# 노트북LM, 현재 Gemini Notebook 공식 문서 요약

- 작성일: 2026-07-18
- 기준: Google 공식 도움말, Google 공식 블로그 중심
- 용도: 코덱스 수업 1주차 참고 자료

## 한 줄 결론

NotebookLM은 2026년 7월 16일 Google 공식 발표 기준으로 **Gemini Notebook**으로 이름이 바뀌었다. 제품은 계속 독립적으로 제공되며, 핵심은 사용자가 올린 자료를 바탕으로 답변, 요약, 오디오, 영상, 마인드맵, 보고서, 표, 발표자료 등을 만들어 주는 AI 연구 보조 도구다.

## 이름 변경과 최신 흐름

Google은 2026년 7월 16일 `NotebookLM is now Gemini Notebook`을 발표했다. 이름은 바뀌었지만 같은 독립 제품이며, 앞으로 Gemini 앱과 Google Search 안에서 더 넓게 연결되는 방향이다.

최신 공식 발표에서 중요한 변화는 세 가지다.

- `NotebookLM`이라는 이름은 공식적으로 `Gemini Notebook`으로 바뀌고 있다.
- Gemini 앱에서 노트북을 보고, 수정하고, 대화할 수 있으며 변경 사항이 동기화된다.
- 일부 유료 사용자와 Workspace 비즈니스 사용자를 시작으로, 노트북 안에서 코드를 작성하고 실행할 수 있는 보안 클라우드 컴퓨터 기능이 제공된다.

## 무엇을 하는 도구인가

Gemini Notebook은 AI 기반 연구 보조 도구다. 사용자가 올린 자료를 지식 기반으로 삼고, 그 자료에 근거한 답변과 결과물을 만든다.

주요 용도는 다음과 같다.

- PDF, 웹페이지, YouTube, 오디오, Google Docs, Google Slides 등 자료 업로드
- 업로드한 자료에 근거한 채팅 답변과 인라인 인용 제공
- 자료를 스터디 가이드, 브리핑, 오디오 개요, 영상 개요, 마인드맵 등으로 변환
- 80개 이상 언어 지원

각 노트북은 독립적이다. 한 노트북은 다른 노트북의 자료를 자동으로 참조하지 못한다.

## 기본 사용 흐름

1. 새 노트북을 만든다.
2. 자료를 추가하거나 웹/Drive에서 자료를 찾는다.
3. `Chat` 패널에서 자료 요약을 보고 질문한다.
4. `Studio` 패널에서 오디오, 영상, 보고서, 퀴즈, 표, 슬라이드 등 결과물을 만든다.

수업에서 설명할 때는 `자료를 넣는 곳`, `질문하는 곳`, `결과물을 만드는 곳`으로 나누면 이해가 쉽다.

## 지원 자료와 제한

공식 도움말 기준으로 지원되는 자료 유형은 다음과 같다.

- 오디오 파일: MP3, WAV 등
- 복사해서 붙여넣은 텍스트
- Google Drive 파일: Docs, Slides, Sheets
- 이미지: jpg, png, webp, heic, tiff 등
- 문서 파일: docx, txt, md, pdf, csv, pptx
- 웹 URL
- ePub
- 공개 YouTube URL
- Gemini 채팅을 노트북 문맥으로 추가

중요 제한은 다음과 같다.

- 소스 1개당 최대 500,000단어 또는 업로드 파일 200MB
- 무료 사용자는 노트북당 최대 50개 소스
- Google Slides는 100슬라이드까지
- Google Sheets는 현재 100k 토큰 제한
- 웹 URL은 HTML 텍스트만 가져오며 이미지, 임베드 영상, 중첩 페이지, 유료 페이지는 지원하지 않는다.
- YouTube는 공개 영상 중 자막이 있는 경우에만 텍스트 transcript를 소스로 가져온다.
- Google Drive에서 가져온 파일은 몇 분 간격으로 자동 동기화될 수 있지만, Notebook이 원본 Drive 파일을 삭제하거나 편집하지는 않는다.

## Studio에서 만들 수 있는 결과물

Studio 패널은 자료를 바탕으로 산출물을 만드는 공간이다.

공식 도움말에 나온 주요 결과물은 다음과 같다.

- Notes
- Audio Overviews
- Video Overviews
- Mind Maps
- Reports: FAQ, study guide, briefing document 등
- Data Tables: Google Sheets로 내보내기 가능
- Flashcards
- Quizzes
- Slide Decks
- Infographics

보고서나 표를 Docs 또는 Sheets로 내보낸 뒤 수정한 내용은 원래 Gemini Notebook 내용과 자동 동기화되지 않는다. 공유 권한도 내보낸 파일로 그대로 이어지지 않는다.

## Chat 기능의 핵심

Gemini Notebook의 채팅은 노트북에 들어 있는 자료를 근거로 답한다. Gemini 앱에서도 노트북과 대화할 수 있지만 차이가 있다.

- Gemini Notebook: 답변이 노트북 소스에만 근거한다.
- Gemini 앱: 노트북 소스 외에 웹 검색이나 다른 도구를 사용할 수 있다.

