# CNSE Works 앱

과학관 실습생과 해설사가 오늘 예약, 교구, 근무표를 한곳에서 보는 앱입니다.

충청남도교육청 과학교육원 장기현장실습 · 혼자 기획, 개발, 운영 · 2025.07 – 2026.01 · [포트폴리오에서 보기](https://hwangjaewon.vercel.app/work/cnse-works/) · [서버 저장소](https://github.com/wodnjs2020136144/ipp-reservation-server)

| 예약 확인 | AI 비서 | 교구 관리 | 근무표 |
|---|---|---|---|
| ![예약 확인](docs/screenshots/home.png) | ![AI 비서](docs/screenshots/ai-chat.png) | ![교구 관리](docs/screenshots/kits.png) | ![근무표](docs/screenshots/schedule.png) |

## 구조

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture.png" alt="예약 확인과 AI 비서는 예약 서버를, 교구 관리와 근무표는 Firestore를 쓰는 구조">
</picture>

## 실행

```bash
npm ci
npx expo start --go    # Expo Go에서 열기
```

- 설정하지 않으면 운영 서버와 운영 데이터에 연결됩니다. 시험할 때는 `.env.example`을 `.env`로 복사해 다른 주소를 넣으세요.
- 네이티브 빌드는 `npm run ios`, `npm run android`입니다. Xcode 26에서는 RCT-Folly 오류로 iOS 빌드가 실패합니다.

## 한계

- 공휴일은 2026년까지 코드에 들어 있어 해마다 고쳐야 합니다.
- 자동 시험이 없습니다.
