# [2025-06-08] DirectX 12 기본 렌더링 시스템 구현

## 🎯 목표
LunarDX12 프로젝트의 기본 구조를 잡고 DirectX 12로 간단한 삼각형을 렌더링할 수 있는 시스템 구축 

## ⚡ 주요 변경사항

### 새로 추가된 파일들
- `MainApp.cpp/h` - 메인 애플리케이션 클래스 
- `main.cpp` - 애플리케이션 진입점 
- `Logger.cpp/h` - 로깅 시스템 
- `Utils.cpp/h` - 유틸리티 함수들 
- `Constants.cpp/h` - 상수 정의 
- `VertexShader.hlsl` - 버텍스 셰이더 
- `PixelShader.hlsl` - 픽셀 셰이더 

## 🔧 구현 내용
- DirectX12 초기화
- 기본적인 삼각형 렌더링 
- 윈도우 생성 및 메시지 처리

### 관련 PR 
[링크](https://github.com/chocobubble/LunarDX12/pull/1)


## 🐛 해결한 문제들

### 1. 렌더링이 되지 않는 문제
**문제 상황**: 화면이 하얗게만 그려지고 삼각형이 보이지 않는 문제가 발생했습니다.

**원인 분석**: 디버깅 결과 `m_frameIndex`가 0에서 변하지 않음을 확인했습니다. Render Target View Handler의 포인터 위치를 바꾸지 않고 `CreateRenderTargetView`를 같은 위치에 계속 호출하고 있었습니다.

**해결 방법**: 
```cpp
index b2f6b9b..8d48529 100644
--- a/MainApp.cpp
+++ b/MainApp.cpp
@@ -192,9 +192,9 @@ void MainApp::CreateRenderTargetView()
                m_device->CreateRenderTargetView(backBuffer.Get(), nullptr, m_rtvHandle);
 
                m_renderTargets[i] = backBuffer;
-               // TODO
-               // m_rtvHandle
-               // backBuffer->Release();
+               
+               // Increment the handle for the next RTV
+               m_rtvHandle.ptr += m_renderTargetViewDescriptorSize;
        }
 }
```
**관련 커밋**: e3bb8b1

### 2. 삼각형이 보이지 않는 문제
**문제 상황**: 렌더링은 되지만 삼각형이 그려지지 않고, 화면 전체가 파랗게 그려지는 문제 (clear 색상만 보임)

**원인 분석**: 디버깅 결과 `vertexBufferView`에서 `SizeInBytes`와 `StrideInBytes`의 수치가 서로 뒤바뀌어 있는 것을 확인했습니다.

**해결 방법**:
```cpp
// 수정 전 (잘못된 코드)
m_vertexBufferView.SizeInBytes = sizeof(Vertex);
m_vertexBufferView.StrideInBytes = sizeof(triangleVertices);

// 수정 후 (올바른 코드)
m_vertexBufferView.SizeInBytes = sizeof(triangleVertices);
m_vertexBufferView.StrideInBytes = sizeof(Vertex);
```
**관련 커밋**: 1c3bbb7

### 3. 픽셀 색상이 의도와 다른 문제
**문제 상황**: 삼각형은 렌더링되지만 색상이 의도한 값과 다르게 나오는 문제

**원인 분석**: `D3D12_INPUT_ELEMENT_DESC` 선언부에서 POSITION 과 COLOR 의 offset 값을 같게 설정했습니다. 그래서 픽셀셰이더에서 color 의 값에 vertex 값이 세팅되었습니다.

**해결 방법**: 
```cpp
diff --git a/MainApp.cpp b/MainApp.cpp
index 81f699f..ee49192 100644
--- a/MainApp.cpp
+++ b/MainApp.cpp
@@ -281,7 +281,7 @@ void MainApp::BuildShadersAndInputLayout()
        m_inputLayout =
        {
                { "POSITION", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0},
-               {"COLOR", 0, DXGI_FORMAT_R32G32B32_FLOAT, 0, 0, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0}
+               {"COLOR", 0, DXGI_FORMAT_R32G32B32A32_FLOAT, 0, 12, D3D12_INPUT_CLASSIFICATION_PER_VERTEX_DATA, 0}
        };
 }
```
**관련 커밋**: fb1c620

### 관련 PR
- [PR #1](https://github.com/chocobubble/LunarDX12/pull/1) 