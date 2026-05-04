
# ray
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/adc2121a-90e6-4645-af07-873e75bb9ebc" />



# 뷰포트가 중요한 이유
레이 트레이싱에서 카메라를 구현할 때, 뷰포트(화면)의 왼쪽 아래 모서리 좌표인 `left_bottom`을 가장 먼저 구합니다. 수식만 보면 복잡해 보이지만, 이 점을 기준점으로 잡는 것은 컴퓨터 그래픽스에서 렌더링 속도와 정확도를 모두 잡기 위한 아주 중요한 설계입니다.

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/0e4f6257-1304-4523-a804-503aa74147b6" />

```c
t_camera camera(t_canvas *canvas, t_point3 orig)
{
     (...)
	/* left_bottom = origin - horizontal/2 - vertical/2 - vec3(0, 0, focal_len) */
	cam.left_bottom = vminus(cam.origin, vdivide(cam.horizontal, 2));
	cam.left_bottom = vminus(cam.left_bottom, vdivide(cam.vertical, 2));
	cam.left_bottom = vminus(cam.left_bottom, vec3(0, 0, focal_len));
	return (cam);
}
```
위 연산은 3차원 공간에서 카메라의 위치(orig)를 기준으로, 우리가 바라볼 도화지(뷰포트)의 절대적인 영점(0, 0)을 찍는 과정이다. 복잡한 3D 회전 행렬을 쓰지 않고도, left_bottom을 원점으로 삼고 horizontal과 vertical을 축으로 삼으면 뷰포트를 단순한 2차원 평면처럼 다룰 수 있게 됩니다. 

left_bottom이라는 기준점(원점, orig)
1. 연산 효율성: 매 픽셀마다 3차원 좌표를 복잡하게 계산하면 컴퓨터에 엄청난 부하가 걸립니다. 하지만 left_bottom을 기준점으로 잡으면 이 곱셈 지옥을 덧셈으로 바꿀 수 있습니다.
- 비효율적인 계산: 좌표 = 기준점 + (가로방향 * u) + (세로방향 * v)
- 최적화 방식: 기준점을 잡았기 때문에 delta_u, delta_v를 더하기만 하면 됩니다. 
- 무거운 벡터 곱셈 연산을 가벼운 덧셈 연산으로 변환하여 처리속도를 극대화 할 수 있습니다.

2. 수치적 안정성(이 부분은 좀 더 파야 할 것 같아요. 지금은 이해가 조금 덜 됩니다.)
- 부동 소수점 오차의 누적 방지
