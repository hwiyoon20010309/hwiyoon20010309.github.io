# 최휘윤 | Full-stack AI Engineer

데이터 분석부터 프론트엔드·백엔드·AI 모델링까지 전체 파이프라인을 직접 구축해본 풀스택 AI 엔지니어 최휘윤의 포트폴리오입니다.

**🔗 포트폴리오 사이트: https://hwiyoon20010309.github.io**

- **E-mail**: hwiyoon01@naver.com
- **GitHub**: [@hwiyoon20010309](https://github.com/hwiyoon20010309)

## Projects

| 프로젝트 | 기간 | 소개 | 주요 기술 |
| --- | --- | --- | --- |
| [TeachING](https://hwiyoon20010309.github.io/portfolio/portfolio-3/) | 2026.03 - 2026.08 | 링크 하나로 학습 자료를 수집·분석해 맞춤형 학습 로드맵으로 정리해주는 AI 학습 서비스 | Spring, MySQL, Qdrant, OpenAI, AWS, Docker |
| [SPEED-JOBS](https://hwiyoon20010309.github.io/portfolio/portfolio-1/) | 2025.07 - 2025.12 | 경쟁사 채용 공고로 채용 트렌드, 스킬 키워드, 공고 품질을 분석하는 AI 채용 인텔리전스 대시보드 | React, Next.js, Spring, FastAPI, LangGraph, MySQL, Qdrant |
| [CultureLens](https://hwiyoon20010309.github.io/portfolio/portfolio-2/) | 2025.03 - 2025.08 | AI가 생성한 이미지-설명의 문화적 적절성을 정량 평가하고 편향을 완화하는 예측 모델 | React, Express, MongoDB, FastAPI, CLIP |

### TeachING

![TeachING 대표 화면](images/portfolio/teaching-preview.png)

- Qdrant 기반 RAG 챗봇 파이프라인 설계·구현, top-K 튜닝과 Multiquery로 검색 정확도 개선
- AI 자료 분석 생성 파이프라인 구현 및 원문 수집·텍스트 추출 파이프라인 공동 개발
- Vector DB 동기화를 DB 커밋 이후로 옮겨 RDB와의 데이터 불일치 해결

### SPEED-JOBS

![SPEED-JOBS 대표 화면](images/portfolio/speedjobs-preview.png)

- React + TypeScript 기반 대시보드 전체 설계 및 구현
- Jaccard + SBERT + Personalized PageRank를 결합한 Hybrid 직무 매칭 알고리즘 설계
- LangGraph 기반 공고 품질 평가 Multi-Agent 파이프라인 구조 설계

### CultureLens

![CultureLens 대표 화면](images/portfolio/culturelens-preview.png)

- React 기반 문화적 적절성 설문 플랫폼과 관리자 통계 대시보드 구현
- CLIP 임베딩과 회귀 모델을 결합한 Human-in-the-loop 모델로 예측 오차(MAE)를 Zero-shot 대비 **2.87 → 0.86**으로 약 70% 개선
- 연구 결과를 논문으로 정리: [From Zero-shot to Human-in-the-loop](https://drive.google.com/file/d/1vi9dApaAEtt3F5BjGlTdg-1Ej1vfiJj8/view?usp=sharing)

## About

| 구분 | 내용 |
| --- | --- |
| **Education** | SKALA, SK AI Leader Academy (2025) |
| **Experience** | 서한 IT 기획 인턴 (2023.12 ~ 2024.02): 사내 ERP 인사관리 모듈 UI 개선 및 프론트엔드 개발 |
| **Awards** | UMC 10th DEMODAY 최우수상 (2026.08)<br>동국대학교 제1회 AI 소프트웨어융합학부 해커톤 우수상 (2024.07) |
| **Certification** | 데이터 분석 준전문가 ADsP (2025.06)<br>SQL 개발자 SQLD (2024.12) |
| **Language** | TOEIC Speaking 140점, Intermediate High (2026.03) |

## 사이트 관리

Jekyll로 만들고 GitHub Pages로 배포합니다.

### 로컬 실행

Docker를 사용하는 경우:

```bash
docker compose up
```

Ruby와 Bundler가 설치되어 있는 경우:

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

실행 후 http://localhost:4000 에서 확인할 수 있습니다. `_config.yml`을 수정했다면 서버를 다시 시작해야 반영됩니다.

### 주요 파일

| 경로 | 내용 |
| --- | --- |
| `_pages/about.md` | 메인 소개 페이지 |
| `_portfolio/` | 프로젝트별 상세 페이지 |
| `images/portfolio/` | 프로젝트 대표 화면 및 아키텍처 이미지 |
| `_config.yml` | 사이트 제목, 프로필 등 전체 설정 |
| `_data/navigation.yml` | 상단 메뉴 |

## License

[Academic Pages](https://github.com/academicpages/academicpages.github.io) 템플릿을 기반으로 하며, 이 템플릿은 [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) 테마(© 2016 Michael Rose)에서 파생되었습니다. 테마는 [MIT License](LICENSE)를 따릅니다.
