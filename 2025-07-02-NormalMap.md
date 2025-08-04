# [2025-07-02] 노멀 매핑 시스템 구현

## 목표
Normal Mapping 기법을 구현하여 표면의 세밀한 디테일을 표현하고, TBN(Tangent-Bitangent-Normal) 공간 변환을 통한 사실적인 조명 효과 구현

## 결과 

![노말맵](images/normalmap.gif)

## 🐛 해결한 문제들

### 1. 조명 효과가 이상한 문제
**문제 상황**: Normal Map과 조명 계산이 제대로 작동하지 않아 최종 렌더링 결과가 나오지 않는 문제

**원인 분석**: 
- Fresnel 계산에서 잘못된 파라미터 사용
- Specular 계산 결과가 제대로 적용되지 않음

**해결 방법**:
```hlsl
// BasicPixelShader.hlsl - Material 시스템 개선
cbuffer Material : register(b2)
{
    float4 diffuseAlbedo;
    float3 fresnelR0;
    float shininess;  // roughness에서 shininess로 변경
}

// Shininess 계산 개선
float CalculateRoughnessFactor(float3 halfVector, float3 normalVector, float shininess)
{
    shininess *= 256.0f;  // 적절한 범위로 스케일링
    return pow(saturate(dot(halfVector, normalVector)), shininess) * (shininess + 8.0f) / 8.0f;
}

// Fresnel 계산 수정
float3 SchlickFresnel(float3 R0, float3 normalVector, float3 halfVector)
{
    float cosTheta = max(dot(halfVector, normalVector), 0.0);  // 올바른 파라미터 사용
    return R0 + (1 - R0) * pow((1 - cosTheta), 5);
}
```

**관련 커밋**: badb458

### 2. WorldInvTranspose 행렬 적용 누락 문제
**문제 상황**: Normal 벡터 변환 시 올바른 변환 행렬을 사용하지 않아 조명 계산이 부정확한 문제

**원인 분석**: 
- Normal 벡터에 World 행렬을 직접 적용
- Non-uniform scaling 시 Normal 벡터가 왜곡됨
- WorldInvTranspose 행렬이 상수 버퍼에 정의되지 않음

**해결 방법**:
```cpp
// ConstantBuffers.h - ObjectConstants에 WorldInvTranspose 추가
struct ObjectConstants
{
    DirectX::XMFLOAT4X4 World;
    DirectX::XMFLOAT4X4 WorldInvTranspose;  // 추가
    int textureIndex;
    float dummy[3];
};

// Geometry.cpp - WorldInvTranspose 계산
void Geometry::UpdateObjectConstants()
{
    XMStoreFloat4x4(&m_objectConstants.WorldInvTranspose, 
        XMMatrixTranspose(XMMatrixInverse(nullptr, XMLoadFloat4x4(&m_objectConstants.World))));
    m_objectCB->CopyData(&m_objectConstants, sizeof(ObjectConstants));
    m_needsConstantBufferUpdate = false;
}
```

```hlsl
// BasicVertexShader.hlsl - Normal 변환에 WorldInvTranspose 사용
cbuffer ObjectConstants : register(b1)
{
    float4x4 world;
    float4x4 worldInvTranspose;  // 추가
    int textureIndex;
}

PixelIn main(VertexIn vIn)
{
    // Normal 벡터에 WorldInvTranspose 적용
    pIn.normal = mul(vIn.normal, (float3x3)worldInvTranspose);
    pIn.tangent = mul(vIn.tangent, (float3x3)world);
    
    return pIn;
}
```
**관련 커밋**: 4df5267

### 3. Normal Map 버퍼를 Shadow Map 버퍼가 덮어쓰는 문제
**문제 상황**: Normal Map 텍스처가 Shadow Map 텍스처로 덮어써지는 문제

**원인 분석**: SRV 디스크립터 힙에서 Shadow Map의 슬롯 위치가 Normal Map과 충돌
- Normal Map: 슬롯 4번 사용
- Shadow Map: 슬롯 4번으로 SRV 생성 (동일한 위치)
- Shadow Map SRV 생성 시 Normal Map SRV를 덮어씀

