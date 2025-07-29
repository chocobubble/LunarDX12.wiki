# [2025-06-10] Constant Buffer 추가

## 📈 결과

### 삼각형 회전 렌더링 결과
![triangle](../images/triangle.gif)

## 🎯 목표
기본 렌더링 시스템에 Constant Buffer를 추가해서 GPU로 데이터를 전달할 수 있게 하고, 타이머를 만들어서 삼각형의 회전을 구현하는 것이 목표였습니다. 

## ⚡ 주요 변경사항

### 새로 추가된 파일들
- `ConstantBuffers.cpp/h` - Constant Buffer 관리 클래스 
- `LunarTimer.cpp/h` - 게임 타이머 시스템 

### 수정된 파일들
- `LunarConstants.cpp/h` - Constants에서 이름 변경 
- `MainApp.cpp/h` - Constant Buffer 연동 및 회전 로직 추가 
- `VertexShader.hlsl` - Constant Buffer 사용하도록 셰이더 수정 

## 🔧 구현 내용

### 1. Constant Buffer 시스템
GPU로 데이터를 전달할 수 있는 Constant Buffer를 구현했습니다.

### 2. ImGui import
ImGui 를 렌더링 되도록 기능을 구현했습니다.

### 3. 타이머 시스템
시간의 흐름에 따른 회전을 위한 타이머 시스템을 구현했습니다.

### 4. 회전 애니메이션 구현
시간에 따라 삼각형이 회전하는 애니메이션을 구현했습니다.  
기능 테스트를 위해 임시로 eyeWorld 값을 수정하였고, 셰이더에서 이 값을 이용하는 방식으로 구현했습니다.

## 🐛 해결한 문제들

### 1. ImGui 가 렌더링되지 않는 문제
**문제 상황**: ImGui 렌더링 코드를 작성했으나 최종 출력 화면에는 렌더링되지 않는 문제가 발생

**원인 분석**: ImGui 를 먼저 렌더링하고 이후 게임 화면이 렌더링되면서 GUI 를 가리는 문제였습니다.

**해결 방법**: ImGui 의 렌더링 순서를 마지막으로 옮겼습니다.

## 🔗 관련 링크

### 관련 PR
- [PR #2](https://github.com/chocobubble/LunarDX12/pull/2) 

### 관련 커밋
- [cde059d](https://github.com/chocobubble/LunarDX12/commit/cde059d) - PR #2 
- [66ab271](https://github.com/chocobubble/LunarDX12/commit/66ab271) - Add ImGui