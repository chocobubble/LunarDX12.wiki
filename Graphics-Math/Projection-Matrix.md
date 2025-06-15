# Projection Matrix (투영 행렬)

## 기본 개념

**투영 행렬의 각 행 역할:**
- **1행**: X축 스케일링과 변환
- **2행**: Y축 스케일링과 변환  
- **3행**: Z축 변환 (깊이 정보)
- **4행**: 원근 나눗셈을 위한 w 성분

### 주요 용도
- 원근 투영(Perspective Projection) 또는 직교 투영(Orthographic Projection)
- 뷰 프러스텀(View Frustum) 정의
- 클리핑 공간으로의 변환

## 수학적 원리

### 1. 원근 투영의 기본 원리

**핀홀 카메라 모델**을 기반으로 합니다:
- 3D 점 (x, y, z)를 2D 화면 (x', y')로 투영
- 시점(eye)에서 투영면(projection plane)까지의 거리를 이용

**기본 투영 공식:**
```
x' = (d * x) / z
y' = (d * y) / z
```
여기서 `d`는 시점에서 투영면까지의 거리

### 2. 뷰 프러스텀(View Frustum) 정의

투영에 필요한 매개변수들:
- **fov**: 시야각 (Field of View)
- **aspect**: 화면 비율 (width/height)
- **near**: 근거리 클리핑 평면
- **far**: 원거리 클리핑 평면

### 3. 투영 행렬 유도 과정

**Step 1: 정규화된 장치 좌표(NDC)로 변환**

X축 변환:
```
x_ndc = x / (z * tan(fov/2))
```

Y축 변환:
```
y_ndc = y / (z * tan(fov/2) * aspect)
```

**Step 2: Z축 깊이 변환**

Z값을 [0,1] 범위로 매핑:
```
z_ndc = (z - near) / (far - near)
```

하지만 원근 나눗셈을 고려하여:
```
z_ndc = (far * z - far * near) / (z * (far - near))
```

**Step 3: 동차 좌표계 적용**

4x4 행렬로 표현하기 위해 w = z로 설정

## 원근 투영

### 투영 행렬 구조

```
[  1/(tan(fov/2)*aspect)    0              0                    0        ]
[  0                        1/tan(fov/2)   0                    0        ]
[  0                        0              far/(far-near)       1        ]
[  0                        0              -near*far/(far-near) 0        ]
```

### 수학적 변환 과정

```
[x']   [P11  0   0   0 ] [x]   [P11*x        ]
[y'] = [0   P22  0   0 ] [y] = [P22*y        ]
[z']   [0    0  P33 P34] [z]   [P33*z + P34 ]
[w']   [0    0   1   0 ] [1]   [z           ]
```

원근 나눗셈 후:
```
x_screen = x'/w' = (P11*x)/z
y_screen = y'/w' = (P22*y)/z
z_depth = z'/w' = (P33 + P34/z)
```
