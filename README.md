# Slack Meal Bot

SK hystemc 구내식당(비원 분당캠퍼스) 메뉴를 크롤링하여 Slack 채널에 자동 전송하는 봇입니다.

## 주요 기능

- **메뉴 크롤링**: mc.skhystec.com에서 당일 식단과 운영시간(`menu_obj.js`)을 가져옵니다.
- **슬랙 카드**: 코너마다 카드 한 장씩, 옆으로 넘겨 보는 carousel로 보냅니다. 카드에는 메뉴 이름과 열량, 메인 메뉴 원산지, 반찬 목록, 사진이 들어갑니다.
- **사진 호스팅**: 식당 사이트의 사진을 내려받아 이 저장소의 `images/`에 올리고, 슬랙에는 GitHub Pages 주소로 보여 줍니다. 파일 이름에는 날짜를 붙이고(`course_0_20261202.jpg`), 올리기 전에 저장소에 있던 이전 사진을 지웁니다.
- **사진 대기**: 11:05부터 1분마다 모든 코너의 사진이 올라왔는지 확인하고, 다 올라오면 바로 보냅니다. 11:20이 지나면 있는 사진만으로 보냅니다.
- **Pages 응답 확인**: 올린 사진이 GitHub Pages에서 실제로 열릴 때까지(HTTP 200) 최대 6분 기다리고, 끝까지 열리지 않는 사진은 빼고 보냅니다. 슬랙이 404 응답을 캐시하면 그 메시지에서는 사진이 다시 뜨지 않기 때문입니다.
- **원본 링크**: 빠진 사진이 하나라도 있으면 원본 메뉴 페이지 링크를 붙입니다.
- **자동 실행**: 회사 서버의 crontab이 평일 11:05 KST에 실행합니다(2026-07-24부터).

## 동작 흐름

```
crontab (회사 서버, 평일 11:05 KST)
  └─ python3 meal_bot.py --check   (timeout 25분)
       ├─ 60초마다 메뉴를 조회해 코너별 사진이 올라왔는지 확인
       ├─ 사진이 모두 올라왔거나 11:20이 지나면:
       │    ├─ 사진 내려받기 (서버의 images/, 실행할 때마다 비우고 새로 받음)
       │    ├─ 저장소 images/의 이전 사진 삭제
       │    ├─ 새 사진 push → Pages 응답 대기 (최대 6분)
       │    └─ Slack Webhook 전송 (빠진 사진이 있으면 원본 메뉴 링크 추가)
       └─ 오늘 메뉴가 없으면 보내지 않고 끝냄
```

## 실행 모드

```bash
# 기본: 메뉴 조회 → 사진 내려받기 → GitHub push → Slack 전송
python meal_bot.py

# 사진 대기 모드 (서버 cron용): 모든 코너 사진을 기다렸다가 전송, 11:20이 지나면 있는 사진만으로 전송
python meal_bot.py --check

# 전송만 (로컬 images/의 사진 사용)
python meal_bot.py --send-only
```

## 설정

`.env.example`을 `.env`로 복사한 뒤 값을 채웁니다. `meal_bot.py`가 같은 폴더의 `.env`를 직접 읽으므로 python-dotenv는 필요 없습니다. Python 3.9 이상(`zoneinfo`)과 `requests`가 필요합니다.

```bash
cp .env.example .env
```

| 변수 | 설명 |
|------|------|
| `SLACK_WEBHOOK_URL` | Slack Incoming Webhook URL |
| `GITHUB_TOKEN` | GitHub PAT (repo 스코프, 사진 push·삭제용). `.env.example`에는 없으니 직접 추가합니다. 비어 있으면 GitHub에 올리지 않습니다 |
| `GITHUB_REPO` | GitHub 저장소 (기본: `SK-AI-Tech-Innovation/slack-meal-bot`) |
| `GITHUB_BRANCH` | 브랜치명 (기본: `main`) |
| `GITHUB_PAGES_BASE` | 슬랙에 보여 줄 사진 주소의 앞부분 (기본: `https://sk-ai-tech-innovation.github.io/slack-meal-bot/images`) |
| `CAMPUS_CODE` | 캠퍼스 코드 (기본: `BD`) |
| `CAFETERIA_SEQ` | 식당 번호 (기본: `21`, 비원) |
| `MEAL_TYPE` | 식사 유형 (`BF`/`LN`/`DN`/`SN`, 기본: `LN`) |

## 회사 서버 배포

서버의 `~/slack-meal-bot/`은 git clone이 아니라 파일 복사본입니다. 코드를 고치면 main에 머지한 뒤 서버에도 복사해야 반영됩니다. 서버 주소와 계정은 팀에 문의하세요.

```bash
scp meal_bot.py requirements.txt <서버>:~/slack-meal-bot/
```

처음 설치할 때는 `.env`도 같은 폴더에 복사합니다. 서버는 시스템 Python(`/usr/bin/python3`, 3.9)을 씁니다.

crontab:

```
5 11 * * 1-5 cd $HOME/slack-meal-bot && timeout 1500 /usr/bin/python3 meal_bot.py --check >> $HOME/slack-meal-bot/cron.log 2>&1
```

실행 로그는 서버의 `~/slack-meal-bot/cron.log`에 쌓입니다.

## 이전 실행 방식 (지금은 쓰지 않음)

- **GitHub Actions** (`.github/workflows/send-menu.yml`): 2026년 3월 말부터 꺼 두었습니다.
- **Google Cloud Run Job + Cloud Scheduler**: 2026-07-24까지 썼고, 클라우드 리소스는 2026-12-02에 지웠습니다. `Dockerfile`은 이때 쓰던 것입니다.
