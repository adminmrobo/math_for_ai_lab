**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 인공지능을 위한 수학 — 공식 12장이 모델 하나가 되기까지

공식을 따로 외우지 않습니다. **생선 가게 AI 모델 하나**를 처음부터 끝까지 만들면서, 공식 하나하나가 모델의 어느 부품이 되는지 따라가는 연구실 해설입니다. 장마다 끝에 **실습 대시보드**가 있어 배운 것을 직접 만져 봅니다.

- 공개 주소: https://adminmrobo.github.io/math_for_ai_lab/
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 원자료: 인포그래픽 「Mathematics for Machine Learning — Complete Notes」 표지와 MATH-01~12 (제작자 표기 확인 중). 표지가 약속했지만 카드에 없던 **최적화·PCA**, 그리고 AI 손실의 바탕인 **정보이론**을 보강 A~C로 새로 썼습니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 세 페이지
| 파일 | 부 | 장 | 원자료 |
|---|---|---|---|
| `index.html` | 1부 숫자로 담고, 한 번에 풀기 | 0 수학 지도 · 1 함수 · 2 행렬 · 3 벡터 연산 · 4 행렬 연산 · 5 연립방정식 | 표지, MATH-01~05 |
| `part2.html` | 2부 데이터를 읽고, 불확실성을 말하기 | 6 통계 · 7 상관·공분산 · 8 고유값·PCA · 9 확률 · 10 베이즈 · 11 확률분포 · 12 정보이론 | MATH-06~10, 보강 A·B |
| `part3.html` | 3부 조금씩 고치며 배우기 | 13 미적분 · 14 편미분·그래디언트 · 15 최적화 · 16 생선 가게 종합 시뮬레이터 | MATH-11·12, 보강 C |
| `practice/index.html` | 마지막 장 · 실전 연습장 | 불량 검사 공장 · 콜센터 · 광고 예산 분석 (탭, 주소 끝 `#factory` `#callcenter` `#ads`) | 1~15장 종합 |

부마다 끝에 **대결**이 있습니다: 1부 릿지 vs 보통 회귀(초파리 승), 2부 30번 vs 1만 번 뽑기(주판봇 승), 3부 시아 vs 모아(모아 승). 숫자는 조수 하루가 발표하고 판정은 박사가 합니다.

## 팀장용 한 장 요약
| 모델의 동작 | 배우는 수학 | 업무에서 읽게 되는 것 |
|---|---|---|
| ① 담기 | 함수·행렬 | 데이터 표의 모양, "모양이 안 맞는다" 오류 |
| ② 계산하기 | 벡터·행렬 연산·연립방정식 | 검색·추천의 유사도, 회귀 계수가 흔들리는 이유 |
| ③ 재기 | 통계·상관·PCA·확률·베이즈·분포·정보이론 | 이상치, 겹치는 항목, 위양성, 분류 손실 |
| ④ 고치기 | 미분·그래디언트·최적화 | 학습률, "학습이 안 돼요"의 원인 |

실전 연습장의 세 현장은 모두 "가장 그럴듯한 숫자 하나가 아니라 흩어짐과 실수의 값까지 넣어 결정한다"는 한 문장으로 묶입니다. 공장은 비용으로 임계값을, 콜센터는 분포의 꼬리로 인원을, 광고 분석은 검증 오차로 λ를 정합니다.

등장인물: 시아·모아가 묻고 조수 하루가 답합니다. 초파리 연구원과 주판봇이 실습을 돕고, 박사가 장마다 정리합니다. 방청석에는 X1~X3이 있습니다.

## 연결 고리 L1~L14 (원자료에 없던 개념 사이의 연결)
| | 연결 | 장 |
|---|---|---|
| L1 | 내적을 여러 번 = 행렬곱 | 3 → 4 |
| L2 | 상관계수 = 평균을 뺀 두 벡터의 코사인 | 3 ↔ 7 |
| L3 | 표준편차 = 평균을 뺀 벡터의 길이 ÷ √n | 3 ↔ 6 |
| L4 | 분산 → 공분산 → 공분산 행렬의 고유벡터(PCA) | 6 → 7 → 8 |
| L5 | 전치·역행렬 → 정규방정식 | 4 → 5 |
| L6 | 겹치는 특성 → 행렬식 ≈ 0 → 단위행렬 λI = 릿지 | 7 → 5 → 4 |
| L7 | 정규방정식과 경사하강은 같은 답 | 5 ↔ 14 |
| L8 | 확률 곱셈 규칙 ↔ 미분 연쇄 법칙 | 9 ↔ 13 |
| L9 | 정규분포 오차 → 제곱 오차 손실 | 11 → 14 |
| L10 | 베르누이 → 교차 엔트로피 | 11 → 12 |
| L11 | 시그모이드 치역 0~1 = 확률 범위 | 1 → 9 |
| L12 | 적분 = 확률 넓이 | 13 → 11 |
| L13 | 고유값 ↔ 헤시안 곡률(학습 속도) | 8 ↔ 15 |
| L14 | 사전확률 ↔ 규제 | 10 ↔ 15 |

## 강의에서 쓸 때 — 실습 대시보드 미션 정답 조작
미션은 자동으로 채점되고 별은 브라우저에만 저장됩니다. 학생이 막혔을 때 보여 줄 정답 조작입니다(스크립트로 판정을 확인한 값).

| 장 | 대시보드 | 미션 1 | 미션 2 | 미션 3 (도전) |
|---|---|---|---|---|
| 0 | 수학 지도 탐험 | 카드 아무거나 | 카드 2~3장 | 카드 15장 모두 |
| 1 | 함수 기계 | 네 모양 모두 누르기 | 직선 a = 2.6, b = −4.9 (합 1.7) | 2차 a = 0.5, b = −1.7 (합 1.0) |
| 2 | 생선 표 만들기 | 생선 1 + 특성 1 | 생선 4 × 특성 2 | 생선 3 × 특성 3 |
| 3 | 닮은 생선 찾기 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 행렬곱 공장 | 표의 한 줄 누르기 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 한 번에 풀기 | 점 하나 끌기 | "한 세로줄에 모으기" (det 0.14) | 그 상태에서 λ = 0.5 (기울기 1.04) |
| 6 | 생선 통계판 | 150cm 넣기 | 표준화 | 150cm + IQR 울타리 |
| 7 | 겹치는 정보 찾기 | 길이-높이 | 길이-입고 날짜 | 평균 빼고 코사인 |
| 8 | 방향 돌리기 | 45° | 고유벡터 보기 | 135° |
| 9 | 확률 통 | 1만 번 | P(빙어) = 0.455 | 0.298 |
| 10 | 베이즈 검사소 | 원자료 숫자 넣기 | 유병률 30% | 유병률 1%, 위양성률 0.5% |
| 11 | 분포 맞추기 | 길이·정규 μ = 29, σ = 9 | 손님 수·포아송 λ = 2.9 | 간격·지수 λ = 0.06 |
| 12 | 놀람 저울 | 도미 점수 5, 나머지 0 | 도미 점수 −5 | 셋 다 0 |
| 13 | 기울기 돋보기 | h 0.01 | w = 3 | 넓이 칠하기, 끝 = 1 |
| 14 | 등고선 내려가기 | 표준화 켜고 α = 0.6, 30걸음 | 표준화 끄고 같은 α로 30걸음 | 미션 1·2를 같은 α로 |
| 15 | 옵티마이저 경주 | 아무 그릇 출발 | 안장점 출발 | 길쭉한 그릇 α = 0.09 |
| 16 | 생선 가게 종합 | 특성 길이³ (검증 25.4g) | 길이³ + 표준화 + 경사하강 | 같은 설정(검증 25.4g) |
| 실전 | 불량 검사 공장 | 임계값 약 1.8 (불량률 2%) | 정확도 최고 임계값 약 2.85 | 불량률을 바꾸고 다시 최소 찾기 |
| 실전 | 콜센터 | 비용 최소 인원 | λ = 12에서 상담원 4명(다 받을 확률 58%) | λ를 바꾸고 다시 최소 찾기 |
| 실전 | 광고 예산 분석 | 검증 오차 최소 λ | 겹침 0.95 이상, λ = 0 | 겹침 0.5 이하로 낮추고 다시 찾기 |

## 폴더
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
다시 만들기: `python3 build/build.py` · 검산: `python3 build/check_numbers.py` · 표지 목록: `python3 build/make_manifest.py`
그림 요청 꾸러미: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (캐릭터 기본 그림, 대화별 요청문, 저장 이름 체크리스트)

## 원자료와 다르게 쓴 곳
1. MATH-10 ② — Cov = 0 예시 "키와 신발 크기"는 실제로 양의 상관이 뚜렷해 "키와 생일 날짜"로 바꿈
2. MATH-07 ④ — 예제 2가 주어진 값을 그대로 답으로 써서, 계산이 필요한 예제 1·3을 손계산으로 보임
3. MATH-12 ③ — f_xy = f_yx의 조건을 "2계 편도함수가 연속이면"으로
4. MATH-08 ⑤ — 상자 그림 라벨 "RoI"(오탈자)를 뺌
5. MATH-05 ⑤ — 유일해 예시를 식과 함께 제시

원자료의 계산 숫자에는 오류가 없었습니다.

