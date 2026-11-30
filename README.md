# Reminiscence Note System · 추억 노트

![추억 노트 로고](frontend/assets/images/favicon.png)

> 사진 속 장면에 나의 이야기를 더해, 한 편의 추억 노트로 남깁니다.

추억 노트는 사진과 사용자가 기억하는 단서를 바탕으로 AI 인터뷰를 진행하고, 그 답변을 다시 읽을 수 있는 기록으로 엮는 서비스입니다. 웹과 Expo 기반 모바일 환경에서 사용할 수 있습니다.

사진은 당시의 모습을 보여주지만, 누구와 함께였는지, 무슨 일이 있었는지, 왜 그날이 특별했는지까지 알려주지는 않습니다. 이 프로젝트에서 **AI는 기억을 대신 만들어내기보다, 사용자가 자기 이야기를 떠올릴 수 있도록 질문을 건넵니다.** 사용자는 기억나는 만큼만 답하고, 최종 제목과 본문을 직접 다듬을 수 있습니다.

## 사용 흐름

1. **사진 등록 및 단서 입력** — 기록할 사진을 선택하고, 시기·장소·함께한 사람 등 기억나는 단서를 입력합니다.
2. **사진별 AI 인터뷰** — Gemini가 사진을 여행·유년 시절 맥락으로 분류하고, 사진과 단서를 함께 참고해 질문을 만듭니다. 관련 사진을 보며 답할 수 있고, 기억나지 않는 질문은 비워둘 수 있습니다.
3. **기억 정리 및 사진 개선** — 답변을 바탕으로 기억을 정리하고, 추천 제목을 고르거나 직접 제목을 정합니다. 필요하면 YouCam으로 사진을 선명하게 만들거나 흑백 사진에 색을 입힙니다.
4. **추억 노트 완성** — 정리한 기억을 노트로 엮고, 제목과 본문을 수정합니다. 완성한 노트는 보관하거나 원하는 형식으로 내보낼 수 있습니다.

**기억 보관함**에서는 수집한 앨범을 폴더별로 정리하고, 기존 사진과 단서로 인터뷰를 다시 진행할 수 있습니다. **추억 보관함**에서는 완성한 노트를 다시 열어보고 내보낼 수 있습니다.

## 내보내기

완성된 노트의 **내보내기** 메뉴에서 다음 형식을 선택할 수 있습니다.

| 형식 | 결과물 |
| --- | --- |
| PDF 추억책 | 사진과 본문을 읽기 좋은 포토북으로 구성한 PDF |
| 이미지 카드 | 메신저나 SNS에 올릴 수 있는 PNG 또는 JPG 카드 묶음 |
| 웹 공유 링크 | 노트를 읽기 전용으로 열어볼 수 있는 링크 |
| 슬라이드쇼 영상 | 선택한 사진과 이야기로 구성한 MP4 영상 |
| 백업 ZIP | 원본·개선 사진, 노트 파일, 앨범 메타데이터 등 보관 자료 |

미리보기에서 대표 사진, 원본·개선본, 템플릿, 출력용 제목과 본문을 조정할 수 있습니다. **내보내기용으로 수정한 내용은 저장된 원본 노트를 변경하지 않습니다.**

## 기술 스택과 저장소 구조

| 영역 | 기술 및 주요 경로 |
| --- | --- |
| 프런트엔드 | Expo SDK 57, React Native, Expo Router, TypeScript · `frontend/` |
| 백엔드 | Python, FastAPI, Uvicorn · `backend/app.py`, `backend/routers/` |
| AI | Gemini API로 사진 분석·인터뷰·노트 생성, YouCam API로 사진 개선 · `backend/services/`, `backend/prompts/` |
| 데이터 저장 | SQLite에 앨범·노트·공유 기록을 저장하고, 사진은 로컬 파일로 관리 · `backend/database.db`, `backend/albums/` |
| 내보내기 | Puppeteer로 PDF·카드 렌더링, FFmpeg로 영상 생성 · `backend/export_renderer/`, `backend/exports/` |

## 로컬 실행

Python 3.12와 Node.js 22 LTS(22.13.0 이상)를 권장합니다. 아래 명령은 macOS/Linux 기준입니다. 이미 저장소를 내려받았다면 복제 단계는 생략하세요.

```bash
git clone https://github.com/leejonghyun0819/Reminiscence_Note_System.git
cd Reminiscence_Note_System
```

