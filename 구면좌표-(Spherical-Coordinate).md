![](https://user-images.githubusercontent.com/33519279/56102994-598c0a00-5f6b-11e9-9ba4-c5fd34e81dff.png)

**원점 O와 좌표공간 위의 임의의 점P에 대해서, 점P를 xy 평면 위로 정사영시킨 점을 Q.**

원점 O와 점P 사이의 거리를 OP = p
선분 OQ가 x축 양의 방향과 이루는 각의 키기를 θ
선분 OP가 z축 양의 방향과 이루는 각의 크기를 Φ

점 P의 좌표를 P(p, θ, Φ) 로 나타내는 좌표계를 **구면좌표계(Spherical Coordinate System)** 이라 한다.


![](https://user-images.githubusercontent.com/33519279/56103468-fea7e200-5f6d-11e9-8386-38d4e4f9cd32.png)

선분OS 와 선분OP가 평행이므로 ∠POS = ∠OPQ = Φ 이다.
따라서 삼각형POQ에 대해 ∠OQP = 90˚ 이므로 

z = p * cosΦ
r = p * sinΦ

삼각형QOR에 대해, ∠QOR = θ, ∠QRO = 90˚ 이므로

x = r * cosθ

y = r * sinθ

따라서, 다음과 같은 관계식이 가능하다.

**x = r * cosθ = p * sinΦ * cosθ**

**y = r * sinθ = p * sinΦ * sinθ**

**z = p * cosΦ**


이는 곧 **직교좌표와 구면좌표의 관계식**


관계식 변형하면 다음 식을 얻을 수 있다.

p² = x² + y² + z²

tanθ = y / x

tanΦ = √(x²+y²) / z


( 구면좌표는 평상시 계산의 편의상 범위를 p ≥ 0, 0 ≤ θ ≤ 2π. 0 ≤ Φ ≤ π 로 제한함 )
