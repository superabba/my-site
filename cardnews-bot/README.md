# 트렌드 카드뉴스 자동 발행 봇

실시간 트렌드를 모아 **조회수가 잘 나올 주제를 추천**하고, 카드뉴스(인스타 캐러셀 1080×1350)를 **만들어서 Instagram·Threads에 발행**까지 하는 프로그램입니다.
게시 후 성과(조회수·저장·공유)를 다시 수집해 다음 주제 추천에 반영합니다.

```
트렌드 수집 ─▶ 주제 추천 ─▶ 웹 검색 자료조사 ─▶ 원고 작성 ─▶ 이미지·릴스 렌더링 ─▶ 공개 URL 업로드 ─▶ IG/릴스/Threads 게시
 (Google Trends,   (Claude/Gemini, (Claude 웹검색 /      (Claude/Gemini,  (Pillow,          (GitHub/S3/     (Graph API
  Google News,      과거 성과 반영)  Google 검색)          구조화 출력)      Pretendard 폰트)   로컬)            캐러셀)
  YouTube, RSS)          ▲                                                                                     │
                         └──────────────────────── 성과 지표(views/saves/shares) 수집 ◀──────────────────────────┘
```

![샘플 카드뉴스](docs/preview.jpg)

## 설치

```bash
cd cardnews-bot
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # 값 채우기
```

폰트(Pretendard, OFL 라이선스)는 처음 렌더링할 때 `fonts/`에 자동으로 받아집니다.

### AI 모델 선택: Claude 또는 Gemini

`LLM_PROVIDER`로 주제 추천·자료 조사·원고 작성에 쓸 모델을 고릅니다. 이미지 렌더링과 게시는 똑같이 동작합니다.