수업에서는 이 차이를 꼭 알려주는 것이 좋다. 자료 기반 답변을 원할 때는 Gemini Notebook에서 확인하는 편이 더 명확하다.

## Audio Overview

Audio Overview는 업로드한 자료의 핵심 주제를 AI 진행자들이 대화하듯 설명하는 기능이다.

공식 도움말 기준으로 선택 가능한 형식은 다음과 같다.

- Deep Dive: 기본값, 두 진행자가 깊이 있게 설명
- Brief: 2분 이내의 짧은 핵심 요약
- Critique: 에세이, 디자인 문서 등에 대한 비판적 피드백
- Debate: 여러 관점을 토론 형식으로 설명

추가 특징은 다음과 같다.

- 언어를 선택할 수 있고 80개 이상 언어를 지원한다.
- 영어에서는 길이를 Shorter, Default, Longer로 조절할 수 있다.
- 오디오를 들으면서 Notebook 안에서 계속 자료를 보고 질문할 수 있다.
- 공유 링크 또는 다운로드로 공유할 수 있다.
- Interactive mode에서는 영어로 AI 진행자에게 음성 질문을 할 수 있다.

주의할 점은 음성과 내용이 AI 생성이라 부정확하거나 오디오 오류가 있을 수 있다는 것이다.

## Video Overview

Video Overview는 노트북의 자료를 시각 자료와 내레이션이 있는 영상으로 바꾸는 기능이다.

공식 도움말 기준으로 형식은 다음과 같다.

- Cinematic: 스토리텔링과 시각 표현이 강화된 몰입형 영상
- Explainer: 구조적이고 종합적인 설명 영상
- Short: 약 60초 안팎의 짧은 핵심 영상

커스터마이즈 요소는 다음과 같다.

- 형식
- 내레이션 언어
- 시각 스타일: Classic, Whiteboard, Watercolor, Retro Print, Heritage, Paper-craft, Kawaii, Anime 등
- 특정 주제에 집중하도록 하는 프롬프트

제한과 주의사항도 있다.

- Cinematic과 Short Video Overview는 영어만 지원하며 18세 이상 사용자에게 제공된다.
- 영상 생성은 30분 이상 걸릴 수 있다.
- 음성, 시각 자료, 내용은 AI 생성이므로 부정확하거나 오류가 있을 수 있다.
- 공개 공유는 개인 계정 중심이며 Workspace Enterprise나 Education 계정에서는 제한된다.

2026년 3월 공식 블로그에서는 Cinematic Video Overview가 Google AI Ultra 가입자, 18세 이상, 영어, 웹과 모바일에서 제공된다고 설명했다.

## Mind Maps

Mind Maps는 업로드한 자료의 핵심 주제와 관련 아이디어를 가지 형태로 보여주는 기능이다.

사용 목적은 다음과 같다.

- 전체 구조 빠르게 파악
- 주요 개념 간 연결 확인
- 학습 주제 탐색
- 생각 정리

공식 도움말 기준으로 모바일 앱은 현재 이 기능을 지원하지 않는다.

## Fast Research와 Deep Research

자료를 직접 업로드하지 않고 검색으로 시작할 수도 있다.

Fast Research는 웹 또는 Google Drive에서 관련 자료를 빠르게 찾아 가져오는 방식이다. 검색 결과에는 제목, 설명, 원문 링크가 표시되고 사용자가 선택한 자료를 노트북으로 가져온다.

Deep Research는 더 강한 연구 기능이다. 공식 도움말은 이 기능을 수백 개 웹사이트를 자동 탐색하고, 분석하고, 여러 페이지의 보고서를 만드는 agentic 기능으로 설명한다. 결과 보고서와 관련 소스를 검토해 노트북에 가져올 수 있다.

주의할 점은 다음과 같다.

- Deep Research는 현재 18세 이상 사용자 대상이다.
- 사용량 제한이 적용된다.
- 가져오지 않은 결과는 Deep Research 모드를 종료하면 버려진다.

## 2026년 고급 연구 기능

2026년 6월 Google 공식 블로그는 NotebookLM의 고급 연구 기능 업그레이드를 발표했다.

핵심 변화는 다음과 같다.

- 더 강한 추론 능력과 agentic chat 경험
- 각 노트북에 보안 클라우드 컴퓨터 제공
- 코드 작성과 실행을 통한 데이터 분석 지원
- 100개 이상의 큐레이션된 소프트웨어 스킬
- 웹에서 고품질 소스를 찾고 노트북에 추가하는 흐름 강화
- 다양한 출력 형식 지원

새 출력 형식으로 언급된 예시는 다음과 같다.

- 데이터 시각화와 차트: png, svg
- 문서: PDF, docx, markdown, txt
- 이미지: png, jpg, gif
- 구조화 데이터: csv, json
- Excel: xlsx
- PowerPoint: pptx

