# 견적 비교 앱 기획서 (이사 / 청소 / 인터넷 / 렌탈)

## 1. 서비스 개요

사용자가 이사, 청소, 인터넷 가입, 가전·가구 렌탈 등 생활 서비스의 견적을 한 번에 받아보고 비교할 수 있는 모바일 앱. iOS / Android 동시 출시.

- **타겟 사용자**: 1~2인 가구, 신혼·이사·신규 입주 가구, 가격 비교에 민감한 20~40대
- **핵심 가치**: "한 번 입력 → 여러 업체 견적 자동 수신 → 비교/예약까지 원스톱"

---

## 2. 핵심 기능 (MVP)

| 분류 | 기능 | 비고 |
|---|---|---|
| 온보딩 | 카카오/애플/구글 소셜 로그인, 휴대폰 인증 | 비회원 견적 1회 허용 옵션 |
| 견적 요청 | 4개 카테고리별 견적 폼 (이사/청소/인터넷/렌탈) | 단계형 위저드 UI |
| 견적 수신 | 푸시 + 인앱 알림으로 업체 견적 도착 알림 | 평균 응답시간 표시 |
| 비교 | 가격/평점/리뷰 기준 정렬, 즐겨찾기 | 카드 뷰 + 비교 모드 |
| 예약/계약 | 인앱 채팅, 일정 선택, 결제(계약금) | 토스페이먼츠/PG 연동 |
| 리뷰 | 서비스 완료 후 별점/사진 리뷰 | 가중치 적용 |
| 마이페이지 | 견적 이력, 진행상태, 영수증, 즐겨찾기 업체 | |

### 카테고리별 입력 항목 예시

- **이사**: 출발/도착 주소, 평수, 이사 유형(가정/사무실/원룸/포장), 희망일, 짐 사진 업로드, 엘리베이터·사다리차 여부
- **청소**: 평수, 청소 유형(입주/이사/거주/사무실), 화장실 개수, 희망 시간대
- **인터넷**: 주소(약정 가능 통신사 자동 조회), 회선 속도, 결합 상품(IPTV/모바일), 현재 약정 만료일
- **렌탈**: 카테고리(정수기/안마의자/가전), 모델 검색, 약정 기간

---

## 3. 기술 스택

### 권장: React Native + Expo (cross-platform)
- **이유**: iOS/Android 단일 코드베이스, 빠른 OTA 업데이트, 한국 PG/카카오 SDK 지원 풍부
- **대안**: Flutter (성능 우위), Native(Swift+Kotlin) - 인력·일정 따라 결정

| 영역 | 스택 |
|---|---|
| 모바일 | React Native (Expo), TypeScript, React Navigation, Zustand/Jotai, React Query |
| UI | NativeWind(Tailwind) 또는 Tamagui, react-native-reanimated |
| 백엔드 | Node.js (NestJS) 또는 Python (FastAPI) |
| DB | PostgreSQL + Prisma, Redis(캐시/세션) |
| 인프라 | AWS (ECS/Fargate, RDS, S3, CloudFront) 또는 Vercel + Supabase (초기) |
| 푸시 | FCM (Android) + APNs (iOS) - Expo Notifications |
| 결제 | 토스페이먼츠 / 카카오페이 / 네이버페이 |
| 인증 | 카카오·애플·구글 OAuth, 휴대폰 본인인증(PASS, NICE) |
| 지도 | 카카오맵 또는 네이버맵 SDK |
| 분석 | Amplitude / Mixpanel, Sentry(에러), Firebase Analytics |
| 채팅 | Sendbird 또는 자체 WebSocket |

---

## 4. 시스템 아키텍처

```
[Mobile App (RN)] ── HTTPS/WebSocket ──> [API Gateway]
                                              │
                ┌─────────────┬───────────────┼────────────────┐
            [Auth]       [Quote Service]  [Chat Service]   [Payment]
                │             │                │                │
                └──────► [PostgreSQL] ◄────────┘                │
                              │                                 │
                         [Redis Cache]                   [PG (Toss 등)]
                              │
                       [업체 파트너 API/대시보드(Web)]
                              │
                         [Push (FCM/APNs)]
```

- **업체용 별도 웹 대시보드**(Next.js) 필수: 견적 요청 수신, 응답, 계약 관리
- 관리자 콘솔: 업체 승인, 정산, CS, 분쟁 처리

---

## 5. 데이터 모델 (요약)

- `User` (id, phone, email, oauth_provider, addresses[])
- `Quote` (id, user_id, category, payload(JSONB), status, expires_at)
- `QuoteOffer` (id, quote_id, partner_id, price, available_dates[], message)
- `Partner` (id, biz_no, category[], rating, region[])
- `Booking` (id, offer_id, status, scheduled_at, payment_id)
- `Review` (id, booking_id, rating, content, images[])
- `ChatRoom`, `Message`

---

## 6. 화면/UX 흐름 (MVP)

1. 스플래시 → 온보딩(3장) → 로그인
2. 홈: 4개 카테고리 카드 + 최근 견적 + 추천 업체
3. 견적 요청 위저드(5~7스텝) → 제출 → "최대 N분 내 견적 도착" 대기 화면
4. 견적 리스트(실시간 갱신) → 상세 → 채팅/예약
5. 예약 확정 → 결제(계약금) → 진행 상태 추적
6. 완료 → 리뷰 작성

---

## 7. 개발 로드맵

| 단계 | 기간 | 주요 산출물 |
|---|---|---|
| **Phase 0** 기획·디자인 | 3주 | 와이어프레임, Figma 디자인, ERD, API 설계서 |
| **Phase 1** MVP (이사 카테고리 단일) | 6주 | 앱+API+업체 대시보드 베타, 클로즈드 테스트 |
| **Phase 2** 카테고리 확장 | 4주 | 청소·인터넷·렌탈 추가, 결제 연동 |
| **Phase 3** 정식 출시 | 3주 | 앱스토어/플레이스토어 심사, CS·운영툴, 마케팅 |
| **Phase 4** 고도화 | 지속 | AI 견적 추천, 가격 예측, 리뷰 분석, 파트너 등급제 |

총 약 **4개월**(MVP→정식) 예상. 최소 인력: 기획 1 / 디자인 1 / 모바일 1~2 / 백엔드 1~2 / QA 1.

---

## 8. 수익 모델

- 업체로부터 **건당 수수료**(계약 성사 시 3~10%)
- 우선 노출 광고(스폰서드)
- 정기 멤버십 (업체용 월 구독)
- 결제 PG 수수료 마진

---

## 9. 리스크 & 체크포인트

- **공급자 확보**: 출시 전 카테고리별 최소 30~50개 업체 사전 모집 필수
- **법규**: 통신판매업 신고, 위치정보·개인정보 처리방침, 본인인증 의무
- **인터넷 카테고리**: 통신사 직접 제휴 또는 대리점 네트워크 확보 난이도 높음
- **결제 분쟁**: 계약금만 받고 잔금은 오프라인 옵션도 제공
- **앱 심사**: Apple 가이드라인 4.2(미니브라우저 금지), 5.1.1(데이터 수집 고지) 주의

---

## 10. 다음 액션

1. 타겟 카테고리 우선순위 확정 (이사부터 추천)
2. 디자인 시안(Figma) 작업 의뢰
3. 파트너 모집 채널 정의
4. RN vs Flutter 최종 결정 → 모노레포 셋업 (`apps/mobile`, `apps/partner-web`, `apps/admin`, `packages/api`)
