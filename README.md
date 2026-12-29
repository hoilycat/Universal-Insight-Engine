# 🧠 Y-Insight Engine (YIE)

> **The Unified Intelligence Engine for Cross-Domain Insights**

---

<p align="left">
  <img src="https://img.shields.io/badge/version-2.0-0891B2?style=flat-square" alt="version">
  <img src="https://img.shields.io/badge/status-developing-1E1B4B?style=flat-square" alt="status">
</p>

<br>

🖋️ **Introduction**  
**Y-Insight Engine (YIE)** 는 여러 독립적인 서비스(Mood-DNA, Cof/fee, Packy)의 지능을 하나로 통합하여 관리하는 **지식 검색 백엔드 엔진**입니다. 단순히 데이터를 처리하는 서버를 넘어, 사용자의 라이프스타일과 디자인 감각을 연결하는 **'공통의 뇌'** 역할을 수행합니다.

현재는 논문 자료를 분야별로 나눠 검색하고, 찾은 근거를 바탕으로 답변을 생성합니다. 최종 목표는 가지고 있는 논문에 근거가 없을 때 AI가 **스스로 웹을 검색해 보강하는 엔진**입니다. 진행 상황은 [Roadmap](#roadmap)에 정리했습니다.

<br>

<p align="left">
  <img src="https://img.shields.io/badge/Python-4F46E5?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-4F46E5?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/LlamaIndex-4F46E5?style=flat-square&logo=llamacdn&logoColor=white" alt="LlamaIndex">
  <img src="https://img.shields.io/badge/Neo4j-4F46E5?style=flat-square&logo=neo4j&logoColor=white" alt="Neo4j">
  <img src="https://img.shields.io/badge/Google_Gemini-4F46E5?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/OpenCV-4F46E5?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
</p>

---

## 🚀 Core Strategy

### 🕸️ 1. Unified Knowledge Graph (Shared Memory)
모든 앱의 데이터는 **Neo4j 기반의 단일 지식 그래프**에 저장됩니다.
*   **Design Domain:** 시각적 지표와 디자인 이론의 관계.
*   **Health Domain:** 카페인 섭취와 신체 반응(통증, 컨디션)의 인과관계.
*   **Domain Filter:** 자료마다 분야 이름표(`domain`)를 붙여, 디자인 질문에는 디자인 자료만, 건강 질문에는 건강 자료만 검색합니다. 서로 다른 분야의 근거가 섞여 엉뚱한 결론이 나오는 문제를 겪고 도입했습니다.
*   **Integrated Mode:** 분야를 넘나드는 탐색은 내부 연구용 `integrated` 모드로 분리했습니다.

### 🤖 2. Evidence Pipeline
질문에 맞는 근거를 고른 뒤, 그 근거를 바탕으로 답변합니다.
*   **Intent Classifier:** 키워드 규칙으로 질문 의도를 분류하고 검색어를 확장.
*   **Search & Rerank:** 키워드·태그 점수로 후보를 최대 30개 찾고, 규칙 기반 재정렬로 최대 6개를 선별.
*   **Grounded Answer:** 선별한 근거를 로컬 LLM(EXAONE 3.5)에 전달해 출처가 포함된 답변 생성.
*   **Model Fallback:** 디자인 비평은 Gemini를 먼저 호출하고, 실패하면 Groq, 로컬 EXAONE 순서로 전환.
*   **Self-Directed Search (예정):** 내부 논문에 근거가 없으면 AI가 스스로 웹을 검색. Tavily 검색 API는 연결해 두었으며, 현재는 테스트용 엔드포인트(`/test-search`)에서만 동작.

### 🔌 3. Plug-and-Play Domain Services
새로운 서비스가 추가되어도 엔진의 구조를 변경할 필요가 없습니다.
*   `services/design`: 디자인 분석 특화 모듈
*   `services/coffee`: 신체 반응 추론 특화 모듈
*   `services/travel`: (예정) 여행 경험 최적화 모듈

### 📚 4. Academic Grounding (학술적 근거 기반 추론)
단순한 생성형 AI의 한계를 넘어, **전문 학술 데이터**를 바탕으로 근거 있는 답변을 제공합니다.
- **`design_wisdom/`**: 디자인 심리학, 색채학, 타이포그래피 논문 데이터를 기반으로 한 객관적 디자인 비평.
- **`health_wisdom/`**: 생리학, 식품영양학 논문을 참조하여 카페인 대사 및 신체 영향을 과학적으로 분석.

---

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EEF2FF', 'primaryTextColor': '#1E1B4B', 'primaryBorderColor': '#4F46E5', 'lineColor': '#4F46E5', 'clusterBkg': '#EEF2FF'}}}%%
graph LR
    A["앱 요청<br/>(질문 + 분야)"]:::input --> B

    subgraph Core["🧠 Evidence Pipeline"]
        direction TB
        B["질문 의도 분류"]:::process --> C["분야 필터 + 키워드 검색"]:::process
        G[("Neo4j<br/>논문 지식 그래프")]:::kg_node --> C
        C --> D["규칙 기반 재정렬"]:::process
    end

    D --> E("EXAONE 3.5<br/>(Ollama)"):::llm_local
    E --> H["✨ 출처가 포함된 답변"]:::output
    D -.->|"근거가 없을 때 (예정)"| F[["🌐 Tavily 웹 검색"]]:::planned
    F -.-> E

    classDef input fill:#EEF2FF,stroke:#4F46E5,color:#4F46E5,stroke-width:2px
    classDef process fill:#F0F9FF,stroke:#0891B2,color:#1E1B4B,stroke-width:1.5px
    classDef llm_local fill:#F0F9FF,stroke:#0891B2,color:#1E1B4B,stroke-width:1px
    classDef kg_node fill:#DBEAFE,stroke:#1D4ED8,color:#1E3A8A,stroke-width:2.5px
    classDef output fill:#EEF2FF,stroke:#4F46E5,color:#4F46E5,stroke-width:2px
    classDef planned fill:#F8FAFC,stroke:#94A3B8,color:#64748B,stroke-width:1.5px,stroke-dasharray:4 4
```

---

<a id="roadmap"></a>

## 🗺️ Roadmap

### ✅ 구현됨
- 논문 자료 1,374개 조각 정리 (디자인 1,043 / 건강 331)
- 분야 이름표로 검색 범위 분리
- 질문 의도 분류와 규칙 기반 근거 재정렬
- 로컬 LLM(EXAONE 3.5)으로 근거 기반 답변 생성
- 검색 결과 점검용 테스트 질문 8개

### 🔧 다음 단계
- 논문 사이의 연결(`SIMILAR_TO`)을 검색에 활용하고 효과 비교
- 정답 근거를 정해두고 검색 품질을 수치로 평가
- 이전 검색 API에도 분야 필터 적용

### 🎯 최종 목표
- **스스로 검색하는 AI:** 가지고 있는 논문에 근거가 없으면 스스로 판단해 웹을 검색하고 보강
  - [x] Tavily 검색 API 연결
  - [ ] 내부 근거가 부족한지 판단하는 기준 만들기
  - [ ] 답변 과정에 웹 검색 연결
  - [ ] 웹에서 찾은 자료의 신뢰도 확인

### 💡 구상 중
- 질문에 맞는 분야를 AI가 스스로 선택
- Packy(여행) 모듈

---

## 🛠️ Tech Stack

*   **Framework:** FastAPI (Python 3.10+)
*   **Orchestration:** LlamaIndex
*   **Graph Database:** Neo4j (GraphRAG)
*   **Web Search:** Tavily API (연결 완료, 답변 과정 적용 예정)
*   **AI Models:** EXAONE 3.5, Google Gemini Flash, Llama 3.3, Llama 3.2 Vision

---

## 📱 Domain Services

### 🌙 Mood-DNA
디자인 이미지를 분석하여 색채, 타이포그래피, 레이아웃을 학술 데이터 기반으로 비평합니다. 단순한 "예쁘다/안예쁘다"를 넘어 디자인 심리학적 근거를 제시합니다.

### ☕ Cof/fee
카페인 섭취 패턴과 신체 반응(두통, 집중도, 수면 질 등)의 인과관계를 추적합니다. 생리학 논문을 참조하여 개인화된 카페인 섭취 가이드를 제공합니다.

### 🧳 Packy *(구상 중)*
여행 짐 목록과 여행 경험 데이터를 기반으로 목적지별 준비 가이드를 제안하는 모듈로, 아직 구현 전입니다.

---

## ⚡ Getting Started

### 1. 저장소 클론
```bash
git clone https://github.com/your-username/Universal-Insight-Engine.git
cd Universal-Insight-Engine/Yongyong-Agentic-Core
```

### 2. 패키지 설치
```bash
pip install -r requirements.txt
```

### 3. 환경변수 설정
```bash
cp .env.example .env
# .env 파일을 열어 API 키를 입력하세요
```

### 4. Neo4j 실행
```bash
# Docker를 사용하는 경우
docker run \
  --name neo4j-yie \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/your_password \
  neo4j:latest
```

### 5. 서버 실행
```bash
uvicorn app.main:app --reload
```

서버가 실행되면 `http://localhost:8000/docs`에서 API 문서를 확인할 수 있습니다.

---

## 🔑 Environment Variables

`.env` 파일에 아래 키들을 설정해야 합니다.

```env
# AI Models
GOOGLE_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key

# Search
TAVILY_API_KEY=your_tavily_api_key
SERPAPI_KEY=your_serpapi_key

# Database
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_password
```

> 각 API 키 발급 방법: [Google AI Studio](https://aistudio.google.com) · [Groq Console](https://console.groq.com) · [Tavily](https://tavily.com)

---

## 📁 Project Structure

```bash
Universal-Insight-Engine/
└── Yongyong-Agentic-Core/
    ├── app/
    │   ├── core/                  # 🧠 공통 지능 엔진 (Agentic Core)
    │   │   ├── __init__.py
    │   │   ├── graph.py           # 통합 지식 그래프 (Neo4j)
    │   │   ├── provider.py        # LLM 모델 연결 (Gemini, Groq 등)
    │   │   └── search.py          # Tavily 외부 지식 탐색 에이전트
    │   │
    │   ├── services/              # 🔌 도메인별 특화 서비스
    │   │   ├── coffee/            # ☕ [Cof/fee] 
    │   │   │   ├── __init__.py
    │   │   │   ├── advisor.py     # 카페인 기반 컨디션 조언 로직
    │   │   │   └── tracker.py     # 신체 반응 추적 및 분석
    │   │   │
    │   │   ├── design/            # 🌙 [Mood-DNA] 학술 기반 디자인 비평 엔진
    │   │   │   ├── __init__.py
    │   │   │   ├── design_analyzer.py   # 시각적 지표(OpenCV/OCR) 분석
    │   │   │   └── design_consultant.py # 하이브리드 RAG 디자인 비평
    │   │   │
    │   │   └── travel/            # 🧳 [Packy] (구상 중)
    │   │
    │   ├── database.py            # ⚙️ 공통 DB 모델
    │   └── main.py                # 🚦 통합 API 게이트웨이 (FastAPI)
    │
    ├── design_wisdom/             # 📚 디자인 지식 텍스트 저장소
    ├── health_wisdom/             # 🍎 건강/카페인 지식 텍스트 저장소
    ├── .env.example               # 🔑 환경변수 템플릿
    ├── .env                       # 🔑 API Key 모음 (git 제외)
    ├── .gitignore                 
    ├── README.md                  # 📄 통합 프로젝트 설명서
    └── requirements.txt           # 📦 파이썬 패키지 의존성 목록
```

---

## ✨ Vision
"분절된 앱의 기능을 넘어, 통합된 지능의 경험으로."