이 업그레이드는 발표 당시 Google AI Ultra 사용자와 Workspace 비즈니스 고객 중 AI Expanded Access 대상부터 웹에서 글로벌 롤아웃된다고 설명되었다. 2026년 7월 16일 이름 변경 발표에서는 Pro 사용자에게도 웹에서 순차 제공될 예정이라고 안내했다.

## 요금제와 사용량 제한

공식 업그레이드 문서에는 Standard, Plus, Pro, Ultra 등급이 나온다. 제한은 바뀔 수 있다.

대표적인 Standard 기준은 다음과 같다.

- 노트북: 사용자당 100개
- 소스: 노트북당 50개
- 채팅: 하루 50회
- Audio Overview: 하루 3회
- Video Overview: 하루 3회
- Reports, Flashcards, Quizzes, Mind Maps: 각각 하루 10회
- Deep Research: 월 10회

Plus, Pro, Ultra로 갈수록 노트북 수, 소스 수, 채팅 수, 오디오/영상/보고서 생성량이 늘어난다. Google Cloud용 Enterprise 플랜은 더 높은 제한, 고급 공유, VPC-SC, IAM 제어, 엔터프라이즈급 데이터 보호를 제공한다고 안내된다.

## 개인정보와 데이터 사용

공식 도움말 기준 핵심은 다음과 같다.

- Gemini Notebook에 추가한 파일, 생성 결과, 채팅 기록은 사용자의 지식 기반을 만들고 연구 작업을 돕는 데 쓰인다.
- 기본적으로 Gemini Notebook 내용은 Google의 기본 생성형 AI 모델을 직접 훈련하는 데 사용되지 않는다. 단, 사용자가 피드백을 제공하면 예외가 될 수 있다.
- 엄지 올림/내림 피드백을 보내면 프롬프트, 소스, 업로드, 결과물, Gemini 채팅 문맥 등이 함께 수집될 수 있다.
- 피드백 데이터는 특별히 훈련된 팀이 검토할 수 있고, 계정과 분리된 상태로 최대 3년 보관될 수 있다.
- Workspace 또는 Workspace for Education 사용자의 업로드, 쿼리, 모델 응답은 피드백을 제공하더라도 인간 검토자가 검토하지 않고 AI 모델 학습에도 사용되지 않는다고 안내된다.

수업에서는 민감한 개인정보, 회사 내부자료, 저작권 자료를 올릴 때 계정 종류와 학교/회사 정책을 먼저 확인하라고 안내하는 것이 안전하다.

## 수업에서 강조하면 좋은 포인트

- Notebook은 `자료를 넣고 그 자료에 대해 묻는 AI 작업장`이다.
- 자료가 좋아야 답변도 좋아진다.
- 노트북 하나에는 하나의 주제나 프로젝트를 담는 것이 좋다.
- 답변은 반드시 출처 인용을 확인하고, 중요한 내용은 원문과 대조한다.
- 의료, 법률, 금융처럼 전문 판단이 필요한 내용은 Notebook 답변만 믿지 않는다.
- 저작권이 있는 자료를 무단으로 공유하거나 공개 노트북에 넣지 않는다.
- 5개 이상 소스가 있을 때 자동 라벨링/분류 기능을 활용하면 수업 자료 정리에 좋다.
- 오디오와 영상은 학습 자료를 쉽게 복습하게 해 주지만, AI 생성 오류가 있을 수 있으므로 최종 확인이 필요하다.

## 공식 출처

- Google Blog, `NotebookLM is now Gemini Notebook`, 2026-07-16: https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/
- Google Blog, `Do better research with NotebookLM`, 2026-06-08, updated 2026-07-16: https://blog.google/innovation-and-ai/products/notebooklm/better-research-notebooklm/
- Google Gemini Notebook Help, `Learn about Gemini Notebook`: https://support.google.com/gemininotebook/answer/16164461
- Google Gemini Notebook Help, `Create a notebook in Gemini Notebook`: https://support.google.com/gemininotebook/answer/16206563
- Google Gemini Notebook Help, `Add or discover new sources for your notebook`: https://support.google.com/gemininotebook/answer/16215270
- Google NotebookLM Help, `Generate Audio Overview in NotebookLM`: https://support.google.com/notebooklm/answer/16212820
- Google Gemini Notebook Help, `Generate Video Overviews in Gemini Notebook`: https://support.google.com/gemininotebook/answer/16454555
- Google Gemini Notebook Help, `Use Mind Maps in Gemini Notebook`: https://support.google.com/gemininotebook/answer/16212283
- Google Gemini Notebook Help, `Notebooks in Gemini Apps`: https://support.google.com/gemininotebook/answer/17003757
- Google Gemini Notebook Help, `Privacy and Terms of Use in Gemini Notebook`: https://support.google.com/gemininotebook/answer/17004255
- Google NotebookLM Help, `Upgrade NotebookLM`: https://support.google.com/notebooklm/answer/16213268
- Google Blog, `Generate your own Cinematic Video Overviews in NotebookLM`, 2026-03-04: https://blog.google/innovation-and-ai/products/notebooklm/generate-your-own-cinematic-video-overviews-in-notebooklm/
