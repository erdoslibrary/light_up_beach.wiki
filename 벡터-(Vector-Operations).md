# 1. 벡터의 기본 연산
## 1.1 덧셈과 뺄셈(vplus, vminus)

### 덧셈
- $\vec{C} = \vec{A} + \vec{B}$ (벡터의 합성)
<img width="573" height="155" alt="image" src="https://github.com/user-attachments/assets/fbc889f8-8ee5-4a8b-96af-e31ac79dd325" />

### 뺄셈
- $\vec{C} = A - B$ (점 B에서 점 A를 향하는 방향 벡터)
- 뺼셈 연산에는 이 두 점의 방향이 중요하다.
<img width="573" height="170" alt="image" src="https://github.com/user-attachments/assets/54664691-bdb3-4cbb-ab79-0c8c4444636b" />

## 1.2 스칼라곱, 나눗셈, 성분별 곱
### 스칼라곱
벡터의 방향은 유지한 채 크기(길이)만 늘리거나 줄이는 연산. 
<img width="532" height="367" alt="image" src="https://github.com/user-attachments/assets/5db6a3d8-aead-4d3f-95bc-3cac6b7734ba" />
(출처: [블로그](https://m.blog.naver.com/chans900/223069791664))

### 성분별 곱(vmult), vmin
#### 색상 연산의 기하학적/물리적 이해
벡터의 성분별 곱(Hadamard Product)을 수행하는 vmult는 3D 기하학보다는 물리적인 빛의 반사와 흡수(Color Blending)를 시뮬레이션하는 핵심 함수입니다. 물체의 고유 색상(Albedo) 벡터와 빛(Light)의 색상 벡터를 vmult하면, 물체가 특정 파장의 빛은 흡수하고 나머지 파장만 반사하는 현실의 물리 현상을 수학적으로 정확히 구현할 수 있습니다.

또한 여러 광원이 중첩되어 색상 값이 허용치(1.0)를 초과하여 과노출(Over-exposure)되는 현상을 방지하기 위해, vmin 함수를 활용해 최종 색상 값을 1.0으로 상한선을 제한하는 데 사용됩니다.
### 나눗셈
나눗셈 구현 시 발생할 수 있는 예외 처리에 대해서는 [여기](#번외)에서 더 자세히 다룹니다.

## 1.3 기하학적 속성들
### 벡터의 길이
단순히 크기를 비교할 때는 vlength2를 사용하는 것이 최적화적인 면에서 좋습니다.(피타고라스 정리) <br>
$|\vec{v}| = \sqrt{x^2 + y^2 + z^2}$

### 벡터의 내적
두 벡터가 얼마나 "같은 방향을 보고 있는가"의 척도입니다. <br>
 $\vec{A} \cdot \vec{B} = |\vec{A}||\vec{B}|\cos\theta$
### 벡터의 외적
두 벡터가 이루는 평면에 수직(직교)인 새로운 벡터 생성합니다.
이는 카메라의 좌표계를 세팅할 때 사용합니다.
- 오른손 법칙
<img width="434" height="230" alt="image" src="https://github.com/user-attachments/assets/964e59e1-9c21-4a22-938c-7108d27f0f29" />
(출처: <a href="https://booknu.github.io/2019/08/30/OuterProduct/" target="_blank">블로그</a>)

- 외적의 결과는 두 벡터와 수직인 **벡터**입니다.
- 외적의 크기는 두 벡터를 변으로 하는 평행사변형의 넓이입니다.
|a⃗ ×b⃗ |=|a⃗ ||b⃗ |sinθ


---
# 번외 (vdivide)
```c
t_vec3	vdivide(t_vec3 vec, double t)
{
	// if (t == 0)
	// {
	// 	printf("Error\n: devider is 0");
	// 	exit(EXIT_FAILURE);
	// } 
	vec.x *= 1 / t;
	vec.y *= 1 / t;
	vec.z *= 1 / t;
	return (vec);
}
```
**TMI**: 벡터 스칼라 나눗셈 함수(vdivide) 구현 시, 분모가 0이 되는 상황 처리에 대한 고민이 있었습니다. 
초기 구현에서는 exit()을 사용하여 프로그램을 종료했으나, 이는 유틸리티 함수의 범용성을 해치고 호출자(Caller)의 예외 처리 기회를 뺏는 Anti-Pattern이라 판단했습니다. 따라서 IEEE 754 실수 표준을 따라 t=0일 때 Infinity를 허용하도록 수정하여 라이브러리의 유연성과 안정성을 높였습니다.

#### 정수(Integer) 연산 vs 실수(Floating-point) 연산의 차이
컴퓨터 내부에서 숫자를 나누다가 0을 만났을 때, 자료형이 정수(int)냐 실수(float, double)냐에 따라 컴퓨터가 반응하는 방식이 완전히 다릅니다.
- 정수형 (예: int a = 1 / 0;) 정수 연산에서 0으로 나누면 운영체제는 즉시 예외(Exception)를 발생시키고 프로그램을 강제 종료(Crash)시킵니다. 이를 보통 Division by zero 오류라고 부릅니다. 수학적으로 "몫"을 정수로 딱 떨어지게 정의할 수 없기 때문입니다.
- 실수형 (예: double a = 1.0 / 0.0;) 실수 연산에서 0으로 나누면 프로그램이 죽지 않습니다. 대신 컴퓨터는 이것을 오류로 보지 않고, 수학적 극한의 개념을 가져와서 Infinity(무한대)라는 특별한 '값'을 만들어 변수에 저장합니다.

#### IEEE 754 표준 (실수의 약속)
"0으로 나누었을 때 프로그램이 죽어버리면 너무 불편하니까, 특수한 값을 만들어서 연산을 계속 이어나가게 하자!"
-  Infinity (무한대)
> 0이 아닌 숫자를 0.0으로 나누었을 때 발생합니다.
>  - 1.0 / 0.0 ➔ +Infinity (양의 무한대)
>  - \-1.0 / 0.0 ➔ -Infinity (음의 무한대)
> 프로그래밍에서 Infinity는 엄연한 '값'으로 취급됩니다. 만약 Infinity에 2를 더하거나 곱하면 여전히 Infinity가 나옵니다.

- NaN (Not a Number, 숫자가 아님)
> 수학적으로 아예 정의가 불가능한 연산을 했을 때 발생합니다.
> - 0.0 / 0.0 ➔ NaN
> - Infinity - Infinity ➔ NaN
> - 음수의 제곱근 (sqrt(-1.0)) ➔ NaN

#### 요약: 함수 내 0으로 나누기(Division by Zero) 예외 처리
C언어에서 int형은 0으로 나누면 프로그램이 비정상 종료(Crash)되지만, double이나 float 같은 부동소수점 자료형은 IEEE 754 표준에 따라 크래시가 발생하지 않고 Infinity(무한대) 또는 NaN(Not a Number)이라는 특수 값을 반환합니다.

---
참고자료: http://kocw.xcache.kinxcdn.com/KOCW/document/2018/honam/yoonkeunyoung141/1.pdf
