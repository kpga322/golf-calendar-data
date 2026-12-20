# golf-calendar-data — 골프대회 일정 공개 데이터

'골프대회 일정' 안드로이드 앱(`com.parkjeongjun.golfcalendar`)이 **자동 업데이트**로 내려받는 공개 일정 데이터와 **개인정보 처리방침** 페이지를 두는 공개 저장소입니다.

> 이 저장소는 **Public**입니다. 개인정보·비공개 정보·연락처(스토어 문의용 `kpga322@gmail.com` 외)는 절대 넣지 마세요.

## 들어 있는 파일

| 파일 | 설명 |
| --- | --- |
| `events.json` | 5개 단체(KPGA·KLPGA·KGA·중고골프연맹·청소년골프협회) 골프대회 일정. 스키마 `golf-calendar-events/v1` |
| `privacy.html` | 개인정보 처리방침 (Galaxy Store · Google Play 등록용 공개 URL) |
| `README.md` | 이 문서 |

## 앱이 읽는 주소

- **일정 데이터**: `https://raw.githubusercontent.com/kpga322/golf-calendar-data/main/events.json`
- **개인정보 처리방침**: `https://kpga322.github.io/golf-calendar-data/privacy.html`

앱은 시작할 때와 헤더의 `↻` 새로고침 버튼을 누를 때 위 `events.json`을 내려받아 검증한 뒤, 더 새로운 내용이면 화면과 기기 캐시를 갱신하고 켜 둔 마감 알림을 새 날짜로 다시 예약합니다.
네트워크가 없거나 파일이 없어도 앱에 들어 있는 일정·저장된 일정을 그대로 보여줍니다.

## GitHub Pages 설정 (최초 1회)

`privacy.html`을 공개 URL로 쓰려면 저장소 **Settings → Pages**에서:

1. **Source**: `Deploy from a branch`
2. **Branch**: `main` / `/(root)` → **Save**

잠시 뒤 `https://kpga322.github.io/golf-calendar-data/privacy.html` 이 열립니다.

## 일정 업데이트 방법

1. `events.json`을 수정합니다. 스키마는 `golf-calendar-events/v1` 그대로 유지합니다.
2. 아래 날짜를 오늘 날짜(`YYYY-MM-DD`)로 올립니다.
   - `meta.updatedAt` (있으면 자동 업데이트 비교에 우선 사용)
   - `meta.verifiedAt` (화면의 '데이터 기준일' 표시)
   - 내용을 바꾼 대회의 `verifiedAt`
3. `main` 브랜치에 커밋·푸시합니다.
4. 앱을 다시 열면 시작 시 자동으로, 또는 헤더의 `↻` 버튼으로 즉시 새 일정을 받습니다.

### 일정 데이터 규칙 요약

- 단체 코드: `kpga` · `klpga` · `kga` · `kjhga`(한국중·고등학교골프연맹) · `youth`(한국청소년골프협회/KYGA)
- 대회 필드: `id, org, category, series, name, startDate, endDate, venue, applyStart, applyEnd, status, fee, note, sourceUrl, applyUrl, verifiedAt[, canceled]`
- 날짜: `YYYY-MM-DD`, 모르면 `미정`, 공고 전이면 `공고 대기`
- `status`: `open`(접수중, `applyEnd` 날짜 필수) · `tbd`(공고 대기, 접수일 `공고 대기`) · `closed`(종료)
- 취소 대회: `status: "closed"` + `canceled: true`
- 5개 단체 모두 대회가 1건 이상 있어야 하며, `id`는 중복될 수 없습니다.
- 잘못된 JSON·스키마 오류는 앱이 조용히 무시하고 이전 일정을 계속 보여줍니다.

## 수동 푸시 예시

```bash
git clone https://github.com/kpga322/golf-calendar-data.git
cd golf-calendar-data
# events.json 수정 후
git add events.json
git commit -m "일정 업데이트: 2026-12-20 기준"
git push origin main
```
