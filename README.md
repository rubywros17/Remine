# 📸 Remine

[![server](https://github.com/rubywros17/Remine/actions/workflows/deploy.yml/badge.svg)](https://github.com/rubywros17/Remine/actions/workflows/deploy.yml) [![app](https://github.com/rubywros17/Remine/actions/workflows/app.yml/badge.svg)](https://github.com/rubywros17/Remine/actions/workflows/app.yml)

> 잊은 캡처, 다시 꺼내드릴게요

나중에 보려고 찍어두고 잊어버린 스크린샷을 자동으로 분류해 보여주고,
자주 캡처했던 **잊은 관심사**를 먼저 꺼내서 알려주는 앱입니다.

**Remine** = **re** (다시) + **mine** (캐내다 / 내 것) — 묵혀둔 캡처를 다시 캐내서, 다시 내 것으로.

> **민감한 캡처는 기기를 떠나지 않고, 분석용 이미지는 동의한 경우에만 보내며 서버에 저장하지 않는다.**

**백엔드(Spring Boot · PostgreSQL · AWS) 중심 1인 개발 — 기획부터 운영까지, 앱은 Flutter로 직접 구현**

---

## 🎬 시연

▶️ **[시연 영상 보기 (YouTube)](https://youtu.be/NSbH5xOyMeo)**

![Remine 앱 화면](docs/images/remine-screens.png)

APK는 공개하지 않습니다(Gemini 무료 등급은 입력이 서비스 개선에 쓰일 수 있어서). 시연 영상으로 대신합니다.

## ✨ 주요 기능

| 기능 | 설명 |
|---|---|
| 첫 분석 | 최신 300장을 기기에서 OCR하고 서버에서 분류. 카드가 카테고리 서랍으로 들어가는 진행 화면 |
| 기기 내 OCR · 개인정보 필터 | ML Kit 한국어 인식. 민감 정보·금융·메신저 캡처는 기기에서 끝나고 서버로 가지 않음 |
| AI 분류 | Gemini로 카테고리 7종 · 태그 · 한 줄 요약. 사용자가 고친 카테고리는 재분석이 덮어쓰지 않음 |
| 잊은 관심사 · 주간 알림 | 전체 기간에 3번 이상 캡처한 태그 = 관심사, 30일 넘게 안 찍으면 **잊고 있었던 관심사**. 머릿속 캡처 지도로 보여 주고 주 1회 FCM 푸시 |
| 정리 탭 | 비울 수 있는 · 비슷한 · 3달째 안 본 스크린샷, 휴지통(갤러리 삭제까지), 서버로 안 보낸 "분석 제외" 모아 보기 |
| 예전 스크린샷 정리 | 범위(300장 · 1년 · 전부 · 직접)를 고르면 앱을 열 때마다 하루 300장씩 이어서 분석 |

## 🏗️ 아키텍처

![시스템 아키텍처](docs/images/remine-architecture.svg)

<details>
<summary>데이터 흐름 (텍스트)</summary>

```
[Flutter 앱]
  기기 내 OCR (ML Kit) → 민감 정보 필터 → 앱 기반 분류
  (민감·은행·증권·메신저 캡처는 기기에서 끝남, 전화번호는 [전화번호]로 가림)
      │
      │  OCR 텍스트 + 메타데이터
      │  + (OCR 150자 미만이고 동의한 경우에만) 긴 변 1024px 축소 이미지
      ▼
[Spring Boot 서버] ── 텍스트(+ 이미지) ──▶ [Gemini]
  이미지는 메모리에서 전달만 하고 저장하지 않음
  저장: 카테고리 · 태그 · 요약 · 메타데이터 (OCR 원문·이미지는 저장하지 않음)   ──▶ [DB]
      │
      └── 관심사 집계 ──▶ FCM 푸시 ──▶ 앱
```
</details>

## 🛠️ Tech Stack

| 영역 | 기술 |
|---|---|
| Backend | Spring Boot 4.1.1, Java 21 |
| DB | PostgreSQL 17, Flyway (로컬은 Docker Compose) |
| AI | Gemini `gemini-3.5-flash-lite` (temperature 1.0) |
| Infra / CI | AWS EC2(서울, t4g.micro arm64) · Docker Compose · Caddy(HTTPS) · GitHub Actions · GHCR |
| Push | Firebase Cloud Messaging |
| App | Flutter (Dart), photo_manager, Google ML Kit |

## 📊 Key Numbers

| 지표 | 결과 | 조건 |
|---|---|---|
| analyze 저장 SQL | **916 → 29회** | 300장, ID `IDENTITY` → `SEQUENCE` + JDBC 배치 |
| LLM 호출 수 | **265 → 53회 (−80%)** | 같은 265장, 텍스트 10 · 이미지 5장씩 배치 |
| 첫 분석 시간 | **약 20분 → 4.6분** (1,197초 → 279초) | 갤럭시 실기기, 최근 300장 중 서버 분석 265장 |
| 첫 분석 시간 (운영) | **244장 약 3분 45초** (장당 0.92초) | AWS 운영 서버 재측정, 2026-11-19 |
| 장당 LLM 비용 | $0.00047 → **약 $0.0004 (−9%)** | Gemini 유료 단가 환산(개발은 무료 등급) |
| 분류 정확도 | **79.1% (34/43)** | 직접 라벨링한 표본 43장 |

<details>
<summary>측정 조건 · 재현 방법</summary>

- **배치 효과는 속도와 호출 수입니다.** 여러 장을 한 LLM 요청에 담아(텍스트 10장, 이미지 5장) 호출 수와 호출 간격 대기가 줄었습니다. 비용은 −9%에 그칩니다: 공통 프롬프트를 나눠 써 입력 토큰은 26% 줄지만 출력 토큰이 44% 늘고, 출력 단가가 입력의 8배 이상입니다.
- **배치로 정확도가 떨어지지 않는지** 같은 43장으로 확인했습니다: 단건 기준선 33/43, 배치 35·34/43, 요약 형식을 바꾼 프롬프트 v3 + 배치 34/43.
- **전**: 앱 요청당 5장 + 서버 배치 끔(장당 1호출). **후**: 앱 요청당 20장 + 서버 배치(텍스트 10 · 이미지 5). 둘 다 프롬프트 v3, 호출 간격 `min-interval-ms` 4500, 앱 데이터 삭제(새 기기 등록) 후 첫 동기화.
- 265장 = 갤러리 최근 300장 − 앱 자기 캡처 30장 − 기기 안에서 끝난 캡처(민감 정보·앱 기반) 5장. 전/후 모두 서버가 265장을 받았고 실패 0건.
- 시간은 서버의 첫 analyze 요청 시작 ~ 마지막 요청 끝(요청 사이 앱의 기기 내 OCR 포함). 가장 긴 요청은 20장 기준 21.8초(측정 당시 앱 타임아웃 2분, 지금은 5분).
- 비용은 Gemini 응답 `usageMetadata` 토큰 × 단가(`GeminiPricing`, gemini-3.5-flash-lite 유료 Standard, 2026-10-27 확인).
- 정확도 표본은 Tesseract OCR 근사(앱은 ML Kit)이고 1인 라벨링 43장입니다. 실사용 정확도는 `GET /api/categories/accuracy`(사용자 수정률)로 따로 잽니다.

```bash
# 서버 (dev 프로필이면 GET/DELETE /api/dev/metrics가 열린다)
./gradlew bootRun --args="--spring.profiles.active=dev --remine.classifier=gemini --remine.llm.batch.text-size=1 --remine.llm.batch.image-size=1"  # 전
./gradlew bootRun --args="--spring.profiles.active=dev --remine.classifier=gemini"                                                               # 후
curl -X DELETE localhost:8080/api/dev/metrics            # 측정 전 초기화

# 앱 (새 기기로 첫 동기화, 디버그 화면 [지금 동기화])
adb shell pm clear com.remine.remine
flutter run -d <id> --dart-define=DATA=device --dart-define=API_BASE=http://localhost:8080 \
  --dart-define=AUTO_SYNC=false --dart-define=SYNC_BATCH_SIZE=5   # 전만 SYNC_BATCH_SIZE=5, 후는 빼면 20장
curl localhost:8080/api/dev/metrics                      # 요청 수·호출 수·토큰·비용·시간

# 정확도 (43장 라벨 표본, 결과 파일은 커밋하지 않음)
./gradlew bootRun --args="--spring.profiles.active=experiment --experiment.prompt=v3 --experiment.batch=10,5"
```
</details>

## 🧭 주요 결정

- **모델·입력 방식은 실험으로 정했습니다.** 본인 스크린샷 43장으로 텍스트만 41.9~44.2%, 텍스트+이미지 74.4%, **하이브리드(OCR 150자 미만만 이미지) 79.1%**. 이미지 전송도 줄었습니다.
- **LLM 호출은 트랜잭션 밖에서, 묶어서, 일부 실패를 허용합니다.** 느린 분류를 다 끝낸 뒤 짧은 트랜잭션 하나로 저장하고, 여러 장을 한 요청으로 보내며, 실패한 장만 `failed`로 돌려줍니다.
- **같은 캡처의 중복 분석을 막았습니다.** 앱 재전송과 느린 처리가 겹쳐 같은 캡처가 최대 5번 동시 분석되던 문제를 (기기, 캡처) 원자적 선점 + `IN_PROGRESS` 응답 + 요청 마감 4분으로 해결했습니다.
- **개인정보 원칙은 테스트로 고정합니다.** OCR 원문·이미지는 저장하지 않고, 앱이 보내는 실제 요청 본문 바이트를 검사해 민감 캡처·파일명·앱 이름이 나가지 않는지 확인합니다.
- **기기 인증을 순차 id에서 토큰으로 바꿨습니다.** 숫자 id만 바꾸면 다른 기기 데이터에 접근할 수 있던 구멍을 찾아, 256비트 토큰을 한 번만 발급하고 SHA-256 해시만 저장(V7)하며 없음·틀림을 구분 없이 401로 돌려줍니다. 운영 중인 기기는 기록 손실 없이 옮긴 뒤 이전 창구 코드까지 지웠습니다.

더 많은 결정과 근거: [docs/decisions.md](docs/decisions.md)

## ⚠️ 알려진 한계

- **정확도 표본이 작습니다.** 43장, 1인 라벨링입니다.
- **분석은 동기 요청입니다.** 외부 API가 크게 느려지면 요청 마감(4분)에 걸려 다음 실행으로 넘어갑니다. 근본 해결은 비동기 분석 작업입니다.
- **자기 캡처 판정은 앱별입니다.** 갤럭시는 Remine 화면 캡처에 앱 이름을 붙이지 않아, 앱이 떠 있던 시간 구간으로 판정합니다.

## ▶️ Run

Docker가 필요합니다. DB 비밀번호는 레포 밖 키 파일(`REMINE_ENV_FILE`, 없으면 `~/.remine.env`)에 `REMINE_DB_PASSWORD=값`으로 둡니다.

```bash
docker compose --env-file "$REMINE_ENV_FILE" up -d     # PostgreSQL
cd server
./gradlew bootRun                                       # fake 분류기 (키 불필요)
./gradlew bootRun --args="--remine.classifier=gemini"   # 실제 Gemini (GEMINI_API_KEY 필요)
./gradlew test                                          # Testcontainers (Docker만 켜져 있으면 됨)

cd app
flutter test
flutter run                                             # 가짜 데이터로 화면만
flutter run --dart-define=DATA=device --dart-define=API_BASE=http://<서버 주소>:8080   # 기기 사진 + 서버
```

## 📄 Docs

- [📒 노션 포트폴리오 (트러블슈팅 · 의사결정 · 회고)](https://remine-app-portfolio.notion.site/Remine-Project-Portfolio-3f269803616781c8b8d7f83764dfde67)
- [서비스 기획서 (API 명세 포함)](docs/spec.md)
- [LLM 분류 실험 요약](experiment/SUMMARY.md)
- [주요 결정 기록](docs/decisions.md)
- [배포 구성](deploy/README.md)
