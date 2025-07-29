# [2025-06-26] 빌보드 렌더링 시스템 구현

## 목표
Geometry Shader를 활용한 빌보드(Billboard) 렌더링 시스템을 구현하여 항상 카메라를 향하는 2D 스프라이트 효과 구현

## 결과 

![billboard](../images/billboard.png)

## 주요 변경사항

### 새로 추가된 파일들
- `BillboardVertexShader.hlsl` - 빌보드 정점 셰이더
- `BillboardGeometryShader.hlsl` - 점을 사각형으로 확장하는 지오메트리 셰이더
- `BillboardPixelShader.hlsl` - 다중 텍스처 지원 픽셀 셰이더
- `TextureManager.cpp/h` - 텍스처 리소스 중앙 관리 시스템
- `Geometry/Tree.cpp/h` - 빌보드 기반 나무 객체 클래스

### 수정된 파일들
- `PipelineStateManager.cpp/h` - 빌보드 전용 PSO 및 입력 레이아웃 추가
- `SceneRenderer.cpp/h` - 빌보드 렌더링 파이프라인 통합
- `MainApp.cpp/h` - TextureManager 통합 및 텍스처 바인딩 로직 분리
- `Utils.cpp/h` - DDS 텍스처 로딩 기능 추가

## 구현 내용

### 1. Geometry Shader 기반 빌보드 시스템
- **Point Primitive 확장**: 단일 점을 4개 정점의 사각형으로 확장
- **뷰 공간 빌보드**: 카메라 방향을 항상 향하는 2D 스프라이트
- **동적 크기 조절**: 정점 데이터에 포함된 크기 정보로 빌보드 스케일링

```cpp
// BillboardGeometryShader.hlsl - 점을 사각형으로 확장
[maxvertexcount(4)]
void main(point GeometryInput gIn[1], inout TriangleStream<PixelInput> stream, uint primID : SV_PrimitiveID)
{
    float width = gIn[0].size.x * 0.5;
    float height = gIn[0].size.y * 0.5;
    
    // 4개 정점으로 사각형 생성 (top-left, top-right, bottom-left, bottom-right)
    PixelInput pIn;
    pIn.primID = primID;
    
    // UV 좌표와 함께 정점 생성
    pIn.posH = gIn[0].posH + float4(-width, height, 0.0, 0.0);
    pIn.uv = float2(0.0, 0.0);
    stream.Append(pIn);
    // ... 나머지 정점들
}
```

### 2. TextureManager 아키텍처
- **중앙집중식 텍스처 관리**: 모든 텍스처 리소스의 생명주기 관리
- **다중 포맷 지원**: JPG, DDS 등 다양한 텍스처 포맷 로딩

```cpp
// TextureManager.cpp - 텍스처 초기화
void TextureManager::Initialize(ID3D12Device* device, ID3D12GraphicsCommandList* commandList)
{
    // 다양한 포맷의 텍스처 로딩
    Texture wall = {};
    wall.Resource = Utils::LoadSimpleTexture(device, commandList, wallTexturePath, wall.UploadBuffer);
    m_textureMap["wall"] = make_unique<Texture>(wall);
    
    Texture tree1 = {};
    tree1.Resource = Utils::LoadDDSTexture(device, commandList, tree1TexturePath, tree1.UploadBuffer);
    m_textureMap["tree1"] = make_unique<Texture>(tree1);
}
```

### 3. 다중 텍스처 바인딩 시스템
- **Primitive ID 기반 선택**: 지오메트리 셰이더에서 생성된 ID로 텍스처 선택
- **알파 테스팅**: 투명 영역 클리핑을 통한 정확한 빌보드 렌더링

```cpp
// BillboardPixelShader.hlsl - 다중 텍스처 처리
float4 main(PixelInput pIn) : SV_TARGET
{
    // Primitive ID를 기반으로 텍스처 선택
    float4 texColor = pIn.primID % 2 == 0 ?
        g_textureTree2.Sample(g_sampler, pIn.uv) :
        g_textureTree1.Sample(g_sampler, pIn.uv);
    
    // 알파 값이 낮은 픽셀 제거 (투명 영역 처리)
    clip(texColor.w - 0.1);
    return texColor;
}
```

## 🐛 해결한 문제들

### 1. 빌보드가 그려지지 않는 문제
**문제 상황**: 지오메트리 셰이더에서 생성된 빌보드가 화면에 렌더링되지 않는 문제

**원인 분석**: 지오메트리 셰이더에서 정점 순서가 잘못되었음.
- 지오메트리 셰이더에서 반시계 방향으로 정점 생성
- 생성된 삼각형이 백페이스로 인식되어 컬링됨