**해결 방법**:
```cpp
// ShadowManager.cpp - Shadow Map SRV 슬롯 위치 변경
void ShadowManager::CreateSRV(ID3D12Device* device, ID3D12DescriptorHeap* srvHeap)
{
    D3D12_CPU_DESCRIPTOR_HANDLE srvHandle = srvHeap->GetCPUDescriptorHandleForHeapStart();
    
    // 기존: 4번 슬롯 사용 (Normal Map과 충돌)
    // srvHandle.ptr += 4 * device->GetDescriptorHandleIncrementSize(D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV);
    
    // 수정: 6번 슬롯으로 이동
    srvHandle.ptr += 6 * device->GetDescriptorHandleIncrementSize(D3D12_DESCRIPTOR_HEAP_TYPE_CBV_SRV_UAV);
    
    device->CreateShaderResourceView(m_shadowTexture.Get(), &srvDesc, srvHandle);
}
```
**관련 커밋**: 05fd86c

### 4. Normal과 Tangent를 World Space로 변환하지 않은 문제
**문제 상황**: 객체가 회전할 때 Normal Map 효과가 함께 회전하지 않는 문제

**원인 분석**: Normal과 Tangent 벡터가 로컬 공간에 머물러 있음
- World 변환 행렬이 Normal/Tangent에 적용되지 않음
- 객체 회전 시 조명 계산이 부정확함
- 정점 위치 계산도 잘못되어 있음

**해결 방법**:
```hlsl
// BasicVertexShader.hlsl - World Space 변환 수정
PixelIn main(VertexIn vIn)
{
    PixelIn pIn;
    float4 pos = float4(vIn.pos, 1.0f);
    
    // 정점 위치 변환 수정
    float4 posW = mul(pos, world);
    pIn.posW = posW.xyz; 
    
    float4 posWV = mul(posW, view); 
    float4 posWVP = mul(posWV, projection);
    pIn.pos = posWVP;
    
    pIn.color = vIn.color;
    pIn.texCoord = vIn.texCoord;
    
    // Normal과 Tangent를 World Space로 변환
    pIn.normal = mul(vIn.normal, (float3x3)world);
    pIn.tangent = mul(vIn.tangent, (float3x3)world);
    
    return pIn;
}
```

**관련 커밋**: 5a282ae

### 5. TBN 공식 수정
**문제 상황**: 보간과 변환 과정에서 Tangent와 Normal 벡터의 직교성이 깨져 TBN 행렬이 부정확한 문제

**원인 분석**: 정점 셰이더에서 픽셀 셰이더로 보간되는 과정에서 Tangent와 Normal 벡터의 직교성이 손실
- 보간 과정에서 벡터들이 더 이상 수직이 아님
- 비직교 TBN 행렬로 인한 부정확한 공간 변환
- Normal Map의 접선 공간 벡터가 잘못 변환됨

**해결 방법**:
```hlsl
// common.hlsl - GetTBN 함수에서 Gram-Schmidt 직교화 적용
float3x3 GetTBN(float3 normal, float3 tangent)
{
    float3 N = normalize(normal);
    float3 T = normalize(tangent);
    
    // Gram-Schmidt 직교화 과정 추가
    T = normalize(T - dot(T, N) * N);
    
    float3 B = cross(N, T);
    
    return float3x3(T, B, N);
}

// NormalTSToWS 함수명도 더 명확하게 변경
float3 NormalTSToWS(float3 normalSample, float3x3 TBN)
{
    float3 n = normalSample * 2.0f - 1.0f;
    return normalize(mul(n, TBN));
}
```
**관련 커밋**: 3716d61

### 6. 텍스처가 로드되지 않는 문제
**문제 상황**: Normal Map 텍스처가 제대로 로드되지 않고 흰색 텍스처로 표시되는 문제

**원인 분석**: RenderDoc 확인 결과 512x64 같은 다른 사이즈의 흰색 텍스처로 로드됨
- 텍스처 로딩 과정에서 포맷 변환 오류
- DDS 텍스처 로드 시 잘못된 파라미터 사용
- 텍스처 바인딩 순서 문제

**해결 방법**:
```cpp
// TextureManager.cpp - 텍스처 로딩 개선
// DDS 텍스처 로드 시 올바른 파라미터 사용
// 텍스처 포맷 검증 및 오류 처리 강화
```
**관련 커밋**: 95cfcc0

## 구현 내용

