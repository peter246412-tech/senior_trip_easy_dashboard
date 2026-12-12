# 배포 버전과 기존 환경 (Deployment)

기준일: 2026-12-12. 기존 개발용 DB와 공개 발표용 버전의 차이를 정리합니다. 이번 기말 문서 작업은 배포·환경변수·빌드 설정을 변경하지 않습니다.

## 현재 공개 발표용 버전

- 공개 주소: [여행이지](https://tripeasy-three.vercel.app/). 2026-12-12 HTTP 200 응답을 확인했습니다. 실제 가격·상품 판매·최신 코드 일치 여부를 모두 검증한 것은 아닙니다.
- 소스 보관 브랜치: [`presentation`](https://github.com/peter246412-tech/senior_trip_easy_dashboard/tree/presentation).
- Next.js / `npm run build`, 별도 DB 환경변수 없이 시드 JSON을 읽는 발표용 버전입니다.
- 여행 선호·비교 상태는 브라우저에 저장하며 서버에서 상품을 수정하지 않습니다. 관리자·상품 변경 API는 비활성입니다.
- 기존 공개 사이트는 Vercel Drop으로 배포한 이력이 있습니다. `main` 문서 푸시만으로 사이트가 새로 배포되었다고 간주하지 않습니다.

GitHub 연결로 갱신할 때는 실제 Vercel 프로젝트의 대상 브랜치와 빌드 설정을 먼저 확인해야 합니다. 이번 작업에서는 계정 연결·배포 실행·자동 배포 활성화를 수행하지 않습니다. 호스팅·DB의 현재 무료 플랜/요금·사용량 정책은 이번 작업에서 검증하지 않았습니다.

## 전체 개발 원본 (`main`)

로컬은 `prisma/schema.prisma`의 SQLite와 관리자 기능을 사용합니다. 실행은 [개발 안내](development-guide.md)를 따릅니다. 저장소의 [vercel.json](../vercel.json)은 별도 PostgreSQL 배포를 준비한 `npm run vercel-build`를 지정합니다. 이것은 DB 없는 발표용 버전의 설정과 다릅니다.

| 준비된 구성 | 역할 |
| --- | --- |
| [PostgreSQL 스키마](../prisma/postgres/schema.prisma) | 별도 데이터베이스 공급자·모델 |
| [마이그레이션](../prisma/postgres/migrations) | 최초 구조·식사/시연 필드 변경 |
| [빌드 스크립트](../scripts/vercel-build.mjs) | Prisma 생성 → 마이그레이션 → 시드 → Next.js 빌드 |
| Preview 제한 | 별도 DB 없이 Production DB를 공유하는 Preview 빌드를 차단 |

실제 PostgreSQL 이전·공개 관리자 운영 검증이 완료되었다는 주장은 하지 않습니다.

## 기존 구성에서 필요한 설정 이름

`DATABASE_URL`(pooled PostgreSQL), `DIRECT_URL`(같은 DB의 unpooled URL), `ADMIN_PASSWORD`, `AUTH_SECRET`, `COOKIE_SECURE`, `APP_ORIGIN`이 기존 문서/코드의 구성 항목입니다. 실제 값·토큰·인증 파일·로컬 DB는 GitHub에 올리지 않습니다. [예제 파일](../.env.example)에는 자리표시자만 있습니다.

기존 빌드 스크립트는 PostgreSQL URL·키 길이·Preview 제한을 검사합니다. 실제 외부 서버 구성에서는 인증 제한 저장소·DB 분리·오류 대응 등을 추가 검증해야 하며, 이 문서화 과정에서 설정을 자동 적용하지 않습니다. 공개용 Prisma Client를 로컬에서 생성한 경우 기존 `npm run db:generate`가 SQLite Client 복원용 명령입니다.

## 사용자에게 제공하는 현재 범위

원본 여행사 페이지 이동과 가상 예약·결제 체험을 제공합니다. 여행사 공식 제휴·재고 확인·실예약·실결제·CPS 정산은 미연결입니다. AI 자동 보행 분석·지도 산출·일본어 서비스·경주 공동 상품을 배포한 것으로 표시하지 않습니다.
