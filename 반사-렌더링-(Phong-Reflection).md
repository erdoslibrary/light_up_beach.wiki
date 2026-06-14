
# Specular Reflection
Phong vs. Blinn-Phong

컴퓨터 그래픽스에서 물체의 질감을 결정짓는 핵심 요소 중 하나는 하이라이트(Specular)를 어떻게 표현하느냐에 있습니다. 본 프로젝트에서는 전통적인 Phong Reflection Model 대신 이를 개선한 Blinn-Phong Model을 채택하였습니다. 그 이유와 수학적 배경은 다음과 같습니다.

---
## Phong Reflection Model
Phong 모델은 반사 벡터($\hat{R}$)와 관찰자 벡터($\hat{V}$) 사이의 각도를 기반으로 광택을 계산합니다.

#### 수식

$$I_{specular} = k_s \cdot I_L \cdot (\hat{R} \cdot \hat{V})^n$$

- $\hat{R} = 2(\hat{N} \cdot \hat{L})\hat{N} - \hat{L}$ (반사 벡터)
- $\hat{V}$: 관찰자(카메라)를 향하는 단위 벡터
- $n$: Shininess (광택 계수)

#### 한계점
Phong 모델은 물리적으로 직관적이지만, 관찰자의 각도가 반사각과 $90^\circ$ 이상 벌어질 경우 하이라이트가 갑자기 사라지는 Cut-off 현상이 발생합니다. 이는 특히 거친 표면을 표현할 때 부자연스러운 경계선을 만드는 원인이 됩니다.

## Blinn-Phong Reflection Model

Blinn-Phong 모델은 반사 벡터 대신 하프웨이 벡터(Halfway Vector, $\hat{H}$)를 도입하여 계산 효율과 물리적 타당성을 동시에 확보합니다.

핵심: 하프웨이 벡터 ($\hat{H}$)하프웨이 벡터는 조명 방향($\hat{L}$)과 시선 방향($\hat{V}$)의 정중앙을 가리키는 벡터입니다. 물체의 법선 벡터($\hat{N}$)가 이 $\hat{H}$와 일치할 때 가장 밝은 하이라이트가 형성됩니다.

$$\hat{H} = \frac{\hat{L} + \hat{V}}{|\hat{L} + \hat{V}|}$$

#### 수식

$$I_{specular} = k_s \cdot I_L \cdot (\hat{N} \cdot \hat{H})^n$$


## phong 조명과 blinn-phong 의 차이

<html><head></head><body>

|구분 | Phong | Blinn-Phong|
|:---: |:---: | :--:|
기준 벡터 | 반사 벡터($\hat{R}$) vs 시선 벡터($\hat{V}$) | 법선 벡터($\hat{N}$) vs 하프웨이 벡터($\hat{H}$)
핵심 수식 | $(\hat{R} \cdot \hat{V})^n$ | $(\hat{N} \cdot \hat{H})^n$
연산 속도 | 상대적으로 느림 (반사 벡터 계산 필요) | 빠름 (벡터 덧셈 및 정규화 위주)
하이라이트 특성 | 날카롭고 선명하지만 경계면 단절 발생 | 부드럽고 넓게 퍼지며 연속성이 유지됨
물리적 근사 | 시선 각도가 클 때 시각적 오류 발생 | 큰 입사각에서도 비교적 정확한 결과 제공
광택 조절 | 설정한 $n$ 값에 충실함 | 동일한 $n$에서 더 넓어 보이므로 보통 2~4배 높게 설정

</body></html>

#### 프레넬 
> 곡률(Curvature)과 부피감을 인지하게 만드는 핵심 열쇠. 정면에서 비춘 빛을 토대로는 질감에 영향을 주는 것 같지만(1에 가까울 수록 금속 반사처럼 표현됨)
1. fresnel = 0
<img width="797" height="603" alt="image" src="https://github.com/user-attachments/assets/05304e1c-3b3a-426e-a032-8d0d23a4e52e" />

2. fresnel = 0.5
<img width="797" height="603" alt="image" src="https://github.com/user-attachments/assets/3e64b13e-8947-4712-979d-d40420ef17a1" />


2. fresnel = 1
<img width="797" height="603" alt="image" src="https://github.com/user-attachments/assets/ebbc3f75-47f7-4205-afd9-8a476ccf9aa9" />


## (번외) Specular Reflection의 역사
#### 1. 1970년대 중반
- Bui Tuong Phong (1975): 퐁(Phong) 교수는 하이라이트가 '반사 벡터'와 '시선 벡터'가 일치할 때 가장 강하다는 점에 착안했습니다. 이것이 최초의 Phong Reflection Model입니다.
- 의의와 한계: 기하학적 벡터 연산만으로 매끄러운 플라스틱 같은 질감을 만들어냈습니다. 하지만 거친 표면이나 금속의 복잡한 반사 특성을 표현하기엔 한계가 있었습니다.

#### 2. 1970년대 후반
- James Blinn (1977): 퐁 조명 발표 2년 후, 짐 블린(Jim Blinn)은 반사 벡터를 매번 계산하는 대신, 하프웨이 벡터($H$)를 사용하는 Blinn-Phong Model을 제안했습니다.
- 이 퐁 조명이 너무나도 강력하고 효율적이었기 때문에 이후 수십 년간 OpenGL과 DirectX 같은 표준 API의 기본 조명 모델(Fixed Function Pipeline)로 자리 잡았습니다.

#### 3. 1980~1990년대
단순하게 매끄러운 표면이 아니라 실제 사물의 미세한 구조에 집중.
- Cook-Torrance Model (1982): 로버트 쿡(Robert Cook)과 케네스 토런스(Kenneth Torrance)는 **미세면 이론(Microfacet Theory)**을 도입했습니다. 물체 표면이 사실은 수많은 미세한 거울들로 이루어져 있다고 가정했습니다. 
- 프레넬 효과(Fresnel Effect): 보는 각도에 따라 반사율이 달라지는 현상(예: 정면에서 보는 물과 비스듬히 보는 물의 반사 차이).
- 기하학적 차폐(Geometric Shadowing): 미세한 굴곡 사이에서 빛이 가려지는 현상.

#### 4. 2010~현대
현대 그래픽스는 모든 재질을 하나의 물리 기반 프레임워크인 PBR(Physically Based Rendering)로 통합했습니다.
- 여전히 광원에서 카메라에서 출발하는 방식(backward ray tracing)을 비중 크게. 하지만 이전과 달라진 점은 빛의 산란(빛이 수천 개의 방향으로 무작위로 튕겨 나가는 경로)를 GPU 병렬 연산으로 시뮬레이션합니다.