## 기본 스킬과 맞춘 것 (v1.1)
연구실 기본 스킬(ai-lab-explainer)과 비전공자판을 대조해 대결, 장마다 퀴즈 2문항, 용어 말풍선·도우미, 실습 그림의 "설명용 모형 · 예시값" 도장, 픽셀 대체 표지(네 캐릭터), 비유의 한계, "현장에 옮기면" 상자, 학습/검증 분리, cover_manifest.json을 더했습니다. 대조 기록은 `docs/PERSONA_REVIEW.md` 2차 감사에 있습니다.

## 예시값
생선 가게의 농어·도미·빙어, 손님 수·간격 숫자는 모두 설명용 예시값입니다(`build/data.json`, 난수 시드 고정). 14·15장의 손실 그릇도 설명용으로 단순하게 만든 모양입니다.

캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.

---

<a id="en"></a>

# Math for AI — how the formulas in 12 chapters become one model

We don't memorize formulas separately. This is a lab guide that builds **one AI model for a fish shop** from start to finish, following which part of the model each formula becomes. Each chapter ends with a **practice dashboard** where you can try out what you learned.

- Public address: https://adminmrobo.github.io/math_for_ai_lab/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Source material: the infographic "Mathematics for Machine Learning — Complete Notes" cover and MATH-01~12 (creator credit being confirmed). The **optimization and PCA** promised on the cover but missing from the cards, and **information theory**, which underlies AI loss, were newly written as supplements A–C.

## Language

This series is available in the original Korean and six translated editions.

- To choose: use the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves you to that language edition. If you open a translated-page address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open that language directly.
- Language edition files are named `name.language-code.html`.

<!-- i18n:langtable -->
| Language | File name | View |
|---|---|---|
| 한국어 | `index.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [View](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Three pages
| Files | Part | Chapter | Raw data |
|---|---|---|---|
| `index.html` | Part 1 — Capturing with numbers, solving in one go | 0 Math map · 1 Functions · 2 Matrices · 3 Vector operations · 4 Matrix operations · 5 Linear systems | Cover, MATH-01~05 |
| `part2.html` | Part 2 — Reading data and stating uncertainty | 6 Statistics · 7 Correlation and covariance · 8 Eigenvalues and PCA · 9 Probability · 10 Bayes · 11 Probability distributions · 12 Information theory | MATH-06~10, supplements A·B |
| `part3.html` | Part 3 — Learning by improving bit by bit | 13 Calculus · 14 Partial derivatives and gradients · 15 Optimization · 16 Fish shop integrated simulator | MATH-11·12, supplement C |
| `practice/index.html` | Final chapter · Practice lab | Defect inspection plant · Call center · Ad budget analysis (tabs; address endings `#factory` `#callcenter` `#ads`) | Chapters 1–15 combined |

Each part ends with a **showdown**: Part 1 ridge vs. plain regression (Fruit Fly wins), Part 2 30 draws vs. 10,000 draws (AbaBot wins), Part 3 Sia vs. Moa (Moa wins). Assistant Haru announces the numbers and the Doctor gives the verdict.

## One-page summary for the team lead
| What the model does | Math you learn | What you'll read on the job |
|---|---|---|
| ① Hold | Functions and matrices | The shape of data tables, "the shapes don't match" errors |
| ② Compute | Vectors, matrix operations, linear systems | Similarity in search and recommendation, why regression coefficients wobble |
| ③ Measure | Statistics, correlation, PCA, probability, Bayes, distributions, information theory | Outliers, overlapping items, false positives, classification loss |
| ④ Fix | Derivatives, gradients, optimization | Learning rate, causes of "it won't learn" |

The three settings in the practice lab all come down to one sentence: "decide by including spread and the values of mistakes, not by one most likely number." The plant sets the threshold by cost, the call center staffs by the tail of the distribution, and the ad analysis picks λ by validation error.

Characters: Sia and Moa ask questions, and Assistant Haru answers. The Fruit Fly Researcher and AbaBot help with the exercises, and the Doctor summarizes each chapter. The gallery includes X1–X3.

## Connections L1–L14 (links between concepts not in the original cards)
| | Connection | Chapter |
|---|---|---|
| L1 | Many dot products = matrix product | 3 → 4 |
| L2 | Correlation = cosine of the two mean-centered vectors | 3 ↔ 7 |
| L3 | Standard deviation = length of the mean-centered vector ÷ √n | 3 ↔ 6 |
| L4 | Variance → covariance → eigenvectors of the covariance matrix (PCA) | 6 → 7 → 8 |
| L5 | Transpose and inverse → normal equation | 4 → 5 |
| L6 | Overlapping features → determinant ≈ 0 → identity matrix λI = ridge | 7 → 5 → 4 |
| L7 | Normal equation and gradient descent give the same answer | 5 ↔ 14 |
| L8 | Probability product rule ↔ differential chain rule | 9 ↔ 13 |
| L9 | Normal-distribution errors → squared-error loss | 11 → 14 |
| L10 | Bernoulli → cross-entropy | 11 → 12 |
| L11 | Sigmoid range 0–1 = probability range | 1 → 9 |
| L12 | Integral = area of probability | 13 → 11 |
| L13 | Eigenvalues ↔ Hessian curvature (learning speed) | 8 ↔ 15 |
| L14 | Prior probability ↔ regularization | 10 ↔ 15 |

## For use in class — answer key for the practice dashboard missions
Missions are graded automatically, and stars are saved only in the browser. This is the answer key to show students when they get stuck (values checked with the script).

| Chapter | Dashboard | Mission 1 | Mission 2 | Mission 3 (challenge) |
|---|---|---|---|---|
| 0 | Math map exploration | Any cards | 2–3 cards | All 15 cards |
| 1 | Function machine | Press all four shapes | Line a = 2.6, b = −4.9 (sum 1.7) | Quadratic a = 0.5, b = −1.7 (sum 1.0) |
| 2 | Making the fish table | 1 fish + 1 feature | 4 fish × 2 features | 3 fish × 3 features |
| 3 | Finding similar fish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matrix multiplication factory | Press one row of the table | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Solve in one go | Drag a point | "Collapse onto one vertical line" (det 0.14) | Then with λ = 0.5 (slope 1.04) |
| 6 | Fish statistics board | Enter 150 cm | Standardize | 150 cm + IQR fences |
| 7 | Finding overlapping information | Length–height | Length–stocking date | Mean-centered cosine |
| 8 | Rotate the direction | 45° | Show eigenvector | 135° |
| 9 | Probability urn | 10,000 draws | P(smelt) = 0.455 | 0.298 |
| 10 | Bayes test center | Enter raw numbers | Prevalence 30% | Prevalence 1%, false-positive rate 0.5% |
| 11 | Matching distributions | Length · normal μ = 29, σ = 9 | Customer count · Poisson λ = 2.9 | Interval · exponential λ = 0.06 |
| 12 | Surprise scale | Sea bream score 5, others 0 | Sea bream score −5 | All three 0 |
| 13 | Slope magnifier | h 0.01 | w = 3 | Fill the area, end = 1 |
| 14 | Going down the contour | Standardization on, α = 0.6, 30 steps | Standardization off, same α, 30 steps | Missions 1 and 2 with the same α |
| 15 | Optimizer race | Start in any bowl | Start at the saddle point | Elongated bowl α = 0.09 |
| 16 | Fish shop integrated | Feature length³ (validation 25.4 g) | Length³ + standardization + gradient descent | Same settings (validation 25.4 g) |
| Practice | Defect inspection plant | Threshold about 1.8 (defect rate 2%) | Highest-accuracy threshold about 2.85 | Change the defect rate and find the minimum again |
| Practice | Call center | Minimum-cost staffing | At λ = 12, 4 agents (chance of answering all 58%) | Change λ and find the minimum again |
| Practice | Ad budget analysis | λ with the lowest validation error | Overlap 0.95 or more, λ = 0 | Lower the overlap to 0.5 or below and find it again |

## Folder
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Rebuild: `python3 build/build.py` · Verify: `python3 build/check_numbers.py` · Cover list: `python3 build/make_manifest.py`
Image request pack: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (default character illustrations, request text per dialogue, saved-name checklist)

## Where it differs from the original
1. MATH-10 ② — The Cov = 0 example "height and shoe size" clearly has a positive correlation in practice, so it was changed to "height and birthday date."
2. MATH-07 ④ — Example 2 gave the given value directly as the answer, so Examples 1 and 3, which need calculation, were shown with hand calculations.
3. MATH-12 ③ — The condition f_xy = f_yx was stated as "if the second partial derivatives are continuous."
4. MATH-08 ⑤ — Removed the box-plot label "RoI" (a typo).
5. MATH-05 ⑤ — Presented the unique-solution example together with its equations.

No errors were found in the calculated numbers of the original.

## Aligned with the basic skills (v1.1)
Checking against the lab's basic skill (ai-lab-explainer) and the non-expert version, we added showdowns, two quiz questions per chapter, term speech bubbles and a helper, the "Illustrative model · sample values" stamp on practice images, placeholder covers with pixel art (the four characters), the limits of analogies, a "Taking it to the field" box, the train/validation split, and cover_manifest.json. The review record is in the second-round audit of `docs/PERSONA_REVIEW.md`.