**해결 방법**:
```cpp
// BillboardGeometryShader.hlsl - 올바른 정점 순서로 수정
// 기존: 잘못된 순서
stream.Append(topLeft);
stream.Append(bottomLeft);
stream.Append(topRight);
stream.Append(bottomRight);

// 수정: Triangle Strip에 맞는 올바른 순서
stream.Append(topLeft);     // 0
stream.Append(topRight);    // 1  
stream.Append(bottomLeft);  // 2
stream.Append(bottomRight); // 3
```
**관련 커밋**: 76cc9a4

### 2. 나무가 하나만 그려지는 문제
**문제 상황**: 여러 개의 나무를 그리려 했지만 하나만 렌더링되는 문제

**원인 분석**: DrawInstanced 호출 시 매개변수를 잘못 설정
- `VertexCountPerInstance`를 1로 설정 (4개 정점 필요)
- `InstanceCount`를 4로 설정 (여러 인스턴스 필요)

**해결 방법**:
```cpp
// Tree.cpp - 올바른 DrawInstanced 매개변수
void Tree::Draw(ID3D12GraphicsCommandList* commandList)
{
    // 기존: 잘못된 매개변수
    commandList->DrawInstanced(1, 4, 0, 0);
    
    // 수정: 4개 정점, 1개 인스턴스
    commandList->DrawInstanced(4, 1, 0, 0);
}
```
**관련 커밋**: 9061f28

### 3. 원하지 않는 텍스처가 그려지는 문제
**문제 상황**: 나무 텍스처 대신 벽 텍스처가 렌더링되는 문제

![not_tree](../images/not_tree.png)

**원인 분석**: `std::unordered_map`을 순회하면서 텍스처를 바인딩 함
- `unordered_map`은 삽입 순서를 보장하지 않음
- 텍스처 바인딩 순서가 예상과 다름
- 셰이더에서 잘못된 텍스처 슬롯 참조

**해결 방법**:
```cpp
// TextureManager.cpp - 명시적 순서로 텍스처 바인딩
void TextureManager::CreateShaderResourceView(ID3D12Device* device)
{
    // 기존: unordered_map 순회 (순서 불확실)
    for (auto& pair : m_textureMap) { ... }
    
    // 수정: 명시적 순서로 바인딩
    std::vector<std::string> textureOrder = {"wall", "tree1", "tree2"};
    for (const auto& textureName : textureOrder) {
        auto it = m_textureMap.find(textureName);
        if (it != m_textureMap.end()) {
            // SRV 생성 및 바인딩
        }
    }
}
```
**관련 커밋**: b86575c

### 4. 빌보드 배경이 검게 그려지는 문제
**문제 상황**: 나무 텍스처의 투명 영역이 검은색으로 렌더링되는 문제

![black_tree](../images/black_tree.png)

**원인 분석**: 알파 채널이 있는 텍스처에서 투명 영역 처리가 되지 않음
- 나무 텍스처는 사각형이지만 실제 나무 부분만 불투명
- 투명 영역도 함께 렌더링되어 검은 사각형으로 표시
- 알파 테스팅 미적용

**해결 방법**:
```cpp
// BillboardPixelShader.hlsl - 알파 테스팅 추가
float4 main(PixelInput pIn) : SV_TARGET
{
    float4 texColor = pIn.primID % 2 == 0 ?
        g_textureTree2.Sample(g_sampler, pIn.uv) :
        g_textureTree1.Sample(g_sampler, pIn.uv);
    
    // 알파 값이 0.1 이하인 픽셀 제거
    clip(texColor.w - 0.1);
    return texColor;
}
```
**관련 커밋**: a4708ab

## 🔗 관련 링크

### 관련 PR
- [PR #10](https://github.com/chocobubble/LunarDX12/pull/10) - Billboard Rendering System

### 관련 커밋
- [9bf157f](https://github.com/chocobubble/LunarDX12/commit/9bf157f) - TextureManager 클래스 추가
- [3080fae](https://github.com/chocobubble/LunarDX12/commit/3080fae) - 텍스처 바인딩 시스템 구현
- [76cc9a4](https://github.com/chocobubble/LunarDX12/commit/76cc9a4) - 빌보드가 그려지지 않는 문제 수정
- [9061f28](https://github.com/chocobubble/LunarDX12/commit/9061f28) - 나무가 하나만 그려지는 문제 수정
- [b86575c](https://github.com/chocobubble/LunarDX12/commit/b86575c) - 원하는 텍스처가 아닌 다른 텍스처가 그려지는 문제 수정
- [a4708ab](https://github.com/chocobubble/LunarDX12/commit/a4708ab) - 사각형 안의 트리가 아닌 부분이 까맣게 그려지는 문제 수정
