# [2025-06-16] 텍스처 시스템 구현

## 목표
3D 큐브에 텍스처를 적용하여 더욱 사실적인 렌더링을 구현

## 결과

![texture](../images/texture.png)

## 🐛 해결한 문제들

### 1. 큐브가 까맣게 나오는 문제 (텍스처 적용 후)
**문제 상황**: 텍스처 시스템을 구현한 후 큐브가 검은색으로 렌더링되는 문제

**원인 분석**: Command List와 Command Allocator를 리셋하지 않아서 발생한 문제였습니다.
- 텍스처 업로드 과정에서 Command List를 사용한 후 리셋하지 않음
- 이후 렌더링 명령들이 제대로 기록되지 않음

**해결 방법**:
```cpp
void MainApp::InitializeTextures()
{
    // 텍스처 로딩 전에 Command List 리셋
    m_commandAllocator->Reset();
    m_commandList->Reset(m_commandAllocator.Get(), nullptr);
    
    // 텍스처 로딩 및 업로드
    m_texture = Utils::LoadSimpleTexture(
        m_device.Get(), 
        m_commandList.Get(), 
        texturePath, 
        m_textureUploadBuffer
    );
    
    // Command List 실행 후 완료 대기
}
```

**왜 이런 문제가 발생했는가?**
Command List를 재사용하기 전에 반드시 리셋해야 합니다. 텍스처 업로드 과정에서 Command List를 사용한 후 리셋하지 않으면, 이후의 렌더링 명령들이 올바르게 기록되지 않아 화면이 검게 나타납니다.

**관련 커밋**: c4c274d

## 주요 변경사항

### 수정된 파일들
- `Utils.cpp/h` - `LoadSimpleTexture` 함수 추가
- `MainApp.cpp/h` - 텍스처 시스템 통합, SRV 생성
- `Cube.cpp` - 버텍스에 텍스처 좌표 추가
- `VertexShader.hlsl` - 텍스처 좌표 전달
- `PixelShader.hlsl` - 텍스처 샘플링 구현

## 구현 내용

### 1. 텍스처 로딩 시스템
- **STB Image 라이브러리**: 다양한 이미지 포맷 지원 (PNG, JPG, BMP 등) 하므로 사용

### 2. DirectX 12 텍스처 파이프라인
- **Texture2D 리소스**: GPU 메모리에 텍스처 데이터 저장
- **버텍스 셰이더**: 텍스처 좌표 전달
- **픽셀 셰이더**: 텍스처 샘플링 및 색상 출력


## 🔗 관련 링크

### 관련 PR
- [PR #5](https://github.com/chocobubble/LunarDX12/pull/5)

### 관련 커밋
- [c4c274d](https://github.com/chocobubble/LunarDX12/commit/c4c274d) - 텍스처 적용 후 큐브가 까맣게 렌더링되는 문제 수정