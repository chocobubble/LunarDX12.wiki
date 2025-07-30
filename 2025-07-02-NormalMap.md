# [2025-07-02] 노멀 매핑 시스템 구현

## 목표
Normal Mapping 기법을 구현하여 표면의 세밀한 디테일을 표현하고, TBN(Tangent-Bitangent-Normal) 공간 변환을 통한 사실적인 조명 효과 구현

## 결과 

![노말맵](images/normalmap.gif)

## 🐛 해결한 문제들

### 1. 조명 효과가 이상한 문제
**문제 상황**: Normal Map 적용 후 조명이 부자연스럽게 계산되는 문제

| 문제 상황 | 해결 후 |
|-----------|---------|
| ![조명 계산 오류]images/2025-07-02-normalmap/lighting_wrong.gif) | ![정상 조명 효과]images/2025-07-02-normalmap/lighting_fixed.gif) |
| TBN 행렬 오류로 부자연스러운 조명 | Tangent 직교화 후 올바른 조명 계산 |

**원인 분석**: TBN 행렬 계산에서 Tangent 벡터의 직교화(Orthogonalization)가 누락되었습니다.
- Tangent와 Normal 벡터가 완전히 수직이 아님
- 비직교 TBN 행렬로 인한 부정확한 공간 변환
- Bitangent 계산 시 외적 순서 오류

**해결 방법**:
```hlsl
// BasicPixelShader.hlsl - Tangent 직교화
float3 N = normalize(pIn.normal);
float3 T = normalize(pIn.tangent);

// Gram-Schmidt 직교화 과정
T = normalize(T - dot(T, N) * N);
float3 B = cross(N, T);

// 올바른 TBN 행렬 구성
float3x3 TBN = float3x3(T, B, N);
```
**관련 커밋**: badb458

### 2. Normal Map 버퍼를 Shadow Map 버퍼가 덮어쓰는 문제
**문제 상황**: Normal Map 텍스처가 Shadow Map 텍스처로 덮어써지는 문제

| 문제 상황 | 해결 후 |
|-----------|---------|
| ![텍스처 슬롯 충돌]images/2025-07-02-normalmap/texture_slot_conflict.png) | ![슬롯 분리 완료]images/2025-07-02-normalmap/texture_slots_fixed.png) |
| Normal Map이 Shadow Map으로 덮어써짐 | 각 텍스처가 독립된 슬롯에 바인딩 |

**원인 분석**: SRV 디스크립터 힙에서 Shadow Map의 슬롯 위치가 Normal Map과 충돌했습니다.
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

### 3. Normal과 Tangent를 World Space로 변환하지 않은 문제
**문제 상황**: 객체가 회전할 때 Normal Map 효과가 함께 회전하지 않는 문제

| 문제 상황 | 해결 후 |
|-----------|---------|
| ![로컬 공간 Normal]images/2025-07-02-normalmap/local_space_normal.gif) | ![월드 공간 Normal]images/2025-07-02-normalmap/world_space_normal.gif) |
| 객체 회전 시 조명이 고정됨 | 객체와 함께 조명 효과 회전 |

**원인 분석**: Normal과 Tangent 벡터가 로컬 공간에 머물러 있었습니다.
- World 변환 행렬이 Normal/Tangent에 적용되지 않음
- 객체 회전 시 조명 계산이 부정확함
- WorldInvTranspose 행렬 미적용

**해결 방법**:
```hlsl
// BasicVertexShader.hlsl - World Space 변환
PixelIn main(VertexIn vIn)
{
    PixelIn pIn;
    
    // Normal을 World Space로 변환 (WorldInvTranspose 사용)
    pIn.normal = normalize(mul(vIn.normal, (float3x3)worldInvTranspose));
    
    // Tangent를 World Space로 변환
    pIn.tangent = normalize(mul(vIn.tangent, (float3x3)world));
    
    return pIn;
}
```
**관련 커밋**: 5a282ae

### 4. TBN 공식 수정
**문제 상황**: Bitangent 계산에서 외적 순서가 잘못되어 TBN 행렬이 부정확한 문제

