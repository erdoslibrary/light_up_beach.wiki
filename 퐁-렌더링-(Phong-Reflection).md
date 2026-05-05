
# Specular Reflection: Phong vs. Blinn-Phong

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


# phong 조명과 blinn-phong 의 차이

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