# Quaternion Mathematics

## 기본 정의

Quaternion은 4차원 수 체계로, 3D 회전을 표현하는 데 사용

**표현:**
```
q = w + xi + yj + zk
```
- `w`: 스칼라 부분 (실수)
- `(x, y, z)`: 벡터 부분 (허수)
- `i², j², k² = ijk = -1`

## 축-각도에서 Quaternion 변환

축 벡터 `(ax, ay, az)`와 회전 각도 `θ`에서:

```
q = cos(θ/2) + sin(θ/2)(ax·i + ay·j + az·k)
```

**성분별:**
- `w = cos(θ/2)`
- `x = ax · sin(θ/2)`
- `y = ay · sin(θ/2)`
- `z = az · sin(θ/2)`

## 오일러 각도에서 Quaternion 변환

Yaw(ψ), Pitch(θ), Roll(φ)에서 ZYX 순서로:

**반각 계산:**
- `cy = cos(ψ/2)`, `sy = sin(ψ/2)`
- `cp = cos(θ/2)`, `sp = sin(θ/2)`
- `cr = cos(φ/2)`, `sr = sin(φ/2)`

**최종 Quaternion:**
```
x = cr·sp·cy + sr·cp·sy
y = cr·cp·sy - sr·sp·cy
z = sr·cp·cy - cr·sp·sy
w = cr·cp·cy + sr·sp·sy
```

## Quaternion 곱셈 (Hamilton Product)

두 Quaternion `q₁ = (w₁, x₁, y₁, z₁)`과 `q₂ = (w₂, x₂, y₂, z₂)`의 곱:

```
q₁ * q₂ = (w₁w₂ - x₁x₂ - y₁y₂ - z₁z₂) + 
          (w₁x₂ + x₁w₂ + y₁z₂ - z₁y₂)i +
          (w₁y₂ - x₁z₂ + y₁w₂ + z₁x₂)j +
          (w₁z₂ + x₁y₂ - y₁x₂ + z₁w₂)k
```

**성분별:**
- `w = w₁w₂ - x₁x₂ - y₁y₂ - z₁z₂`
- `x = w₁x₂ + x₁w₂ + y₁z₂ - z₁y₂`
- `y = w₁y₂ - x₁z₂ + y₁w₂ + z₁x₂`
- `z = w₁z₂ + x₁y₂ - y₁x₂ + z₁w₂`

## Quaternion을 회전 행렬로 변환

Quaternion `q = (w, x, y, z)`에서 DirectX(Left-handed, Row-major) 4×4 회전 행렬:

```
R = [1-2(y²+z²)  2(xy+wz)   2(xz-wy)   0]
    [2(xy-wz)    1-2(x²+z²) 2(yz+wx)   0]
    [2(xz+wy)    2(yz-wx)   1-2(x²+y²) 0]
    [0           0          0          1]
```

**성분별 계산:**
```
m00 = 1 - 2(y² + z²)    m01 = 2(xy + wz)        m02 = 2(xz - wy)        m03 = 0
m10 = 2(xy - wz)        m11 = 1 - 2(x² + z²)    m12 = 2(yz + wx)        m13 = 0
m20 = 2(xz + wy)        m21 = 2(yz - wx)        m22 = 1 - 2(x² + y²)    m23 = 0
m30 = 0                 m31 = 0                 m32 = 0                 m33 = 1
```

**최적화된 계산 (중복 계산 제거):**
```
xx = x²,  yy = y²,  zz = z²
xy = xy,  xz = xz,  yz = yz
wx = wx,  wy = wy,  wz = wz

m00 = 1 - 2(yy + zz)    m01 = 2(xy + wz)        m02 = 2(xz - wy)
m10 = 2(xy - wz)        m11 = 1 - 2(xx + zz)    m12 = 2(yz + wx)
m20 = 2(xz + wy)        m21 = 2(yz - wx)        m22 = 1 - 2(xx + yy)
```

### 수학적 유도 과정

**기본 원리:**
Quaternion `q = w + xi + yj + zk`로 벡터 `v`를 회전시키는 공식:
```
v' = q * v * q⁻¹
```

**단위 Quaternion에서 q⁻¹ = q*:**
```
q* = w - xi - yj - zk (켤레)
```

**벡터를 순수 Quaternion으로 표현:**
```
v = 0 + vₓi + vᵧj + vᵤk
```

**회전 공식 전개:**
```
v' = (w + xi + yj + zk) * (vₓi + vᵧj + vᵤk) * (w - xi - yj - zk)
```

**Quaternion 곱셈 규칙:**
- `i² = j² = k² = -1`
- `ij = k`, `jk = i`, `ki = j`
- `ji = -k`, `kj = -i`, `ik = -j`

## 정규화

Quaternion의 크기(norm):
```
||q|| = √(w² + x² + y² + z²)
```

단위 Quaternion (정규화):
```
q̂ = q / ||q|| = (w/||q||, x/||q||, y/||q||, z/||q||)
```

## 켤레 (Conjugate)

```
q* = w - xi - yj - zk = (w, -x, -y, -z)
```

## 역원 (Inverse)

단위 Quaternion의 경우:
```
q⁻¹ = q*
```

일반적인 경우:
```
q⁻¹ = q* / ||q||²
```

## 두 벡터 간의 회전 구하기

벡터 `v₁`에서 벡터 `v₂`로의 회전을 나타내는 Quaternion을 구하는 방법:

**1단계: 회전축 구하기**
```
회전축 = v₁ × v₂  (외적)
```

**2단계: 회전각 구하기**
```
cos θ = (v₁ · v₂) / (||v₁|| × ||v₂||)
θ = arccos(cos θ)
```

**3단계: Quaternion 생성**
```
axis_normalized = 회전축 / ||회전축||
q = cos(θ/2) + sin(θ/2) × axis_normalized
```

**예시:**
벡터 (1.5, 0, 0)을 (1, 1, 0.5)로 회전시키는 경우:
- 회전축: 두 벡터 외적 -> (0, -0.75, 1.5) → 정규화: (0, -0.447, 0.894)
- 회전각: arccos(2/3) ≈ 48.19°

## 1인칭 카메라에서의 적용

**Yaw 회전 (Y축):**
```
qyaw = cos(ψ/2) + sin(ψ/2)·j
```

**Pitch 회전 (X축):**
```
qpitch = cos(θ/2) + sin(θ/2)·i
```

**조합 순서:**
```
qfinal = qyaw * qpitch
```

## 벡터를 Quaternion으로 회전시키는 방법

**기본 공식:**
```
v' = q * v * q⁻¹
```

**단계별 과정:**
1. 벡터를 순수 Quaternion으로 변환: `(x, y, z) → (0, x, y, z)`
2. 회전 Quaternion 준비: `q = (w, x, y, z)` (단위 quaternion)
3. 회전 적용: `v' = q * v * q*`
4. 결과에서 벡터 추출: `(0, x', y', z') → (x', y', z')`