### 1. TBN(Tangent-Bitangent-Normal) 공간 변환
- **Tangent 벡터 계산**: 삼각형의 UV 좌표와 정점 위치를 이용한 자동 Tangent 계산
- **접선 공간 변환**: Normal Map의 접선 공간 벡터를 월드 공간으로 변환

### 2. 노멀 벡터 시각화 시스템
- **지오메트리 셰이더 활용**: 정점에서 노멀 벡터를 라인으로 확장하여 실시간 디버깅
- **색상 매핑**: 노멀 벡터의 방향을 RGB 색상으로 표현

## 주요 변경사항

### 새로 추가된 파일들
- `Shaders/NormalVertexShader.hlsl` - 노멀 벡터 시각화용 정점 셰이더
- `Shaders/NormalGeometryShader.hlsl` - 노멀 벡터를 라인으로 렌더링하는 지오메트리 셰이더
- `Shaders/NormalPixelShader.hlsl` - 노멀 벡터 시각화용 픽셀 셰이더
- `Shaders/common.hlsl` - 공통 셰이더 상수 및 구조체 정의
- `LightViewModel.cpp/h` - 조명 시스템 UI 제어를 위한 ViewModel
- `PerformanceProfiler.cpp/h` - 성능 측정 및 프로파일링 시스템
- `PerformanceViewModel.cpp/h` - 성능 데이터 UI 바인딩 ViewModel

### 수정된 파일들
- `Shaders/BasicVertexShader.hlsl` - Tangent 공간 변환 및 TBN 행렬 계산
- `Shaders/BasicPixelShader.hlsl` - Normal Map 샘플링 및 조명 계산 개선
- `Geometry/Geometry.cpp/h` - Tangent 벡터 자동 계산 및 노멀 시각화 기능
- `LunarGUI.cpp/h` - 체크박스, 슬라이더 등 UI 컨트롤 확장
- `SceneRenderer.cpp/h` - 노멀 시각화 렌더링 파이프라인 추가

## 🔗 관련 링크

### 관련 PR
- [PR #12](https://github.com/chocobubble/LunarDX12/pull/12) - Normal Mapping System

### 관련 커밋
- [8d00723](https://github.com/chocobubble/LunarDX12/commit/8d00723) - PerformanceProfiler 클래스 추가
- [21bf11b](https://github.com/chocobubble/LunarDX12/commit/21bf11b) - PerformanceViewModel 클래스 추가
- [68e88f4](https://github.com/chocobubble/LunarDX12/commit/68e88f4) - Tangent 계산 기능 추가
- [9700a65](https://github.com/chocobubble/LunarDX12/commit/9700a65) - Normal Mapping 디버깅 기능 추가
- [3716d61](https://github.com/chocobubble/LunarDX12/commit/3716d61) - TBN 공식 수정 (Gram-Schmidt 직교화)
- [5a282ae](https://github.com/chocobubble/LunarDX12/commit/5a282ae) - Normal, Tangent World Space 변환 수정
- [9ce33e7](https://github.com/chocobubble/LunarDX12/commit/9ce33e7) - Normal Map, Shadow Map, Light 통합 적용
- [00abf3f](https://github.com/chocobubble/LunarDX12/commit/00abf3f) - 카메라 이동 속도 수정 (Delta time 단위 변경)
- [95cfcc0](https://github.com/chocobubble/LunarDX12/commit/95cfcc0) - 텍스처 로드 문제 수정
- [4df5267](https://github.com/chocobubble/LunarDX12/commit/4df5267) - WorldInvTranspose 행렬 적용
- [d5fa389](https://github.com/chocobubble/LunarDX12/commit/d5fa389) - Normal Map On/Off 기능 추가
- [18a058c](https://github.com/chocobubble/LunarDX12/commit/18a058c) - Normal 벡터 시각화 렌더링
- [d0bf379](https://github.com/chocobubble/LunarDX12/commit/d0bf379) - LightViewModel 추가
- [43a7d58](https://github.com/chocobubble/LunarDX12/commit/43a7d58) - 디버깅용 Light Cube 생성
- [05fd86c](https://github.com/chocobubble/LunarDX12/commit/05fd86c) - Normal Map 버퍼 충돌 문제 수정
- [badb458](https://github.com/chocobubble/LunarDX12/commit/badb458) - 조명 효과 종합 수정