## Sample values
The sea bream, smelt, and herring of the fish shop, and the customer-count and interval figures, are all illustrative sample values (`build/data.json`, fixed random seed). The loss bowls in Chapters 14 and 15 are also simplified shapes for explanation.

Character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

---

<a id="zh"></a>

# 人工智能的数学——公式如何成为第12章的一个模型

我们不单独背公式。从头到尾构建**生鱼店 AI 模型**，跟随每个公式如何成为模型的某个部件的研究室解说。每章结尾都有**实践仪表盘**，可以亲手操作所学内容。

- 公开地址：https://adminmrobo.github.io/math_for_ai_lab/index.zh.html
- 作者 安尚善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原始资料：信息图「Mathematics for Machine Learning — Complete Notes」封面与 MATH-01~12（确认署名中）。封面承诺但卡片中没有的**优化·PCA**，以及作为 AI 损失基础的**信息论**，以补充 A~C 新写。

## 语言

本系列有韩语原版与 6 种外语版本可以阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，如果浏览器语言是支持的语言，会跳转到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 之类即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 三个页面
| 文件 | 部 | 章 | 原始数据 |
|---|---|---|---|
| `index.html` | 第1部 用数字表达，一次解决 | 0 数学地图 · 1 函数 · 2 矩阵 · 3 向量运算 · 4 矩阵运算 · 5 联立方程 | 封面，MATH-01~05 |
| `part2.html` | 第2部 读懂数据，说出不确定性 | 6 统计 · 7 相关·协方差 · 8 特征值·PCA · 9 概率 · 10 贝叶斯 · 11 概率分布 · 12 信息论 | MATH-06~10，补充 A·B |
| `part3.html` | 第3部 一点点修改，边学边做 | 13 微积分 · 14 偏导·梯度 · 15 优化 · 16 生鱼店综合模拟器 | MATH-11·12，补充 C |
| `practice/index.html` | 最后一章 · 实战练习场 | 不良品检验工厂 · 呼叫中心 · 广告预算分析（标签页，地址末尾 `#factory` `#callcenter` `#ads`） | 第1~15章综合 |

每部结尾都有**对决**：第1部 岭回归 vs 普通回归（果蝇胜），第2部 30 次 vs 1 万次抽样（算盘宝胜），第3部 西娅 vs 茉雅（茉雅胜）。数字由助手 Haru 公布，判定由博士做出。

## 负责人速览
| 模型的动作 | 所学数学 | 工作中会读到的内容 |
|---|---|---|
| ① 装载 | 函数·矩阵 | 数据表的形状，“形状对不上”的错误 |
| ② 计算 | 向量·矩阵运算·联立方程 | 搜索·推荐中的相似度，回归系数为何摇摆 |
| ③ 测量 | 统计·相关·PCA·概率·贝叶斯·分布·信息论 | 异常值、重叠的项目、误报、分类损失 |
| ④ 修正 | 微分·梯度·优化 | 学习率，“学习不动”的原因 |

实战练习场的三个现场都可以归结为一句话：“不是决定于最像的一个数字，而是把散布与误差的值也考虑进去。”工厂用成本定阈值，呼叫中心用分布的尾部定人数，广告分析用验证误差定 λ。

登场人物：西娅·茉雅提问，助手 Haru 回答。果蝇研究员和算盘宝协助实习，博士每章做总结。观众席上有 X1~X3。

## 连接线索 L1~L14（原始资料中没有的概念之间的联系）
| | 连接 | 章 |
|---|---|---|
| L1 | 多次点积 = 矩阵乘法 | 3 → 4 |
| L2 | 相关系数 = 去均值后两个向量的余弦 | 3 ↔ 7 |
| L3 | 标准差 = 去均值向量的长度 ÷ √n | 3 ↔ 6 |
| L4 | 方差 → 协方差 → 协方差矩阵的特征向量（PCA） | 6 → 7 → 8 |
| L5 | 转置·逆矩阵 → 正规方程 | 4 → 5 |
| L6 | 重叠的特征 → 行列式 ≈ 0 → 单位矩阵 λI = 岭 | 7 → 5 → 4 |
| L7 | 正规方程与梯度下降得到相同的答案 | 5 ↔ 14 |
| L8 | 概率乘法规则 ↔ 微分链式法则 | 9 ↔ 13 |
| L9 | 正态分布误差 → 平方误差损失 | 11 → 14 |
| L10 | 伯努利 → 交叉熵 | 11 → 12 |
| L11 | Sigmoid 值域 0~1 = 概率范围 | 1 → 9 |
| L12 | 积分 = 概率面积 | 13 → 11 |
| L13 | 特征值 ↔ 海森矩阵曲率（学习速度） | 8 ↔ 15 |
| L14 | 先验概率 ↔ 正则化 | 10 ↔ 15 |

## 在课堂上使用 — 实践仪表盘任务答案操作
任务会自动评分，星标只保存在浏览器中。这是学生卡住时可以展示的答案操作（通过脚本确认判定的值）。

| 章 | 仪表盘 | 任务 1 | 任务 2 | 任务 3（挑战） |
|---|---|---|---|---|
| 0 | 探索数学地图 | 任意一张卡片 | 2~3 张卡片 | 全部 15 张卡片 |
| 1 | 函数机器 | 按下全部四种形状 | 直线 a = 2.6, b = −4.9（和 1.7） | 二次 a = 0.5, b = −1.7（和 1.0） |
| 2 | 制作生鱼表 | 生鱼 1 + 特征 1 | 生鱼 4 × 特征 2 | 生鱼 3 × 特征 3 |
| 3 | 找相似的生鱼 | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 矩阵乘法工厂 | 按下表的一行 | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一次解决 | 拖动一个点 | “压到同一竖线上”（det 0.14） | 在此状态下 λ = 0.5（斜率 1.04） |
| 6 | 生鱼统计板 | 输入 150cm | 标准化 | 150cm + IQR 栅栏 |
| 7 | 找出重叠的信息 | 长度-高度 | 长度-入库日期 | 去均值后求余弦 |
| 8 | 旋转方向 | 45° | 查看特征向量 | 135° |
| 9 | 概率桶 | 1 万次 | P(银鱼) = 0.455 | 0.298 |
| 10 | 贝叶斯检测站 | 输入原始数字 | 患病率 30% | 患病率 1%，假阳性率 0.5% |
| 11 | 匹配分布 | 长度·正态 μ = 29, σ = 9 | 顾客数·泊松 λ = 2.9 | 间隔·指数 λ = 0.06 |
| 12 | 惊讶秤 | 鲈鱼得分 5，其余 0 | 鲈鱼得分 −5 | 全部为 0 |
| 13 | 斜率放大镜 | h 0.01 | w = 3 | 给面积涂色，终点 = 1 |
| 14 | 沿等高线下降 | 开启标准化，α = 0.6，走 30 步 | 关闭标准化，同样 α 走 30 步 | 任务 1·2 用同样的 α |
| 15 | 优化器竞赛 | 任意碗出发 | 从鞍点出发 | 细长的碗 α = 0.09 |
| 16 | 生鱼店综合 | 特征长度³（验证 25.4g） | 长度³ + 标准化 + 梯度下降 | 相同设置（验证 25.4g） |
| 实战 | 不良品检验工厂 | 阈值约 1.8（不良率 2%） | 准确率最高阈值约 2.85 | 改变不良率后重新寻找最少点 |
| 实战 | 呼叫中心 | 成本最少的人数 | λ = 12 时 4 名客服（接通所有电话概率 58%） | 改变 λ 后重新寻找最少点 |
| 实战 | 广告预算分析 | 验证误差最小的 λ | 重叠 0.95 以上，λ = 0 | 把重叠降到 0.5 以下后重新寻找 |