| 문제 상황 | 해결 후 |
|-----------|---------|
| ![잘못된 TBN]images/2025-07-02-normalmap/wrong_tbn.gif) | ![올바른 TBN]images/2025-07-02-normalmap/correct_tbn.gif) |
| 외적 순서 오류로 뒤집힌 조명 | 올바른 외적 순서로 정상 조명 |

**원인 분석**: 외적의 순서에 따라 Bitangent의 방향이 결정됩니다.
- 잘못된 순서: `B = cross(T, N)` (왼손 좌표계)
- 올바른 순서: `B = cross(N, T)` (오른손 좌표계)
- DirectX는 왼손 좌표계이지만 TBN은 오른손 좌표계 규칙 사용

**해결 방법**:
```hlsl
// BasicPixelShader.hlsl - 올바른 Bitangent 계산
float3 N = normalize(pIn.normal);
float3 T = normalize(pIn.tangent - dot(pIn.tangent, N) * N);
float3 B = cross(N, T);  // 순서 수정
```
**관련 커밋**: 3716d61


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

## 아키텍처 개선사항

### 1. 셰이더 모듈화
- **common.hlsl**: 공통 상수 버퍼 및 구조체 정의로 코드 중복 제거
- **셰이더 분리**: 기능별 셰이더 파일 분리로 유지보수성 향상
- **조건부 컴파일**: Normal Map 활성화/비활성화 런타임 제어

### 2. ViewModel 패턴 확장
- **LightViewModel**: 조명 시스템의 UI 제어 분리
- **PerformanceViewModel**: 성능 데이터의 실시간 모니터링
- **데이터 바인딩**: UI와 렌더링 시스템 간의 느슨한 결합

### 3. 성능 프로파일링 시스템
- **실시간 측정**: 프레임 시간, 렌더링 시간 등 성능 지표 수집
- **UI 통합**: ImGui를 통한 성능 데이터 시각화
- **병목 지점 식별**: 렌더링 파이프라인의 성능 분석

## 성능 고려사항

### 1. Tangent 계산 최적화
- **초기화 시점 계산**: 런타임이 아닌 로딩 시점에 Tangent 계산
- **메모리 효율성**: 계산된 Tangent 벡터의 정점 버퍼 통합
- **캐싱**: 동일한 지오메트리의 중복 계산 방지

### 2. 텍스처 바인딩 최적화
- **슬롯 관리**: 텍스처 슬롯의 체계적 관리로 충돌 방지
- **배치 렌더링**: 동일한 텍스처를 사용하는 객체들의 일괄 렌더링
- **압축 텍스처**: DDS 포맷을 통한 메모리 사용량 최적화

### 3. 셰이더 최적화
- **분기 최소화**: 조건부 렌더링의 성능 영향 최소화
- **정밀도 최적화**: 필요에 따른 float/half 정밀도 선택
- **상수 버퍼 정렬**: GPU 메모리 접근 최적화

## 🔗 관련 링크

### 관련 PR
- [PR #12](https://github.com/chocobubble/LunarDX12/pull/12) - Normal Mapping System

### 관련 커밋
- [68e88f4](https://github.com/chocobubble/LunarDX12/commit/68e88f4) - Tangent 계산 기능 추가
- [3716d61](https://github.com/chocobubble/LunarDX12/commit/3716d61) - TBN 공식 수정
- [5a282ae](https://github.com/chocobubble/LunarDX12/commit/5a282ae) - Normal, Tangent World Space 변환 수정
- [9ce33e7](https://github.com/chocobubble/LunarDX12/commit/9ce33e7) - Normal Map, Shadow Map, Light 통합 적용
- [d5fa389](https://github.com/chocobubble/LunarDX12/commit/d5fa389) - Normal Map On/Off 기능 추가
- [18a058c](https://github.com/chocobubble/LunarDX12/commit/18a058c) - Normal 벡터 시각화 렌더링
- [d0bf379](https://github.com/chocobubble/LunarDX12/commit/d0bf379) - LightViewModel 추가
- [05fd86c](https://github.com/chocobubble/LunarDX12/commit/05fd86c) - Normal Map 버퍼 충돌 문제 수정
- [badb458](https://github.com/chocobubble/LunarDX12/commit/badb458) - 조명 효과 이상 문제 수정
