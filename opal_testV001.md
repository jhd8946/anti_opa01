# 🚀 OPAL Test V001: 영상 제작 원스톱 자동화 워크플로우

**[워크플로우명]: 트렌드 리포트 비디오 제너레이터**
**[목적]:** 초기 주제 하나만 입력하면, 웹 트렌드 분석 ➔ 대본 작성 ➔ 음악/나레이션 기획 ➔ 이미지 생성 ➔ 영상 생성 프롬프트까지 9단계 파이프라인을 거쳐 **최종 보고서**를 자동 완성합니다.

---

## ⚙️ 노드(Node) 설계 및 프롬프트 구조

### 🟢 Node 1: 트렌드 분석 및 기획 (Trend Analyzer)
* **[User Input]**: "최신 AI 영상 생성 기술"
* **[System Prompt]**: 
  입력된 주제에 대해 웹 검색을 실행하여 현재 가장 핫한 토픽 10가지를 선정하고, 그중 가장 파급력이 큰 1가지 주제를 채택하세요.
  채택된 주제를 바탕으로 **기-승-전-결-합 5개 씬(Scene)**으로 구성된 30초 분량의 쇼츠(Shorts) 대본을 작성하세요.

### 🔵 Node 2: 오디오 디렉터 (Audio Director)
* **[System Prompt]**:
  Node 1에서 작성된 대본의 분위기를 분석하여, 그에 맞는 배경음악(BGM) 프롬프트와 나레이션 지시사항(성우의 톤, 속도)을 작성하세요.

### 🟣 Node 3: 비주얼 캐스팅 & 시각화 (Visual Director)
* **[System Prompt]**:
  영상을 이끌어갈 '대표 주인공'을 설정하고 외모와 스타일을 디테일하게 묘사하세요. 
  이후 대본의 5개 씬에 맞춰 주인공이 등장하는 **이미지 생성 프롬프트**와 최종 **동영상 생성 프롬프트(카메라 무빙 포함)**를 영문으로 작성하세요.

---

## 📊 [최종 보고서] 실제 실행 결과 시뮬레이션

위 워크플로우를 **"최신 AI 영상 생성 기술"**이라는 주제로 실제 실행한 결과입니다.

### 1. 트렌드 분석 및 대본 완성
* **선정된 핫 토픽:** "텍스트-투-비디오(Text-to-Video)의 고도화 (물리 법칙을 이해하는 초현실적 AI)"
* **주인공 설정:** 알렉스 (Alex) - 30대 초반 열정적인 크리에이터, 검은색 터틀넥과 금속 안경 착용.

### 2. 오디오 기획
* **배경음악(BGM):** 초반엔 미스테리한 신디사이저 음악으로 시작해, 영상이 생성되는 순간 웅장하고 희망찬 비트로 폭발하는 에픽 일렉트로닉 30초 음원.
* **나레이션 톤:** 신뢰감 있고 트렌디한 30대 남성의 목소리, 후반부로 갈수록 에너지가 넘치고 확신에 찬 어조.

### 3. 씬(Scene)별 상세 결과 (대본 & 생성된 이미지)

#### [씬 1: 기 - 도입부]
* **대본:** "머릿속 상상, 영상으로 만들기 너무 힘드셨죠?"
* **영상 프롬프트:** Slow zoom in on Alex in a dark studio, looking frustrated.
![씬1](scene_1_alex_thinking_1778483545658.png)

#### [씬 2: 승 - 전개]
* **대본:** "이제 단 한 줄의 텍스트면 충분합니다."
* **영상 프롬프트:** Medium shot of Alex happily typing. Holographic text flows from his fingers.
![씬2](scene_2_alex_typing_1778483573804.png)

#### [씬 3: 전 - 반전/놀람]
* **대본:** "물리 법칙까지 이해하는 압도적인 리얼리티."
* **영상 프롬프트:** Close-up of Alex's face looking amazed, glowing reflections of a hyper-realistic futuristic city on his glasses.
![씬3](scene_3_alex_amazed_1778483592528.png)

#### [씬 4: 결 - 결과/성공]
* **대본:** "여러분의 상상력을 완벽한 현실로 만들어줍니다."
* **영상 프롬프트:** Wide shot of Alex cheering with fists raised in a brightly lit studio.
![씬4](scene_4_alex_cheering_1778483608767.png)

#### [씬 5: 합 - 마무리/CTA]
* **대본:** "차세대 AI 영상 혁명, 지금 바로 경험하세요."
* **영상 프롬프트:** Alex points directly at the camera with a charismatic smile, futuristic UI elements floating around him.
![씬5](scene_5_alex_pointing_1778483625560.png)
