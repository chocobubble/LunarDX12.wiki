# [2025-06-30] 섀도우 매핑 시스템 구현

## 목표
Shadow Mapping 기법을 구현하여 실시간 그림자 렌더링 시스템을 구축하고, 깊이 버퍼를 활용한 정확한 그림자 계산 구현

## 🐛 해결한 문제들

### 1. D3D12 ERROR: CreateDepthStencilView 디스크립터 힙 오류
**문제 상황**: Shadow Map용 DSV 생성 시 "Specified CPU descriptor handle does not refer to a location in a descriptor heap" 오류 발생

**원인 분석**: DSV 디스크립터 힙의 크기가 부족했습니다.
- 기존 DSV 힙을 NumDescriptors = 1로 생성
- Shadow Map용 DSV를 추가하면서 힙 크기를 늘리지 않음
- 두 번째 DSV 생성 시 힙 범위를 벗어나는 핸들 참조

**관련 커밋**: b35decc

### 2. 깊이 값이 모두 빨갛게 렌더링되는 문제
**문제 상황**: Shadow Map 디버깅을 위해 깊이 값을 시각화했을 때 모든 객체가 빨간색으로 표시되는 문제

| 문제 상황 |
|-----------|
| ![깊이 값 빨간색](../images/depth_red_problem.jpg) |
| 모든 깊이 값이 1.0 (빨간색)으로 표시 |

**원인 분석**: Orthographic 투영 행렬의 수식이 잘못되었음
- 잘못된 Orthographic 행렬로 인해 모든 객체가 NDC 범위를 벗어남
- 클리핑된 객체들의 깊이 값이 모두 1.0으로 설정됨

**해결 방법**:
```cpp
// MathUtils.cpp - 올바른 Orthographic 행렬 구현
XMMATRIX MathUtils::CreateOrthographicOffCenterLH(float left, float right, float bottom, float top, float zNear, float zFar)
{
    float reciprocalWidth = 1.0f / (right - left);
    float reciprocalHeight = 1.0f / (top - bottom);
    float reciprocalDepth = 1.0f / (zFar - zNear);

    return XMMATRIX(
        2.0f * reciprocalWidth, 0.0f, 0.0f, 0.0f,
        0.0f, 2.0f * reciprocalHeight, 0.0f, 0.0f,
        0.0f, 0.0f, reciprocalDepth, 0.0f,
        -(left + right) * reciprocalWidth, -(top + bottom) * reciprocalHeight, -zNear * reciprocalDepth, 1.0f
    );
}
```
**관련 커밋**: 62ebc0c

### 3. 그림자 경쟁 현상 (Z-Fighting)
**문제 상황**: 그림자가 흰색과 검은색으로 번갈아 나타나는 패턴 발생

| 문제 상황 | 해결 후 |
|-----------|---------|
| ![그림자 경쟁 현상](../images/shadow_acne.png) | ![깔끔한 그림자](../images/shadow_acne_fixed.png) |
| 그림자 영역에서 흰검 패턴 반복 | 부드럽고 일관된 그림자 |

**원인 분석**: Shadow Map의 해상도 한계로 인한 정밀도 부족
- 표면과 Shadow Map 깊이 값의 미세한 차이

**해결 방법**:
```cpp
// PipelineStateManager.cpp - Depth Bias 설정
void PipelineStateManager::BuildShadowPSO(ID3D12Device* device)
{
    D3D12_GRAPHICS_PIPELINE_STATE_DESC psoDesc = basePsoDesc;
    
    // Depth Bias 설정으로 Shadow Acne 방지
    psoDesc.RasterizerState.DepthBias = 100000;           // 상수 바이어스
    psoDesc.RasterizerState.DepthBiasClamp = 0.0f;        // 바이어스 최대값
    psoDesc.RasterizerState.SlopeScaledDepthBias = 1.0f;  // 기울기 기반 바이어스
    
    THROW_IF_FAILED(device->CreateGraphicsPipelineState(&psoDesc, IID_PPV_ARGS(m_shadowPSO.GetAddressOf())));
}
```
**관련 커밋**: ab5a33c

## 구현 내용

### 1. Shadow Mapping 파이프라인
- **2-Pass 렌더링**: 1단계에서 Shadow Map 생성, 2단계에서 그림자 적용
- **Orthographic 투영**: 방향광을 위한 직교 투영 행렬 사용

### 2. ShadowManager 아키텍처
- **전용 리소스 관리**: Shadow Map 텍스처, DSV, SRV의 통합 관리
- **NDC 변환**: 라이트 공간에서 텍스처 좌표로의 변환 행렬 제공
- **디버깅 지원**: Shadow Map 시각화 및 실시간 파라미터 조정

## 주요 변경사항

### 새로 추가된 파일들
- `ShadowManager.cpp/h` - Shadow Map 리소스 및 렌더링 관리
- `ShadowViewModel.cpp/h` - Shadow Map 파라미터 UI 제어
- `Shaders/ShadowMapVertexShader.hlsl` - Shadow Map 생성용 정점 셰이더
- `Shaders/ShadowMapPixelShader.hlsl` - Shadow Map 생성용 픽셀 셰이더

### 수정된 파일들
- `SceneRenderer.cpp/h` - 2-Pass 렌더링 파이프라인 구현
- `MathUtils.cpp/h` - Orthographic 투영 행렬 및 NDC 변환 행렬 추가
- `PipelineStateManager.cpp/h` - Shadow Map 전용 PSO 및 Depth Bias 설정
- `Shaders/BasicPixelShader.hlsl` - Shadow Map 샘플링 및 그림자 계산
- `LightingSystem.cpp/h` - 라이트 공간 변환 행렬 계산

## 🔗 관련 링크

### 관련 PR
- [PR #11](https://github.com/chocobubble/LunarDX12/pull/11) - Shadow Mapping System

### 관련 커밋
- [bc395e9](https://github.com/chocobubble/LunarDX12/commit/bc395e9) - ShadowManager 클래스 추가
- [b35decc](https://github.com/chocobubble/LunarDX12/commit/b35decc) - SRV, DSV 힙 리팩터링
- [62ebc0c](https://github.com/chocobubble/LunarDX12/commit/62ebc0c) - Orthographic 잘못된 수식 값 수정
- [ab5a33c](https://github.com/chocobubble/LunarDX12/commit/ab5a33c) - Shadow Acne 수정
- [33b72ee](https://github.com/chocobubble/LunarDX12/commit/33b72ee) - Shadow Mapping 디버깅 기능