# 출근길 브리핑 봇

주가와 날씨 정보를 모아 Slack 채널에 전달하는 파이썬 브리핑 봇입니다.

## 주요 기능

- Finnhub API로 주가 정보를 조회합니다.
- 기상청 API로 날씨 정보를 조회합니다.
- Slack Incoming Webhook으로 브리핑 메시지를 전송합니다.

## 환경 설정

로컬에서 실행하려면 프로젝트 폴더에 `.env` 파일을 만들고 아래 항목에 값을 입력합니다.

```env
FINNHUB_API_KEY=
KMA_SERVICE_KEY=
SLACK_WEBHOOK_URL=
```

GitHub Actions에서 실행할 때는 같은 이름으로 GitHub Actions Secrets를 등록합니다.
실제 API 키와 웹훅 URL이 들어 있는 `.env` 파일은 저장소에 올리지 않습니다.