| | `LLM_PROVIDER=claude` (기본) | `LLM_PROVIDER=gemini` |
|---|---|---|
| API 키 | `ANTHROPIC_API_KEY` ([console.anthropic.com](https://console.anthropic.com)) | `GEMINI_API_KEY` ([aistudio.google.com/apikey](https://aistudio.google.com/apikey)) |
| 모델 | `ANTHROPIC_MODEL` (기본 `claude-opus-5`) | `GEMINI_MODEL` (기본 `gemini-flash-latest`) |
| 자료 조사 | Claude 웹 검색 도구 | Google 검색 그라운딩 |
| 비용 | 선불 충전 | 무료 등급 있음 (한도·조건은 AI Studio에서 확인) |

두 모델을 비교하려면 같은 주제로 각각 초안을 만들어 보세요:
```bash
LLM_PROVIDER=claude python -m cardbot make --topic "연말정산 꿀팁"
LLM_PROVIDER=gemini python -m cardbot make --topic "연말정산 꿀팁"
```
Gemini 무료 등급은 입력한 내용이 Google 제품 개선에 쓰일 수 있습니다. 민감한 내용은 넣지 마세요.

## 사용법

```bash
python -m cardbot trends               # 지금 수집되는 트렌드 신호 보기
python -m cardbot recommend -n 5       # 조회수 잘 나올 주제 TOP 5 (점수·이유·리스크 포함)
python -m cardbot make                 # 1순위 주제로 카드뉴스 초안 생성 → output/<폴더>
python -m cardbot make --pick 2        # 2순위 주제로
python -m cardbot make --topic "청년도약계좌 해지 조건" --angle "오해와 진실"
python -m cardbot publish output/<폴더>  # 검토 후 게시 (caption.txt / threads.txt 수정 가능)
python -m cardbot blog output/<폴더>     # 블로그 글 초안 다시 만들기
python -m cardbot run --publish        # 추천→제작→게시 한 번에
python -m cardbot auto --publish       # INTERVAL_MINUTES마다 반복 (성과 수집 포함)
python -m cardbot insights             # 성과 지표 갱신 + 상위 게시물 보기
python -m cardbot refresh-token instagram   # 장기 토큰(60일) 갱신
```

`output/<폴더>`에는 `slide_01.jpg…`, `card.json`(원고), `caption.txt`, `threads.txt`, `research.md`(출처 포함 팩트 시트), `published.json`(게시 결과)이 저장됩니다.

### 인스타그램 릴스

카드뉴스를 만들 때 같은 슬라이드로 **세로 영상(1080×1920, 약 20~25초)**도 만들어 `reel.mp4`로 저장하고, 게시할 때 인스타그램 릴스로 함께 올립니다 (피드에도 공유).
글자 수에 맞춰 한 장 2.5~4초씩(제목·강조 문구는 읽고 본문은 훑어볼 정도) 보여줍니다. 모든 장을 같은 시간으로 하려면 `REELS_SECONDS_PER_SLIDE=3`처럼 지정하세요. `PLATFORMS`에서 `reels`를 빼면 끌 수 있습니다.

- **배경음악**: API로는 인스타그램 음악 라이브러리를 쓸 수 없어서, 기본(`REELS_AUDIO=auto`)으로 **잔잔한 배경음악을 게시물마다 직접 합성**해 넣습니다 (부드러운 화음 + 피아노풍 아르페지오, 게시물마다 키·코드 진행·빠르기가 달라짐, 저작권 걱정 없음). 가진 음원을 쓰려면 저장소에 `cardnews-bot/assets/music/` 같은 폴더를 만들어 mp3를 넣고 `REELS_AUDIO=assets/music`으로 지정하세요 (폴더면 게시물마다 그중 하나를 고름). 무음은 `REELS_AUDIO=none`.
- **영상 호스팅**: GitHub raw 주소는 영상 형식을 알려주지 않아서, jsDelivr CDN 주소를 먼저 쓰고 실패하면 raw 주소로 다시 시도합니다.
- 스레드에는 카드뉴스(이미지)만 올립니다.

### 스타일 릴스 (한국어 여성 아나운서 내레이션) — `REELS_ENGINE=lemo`

카드 이미지를 넘기는 기본 릴스(`classic`) 대신, **주제에 맞는 스타일**을 골라 내레이션·자막·배경음악·효과음까지 입힌 세로 영상(1080×1920)을 만든다.
릴스·유튜브 쇼츠·네이버 클립이 같은 영상을 쓴다. 렌더 도구는 [lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)(MIT)에서 가져왔다 (`reelstudio/`, 라이선스 `reelstudio/LICENSE-lemo-opuscar`).

```
카드뉴스 원고 → (LLM) 스타일 고르기 + 슬라이드별 내레이션 쓰기
              → 목소리 합성 (ko-KR-SunHiNeural, edge-tts) → 장면·자막 타임라인
              → 스타일 페이지를 프레임마다 렌더링 (headless Chrome)
              → 스타일별 믹싱(목소리·배경음악 덕킹·효과음) → −14 LUFS → reel.mp4
```

| 스타일 | 어울리는 주제 | 소리 |
|---|---|---|
| `caption-news` 뉴스 캡션 | 새 제도·정책·이슈, 한 줄 결론이 강한 주제 | 경쾌한 음악, 장면마다 whoosh·thump |
| `chalkboard` 칠판 수업 | 방법·신청 요령·오해와 진실·절세 팁 | 잔잔한 음악, 분필 긁는 소리, 교실 같은 공간감 |
| `swiss-motion` 스위스 타이포 | 금리·세율·수수료 같은 숫자와 비교 | 리듬감 있는 음악, 자막마다 tick |

- **제목 상자·자막은 앱 버튼 영역을 피한 안쪽**에만 둔다 (위 250px, 아래 360px, 오른쪽 130px). 기준값은 `reelstudio/styles/common.js`의 `SAFE`.
- 배경음악은 `music/` 곡 라이브러리의 분위기 곡(없으면 합성). CC BY 곡이면 캡션·설명에 출처가 붙는다.
- 스타일 고르기·내레이션 쓰기가 실패하면 규칙(단어)으로 대신하고, 영상 제작 자체가 실패하면 기존 방식 릴스로 대신한다 (`reel_error.txt`에 이유).
- 환경변수: `REELS_ENGINE`(classic|lemo), `REELS_STYLE`(auto|스타일 이름), `REELS_VOICE`(기본 ko-KR-SunHiNeural), `REELS_VOICE_RATE`(기본 +0%).
- 초안 하나를 다시 만들어 보기(게시 안 함): `python -m cardbot reel <초안 폴더> [--style chalkboard]`, Actions에서는 action `reel`.
- 설치: `cd reelstudio && npm ci` (Node 20+), 크롬(`PLAYWRIGHT_CHROME`, Actions 러너에는 설치되어 있음). 인터넷이 막힌 곳에서는 `REELS_FAKE_TTS=1`로 길이만 맞춘 소리를 써서 화면만 시험할 수 있다 (개발용).
- 스타일 추가: `reelstudio/styles/<이름>/index.html`을 만들고(페이지 규약은 `styles/common.js`) `cardbot/lemoreel.py`의 `STYLES`에 등록.

### 블로그 글 초안 (네이버 블로그 · 티스토리)

카드뉴스를 만들 때마다 **같은 주제의 검색용 블로그 글 초안**도 함께 만듭니다 (`BLOG_ENABLED=false`로 끌 수 있음).
블로그 기능 이전에 만든 초안은 게시할 때 자동으로 채워지고, `python -m cardbot blog output/<폴더>`로 다시 만들 수 있습니다.

| 파일 | 용도 |
|---|---|
| `blog_naver.txt` | 맨 위 [제목]은 제목칸에, 구분선 아래는 네이버 스마트에디터 본문에 ('■'는 소제목, 맨 아래 인스타 캡션과 같은 해시태그) |
| `blog_tistory.html` | 맨 위 주석의 제목은 제목칸에, 나머지는 티스토리 에디터 **HTML 모드**에 (맨 아래 해시태그 포함) |
| `blog_guide.md` | 제목 후보, 핵심·보조 키워드, 요약문, 태그, 게시 체크리스트 |

두 플랫폼 모두 공식 글쓰기 API가 없어서(티스토리 오픈 API는 2024년 종료) **자동 게시는 하지 않습니다.**
📷 표시에 카드뉴스 이미지를 넣고, ✍️ 표시에 **직접 겪은 경험·의견**을 덧붙인 뒤 게시하거나 임시저장하세요.
검색엔진은 사람이 직접 쓴 경험을 높게 평가하므로, AI 초안을 그대로 올리는 것보다 노출과 수익화에 유리합니다. 상위노출이나 홈판 노출은 보장되지 않습니다.
게시가 한 플랫폼에서만 실패하면 같은 `publish` 명령을 다시 실행하면 실패한 쪽만 재시도합니다.

### 완전 자동 운영

기본값은 **초안만 만들고 게시는 하지 않습니다** (`AUTO_PUBLISH=false`). 몇 번 결과물을 검토해 보고 품질이 만족스러우면 켜세요.
서버에서 cron으로 돌리는 예시 (하루 3번):

```cron
10 8,12,19 * * * cd /path/cardnews-bot && .venv/bin/python -m cardbot auto --once --publish >> data/cron.log 2>&1
```

### GitHub Actions로 자동 운영 (PC 없이)

`.github/workflows/cardnews.yml`은 하루 1번 게시합니다. GitHub 예약(`schedule`)은 몇 시간씩 늦거나 빠지므로, 정시 실행은 [cron-job.org](https://cron-job.org)가 매일 KST 15:05에 GitHub API로 `workflow_dispatch`(action=`auto`)를 호출해 깨웁니다. 워크플로 안의 KST 19:05 예약은 예비이며, `auto`는 오늘(KST) 이미 게시했거나(`--daily`) KST 15~23시가 아니면(`--hours 15-23`) 건너뜁니다. 다만 오늘 게시에서 일부 채널만 실패했으면, 건너뛰기 전에 실패한 채널만 다시 올립니다.

cron-job.org 설정: URL `https://api.github.com/repos/<owner>/<repo>/actions/workflows/cardnews.yml/dispatches`, 방식 POST, 본문 `{"ref":"main","inputs":{"action":"auto"}}`, 헤더 `Authorization: Bearer <토큰>`, `Accept: application/vnd.github+json`, `Content-Type: application/json`. 토큰은 이 저장소만, **Actions: Read and write** 권한만 준 fine-grained 토큰을 쓰세요.
발행 이력 DB·초안·게시용 이미지는 코드와 분리된 **`cardbot-data` 브랜치**에 자동 커밋되어 다음 실행에 이어집니다.

1. 이 브랜치를 기본 브랜치(`main`)에 병합하세요. 예약 실행은 기본 브랜치에 있는 워크플로만 동작합니다.
2. 저장소 **Settings → Secrets and variables → Actions** 에 등록:
   - **Secrets**: `ANTHROPIC_API_KEY`(또는 Gemini를 쓰면 `GEMINI_API_KEY`), `IG_USER_ID`, `IG_ACCESS_TOKEN`, `THREADS_USER_ID`, `THREADS_ACCESS_TOKEN` (선택: `YOUTUBE_API_KEY`)
   - **Variables** (선택, 비우면 기본값): `CARD_NICHE`, `CARD_TONE`, `BRAND_HANDLE`, `CARD_THEME`, `PLATFORMS`, `POSTS_PER_RUN`, `LLM_PROVIDER`, `ANTHROPIC_MODEL`, `GEMINI_MODEL`, `CARD_EFFORT`, `AUTO_PUBLISH`
3. 처음엔 `AUTO_PUBLISH`를 설정하지 마세요. 예약 실행이 **초안만** 만들고, 실행 결과 화면(Summary)에 슬라이드 미리보기·캡션이 표시됩니다.
   마음에 들면 **Actions → 카드뉴스 자동 발행 → Run workflow** 에서 `publish-draft`를 고르고 폴더 이름을 넣어 게시합니다.
4. 품질이 안정되면 Variables에 `AUTO_PUBLISH=true`를 추가 → 예약 실행이 바로 게시까지 합니다.

수동 실행(Run workflow) 옵션: `draft`(초안, 주제 직접 지정 가능) · `publish-now`(추천→제작→즉시 게시) · `publish-draft`(검토한 초안 게시) · `blog`(초안의 블로그 글 다시 만들기)

실행 결과 화면(Summary)에 블로그 글 초안 링크(네이버용·티스토리용·게시 가이드)가 함께 표시되고, 아티팩트 zip에도 들어 있습니다.

**이미지 호스팅**: 기본으로 이 저장소(공개)의 `cardbot-data` 브랜치 `images/`에 올리고 기본 제공 토큰을 씁니다. 저장소가 비공개라면 공개 저장소를 따로 만들어
Variables에 `IMAGE_REPO=owner/repo`, Secrets에 `CARDBOT_GITHUB_TOKEN`(그 저장소 Contents 쓰기 권한 PAT)을 넣으세요.

**토큰 자동 갱신**: `.github/workflows/cardnews-refresh-tokens.yml`이 매달 1일 인스타·스레드 토큰을 갱신해 Secrets에 다시 저장합니다.
이 저장소에 대해 *Secrets: Read and write* 권한만 준 fine-grained PAT을 `CARDBOT_ADMIN_TOKEN` 시크릿으로 등록해야 동작합니다.

참고: 공개 저장소는 60일간 활동이 없으면 예약 실행이 자동으로 꺼질 수 있습니다 (GitHub이 메일로 알려주며 Actions 탭에서 다시 켤 수 있음).

## 유튜브 쇼츠 (선택)

릴스 영상(세로 1080×1920, 3분 이하)을 그대로 유튜브에 올리면 **쇼츠**로 분류됩니다.
아래 세 값이 GitHub Secrets에 있으면 쇼츠 업로드가 자동으로 켜집니다 (`PLATFORMS`를 직접 정했다면 `youtube`를 넣으세요).

1. [Google Cloud 콘솔](https://console.cloud.google.com/)에서 프로젝트 만들기 → **API 및 서비스 → 라이브러리**에서 **YouTube Data API v3** 사용 설정
2. **OAuth 동의 화면**: 사용자 유형 *외부*, 앱 이름·이메일 입력, 범위는 건너뛰어도 됨 → 테스트 사용자에 본인 구글 계정 추가
   → 설정이 끝나면 **게시 상태를 '프로덕션'으로 전환** (테스트 상태면 토큰이 7일마다 만료됨. 본인 계정만 쓰면 구글 앱 인증 심사 없이 사용 가능, 로그인 때 '확인되지 않은 앱' 경고는 '고급 → 계속'으로 진행)
3. **사용자 인증 정보 → OAuth 클라이언트 ID 만들기** → 유형 **데스크톱 앱** → 클라이언트 ID와 보안 비밀번호 복사
4. 내 컴퓨터에서 한 번 실행:
   ```bash
   python -m cardbot.youtube_auth <클라이언트 ID> <보안 비밀번호>
   ```
   브라우저에서 로그인한 뒤 **'채널 선택' 화면에서 쇼츠를 올릴 채널**을 고르세요. 한 구글 계정에 채널(브랜드 계정)이 여러 개여도 여기서 고른 채널로 올라갑니다.
   터미널에 인증된 채널 이름·ID와 refresh token이 출력됩니다.
5. GitHub **Secrets**: `YOUTUBE_CLIENT_ID`, `YOUTUBE_CLIENT_SECRET`, `YOUTUBE_REFRESH_TOKEN`
   **Variables**: `YOUTUBE_CHANNEL_ID`(4번에서 출력된 채널 ID — 다른 채널이면 업로드하지 않음), `YOUTUBE_PRIVACY`(기본 `private`)

**공개 범위**: `YOUTUBE_PRIVACY` 변수로 정합니다 (기본 `private`). 바로 공개로 올리려면 `public`으로 등록하세요.
API로 올린 영상이 자동으로 비공개가 되지는 않습니다 (YouTube API 지원팀 확인). 유튜브가 요청과 다른 공개 범위로 바꾸면 실행 로그에 경고가 남습니다.
제목은 카드뉴스 주제, 설명은 인스타 캡션(해시태그 포함, `#Shorts` 자동 추가), 태그는 캡션 해시태그로 채웁니다. 조회수·좋아요·댓글 수도 성과 수집에 포함됩니다.

## 직접 찍은 영상 올리기 (별도 기능)

PC 앱 [`video-uploader/`](../video-uploader/README.md)로 영상을 보내면 `.github/workflows/video-upload.yml`이 카드뉴스와 다른 **영상 전용 계정**(`VIDEO_*` Secrets)으로 릴스·스레드·쇼츠에 게시합니다 (`cardbot/videopost.py`). 영상용 값이 없으면 카드뉴스 계정으로 대신 올리지 않습니다.
카드뉴스 자동 발행과는 워크플로·실행 순서 그룹·브랜치(`video/<ID>`, `video-records`)가 모두 따로이고 카드뉴스 이력 DB에 쓰지 않으므로, 영상을 올려도 카드뉴스의 하루 1번 게시는 그대로 진행됩니다.

## 쇼츠 스튜디오 발행 (경제주막 계정, 별도 기능)

PC 앱 **쇼츠 스튜디오**(글 → 목소리·음악·자막이 들어간 세로 영상 생성)가 만든 영상을 `.github/workflows/shorts-upload.yml`이 **카드뉴스와 같은 경제주막(@economypub) 계정**의 릴스·스레드·유튜브 쇼츠에 게시합니다 (`cardbot/shortspost.py`).
계정은 같지만 실행은 카드뉴스와 완전히 따로입니다.

| | 카드뉴스 자동 발행 | 쇼츠 스튜디오 발행 |
|---|---|---|
| 워크플로 / 실행 순서 그룹 | `cardnews.yml` / `cardbot` | `shorts-upload.yml` / `shorts-upload` — 서로 기다리거나 막지 않음 |
| 데이터 | `cardbot-data` 브랜치, 이력 DB | `shorts/<ID>`, `shorts-records` 브랜치 — 카드뉴스 이력 DB에 쓰지 않음 |
| 계정 값 | `IG_*`, `THREADS_*`, `YOUTUBE_*` | 같은 값을 **읽기만** 함 (토큰 갱신은 `cardnews-refresh-tokens.yml`만) |

따로 넣을 Secrets는 없습니다. 같은 계정을 쓰기 때문에 카드뉴스가 막히지 않도록 게시 직전에 확인합니다 (저장소 **Variables**로 조정, 비우면 기본값):

| Variable | 기본값 | 하는 일 |
|---|---|---|
| `SHORTS_ACCOUNT` | `economypub` | 인스타·스레드 아이디가 이것과 다르면 올리지 않음 (유튜브는 `YOUTUBE_CHANNEL_ID`로 확인) |
| `SHORTS_RESERVE` | `10` | 인스타·스레드의 24시간 게시 한도를 조회해, 남은 횟수가 이 이하면 카드뉴스 몫으로 남기고 건너뜀 |
| `SHORTS_DAILY_MAX` | `5` | 플랫폼마다 최근 24시간에 쇼츠를 이 개수까지만 올림 (유튜브 API 하루 할당량도 카드뉴스와 나눠 씀) |
| `SHORTS_YOUTUBE_CATEGORY` | `YOUTUBE_CATEGORY` | 쇼츠의 유튜브 카테고리 |

유튜브 할당량을 카드뉴스와 아예 나누고 싶으면, 다른 구글 Cloud 프로젝트의 OAuth 앱으로 경제주막 채널 토큰을 받아 Secrets `SHORTS_YOUTUBE_CLIENT_ID`, `SHORTS_YOUTUBE_CLIENT_SECRET`, `SHORTS_YOUTUBE_REFRESH_TOKEN`에 넣으세요 (카드뉴스의 `YOUTUBE_REFRESH_TOKEN`은 그대로 둡니다).
공개 범위와 'AI 합성 콘텐츠' 표시는 PC 앱에서 영상마다 고릅니다. 실패한 플랫폼은 Actions 실행 기록의 **Re-run jobs**로 그 플랫폼만 다시 올릴 수 있습니다.

**매일 자동 쇼츠**: `.github/workflows/shorts-daily.yml`이 매일 KST 06:45(cron-job.org)에 경제 쇼츠를 만들어 **07:10에 같은 경제주막 계정**으로 게시합니다 (`shorts-studio/shorts/daily.py` → 게시는 위와 같은 `cardbot.shortspost`, 같은 안전장치).
카드뉴스 이력 DB는 최근 주제를 피하려고 **읽기만** 하고, 결과는 `shorts-records`에만 씁니다. 설정은 [`shorts-studio/README.md`](../shorts-studio/README.md)의 '매일 자동 발행' 참고.

## 사전 준비 (Meta 쪽)

1. **Instagram**: 프로페셔널(비즈니스/크리에이터) 계정 → [Meta for Developers](https://developers.facebook.com/)에서 앱 생성 → *Instagram API with Instagram Login* 추가 →
   `instagram_business_basic`, `instagram_business_content_publish`, `instagram_business_manage_insights` 권한으로 장기 토큰 발급 → `IG_USER_ID`, `IG_ACCESS_TOKEN`
2. **Threads**: 같은 앱에 *Threads API* 추가 → `threads_basic`, `threads_content_publish`, `threads_manage_insights` 권한 → `THREADS_USER_ID`, `THREADS_ACCESS_TOKEN`
3. 본인 계정에만 게시한다면 앱 검수 없이 개발 모드(테스터 등록)로 사용 가능합니다.
4. 토큰은 60일마다 만료되니 `refresh-token` 명령을 주기적으로(예: 월 1회) 실행하세요.

**이미지 호스팅**: 두 API 모두 파일 업로드가 아니라 공개 URL에서 이미지를 가져갑니다.
가장 간단한 방법은 **공개 GitHub 저장소**를 하나 만들어 `IMAGE_HOSTING=github`으로 쓰는 것입니다 (`GITHUB_TOKEN`은 해당 저장소 Contents 쓰기 권한만 주세요).
트래픽이 많아지면 Cloudflare R2(`IMAGE_HOSTING=s3`, `pip install boto3`)를 권장합니다.

## 추천 로직

- **신호**: Google Trends 실시간 인기 검색어(검색량 추정치 + 관련 기사), Google News 주요 기사, (선택) YouTube 인기 동영상 조회수, (선택) 원하는 RSS
- **판단**: AI 모델(Claude/Gemini)이 계정 니치(`CARD_NICHE`), 신호 규모, 카드뉴스로 풀었을 때 저장·공유 가치, 과거 잘 된 게시물 패턴을 보고 0~100점으로 순위를 매깁니다. 최근 14일 안에 다룬 주제는 제외합니다.
- **안전장치**: 참사·사건 피해자 소비, 개인 루머, 미확인 의혹, 정치 편가르기, 근거 없는 의료·투자 조언은 피하도록 지시하고, 주제마다 리스크를 표시합니다. 원고는 웹 검색 팩트 시트에 근거하고 출처를 `research.md`에 남깁니다.

## 비용과 설정

- AI 호출은 게시물 1건당 4회(추천·조사·카드뉴스 원고·블로그 글)입니다. Claude는 `CARD_EFFORT=medium`이나 `ANTHROPIC_MODEL=claude-sonnet-5`로, 또는 `LLM_PROVIDER=gemini`로 비용을 줄일 수 있습니다. (`CARD_EFFORT`는 Claude에만 적용)
- `CLAUDE_FALLBACKS=default`는 Claude가 요청을 거절할 경우 Anthropic 서버에서 다른 모델로 자동 재시도하는 옵션입니다 (Claude API 전용, Bedrock/Vertex에서는 `off`).
- 인스타그램 API 게시 한도는 24시간에 게시물 50개입니다.

## 테스트

```bash
pip install pytest
python -m pytest -q tests
```

외부 API(Claude, Gemini, Google, Meta)는 테스트에서 모두 모킹되어 있어 키 없이 실행됩니다.

## 루틴 방식 (LLM API 없이): `CONTENT_SOURCE=routine`

주제·조사·원고·블로그 글을 LLM API 대신 **Claude 루틴**이 쓴다 (지침: `routine/write_cardnews.md`). 이미지·릴스·게시는 그대로다.

```
Actions KST 13:30   트렌드 신호를 data/signals.json 으로 저장 (python -m cardbot signals)
루틴 KST 13:50      신호·최근 주제를 읽고 cardnews-bot/content/<폴더>/ 에 원고를 올림 (claude/ 브랜치)
Actions (push)      python -m cardbot ingest → 초안(카드 이미지·릴스·블로그 파일) → 상태 브랜치(cardbot-data), claude/ 브랜치 삭제
Actions KST 15:05   auto → 오늘 초안을 인스타·스레드·유튜브에 게시 (기존 네이버 루틴이 그 결과로 블로그·클립 게시)
```
- 켜는 법: 저장소 변수 `CONTENT_SOURCE=routine`. 끄면(지우면) 기존 API 방식으로 바로 돌아간다 (`ANTHROPIC_API_KEY`/`GEMINI_API_KEY` Secrets는 그대로 두어야 한다).
- `routine` 이면 워크플로가 LLM API 키를 실행 환경에 넘기지 않는다 (API 없이 돌아가는 것을 보장).
- 원고 형식 확인: `python -m cardbot.validate_content content/<폴더>` (pydantic·requests 만 필요).
- 스타일은 직전 두 편과 다르게 자동 조정되고, 비트 스타일은 쓰지 않는다. 30시간 넘은 초안은 늦게 올리지 않는다.

### 인스타 카드 슬라이드는 올리지 않음
인스타그램 **카드 슬라이드(캐러셀) 게시는 꺼져 있습니다.** 릴스·스레드·유튜브 쇼츠는 그대로 올라갑니다. `PLATFORMS` 변수에 `instagram` 이 들어 있어도 무시되며, 다시 올리려면 저장소 Variables 에 `INSTAGRAM_CAROUSEL=true` 를 넣으세요. (스레드는 같은 슬라이드를 캐러셀로 올립니다.)

### 스레드 이미지는 릴스 영상 캡처 (블로그는 아래 정사각형)
스레드 캐러셀과 네이버 블로그 글에는 카드 슬라이드 대신 **릴스 영상의 장면 캡처**(`frame_01.jpg` …, 1080×1920)를 씁니다. 릴스를 만든 뒤 컷마다 내레이션이 70% 읽힌 시점의 화면(자막·글씨가 입혀진 상태)을 캡처하고(`reel_plan.json` 의 `frames`), 게시할 때 이 캡처를 올려 `published.json` 의 `image_urls` 로 기록합니다. 그래서 이 주소를 읽는 곳(스레드 게시, 블로그 파일, 네이버 루틴)은 바꾸지 않아도 캡처를 씁니다. 블로그 글의 `slide_NN.jpg` 는 같은 번호의 `frame_NN.jpg` 로 바뀝니다. 릴스 영상이 없으면 예전처럼 슬라이드를 씁니다. 인스타 카드 슬라이드를 다시 켜면(`INSTAGRAM_CAROUSEL=true`) 캐러셀에는 슬라이드 원본을 따로 올립니다.

### 릴스 스타일은 두 저장소가 서로 피함
카드뉴스(my-site)와 청년 카드뉴스(economypub-youth)는 같은 계정에 올라가므로, 각자 직전 두 편의 스타일에 더해 **상대 저장소(공개)가 최근에 쓴 스타일**도 피합니다 (`cardbot/stylefeed.py`: 상대의 최신 `reel_plan.json`을 읽음). 그러면 쓸 스타일이 하나도 안 남거나 상대 저장소를 읽지 못하면 이 확인은 건너뜁니다. 끄려면 `STYLE_CROSS_AVOID=false`.

### 네이버 블로그 이미지: 첫 장 1:1, 나머지 4:5 (글자 있는 부분만)
네이버 블로그 피드는 글의 **첫 이미지를 정사각형(1:1)으로 잘라** 썸네일로 보여 줍니다. 세로 영상 캡처(9:16)를 그대로 넣으면 썸네일이 잘리고, 글 안에서는 양옆 빈 배경 때문에 글자가 작아 보였습니다. 그래서 블로그용 이미지(`blog_NN.jpg`)는 캡처에서 **글자·그림이 모인 세로 구간만 가로 꽉 차게 잘라** 만듭니다: 첫 장은 **1080×1080**(썸네일이 안 잘림, 구간이 정사각형에 안 들어오면 그림 전체를 정사각형에 넣음), 나머지는 **1080×1350(4:5)**. 릴스 캡처(`frame_NN.jpg`)가 있으면 그것을, 없으면 슬라이드를 씁니다.
- `published.json` 의 `image_urls` = 블로그·네이버 루틴이 읽는 정사각형 이미지 주소, `threads_image_urls` = 스레드 캐러셀용 세로 영상 캡처 주소.
- 블로그 글의 `slide_NN.jpg`·`frame_NN.jpg` 는 같은 번호의 `blog_NN.jpg` 로 바뀝니다.
