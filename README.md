# QGeoAgenticAI

**QGIS Agentic AI Plugin with LangChain**

QGeoAgenticAI는 QGIS 환경 내에서 **LangChain** 기반의 멀티 에이전트 시스템을 활용하여 복잡한 공간 데이터 처리 작업을 자동화하는 플러그인입니다. 사용자는 **'Recipe(레시피)'** 단위로 분석 노하우를 관리하며, 전문화된 **AI Agent(에이전트)**들이 협업하여 이 레시피를 작성하고 실행합니다.

## 🌟 프로젝트 비전

- **AI Agent가 만드는 레시피**: 사용자가 자연어로 요청하면, AI 에이전트(Planner, Implementer)가 전문적인 공간 분석 절차가 담긴 **'Recipe(소스 코드 + 워크플로우)'**를 자동으로 생성합니다.
- **멀티 에이전트 협업**: 계획(Planner), 구현(Implementer), 실행(Executor), 확인(Reviewer) 에이전트가 유기적으로 협력하여 레시피를 완성하고 검증합니다.
- **버전 맞춤형 코드 생성**: 현재 실행 중인 QGIS 버전을 감지하고, 맞춤형 API를 참조하여 호환성 높은 레시피를 작성합니다.
- **자율 수정 (Self-Correction)**: 실행 중 에러가 발생하면 에이전트가 스스로 레시피를 수정(Refine)하여 재실행합니다.
- **병렬 실행**: 여러 개의 레시피를 동시에 실행(Cooking)할 수 있으며, 진척도를 실시간으로 모니터링합니다.

## 📐 시스템 아키텍처 (System Architecture)

```mermaid
graph TD
    User((User)) -->|Natural Language Request| UI[Plugin UI]
    
    subgraph "QGIS Environment"
        UI -->|Create/Run Recipe| RecipeMgr[Recipe Manager]
        RecipeMgr -->|Assign to| AgentEngine[Agent Engine<br/>(LangChain)]
        
        subgraph "Agentic Workflow (Recipe Creation)"
            Planner[🧠 Planner Agent] -->|Design Recipe| Implementer[💻 Implementer Agent]
            Implementer -->|Write Code| Executor[⚡ Executor Tool]
            Executor -->|Test Run| QGIS[QGIS Interface]
            QGIS -->|Result| Reviewer[✅ Reviewer Agent]
            
            Reviewer -->|Success| Save[💾 Save Recipe]
            Reviewer -->|Fail/Refine| Implementer
            
            Implementer -.->|RAG| KB[(QGIS API / Docs)]
        end
    end

    subgraph "Business & Cloud"
        Save -->|Upload| CloudAPI[Cloud API Server]
        CloudAPI -->|Sell/Share| RecipeStore[(Recipe Market)]
    end
```

## 💼 비즈니스 모델 (Business Model)

1.  **👥 팀/기업용 구독 (Team License)**: 팀 내에서 비공개 레시피 공유, 중앙화된 에이전트 관리.
2.  **🧩 레시피 마켓플레이스 (Recipe Store)**: 검증된 고품질 공간 분석 레시피(예: "적지 분석 자동화 레시피")를 사고파는 스토어.
3.  **🏢 온프레미스 (On-Premise)**: 보안 환경을 위한 로컬 에이전트 및 내부 레시피 저장소 구축.
4.  **📢 프리미엄 광고**: 무료 사용자에게 관련 레시피나 데이터셋 광고 노출.

## 📱 UI/UX 구성 (Widgets)

1.  **📜 레시피 관리자 (Recipe Manager)**
    *   **나의 레시피**: 생성된 레시피 목록 관리 (생성, 수정, 삭제)
    *   **레시피 실행**: 선택한 레시피를 현재 프로젝트 데이터에 적용 (병렬 실행 지원)
    *   **스토어 탐색**: 외부 마켓플레이스에서 새로운 레시피 다운로드

2.  **🤖 에이전트 작업실 (Agent Workspace)**
    *   **채팅 인터페이스**: 에이전트에게 "이런 분석 레시피 만들어줘"라고 지시
    *   **실시간 코딩 뷰**: 에이전트가 레시피(코드)를 작성하고 수정하는 과정 시각화
    *   **결과 미리보기**: 테스트 실행 결과(지도, 로그) 확인

3.  **⚙️ 설정 (Settings)**
    *   API Key 설정, 모델 선택, 사용자 인증

## 🤖 에이전트 아키텍처

1.  **🧠 계획기 (Planner)**: 사용자 요청을 분석하여 레시피의 단계(Step)를 설계
2.  **💻 구현기 (Implementer)**: 설계된 단계별로 실제 PyQGIS 코드를 작성하여 레시피 완성
3.  **⚡ 코드 실행기 (Executor)**: 작성된 레시피를 중간 테스트 실행
4.  **✅ 확인기 (Reviewer)**: 레시피의 안정성과 결과를 검증

## 🗺️ 개발 로드맵

### Phase 1: 기반 시스템 구축
- [ ] **플러그인 스캐폴딩**: 기본 구조 및 리소스 설정
- [ ] **UI 구현**: 레시피 목록(Recipe List), 에이전트 채팅창(Agent Chat)
- [ ] **환경 설정**: API Key 보안 저장

### Phase 2: LangChain 멀티 에이전트 코어
- [ ] **에이전트 구현**: Recipe Creator (Planner -> Implementer -> Reviewer)
- [ ] **지식 베이스**: QGIS 버전별 API 문서 참조 (RAG)
- [ ] **자율 수정**: 에러 발생 시 레시피 자동 수정 로직

### Phase 3: 레시피 관리 및 저장소
- [ ] **데이터 모델**: Recipe(ID, Name, Code, Description, Steps) 정의
- [ ] **저장소**: SQLite 기반 로컬 레시피 DB
- [ ] **실행 엔진**: 다수 레시피 병렬 실행 처리

### Phase 4: 비즈니스 플랫폼
- [ ] **레시피 스토어 연동**: Import/Export 및 마켓플레이스 API
- [ ] **협업 기능**: 팀 간 레시피 공유

## 🛠️ 기술 스택
- **Language**: Python 3.9+
- **Framework**: PyQt5, PyQGIS, LangChain
- **Storage**: SQLite (Local Recipe DB)