## 文件夹
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
重新生成：`python3 build/build.py` · 复算：`python3 build/check_numbers.py` · 封面清单：`python3 build/make_manifest.py`
图像请求包：`python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（角色默认图、各对话的请求文字、保存文件名清单）

## 与原始资料不同之处
1. MATH-10 ② — Cov = 0 的示例“身高与鞋码”实际上有明显的正相关，因此改为“身高与生日日期”
2. MATH-07 ④ — 例题 2 直接把给定值作为答案，因此手算了需要计算的例题 1·3
3. MATH-12 ③ — f_xy = f_yx 的条件改为“二阶偏导数连续”
4. MATH-08 ⑤ — 删除了箱线图标签“RoI”（拼写错误）
5. MATH-05 ⑤ — 唯一解示例附上了方程式

原始资料中的计算数字没有错误。

## 与基础技能保持一致之处（v1.1）
对照研究室基础技能（ai-lab-explainer）与非专业版，增加了对决、每章 2 道测验、术语气泡与助手、实验插图的「说明用模型 · 示例值」标记、像素替代封面（四个角色）、比喻的局限、「搬到实际工作中」框、训练/验证分离、cover_manifest.json。对照记录见 `docs/PERSONA_REVIEW.md` 第二次审计。

## 示例值
生鱼店的鲈鱼、鲫鱼、银鱼，以及顾客数和间隔数字均为说明用示例值（`build/data.json`，随机种子固定）。第 14·15 章的损失碗形状也是为说明而简化的形状。

角色名称、设定、插图未经版权所有者安尚善许可不得使用。

---

<a id="ja"></a>

# AIのための数学 — 公式12章がモデル1つになるまで

公式を別々に暗記するのではありません。**魚屋のAIモデル1つ**を最初から最後まで作りながら、公式がモデルのどの部品になるのかをたどる研究室の解説です。各章の最後には**実習ダッシュボード**があり、学んだことを直接いじってみられます。

- 公開アドレス: https://adminmrobo.github.io/math_for_ai_lab/index.ja.html
- 執筆 · アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- 原資料: インフォグラフィック「Mathematics for Machine Learning — Complete Notes」の表紙と MATH-01〜12（制作者表記を確認中）。表紙で約束していたのにカードにはなかった**最適化・PCA**、そしてAI損失の土台である**情報理論**を、補強 A〜C として新たに書きました。

## 言語

このシリーズは韓国語の原本と、外国語版6つで読むことができます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語のページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 直接見る |
|---|---|---|
| 한국어 | `index.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接見る](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 3つのページ
| ファイル | 部 | 章 | 元データ |
|---|---|---|---|
| `index.html` | 第1部 数で表し、一度に解く | 0 数学の地図 · 1 関数 · 2 行列 · 3 ベクトル演算 · 4 行列演算 · 5 連立方程式 | 表紙、MATH-01〜05 |
| `part2.html` | 第2部 データを読み、不確実さを語る | 6 統計 · 7 相関・共分散 · 8 固有値・PCA · 9 確率 · 10 ベイズ · 11 確率分布 · 12 情報理論 | MATH-06〜10、補強 A・B |
| `part3.html` | 第3部 少しずつ直しながら学ぶ | 13 微分積分 · 14 偏微分・勾配 · 15 最適化 · 16 魚屋の総合シミュレーター | MATH-11・12、補強 C |
| `practice/index.html` | 最後の章 · 実戦練習場 | 不良品検査工場 · コールセンター · 広告予算分析（タブ、アドレス末尾 `#factory` `#callcenter` `#ads`） | 1〜15章の総合 |

各部の最後に**対決**があります: 第1部 リッジ vs 普通の回帰（ショウジョウバエの勝ち）、第2部 30回 vs 1万回の抽出（アバボットの勝ち）、第3部 シアvsモア（モアの勝ち）。数字は助手ハルが発表し、判定は博士が行います。

## チームリーダー用の1枚まとめ
| モデルの動作 | 学ぶ数学 | 業務で読むことになるもの |
|---|---|---|
| ① 取り込む | 関数・行列 | データ表の形、「形が合わない」エラー |
| ② 計算する | ベクトル・行列演算・連立方程式 | 検索・推薦の類似度、回帰係数が揺れる理由 |
| ③ 測る | 統計・相関・PCA・確率・ベイズ・分布・情報理論 | 外れ値、重なる項目、偽陽性、分類の損失 |
| ④ 直す | 微分・勾配・最適化 | 学習率、「学習が進まない」の原因 |

実戦練習場の3つの現場は、すべて「最もありそうな数字1つではなく、ばらつきと誤差の値まで入れて決める」という1文でまとまります。工場はコストでしきい値を、コールセンターは分布のしっぽでオペレーター数を、広告分析は検証誤差でλを決めます。

登場人物: シアとモアが質問し、助手ハルが答えます。ショウジョウバエ研究員とアバボットが実習を手伝い、博士が各章をまとめます。傍聴席にはX1〜X3がいます。

## つながり L1〜L14（原資料になかった概念同士のつながり）
| | つながり | 章 |
|---|---|---|
| L1 | 内積を何回も = 行列積 | 3 → 4 |
| L2 | 相関係数 = 平均を引いた2つのベクトルのコサイン | 3 ↔ 7 |
| L3 | 標準偏差 = 平均を引いたベクトルの長さ ÷ √n | 3 ↔ 6 |
| L4 | 分散 → 共分散 → 共分散行列の固有ベクトル（PCA） | 6 → 7 → 8 |
| L5 | 転置・逆行列 → 正規方程式 | 4 → 5 |
| L6 | 重なる特徴 → 行列式 ≈ 0 → 単位行列 λI = リッジ | 7 → 5 → 4 |
| L7 | 正規方程式と勾配降下は同じ答え | 5 ↔ 14 |
| L8 | 確率の掛け算の規則 ↔ 微分の連鎖律 | 9 ↔ 13 |
| L9 | 正規分布の誤差 → 二乗誤差の損失 | 11 → 14 |
| L10 | ベルヌーイ → 交差エントロピー | 11 → 12 |
| L11 | シグモイドの値域0〜1 = 確率の範囲 | 1 → 9 |
| L12 | 積分 = 確率の面積 | 13 → 11 |
| L13 | 固有値 ↔ ヘッセ行列の曲がり方（学習の速さ） | 8 ↔ 15 |
| L14 | 事前確率 ↔ 正則化 | 10 ↔ 15 |

## 講義で使うとき — 実習ダッシュボードのミッション正解の操作
ミッションは自動で採点され、星はブラウザにだけ保存されます。学生が詰まったときに見せる正解の操作です（スクリプトで判定を確認した値）。

| 章 | ダッシュボード | ミッション 1 | ミッション 2 | ミッション 3（チャレンジ） |
|---|---|---|---|---|
| 0 | 数学の地図を探検 | カードどれでも | カード2〜3枚 | カード15枚すべて |
| 1 | 関数マシン | 4つの形すべて押す | 直線 a = 2.6、b = −4.9（合計 1.7） | 2次 a = 0.5、b = −1.7（合計 1.0） |
| 2 | 魚の表を作る | 魚1 + 特徴1 | 魚4 × 特徴2 | 魚3 × 特徴3 |
| 3 | 似た魚を探す | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | 行列積工場 | 表の1行を押す | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | 一度に解く | 点を1つ引っ張る | 「1本の縦線に集める」（det 0.14） | その状態で λ = 0.5（傾き 1.04） |
| 6 | 魚の統計ボード | 150cmを入れる | 標準化 | 150cm + IQRの柵 |
| 7 | 重なる情報を探す | 長さ-高さ | 長さ-入荷日 | 平均を引いてコサイン |
| 8 | 向きを回す | 45° | 固有ベクトルを見る | 135° |
| 9 | 確率の壺 | 1万回 | P(ワカサギ) = 0.455 | 0.298 |
| 10 | ベイズ検査所 | 元データの数字を入れる | 有病率30% | 有病率1%、偽陽性率0.5% |
| 11 | 分布を合わせる | 長さ・正規 μ = 29、σ = 9 | 客数・ポアソン λ = 2.9 | 間隔・指数 λ = 0.06 |
| 12 | 驚きの秤 | タイのスコア5、残り0 | タイのスコア −5 | 3つとも0 |
| 13 | 傾きの虫眼鏡 | h 0.01 | w = 3 | 面積を塗る、終わり = 1 |
| 14 | 等高線を下る | 標準化をオン、α = 0.6、30歩 | 標準化をオフ、同じ α で30歩 | ミッション1・2を同じ α で |
| 15 | オプティマイザーのレース | どの器からでも出発 | 鞍点から出発 | 細長い器 α = 0.09 |
| 16 | 魚屋の総合 | 特徴 長さ³（検証 25.4g） | 長さ³ + 標準化 + 勾配降下 | 同じ設定（検証 25.4g） |
| 実戦 | 不良品検査工場 | しきい値 約1.8（不良率2%） | 正解率最高のしきい値 約2.85 | 不良率を変えて、もう一度最小を探す |
| 実戦 | コールセンター | 費用が最小のオペレーター数 | λ = 12でオペレーター4人（すべて受けられる確率58%） | λを変えて、もう一度最小を探す |
| 実戦 | 広告予算分析 | 検証誤差が最小のλ | 重なり0.95以上、λ = 0 | 重なりを0.5以下に下げて、もう一度探す |

## フォルダ
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
作り直し: `python3 build/build.py` · 検算: `python3 build/check_numbers.py` · 表紙リスト: `python3 build/make_manifest.py`
絵のリクエストパック: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip`（キャラクターの基本の絵、会話ごとのリクエスト文、保存名のチェックリスト）

## 原資料と違えて書いた箇所
1. MATH-10 ② — Cov = 0の例「身長と靴のサイズ」は実際には強い正の相関があるため、「身長と誕生日」に変更
2. MATH-07 ④ — 例題2が与えられた値をそのまま答えにしているため、計算が必要な例題1・3を手計算で示した
3. MATH-12 ③ — f_xy = f_yxの条件を「2階偏導関数が連続なら」に
4. MATH-08 ⑤ — 箱ひげ図のラベル「RoI」（誤植）を削除
5. MATH-05 ⑤ — 一意解の例を式とともに提示

原資料の計算の数字には誤りはありませんでした。

## 基本スキルとの整合 (v1.1)
研究室の基本スキル（ai-lab-explainer）と非専門家向けの版を照合し、対決、各章のクイズ2問、用語の吹き出しとヘルパー、実習の絵の「説明用のモデル · 例示値」の印、ピクセル代替の表紙（4キャラクター）、たとえの限界、「現場に移すと」の箱、学習/検証の分離、cover_manifest.jsonを追加しました。照合の記録は `docs/PERSONA_REVIEW.md` の2次監査にあります。

## 例示値
魚屋のスズキ・タイ・ワカサギ、客数・間隔の数字はすべて説明用の例示値です（`build/data.json`、乱数シードは固定）。14・15章の損失の器も説明用に単純化した形です。

キャラクター名・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

---

<a id="uz"></a>

# Sun'iy intellekt uchun matematika — 12 ta kartochkadan bitta model boʻlgunga qadar

Formulalarni yodlab oʻtirmaymiz. **Baliq doʻkoni sun'iy intellekt modelini** boshidan oxirigacha qurib, har bir formula modelning qaysi qismiga aylanishini kuzatamiz. Har bobning oxirida **amaliy boshqaruv paneli** bor — oʻrgangan narsangizni oʻzingiz sinab koʻrasiz.

- Ochiq manzil: https://adminmrobo.github.io/math_for_ai_lab/index.uz.html
- Muallif: Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Manba: «Mathematics for Machine Learning — Complete Notes» infografikasi va MATH-01~12 (muallif koʻrsatkichi tekshirilmoqda). Muqovada va'da qilingan, lekin kartochkalarda yoʻq **optimallashtirish** va **PCA** hamda AI yoʻqotishlarining asosi boʻlgan **axborot nazariyasi** qoʻshimcha A–C boblarda yangi yozilgan.

## Til

Bu seriyani koreyscha asl nusxa va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki pastki oʻng burchakdagi 🌐 banner orqali tanlang. Tanlangan til brauzerda saqlanadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtadi. Tarjima manziliga toʻgʻridan-toʻgʻri kirsangiz, oʻsha holda ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Til fayllari `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Uch sahifa
| Fayllar | Qism | Bob | Manba |
|---|---|---|---|
| `index.html` | 1-qism: raqamlar bilan ifodalash va bir zumda yechish | 0 matematika xaritasi · 1 funksiyalar · 2 matritsalar · 3 vektor amallari · 4 matritsa amallari · 5 chiziqli tenglamalar | Muqova, MATH-01~05 |
| `part2.html` | 2-qism: maʼlumotlarni oʻqish va noaniqlikni aytish | 6 statistika · 7 korrelyatsiya, kovariatsiya · 8 xos qiymatlar, PCA · 9 ehtimollik · 10 Bayes · 11 ehtimollik taqsimoti · 12 axborot nazariyasi | MATH-06~10, qoʻshimcha A·B |
| `part3.html` | 3-qism: asta-sekin tuzatib oʻrganish | 13 hosila · 14 xususiy hosila, gradiyent · 15 optimallashtirish · 16 Baliq doʻkoni yakuniy simulyatori | MATH-11·12, qoʻshimcha C |
| `practice/index.html` | Soʻnggi bob · amaliy mashq maydoni | Nuqsonni tekshirish zavodi · Call-markaz · Reklama byudjetini tahlil qilish (yorliqlar, manzil oxirida `#factory` `#callcenter` `#ads`) | 1–15-boblar yakuniy |

Har bir qism oxirida **bellashuv** bor: 1-qism ridge va oddiy regressiya (Meva pashshasi gʻolib), 2-qism 30 ta va 10 000 ta tanlash (AbaBot gʻolib), 3-qism Sia va Moa (Moa gʻolib). Raqamlarni yordamchi Haru eʼlon qiladi, hukmni doktor chiqaradi.

## Rahbar uchun bir varaqlik xulosa
| Modelning ishlashi | Oʻrganiladigan matematika | Ishda oʻqiydigan narsalar |
|---|---|---|
| ① Joylashtirish | Funksiyalar, matritsalar | Maʼlumot jadvali shakli, "shakllari mos emas" xatosi |
| ② Hisoblash | Vektorlar, matritsa amallari, chiziqli tenglamalar | Qidiruv va tavsiyalardagi oʻxshashlik, regressiya koeffitsientlari nega chayqalishi |
| ③ Oʻlchash | Statistika, korrelyatsiya, PCA, ehtimollik, Bayes, taqsimotlar, axborot nazariyasi | Chetga chiqqan qiymatlar, bir-biriga oʻxshash elementlar, yolgʻon ogohlantirish, tasniflash yoʻqotishi |
| ④ Tuzatish | Hosila, gradiyent, optimallashtirish | Oʻrganish tezligi, "oʻrgana olmayapti" sababi |

Amaliy mashq maydonidagi uchta vaziyat bitta gapga jamlanadi: "eng ehtimolli bitta raqam emas, tarqoqlik va xato qiymati ham hisobga olinadi". Zavod chegarani xarajat bilan, call-markaz operatorlarni taqsimot dumi bilan, reklama tahlili λ ni tekshiruv xatosi bilan belgilaydi.

Personajlar: Sia va Moa savol beradi, yordamchi Haru javob beradi. Meva pashshasi tadqiqotchisi va AbaBot amaliyotda yordam beradi, doktor har bobni yakunlaydi. Tomoshabinlar qatorida X1–X3 bor.

## Bogʻlanishlar L1–L14 (manba matnida boʻlmagan tushunchalar oʻrtasidagi bogʻlanishlar)
| | Bogʻlanish | Bob |
|---|---|---|
| L1 | Ichki koʻpaytmani koʻp marta = matritsa koʻpaytmasi | 3 → 4 |
| L2 | Korrelyatsiya koeffitsienti = oʻrtachasi ayirilgan ikki vektorning kosinusi | 3 ↔ 7 |
| L3 | Standart chetlanish = oʻrtachasi ayirilgan vektor uzunligi ÷ √n | 3 ↔ 6 |
| L4 | Dispersiya → kovariatsiya → kovariatsiya matritsasining xos vektorlari (PCA) | 6 → 7 → 8 |
| L5 | Transponirlash, teskari matritsa → normal tenglama | 4 → 5 |
| L6 | Bir-biriga bogʻliq xususiyatlar → determinant ≈ 0 → birlik matritsa λI = ridge | 7 → 5 → 4 |
| L7 | Normal tenglama va pastga tushish bir xil javob beradi | 5 ↔ 14 |
| L8 | Ehtimollik koʻpaytirish qoidasi ↔ hosilaning zanjir qoidasi | 9 ↔ 13 |
| L9 | Normal taqsimot xatosi → kvadrat xato yoʻqotishi | 11 → 14 |
| L10 | Bernulli → kross-entropiya | 11 → 12 |
| L11 | Sigmoid qiymatlar sohasi 0–1 = ehtimollik diapazoni | 1 → 9 |
| L12 | Integral = ehtimollik yuzasi | 13 → 11 |
| L13 | Xos qiymat ↔ Hessian egriligi (oʻrganish tezligi) | 8 ↔ 15 |
| L14 | Oldingi ehtimollik ↔ regulyarizatsiya | 10 ↔ 15 |

## Darsda ishlatish uchun — amaliy boshqaruv panelidagi vazifa javobini koʻrsatish
Vazifalar avtomatik baholanadi, yulduzlar faqat brauzerda saqlanadi. Oʻquvchi qiynalganda koʻrsatish uchun javob boshqaruvi (skript bilan tekshirilgan qiymatlar).

| Bob | Boshqaruv paneli | Vazifa 1 | Vazifa 2 | Vazifa 3 (chaqiriq) |
|---|---|---|---|---|
| 0 | Matematika xaritasi sayohati | Istalgan kartochka | 2–3 ta kartochka | Barcha 15 ta kartochka |
| 1 | Funksiya mashinasi | Toʻrt shaklning hammasini bosish | To‘g‘ri chiziq a = 2,6, b = −4,9 (yig‘indi 1,7) | Ikkinchi darajali a = 0,5, b = −1,7 (yig‘indi 1,0) |
| 2 | Baliq jadvalini tuzish | 1 baliq × 1 xususiyat | 4 baliq × 2 xususiyat | 3 baliq × 3 xususiyat |
| 3 | Oʻxshash baliqni topish | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Matritsa koʻpaytirish fabrikasi | Jadval qatorini bosish | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Bir zumda yechish | Nuqtani sudrash | "Bitta ustunga yigʻish" (det 0,14) | Oʻsha holatda λ = 0,5 (qiyalik 1,04) |
| 6 | Baliq statistika taxtasi | 150 sm kiritish | Standartlashtirish | 150 sm + IQR chegaralari |
| 7 | Bir-biriga bogʻliq maʼlumotni topish | Uzunlik-balandlik | Uzunlik-kelib tushgan sana | Oʻrtachani ayirib kosinus |
| 8 | Yoʻnalishni burish | 45° | Xos vektorni koʻrsatish | 135° |
| 9 | Ehtimollik qutisi | 10 000 marta | P(xiprinus) = 0.455 | 0.298 |
| 10 | Bayes tekshiruv punkti | Manba raqamlarini kiritish | Kasallik tarqalishi 30% | Kasallik tarqalishi 1%, yolgʻon ijobiy 0,5% |
| 11 | Taqsimotni moslash | Uzunlik · normal μ = 29, σ = 9 | Mijozlar soni · Puasson λ = 2,9 | Oraliq · eksponensial λ = 0,06 |
| 12 | Hayrat tarozisi | Qizilcha ball 5, qolganlari 0 | Qizilcha ball −5 | Uchalasi 0 |
| 13 | Qiyalik lupasi | h 0.01 | w = 3 | Yuzani boʻyash, oxiri = 1 |
| 14 | Kontur boʻylab pastga tushish | Standartlashtirish yoqilgan, α = 0,6, 30 qadam | Standartlashtirish oʻchirilgan, xuddi shu α bilan 30 qadam | 1 va 2-vazifalarni xuddi shu α bilan |
| 15 | Optimizatorlar poygasi | Istalgan idishdan boshlash | Egar nuqtasidan boshlash | Cho‘zinchoq idish α = 0,09 |
| 16 | Baliq doʻkoni yakuniy | Xususiyat uzunlik³ (tekshiruv 25,4 g) | Uzunlik³ + standartlashtirish + pastga tushish | Xuddi shu sozlamalar (tekshiruv 25,4 g) |
| Amaliy | Nuqsonni tekshirish zavodi | Chegara taxminan 1,8 (nuqson 2%) | Aniqlik eng yuqori chegara taxminan 2,85 | Nuqson ulushini oʻzgartirib, yana eng kamini toping |
| Amaliy | Call-markaz | Xarajat eng kam operatorlar soni | λ = 12 da 4 ta operator (hammasini olish ehtimoli 58%) | λ ni oʻzgartirib, yana eng kamini toping |
| Amaliy | Reklama byudjetini tahlil qilish | Tekshiruv xatosi eng kichik λ | Bogʻliqlik 0,95 dan katta, λ = 0 | Bogʻliqlikni 0,5 dan pastga tushirib, yana toping |

## Papka
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Qayta yasash: `python3 build/build.py` · Tekshiruv: `python3 build/check_numbers.py` · Muqova roʻyxati: `python3 build/make_manifest.py`
Rasm soʻrovlar toʻplami: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (personajlar asosiy rasmi, suhbat boʻyicha soʻrovlar, saqlash nomlari roʻyxati)

## Asl nusxadan farq qilgan joylar
1. MATH-10 ② — Cov = 0 misoli "boʻy va poyabzal oʻlchami" edi, lekin bu yerda kuchli musbat bogʻliqlik bor, shuning uchun "boʻy va tugʻilgan kun sanasi"ga oʻzgartirildi
2. MATH-07 ④ — 2-misol berilgan qiymatni javob sifatida yozgan edi, shuning uchun hisoblash kerak boʻlgan 1 va 3-misollar qoʻl bilan koʻrsatildi
3. MATH-12 ③ — f_xy = f_yx sharti "2-tartibli xususiy hosilalar uzluksiz boʻlsa" deb aniqlashtirildi
4. MATH-08 ⑤ — quti chizmasidagi "RoI" yorlig‘i (imlo xatosi) olib tashlandi
5. MATH-05 ⑤ — yagona yechim misoli tenglama bilan birga koʻrsatildi

Asl nusxadagi hisob-kitob raqamlarida xato topilmadi.

## Asosiy mahorat bilan moslashtirish (v1.1)
Tadqiqot laboratoriyasining asosiy koʻnikmasi (ai-lab-explainer) va nomutaxassislar varianti solishtirilib, bellashuvlar, har bobda 2 ta test savoli, atamalar izohi va yordamchi, amaliy rasmlarda "tushuntirish modeli · misol qiymatlar" belgisi, piksel oʻrnini bosuvchi muqova (toʻrt personaj), taqqoslashning chegarasi, "amaliyotga koʻchirsak" bloki, oʻrganish/tekshiruv ajratilishi, cover_manifest.json qoʻshildi. Solishtirish yozuvi `docs/PERSONA_REVIEW.md` 2-audit boʻlimida.

## Misol qiymatlar
Baliq doʻkonidagi xarkach, mokki va qoʻngʻiroqlar soni, vaqt oraligʻi raqamlari — barchasi tushuntirish uchun misol qiymatlar (`build/data.json`, tasodifiy urugʻ qat'iy). 14 va 15-boblardagi yoʻqotish idishlari ham soddalashtirilgan shakl.

Personajlar nomi, sozlamalari va rasmlari muallif Ahn Sangsun roziligisiz ishlatilishi mumkin emas.

---

<a id="ru"></a>

# Математика для ИИ — от 12 формул до одной модели

Формулы отдельно учить не нужно. Это лабораторное пособие, в котором вы с нуля строите **одну модель ИИ для рыбной лавки** и проходите путь от каждой формулы до конкретной детали модели. В конце каждой главы есть **панель практики**, где можно потрогать то, что вы изучили.

- Публичный адрес: https://adminmrobo.github.io/math_for_ai_lab/index.ru.html
- Автор: Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Исходный материал: инфографика «Mathematics for Machine Learning — Complete Notes», карточки MATH-01–12 (уточняется указание автора). Обещанные на обложке, но не вошедшие в карточки **оптимизация** и **PCA**, а также **теория информации**, лежащая в основе функций потерь в ИИ, написаны заново как дополнения A–C.

## Язык

Этот цикл можно читать на корейском оригинале и на 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 справа внизу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы зашли по адресу перевода, страница откроется сразу.
- Чтобы открыть сразу на нужном языке, добавьте к адресу `?lang=en` и т. п.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Три страницы
| Файлы | Часть | гл. | Исходные данные |
|---|---|---|---|
| `index.html` | Часть 1 Выразить числами и решить разом | 0 Карта математики · 1 Функции · 2 Матрицы · 3 Векторные операции · 4 Матричные операции · 5 Системы уравнений | Обложка, MATH-01–05 |
| `part2.html` | Часть 2 Читать данные и говорить о неопределённости | 6 Статистика · 7 Корреляция и ковариация · 8 Собственные значения, PCA · 9 Вероятность · 10 Байес · 11 Распределения · 12 Теория информации | MATH-06–10, дополнения A, B |
| `part3.html` | Часть 3 Учиться, понемногу исправляя | 13 Дифференцирование · 14 Частные производные, градиент · 15 Оптимизация · 16 Итоговый симулятор рыбного магазина | MATH-11, 12, дополнение C |
| `practice/index.html` | Финальный раздел · Практический полигон | Завод контроля качества · Колл-центр · Анализ рекламного бюджета (вкладки, адрес с `#factory` `#callcenter` `#ads`) | Итог глав 1–15 |

В конце каждой части есть **поединок**: часть 1 — ридж против обычной регрессии (победила дрозофила), часть 2 — 30 выборок против 10 000 выборок (победил АбаБот), часть 3 — Сия против Моа (победила Моа). Числа объявляет ассистент Хару, а решение выносит доктор.

## Шпаргалка для руководителя
| Как работает модель | Какая математика нужна | Что вы будете видеть в работе |
|---|---|---|
| ① Вместить | Функции, матрицы | Форма таблицы данных, ошибка «размеры не совпадают» |
| ② Посчитать | Векторы, матричные операции, системы уравнений | Сходство в поиске и рекомендациях, почему коэффициенты регрессии скачут |
| ③ Измерить | Статистика, корреляция, PCA, вероятность, Байес, распределения, теория информации | Выбросы, перекрывающиеся признаки, ложноположительные срабатывания, потери классификации |
| ④ Исправить | Производные, градиент, оптимизация | Скорость обучения, причины «модель не учится» |

Все три сцены практического полигона объединяет одна мысль: решение принимается не по одному «самому правдоподобному числу», а с учётом разброса и ошибок. Завод задаёт порог по стоимости, колл-центр — число операторов по хвосту распределения, анализ рекламы — λ по ошибке на проверке.

Персонажи: Сия и Моа задают вопросы, ассистент Хару отвечает. Исследователь-дрозофила и АбаБот помогают на практике, доктор подводит итог каждой главы. В зрительском зале сидят X1–X3.

## Связующие звенья L1–L14 (связи между понятиями, которых не было в исходном материале)
| | Связь | гл. |
|---|---|---|
| L1 | Много скалярных произведений = матричное произведение | 3 → 4 |
| L2 | Корреляция = косинус двух векторов после вычитания средних | 3 ↔ 7 |
| L3 | Стандартное отклонение = длина вектора после вычитания среднего ÷ √n | 3 ↔ 6 |
| L4 | Дисперсия → ковариация → собственные векторы матрицы ковариаций (PCA) | 6 → 7 → 8 |
| L5 | Транспонирование·обратная матрица → нормальное уравнение | 4 → 5 |
| L6 | Коррелирующие признаки → определитель ≈ 0 → единичная матрица λI = ридж | 7 → 5 → 4 |
| L7 | Нормальное уравнение и градиентный спуск дают один ответ | 5 ↔ 14 |
| L8 | Правило умножения вероятностей ↔ правило цепочки производных | 9 ↔ 13 |
| L9 | Нормальная ошибка → квадратичная функция потерь | 11 → 14 |
| L10 | Бернулли → перекрёстная энтропия | 11 → 12 |
| L11 | Диапазон сигмоиды 0–1 = диапазон вероятностей | 1 → 9 |
| L12 | Интеграл = площадь вероятности | 13 → 11 |
| L13 | Собственные значения ↔ кривизна гессиана (скорость обучения) | 8 ↔ 15 |
| L14 | Априорная вероятность ↔ регуляризация | 10 ↔ 15 |

## Для лекции — как пользоваться подсказками панели (контрольные ответы)
Задания проверяются автоматически, звёзды сохраняются только в браузере. Это контрольные значения для показа, когда студент застрял (получены проверкой скриптом).

| гл. | Панель | Задание 1 | Задание 2 | Задание 3 (испытание) |
|---|---|---|---|---|
| 0 | Исследование карты математики | Любая карточка | 2–3 карточки | Все 15 карточек |
| 1 | Машина-функция | Нажать все четыре формы | Прямая a = 2,6, b = −4,9 (сумма 1,7) | Парабола a = 0,5, b = −1,7 (сумма 1,0) |
| 2 | Таблица рыбы | 1 рыба + 1 признак | 4 рыбы × 2 признака | 3 рыбы × 3 признака |
| 3 | Найти похожую рыбу | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Фабрика матричного умножения | Нажмите строку таблицы | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Решить разом | Потяните точку | «Сложить в один столбец» (det 0,14) | Затем λ = 0,5 (наклон 1,04) |
| 6 | Статистическая панель рыбы | Ввести 150 см | Стандартизация | 150 см + ограды IQR |
| 7 | Найти перекрывающуюся информацию | Длина-высота | Длина-дата поступления | Среднее вычесть и косинус |
| 8 | Повернуть направление | 45° | Собственный вектор | 135° |
| 9 | Урна вероятностей | 10 000 раз | P(корюшка) = 0.455 | 0.298 |
| 10 | Байесовский пункт тестирования | Ввести исходные цифры | Распространённость 30% | Распространённость 1%, ложноположительные 0,5% |
| 11 | Подобрать распределение | Длина · нормальное μ = 29, σ = 9 | Число клиентов · Пуассон λ = 2,9 | Интервалы · экспоненциальное λ = 0,06 |
| 12 | Весы удивления | Оценка ласкиря 5, остальные 0 | Оценка ласкиря −5 | Все три 0 |
| 13 | Лупа наклона | h 0.01 | w = 3 | Закрасить площадь, конец = 1 |
| 14 | Спуск по изолиниям | Стандартизация вкл., α = 0,6, 30 шагов | Стандартизация выкл., тот же α, 30 шагов | Задания 1 и 2 с одним α |
| 15 | Гонка оптимизаторов | Старт из любой чаши | Старт из седловой точки | Вытянутая чаша, α = 0,09 |
| 16 | Итог рыбного магазина | Признак длина³ (проверка 25,4 г) | Длина³ + стандартизация + градиентный спуск | Те же настройки (проверка 25,4 г) |
| Практика | Завод контроля качества | Порог около 1,8 (доля брака 2%) | Порог с максимальной точностью около 2,85 | Измените долю брака и снова найдите минимум |
| Практика | Колл-центр | Число операторов с минимальными издержками | При λ = 12 — 4 оператора (вероятность принять все 58%) | Измените λ и снова найдите минимум |
| Практика | Анализ рекламного бюджета | λ с минимальной ошибкой на проверке | Перекрытие 0,95 и выше, λ = 0 | Снизьте перекрытие до 0,5 и ниже, найдите заново |

## Папка
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Пересборка: `python3 build/build.py` · Проверка чисел: `python3 build/check_numbers.py` · Список обложек: `python3 build/make_manifest.py`
Пакет запроса иллюстраций: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (базовые изображения персонажей, запросы по диалогам, чек-лист имён файлов)

## Где текст отличается от исходника
1. MATH-10 ② — пример «рост и размер обуви» для Cov = 0 заменён на «рост и дата рождения», так как между ростом и обувью явная положительная корреляция
2. MATH-07 ④ — в примере 2 готовое значение записано как ответ; для примеров 1 и 3, где нужны вычисления, показан ручной расчёт
3. MATH-12 ③ — условие f_xy = f_yx сформулировано как «вторые частные производные непрерывны»
4. MATH-08 ⑤ — убрана опечатка в подписи коробчатой диаграммы «RoI»
5. MATH-05 ⑤ — пример единственного решения дан вместе с формулой

В числах расчётов исходного материала ошибок не найдено.

## Соответствие базовым навыкам (v1.1)
Сверив с базовым навыком лаборатории (ai-lab-explainer) и версией для непрофессионалов, мы добавили поединки, по два контрольных вопроса в каждой главе, выноски с терминами и помощника, печать «Упрощённая модель · примерные значения» на иллюстрациях практики, заменитель обложки в виде четырёх персонажей, границы применимости аналогий, блоки «Если перенести в практику», разделение обучения и проверки и cover_manifest.json. Протокол сверки — в `docs/PERSONA_REVIEW.md`, второй аудит.

## Примерные значения
Окунь, камбала и корюшка в рыбном магазине, числа клиентов и интервалов — все это примерные значения для объяснения (`build/data.json`, фиксированный random seed). Чаши функций потерь в главах 14 и 15 тоже упрощённые формы для объяснения.

Персонажи, их настройки и иллюстрации защищены авторскими правами Ан Сансун; без её разрешения использовать нельзя.

---

<a id="vi"></a>

# Toán cho AI — Từ công thức Chương 12 đến một mô hình

Không học thuộc công thức riêng lẻ. Đây là bài giải thích của phòng thí nghiệm, xây dựng **một mô hình AI cửa hàng cá** từ đầu đến cuối và theo dõi từng công thức trở thành bộ phận nào của mô hình. Cuối mỗi chương có **bảng điều khiển thực hành** để bạn tự thao tác với những gì đã học.

- Địa chỉ công khai: https://adminmrobo.github.io/math_for_ai_lab/index.vi.html
- Viết bởi · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
- Tài liệu gốc: infographic 「Mathematics for Machine Learning — Complete Notes」 bìa và MATH-01~12 (đang xác nhận ghi công tác giả). Phần bìa hứa nhưng thẻ không có — **tối ưu hóa·PCA** — và **lý thuyết thông tin** làm nền cho hàm mất mát AI được viết mới trong bổ sung A~C.

## Ngôn ngữ

Loạt bài này có thể xem bằng bản tiếng Hàn gốc và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ thì chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/math_for_ai_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ba trang
| Tệp | Phần | Chương | Tài liệu gốc |
|---|---|---|---|
| `index.html` | Phần 1 Ghi bằng số, giải một lần | 0 Bản đồ toán · 1 Hàm · 2 Ma trận · 3 Phép toán vector · 4 Phép toán ma trận · 5 Hệ phương trình | Bìa, MATH-01~05 |
| `part2.html` | Phần 2 Đọc dữ liệu, nói về bất định | 6 Thống kê · 7 Tương quan·Hiệp phương sai · 8 Trị riêng·PCA · 9 Xác suất · 10 Bayes · 11 Phân phối xác suất · 12 Lý thuyết thông tin | MATH-06~10, bổ sung A·B |
| `part3.html` | Phần 3 Sửa từng chút để học | 13 Vi tích phân · 14 Đạo hàm riêng·Gradient · 15 Tối ưu hóa · 16 Bộ mô phỏng tổng hợp cửa hàng cá | MATH-11·12, bổ sung C |
| `practice/index.html` | Chương cuối · Phòng thực hành | Nhà máy kiểm tra lỗi · Tổng đài · Phân tích ngân sách quảng cáo (tab, địa chỉ kết thúc `#factory` `#callcenter` `#ads`) | Tổng hợp chương 1~15 |

Cuối mỗi phần đều có một **Đối đầu**: Phần 1 Ridge vs hồi quy thông thường (Ruồi giấm thắng), Phần 2 bốc 30 lần vs 10,000 lần (AbaBot thắng), Phần 3 Sia vs Moa (Moa thắng). Trợ lý Haru công bố các con số, còn Tiến sĩ đưa ra phán quyết.

## Tóm tắt một trang cho trưởng nhóm
| Mô hình hoạt động | Toán được học | Điều sẽ đọc được trong công việc |
|---|---|---|
| ① Biểu diễn | Hàm·ma trận | Hình dạng bảng dữ liệu, lỗi "không khớp kích thước" |
| ② Tính toán | Vector·phép toán ma trận·hệ phương trình | Độ tương đồng trong tìm kiếm·gợi ý, lý do hệ số hồi quy lung lay |
| ③ Đo lường | Thống kê·tương quan·PCA·xác suất·Bayes·phân phối·lý thuyết thông tin | Giá trị ngoại lai, mục chồng lấp, dương tính giả, mất mát phân loại |
| ④ Sửa chữa | Vi phân·gradient·tối ưu hóa | Tốc độ học, nguyên nhân "không học được" |

Ba hiện trường trong phòng thực hành được gộp lại bởi một câu: "không quyết định bằng một con số hợp lý nhất mà bằng độ phân tán và giá trị sai số". Nhà máy chọn ngưỡng theo chi phí, tổng đài chọn số nhân viên theo đuôi phân bố, phân tích quảng cáo chọn λ theo sai số kiểm định.

Nhân vật: Sia·Moa đặt câu hỏi và trợ lý Haru trả lời. Nhà nghiên cứu Ruồi giấm và AbaBot giúp thực hành, Tiến sĩ tổng kết mỗi chương. Khán phòng có X1~X3.

## Liên kết L1~L14 (liên kết giữa các khái niệm không có trong tài liệu gốc)
| | Kết nối | Chương |
|---|---|---|
| L1 | Nhiều tích vô hướng = phép nhân ma trận | 3 → 4 |
| L2 | Hệ số tương quan = cosin của hai vector đã trừ trung bình | 3 ↔ 7 |
| L3 | Độ lệch chuẩn = độ dài vector đã trừ trung bình ÷ √n | 3 ↔ 6 |
| L4 | Phương sai → hiệp phương sai → vector riêng của ma trận hiệp phương sai (PCA) | 6 → 7 → 8 |
| L5 | Chuyển vị·nghịch đảo → phương trình chuẩn | 4 → 5 |
| L6 | Đặc trưng chồng lấp → định thức ≈ 0 → λI của ma trận đơn vị = ridge | 7 → 5 → 4 |
| L7 | Phương trình chuẩn và hạ gradient cho cùng đáp số | 5 ↔ 14 |
| L8 | Quy tắc nhân xác suất ↔ quy tắc chuỗi đạo hàm | 9 ↔ 13 |
| L9 | Sai số phân phối chuẩn → hàm mất mát bình phương | 11 → 14 |
| L10 | Bernoulli → entropy chéo | 11 → 12 |
| L11 | Miền giá trị sigmoid 0~1 = khoảng xác suất | 1 → 9 |
| L12 | Tích phân = diện tích xác suất | 13 → 11 |
| L13 | Trị riêng ↔ độ cong Hessian (tốc độ học) | 8 ↔ 15 |
| L14 | Xác suất tiên nghiệm ↔ điều chuẩn | 10 ↔ 15 |

## Khi dùng trong bài giảng — thao tác đáp án nhiệm vụ bảng điều khiển thực hành
Nhiệm vụ được chấm tự động và sao chỉ lưu trong trình duyệt. Đây là thao tác đáp án để hiển thị khi học viên bị kẹt (giá trị đã kiểm tra bằng script).

| Chương | Bảng điều khiển | Nhiệm vụ 1 | Nhiệm vụ 2 | Nhiệm vụ 3 (thử thách) |
|---|---|---|---|---|
| 0 | Khám phá bản đồ toán | Chọn thẻ nào cũng được | Chọn 2~3 thẻ | Cả 15 thẻ |
| 1 | Máy hàm | Bấm đủ bốn hình dạng | Đường thẳng a = 2.6, b = −4.9 (tổng 1.7) | Bậc hai a = 0.5, b = −1.7 (tổng 1.0) |
| 2 | Lập bảng cá | Cá 1 + đặc trưng 1 | Cá 4 × đặc trưng 2 | Cá 3 × đặc trưng 3 |
| 3 | Tìm cá giống nhau | a = (4, 1), b = (−1, 4) | a = (6, 2), b = (3, 1) | a = (3, 4) |
| 4 | Nhà máy nhân ma trận | Bấm một hàng của bảng | 3 × 1 → 2 × 1 | w₁ = 26, w₂ = 0, b = −460 (62.8g) |
| 5 | Giải một lần | Kéo một điểm | "Gom vào một cột dọc" (det 0.14) | Ở trạng thái đó với λ = 0.5 (độ dốc 1.04) |
| 6 | Bảng thống kê cá | Nhập 150cm | Chuẩn hóa | 150cm + hàng rào IQR |
| 7 | Tìm thông tin chồng lấp | Dài-cao | Dài-ngày nhập kho | Trừ trung bình rồi cosin |
| 8 | Xoay hướng | 45° | Xem vectơ riêng | 135° |
| 9 | Hộp xác suất | 10,000 lần | P(cá cơm) = 0.455 | 0.298 |
| 10 | Trạm kiểm tra Bayes | Nhập số liệu gốc | Tỷ lệ mắc 30% | Tỷ lệ mắc 1%, dương tính giả 0.5% |
| 11 | Khớp phân bố | Chiều dài·chuẩn μ = 29, σ = 9 | Số khách·Poisson λ = 2.9 | Khoảng cách·mũ λ = 0.06 |
| 12 | Cân ngạc nhiên | Điểm cá mú 5, còn lại 0 | Điểm cá mú −5 | Cả ba đều 0 |
| 13 | Kính lúp độ dốc | h 0.01 | w = 3 | Tô diện tích, cuối = 1 |
| 14 | Đi xuống theo đường đồng mức | Bật chuẩn hóa và α = 0.6, 30 bước | Tắt chuẩn hóa và cùng α, 30 bước | Nhiệm vụ 1·2 với cùng α |
| 15 | Đua bộ tối ưu | Xuất phát từ bát bất kỳ | Xuất phát từ điểm yên ngựa | Bát dài hẹp α = 0.09 |
| 16 | Tổng hợp cửa hàng cá | Đặc trưng chiều dài³ (sai số kiểm định 25.4g) | Chiều dài³ + chuẩn hóa + hạ gradient | Cùng thiết lập (sai số kiểm định 25.4g) |
| Thực chiến | Nhà máy kiểm tra lỗi | Ngưỡng khoảng 1.8 (tỷ lệ lỗi 2%) | Ngưỡng độ chính xác cao nhất khoảng 2.85 | Đổi tỷ lệ lỗi rồi tìm lại mức thấp nhất |
| Thực chiến | Tổng đài | Số người có chi phí thấp nhất | Với λ = 12, 4 nhân viên (xác suất nhận hết 58%) | Đổi λ rồi tìm lại mức thấp nhất |
| Thực chiến | Phân tích ngân sách quảng cáo | λ có sai số kiểm định nhỏ nhất | Chồng lấp từ 0.95 trở lên, λ = 0 | Hạ chồng lấp xuống 0.5 trở xuống rồi tìm lại |

## Thư mục
```
index.html, part2.html, part3.html   세 페이지 (빌드 결과)
assets/lab.css          낮의 연구실(흰 배경) 디자인 — 유클리드 공간 해설의 디자인을 이어 씀
assets/core_head.js     그림·끌기·미션·별 도구 / core_tail.js 퀴즈·지식 색인·꾸러미
assets/p1.js p2.js p3.js  부마다 실습 대시보드와 대결 계산 / practice.js 실전 연습장
assets/chars/           캐릭터 표정 160px WebP (fruitfly-lab-expressions)
assets/og/              공유 미리보기 1200×630 (표지 그림이 들어오기 전 임시판)
assets/cover/, assets/scenes/  픽셀풍 표지·장면 그림을 넣을 자리 (넣고 빌드하면 자동 반영)
build/                  문구(content1~3.py, extra.py) → 빌드(build.py), 예시 데이터(data.json), 숫자 검산(check_numbers.py), og(make_og.py),
                        표지 목록(make_manifest.py → cover_manifest.json), 그림 요청 꾸러미(make_image_pack.py)
cover_manifest.json     표지 현황판(ahnboat_lab_cover_status)이 읽는 그림·온톨로지·언어 목록
docs/                   기획안 v1.2, 페르소나 감사, 교수법 자가 채점, 픽셀풍 그림 프롬프트
```
Dựng lại: `python3 build/build.py` · Kiểm tra số: `python3 build/check_numbers.py` · Danh sách bìa: `python3 build/make_manifest.py`
Gói yêu cầu hình ảnh: `python3 build/make_image_pack.py <fruitfly-lab-expressions/images> pack.zip` (ảnh mặc định của nhân vật, lời yêu cầu theo hội thoại, danh sách kiểm tra tên lưu)

## Chỗ viết khác với tài liệu gốc
1. MATH-10 ② — Ví dụ Cov = 0 "chiều cao và cỡ giày" thực tế có tương quan dương rõ, nên đổi thành "chiều cao và ngày sinh"
2. MATH-07 ④ — Ví dụ 2 dùng luôn giá trị đã cho làm đáp số, nên tính tay ví dụ 1·3 cần tính toán
3. MATH-12 ③ — Điều kiện f_xy = f_yx đổi thành "đạo hàm riêng cấp 2 liên tục"
4. MATH-08 ⑤ — Bỏ nhãn "RoI" (lỗi chính tả) trên biểu đồ hộp
5. MATH-05 ⑤ — Đưa ví dụ nghiệm duy nhất cùng với phương trình

Các số tính toán trong tài liệu gốc không có lỗi.

## Điểm khớp với kỹ năng cơ bản (v1.1)
Đối chiếu với kỹ năng cơ bản của phòng thí nghiệm (ai-lab-explainer) và bản dành cho người không chuyên, đã thêm đối đầu, 2 câu quiz mỗi chương, bong bóng và trợ lý thuật ngữ, dấu "mô hình minh họa · giá trị ví dụ" trên hình thực hành, ảnh bìa thay pixel (bốn nhân vật), giới hạn của ví von, hộp "Áp dụng vào thực tế", tách học/kiểm định và cover_manifest.json. Hồ sơ đối chiếu nằm trong kiểm toán lần 2 của `docs/PERSONA_REVIEW.md`.

## Giá trị ví dụ
Các loại cá cơm·cá mú·cá chép của cửa hàng cá và số khách·khoảng cách là giá trị ví dụ để giải thích (`build/data.json`, hạt giống ngẫu nhiên cố định). Các bát mất mát ở chương 14·15 cũng là hình dạng đơn giản hóa để giải thích.

Tên nhân vật·bối cảnh·hình ảnh không được dùng nếu không có sự cho phép của tác giả bản quyền Ahn Sangsun.