### 1. 백엔드

저장소 루트에서 실행합니다.

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
test -f .env || cp .env.example .env
```

`backend/.env`에 키를 입력합니다. Gemini 키는 AI 기능에 필요하고, YouCam 키는 사진 개선 기능을 사용할 때 필요합니다. `GEMINI_MODEL`을 생략하면 저장소 기본 모델인 `gemini-3.8-flash`를 사용합니다.

```dotenv
GEMINI_API_KEY=your_gemini_api_key
YOUCAM_API_KEY=
GEMINI_MODEL=gemini-3.8-flash
```

같은 터미널에서 서버를 시작합니다.

```bash
python app.py
```

백엔드 주소는 `http://localhost:8000`이며, [API 문서](http://localhost:8000/docs)에서 요청과 응답 형식을 확인할 수 있습니다.

### 2. 프런트엔드

새 터미널을 열고 **저장소 루트**에서 실행합니다.

```bash
cd frontend
npm install
npm run web
```

Expo 터미널에 표시되는 주소를 브라우저에서 엽니다. 모바일에서 실행하거나 백엔드가 다른 컴퓨터에 있다면, 없는 경우에만 `frontend/.env.example`을 `.env.local`로 복사하고 `EXPO_PUBLIC_API_URL`을 바꿉니다.

| 실행 환경 | `frontend/`에서 실행 | 백엔드 주소 예시 |
| --- | --- | --- |
| 웹 | `npm run web` | `http://localhost:8000` |
| iOS 시뮬레이터 | `npm run ios` · macOS 및 Xcode 필요 | `http://localhost:8000` |
| Android 에뮬레이터 | `npm run android` · Android Studio 에뮬레이터 필요 | `http://10.0.2.2:8000` |
| 실제 스마트폰 | `npm start` | `http://192.168.0.10:8000`처럼 백엔드를 실행하는 컴퓨터의 내부 IP |

실제 스마트폰과 백엔드 컴퓨터는 같은 네트워크에 연결하세요. 다른 기기에서도 웹 공유 링크를 열려면, `EXPO_PUBLIC_SHARE_BASE_URL`에 그 기기에서 접속할 수 있는 웹 주소를 지정하고 백엔드 API에도 연결할 수 있어야 합니다. `localhost` 주소는 링크를 받은 상대 기기에서 내 컴퓨터를 가리키지 않습니다.

### 3. 내보내기 추가 설정

한국어 PDF와 이미지 카드의 렌더링 품질을 위해 Puppeteer 설치를 권장합니다. 저장소 루트에서 실행합니다.

```bash
cd backend/export_renderer
npm install
```

Chromium을 실행할 수 없는 환경에서는 Python 보조 렌더러가 PDF와 이미지 카드를 생성합니다. **MP4 슬라이드쇼에는 FFmpeg가 필요**합니다. macOS에서 Homebrew를 사용한다면 `brew install ffmpeg`로 설치할 수 있습니다.

자세한 설정과 API, 백업 파일 구조는 [내보내기 기능 문서](docs/export-feature.md)를 참고하세요.

## 검증 및 문제 해결

- **백엔드 내보내기 테스트:** `backend/`에서 `python -m unittest discover -s tests -v`
- **프런트엔드 타입 검사:** `frontend/`에서 `npm run typecheck`
- **업데이트 후 `expo-sharing`을 찾지 못할 때:** `frontend/`에서 `npm install`을 다시 실행하고 `npm run web:clear`로 시작합니다.
- **인터뷰 생성 시간이 초과될 때:** 먼저 사진 수를 줄여 요청을 확인하세요. 요청당 대기 시간은 `backend/.env`의 `GEMINI_HTTP_TIMEOUT_MS`로 조정할 수 있습니다. 단위는 밀리초입니다.

## 데이터와 공유 유의사항

API 키는 `backend/.env`에만 보관하고, 개인 사진이나 로컬 DB와 함께 Git에 커밋하지 않습니다. AI 분석과 화질 개선에 사용하는 사진은 해당 외부 API로 전송됩니다. 공유 링크는 다른 사람이 열어도 괜찮은 노트에만 발급하고, 기본 개발 서버를 그대로 인터넷에 공개하지 마세요.

---

아주대학교 소프트웨어학과 자기주도프로젝트 · [이종현](https://github.com/leejonghyun0819)
