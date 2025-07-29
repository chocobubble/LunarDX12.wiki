# [2025-06-12] 3D 큐브 렌더링

## 📈결과

### 3D 큐브 렌더링 결과
![Cube](../images/Lunar-2025-06-14-cube.gif)

## 🎯 목표
삼각형에서 더 나아가 3D 큐브를 렌더링

## ⚡ 주요 변경사항

### 새로 추가된 파일들
- `Cube.cpp/h` - 3D 큐브 렌더링 클래스 

### 수정된 파일들
- `MainApp.cpp/h` - 큐브 렌더링으로 전환 
- `VertexShader.hlsl` - 3D 변환 지원하도록 수정 
- `ConstantBuffers.h` - 3D 변환용 상수 추가 

## 🔧 구현 내용

### 1. 3D 큐브 렌더링 시스템
8개 버텍스와 12개 삼각형으로 구성된 큐브를 인덱스 버퍼를 활용해 구현했습니다.

### 2. 큐브 회전
큐브의 6면이 잘 렌더링되는 지 확인하기 위해 시간에 따른 큐브의 회전을 구현했습니다.

## 🐛 해결한 문제들

### 1. 큐브가 렌더링 안 되는 문제
**문제 상황**: 큐브 데이터를 설정했지만 일부 면이 보이지 않는 문제.

| 문제 상황 | 
|-----------|
| ![큐브 문제](../images/cube_not_rendering.gif) |
| 큐브 일부 면이 렌더링 되지 않음 | 


**원인 분석**: 인덱스 버퍼 안의 인덱스 순서를 잘못 넣어버려서 일부 면의 삼각형들이 counter clock wise 가 되어 그려지지 않았습니다.

**해결 방법**: 각 삼각형의 인덱스 순서를 재지정하였습니다.

**관련 커밋**: dc70f49

### 2. 윈도우 핸들이 null이 되는 문제
**문제 상황**: ImGui 초기화 과정에서 `m_mainWindow`가 null이 되어 크래시가 발생하는 문제

**원인 분석**: 경고 문구 제거를 위해 윈도우 메시지 처리 메서드에 default 를 추가했습니다. 이 추가로 인해 모든 케이스에서 MessageProc 메서드가 return 0 을 호출하게 되었습니다.

**해결 방법**: default 문을 맨 아래로 내리는 방법도 있었지만, 의미없는 default 문을 유지할 필요는  없다고 판단하여 제거했습니다. 

```cpp
--- a/MainApp.cpp
+++ b/MainApp.cpp
@@ -69,7 +69,6 @@ LRESULT MainApp::MessageProc(HWND hWnd, UINT msg, WPARAM wParam, LPARAM lParam)
                        break;
                case WM_DESTROY:
                        ::PostQuitMessage(0);
-               default: ;
                return 0;
        }
        return ::DefWindowProc(hWnd, msg, wParam, lParam);
```
**관련 커밋**: 1d2010b

## 🔗 관련 링크

### 관련 PR
- [PR #3](https://github.com/chocobubble/LunarDX12/pull/3) 

### 관련 커밋
- [d798276](https://github.com/chocobubble/LunarDX12/commit/d798276) - pr #3