> 작성 중!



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
위 연산은 3차원 공간에서 카메라의 위치(orig)를 기준으로, 우리가 바라볼 도화지(뷰포트)의 절대적인 영점(0, 0)을 찍는 과정입니다. 복잡한 3D 회전 행렬을 쓰지 않고도, left_bottom을 원점으로 삼고 horizontal과 vertical을 축으로 삼으면 뷰포트를 단순한 2차원 평면처럼 다룰 수 있게 됩니다. 

left_bottom이라는 기준점(원점, orig)
1. 연산 효율성: 매 픽셀마다 3차원 좌표를 복잡하게 계산하면 컴퓨터에 엄청난 부하가 걸립니다. 하지만 left_bottom을 기준점으로 잡으면 이 곱셈 지옥을 덧셈으로 바꿀 수 있습니다.
- 비효율적인 계산: 좌표 = 기준점 + (가로방향 * u) + (세로방향 * v)
- 최적화 방식: 기준점을 잡았기 때문에 delta_u, delta_v를 더하기만 하면 됩니다. 
- 무거운 벡터 곱셈 연산을 가벼운 덧셈 연산으로 변환하여 처리속도를 극대화 할 수 있습니다.

2. 수치적 안정성(이 부분은 좀 더 파야 할 것 같아요. 지금은 이해가 덜 되었음....)
- 부동 소수점 오차의 누적 방지

# (번외) 안티 에일리어싱(Anti-Aliasing)
단순하게 정수 좌표로만 광선을 쏘면 이미지는 계단 현상(Jaggies)이 발생합니다. 하지만, 픽셀 하나를 여러 번 샘플링해서 평균을 내면 더 그럴듯한 결과를 얻을 수 있습니다.
디지털 이미지는 격자 형태의 픽셀로 구성. 
- 경계선을 부드럽게 하기 위해 작업
<img width="320" height="160" alt="image" src="https://github.com/user-attachments/assets/340bcd74-8eb6-44fc-b566-d1bb45359fea" /> 

```c
// random_double()은 [0, 1) 범위의 난수 -> 임의의 지점들을 여러번 검사합니다.
// 여러 지점의 색상을 평균 냄으로써 경계면이 시각적으로 훨씬 부드러워집니다.
u = (double)(i + random_double()) / (scene->canvas.width - 1);
v = (double)(j + random_double()) / (scene->canvas.height - 1);
```
- Stochastic Sampling, Jittering 기법 <br><br>
$$u = \dfrac{i + \text{random\\_double}()}{\text{width} - 1}$$

### 이론적 배경
디지털 이미지는 본래 연속적인 신호(빛)를 격자 형태의 불연속적인 점(픽셀)으로 변환하는 sampling 과정을 거칩니다.

#### 나이퀴스트-섀넌 정리(Nyquist-Shannon Threorem)
이론적으로 신호를 완벽하게 복원하려면 신호가 가진 가장 높은 주파수의 최소 2배 이상의 속도로 샘플링을 해야 합니다. 이 한계 주파수가 나이퀴스트 주파수.
- Aliasing: 샘플링 주파수가 나이퀴스트 주파수보다 낮을 때, 고주파 성분이 저주파 성분으로 오인되어 나타나는 현상. 그래픽스에서는 물체의 경계선이 계단 모양으로 깨지는 자이즈(Jaggies)나 격자 무늬가 겹쳐 보이는 모아레 현상으로 나타납니다.
- 해결책: 샘플링 효율을 높이거나 샘플링 전에 고주파 성분을 제거하는 Low-pass Filtering 수행

### 역사적 흐름
#### 초기단계(1970~1980): 이론 정립
- Area Sampling([Edwin Catmull, 1974](https://syncedreview.com/2020/04/25/turing-award-a-closer-look-into-edwin-catmulls-phd-thesis/))
- 에일리어싱이 신호 처리 문제임을 명확하게 정의, Pre-filtering, Super-sampling 기초 마련([Franklin Crow, 1977](https://en.wikipedia.org/wiki/Franklin_C._Crow))

#### 하드웨어 가속기 시대(1990~2000년대 초): SSAA와 MSAA
- SSAA(Super Sampling AA): 화면 해상도보다 몇 배 더 높은 해상도로 렌더링한 뒤 다시 축소. 품질은 좋으나 성능 부하가 큼
- MSAA(Multi-Sample AA): SSAA의 비효율을 개선한 방식. 픽셀 전체가 아닌 물체의 경계선 부분만 다중 샘플링

#### (2010~현재)
해상도가 4K 이상, 렌더링 이후 단계에서 처리하는 방식이 주류
-  FXAA / SMAA (Post-Precessing AA):렌더링이 끝난 이미지의 픽셀들을 분석해 대비가 급격한 경계선을 찾아 흐리게 처리. 이미지가 다소 뭉개진다는 단점
- TAA(Temporal AA): 현재 널리 쓰이는 방식.현재 프레임과 이전 프레임들의 정보를 누적해 샘플링 효율 극대화. 단, 움직일 때 잔상이 남는 한계

### rand()구현
> 선형 합동 생성기(Linear congruential generator, LCG) rand() 구현

- 해당 내용은 man 3 rand() 를 참조했습니다.
```bash
POSIX.1-2001 gives the following example of an implementation of rand() and srand(),  possibly
useful when one needs the same sequence on two different machines.

	static unsigned long next = 1;

	/* RAND_MAX assumed to be 32767 */
	int myrand(void) {
		next = next * 1103515245 + 12345;
		return((unsigned)(next/65536) % 32768);
	}

	void mysrand(unsigned int seed) {
		next = seed;
	}
```
- 난수가 특정 주기에 빠지지 않고 최대한 골고루 퍼지도록 설계된 숫자들입니다.
```c 
double random_double(void)
{
	static unsigned long long seed = 1;
	static int init_flag = 0;
	struct timeval tv;
	if(!init_flag)
	{
		gettimeofday(&tv, NULL);
		seed = tv.tv_usec;
		init_flag = 1;
	}
	seed = (1103515245 * seed + 12345);
	return (((double)(seed & 0x7FFFFFFF) / (double)0x80000000));
}

```


참고: [wiki: 선형합동생성기](https://ko.wikipedia.org/wiki/%EC%84%A0%ED%98%95_%ED%95%A9%EB%8F%99_%EC%83%9D%EC%84%B1%EA%B8%B0) <br>
[antialiasing 그림 참고: Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html#addingasphere/ray-sphereintersection)