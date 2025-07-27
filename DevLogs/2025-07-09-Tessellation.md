# [2025-07-09] 테셀레이션 시스템 구현

## 목표
DirectX12의 Hull Shader와 Domain Shader를 활용한 하드웨어 테셀레이션 시스템을 구현하여 거리 기반 적응적 지오메트리 세분화와 와이어프레임 시각화 구현

## 결과

![Tessellation](../images/tessellation.gif)

## 🐛 해결한 문제들

### 1. Primitive Topology 불일치 오류
**문제 상황**: "The primitive topology does not belong to the appropriate group specified by the current pipeline state" 오류 발생

**원인 분석**: 파이프라인 상태에서 설정한 primitive topology와 실제 그리려는 도형의 primitive topology가 일치하지 않음
- 테셀레이션 PSO는 D3D12_PRIMITIVE_TOPOLOGY_TYPE_PATCH로 설정
- 하지만 지오메트리는 여전히 D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST 사용

**해결 방법**:
```cpp
// Geometry.cpp - 동적 토폴로지 타입 설정
void Geometry::Draw(ID3D12GraphicsCommandList* commandList)
{
    if (m_needsConstantBufferUpdate) UpdateObjectConstants();
    BindObjectConstants(commandList);
    commandList->IASetVertexBuffers(0, 1, &m_vertexBufferView);
    commandList->IASetIndexBuffer(&m_indexBufferView);
    
    // 기존: 고정된 토폴로지
    // commandList->IASetPrimitiveTopology(D3D_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
    
    // 수정: 동적 토폴로지 설정
    commandList->IASetPrimitiveTopology(m_topologyType);
    
    commandList->DrawIndexedInstanced(static_cast<UINT>(m_indices.size()), 1, 0, 0, 0);
}

// SceneRenderer.cpp - 테셀레이션 레이어에 패치 토폴로지 설정
template<typename T>
void SceneRenderer::AddGeometry(const string& name, const Transform& spawnTransform, RenderLayer layer, ...)
{
    auto geometry = make_unique<T>();
    // ... 초기화 코드 ...
    
    // 테셀레이션 레이어인 경우 패치 토폴로지 설정
    if (layer == RenderLayer::Tessellation) 
        geometry->SetTopologyType(D3D_PRIMITIVE_TOPOLOGY_3_CONTROL_POINT_PATCHLIST);
}
```
**관련 커밋**: fce12fd

### 2. 테셀레이션이 적용되지 않는 문제
**문제 상황**: Hull Shader에서 테셀레이션 팩터를 계산했지만 실제로 지오메트리가 세분화되지 않는 문제

**원인 분석**: 평면이 X축 방향으로 크게 스케일링되어 체의 원점과의 거리가 최대가 됨
- 평면의 크기가 (100, 0.2, 100)으로 설정되어 매우 큰 범위
- 카메라와 평면 중심 간의 거리가 항상 테셀레이션 최대 거리(d1=10.0) 초과
- 결과적으로 테셀레이션 팩터가 최소값(1.0)으로 고정됨

**해결 방법**: 평면의 스케일을 줄이고, 평면을 cpu 단계에서 어느정도 세분화 함
```cpp
// MainApp.cpp - 평면 크기 조정
void MainApp::InitializeGeometry()
{
    // 기존: 너무 큰 평면
    // m_sceneRenderer->AddGeometry<Plane>("TessellationPlane", 
    //     {{0, -0.1f, 0}, {0, 0, 0}, {100.0f, 0.2f, 100.0f}}, RenderLayer::Tessellation);
    
    // 수정: 적절한 크기의 평면
    m_sceneRenderer->AddGeometry<Plane>("TessellationPlane", 
        {{0, -0.1f, 0}, {0, 0, 0}, {5.0f, 0.2f, 5.0f}}, RenderLayer::Tessellation);
}
```

```hlsl
// BasicHullShader.hlsl - 거리 기반 테셀레이션 팩터 계산
PatchConstOutput PatchConstantFunc(InputPatch<VertexOut, 3> input, uint patchID : SV_PrimitiveID)
{
    // 패치의 중심점 계산
    float3 centerOfPatch = (input[0].posW + input[1].posW + input[2].posW) / 3.0;
    float distanceFromEye = length(centerOfPatch - eyePos);
    
    // 거리 기반 테셀레이션 팩터 계산
    float d0 = 2.0;   // 최대 테셀레이션 거리
    float d1 = 10.0;  // 최소 테셀레이션 거리
    float tess = 64.0f * saturate((d1 - distanceFromEye) / (d1 - d0)) + 1.0;
    
    PatchConstOutput output;
    output.edges[0] = tess;
    output.edges[1] = tess;
    output.edges[2] = tess;
    output.inside = tess;
    return output;
}
```
**관련 커밋**: 684ca25

## 구현 내용

### 1. 하드웨어 테셀레이션 파이프라인
- **Hull Shader**: 패치 상수 함수를 통한 테셀레이션 팩터 계산 및 제어점 처리
- **Domain Shader**: 무게중심 좌표를 이용한 새로운 정점 생성 및 속성 보간
- **거리 기반 LOD**: 카메라와의 거리에 따른 적응적 테셀레이션 레벨 조정

### 2. 와이어프레임 시각화 시스템
- **이중 PSO**: 일반 렌더링과 와이어프레임 렌더링을 위한 별도 파이프라인 상태
- **레이어별 렌더링**: 테셀레이션 객체와 일반 객체의 분리된 와이어프레임 처리
- **실시간 토글**: UI를 통한 와이어프레임 모드 실시간 전환

## 주요 변경사항

### 새로 추가된 파일들
- `Shaders/BasicHullShader.hlsl` - 테셀레이션 제어 및 패치 상수 함수
- `Shaders/BasicDomainShader.hlsl` - 무게중심 좌표 기반 정점 생성

### 수정된 파일들
- `Geometry/Geometry.cpp/h` - 동적 primitive topology 지원
- `Geometry/Plane.cpp/h` - Z축 기반 평면 생성 및 depthSegments 사용
- `PipelineStateManager.cpp` - 테셀레이션 및 와이어프레임 PSO 추가
- `SceneRenderer.cpp/h` - 테셀레이션 레이어 및 와이어프레임 렌더링 지원
- `LunarConstants.h` - 테셀레이션 관련 상수 및 RenderLayer 추가

## 🔗 관련 링크

### 관련 PR
- [PR #15](https://github.com/chocobubble/LunarDX12/pull/15) - Tessellation System

### 관련 커밋
- [146136a](https://github.com/chocobubble/LunarDX12/commit/146136a) - 와이어프레임 렌더링 분기
- [7f83aa1](https://github.com/chocobubble/LunarDX12/commit/7f83aa1) - Hull, Domain 셰이더 작성
- [fce12fd](https://github.com/chocobubble/LunarDX12/commit/fce12fd) - Primitive Topology 관련 예외 수정
- [05482bb](https://github.com/chocobubble/LunarDX12/commit/05482bb) - Plane 생성 시 Y 대신 Z축 값을 스케일에 사용하도록 수정
- [684ca25](https://github.com/chocobubble/LunarDX12/commit/684ca25) - SV_DomainLocation tri domain에서 float3 수정
