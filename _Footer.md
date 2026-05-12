# ERD / DB 스키마

## 테이블 목록

| 테이블명 | 설명 |
|----------|------|
| users | 회원 정보 |
| sms_verifications | SMS 인증 |
| stadiums | 경기장 정보 |
| teams | 팀 정보 |
| games | 경기 일정 |
| seat_zones | 좌석 구역 |
| seats | 개별 좌석 |
| seat_locks | 좌석 임시 잠금 |
| queue_tokens | 대기열 토큰 |
| payments | 결제 정보 |
| reservations | 예매 정보 |
| tickets | 티켓 |

---

## users

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| email | varchar | 이메일 |
| password_hash | varchar | 암호화된 비밀번호 |
| name | varchar | 이름 |
| phone | varchar | 전화번호 |
| is_verified | boolean | 이메일 인증 여부 |
| role | varchar | 권한 (user / admin 등) |
| login_fail_count | int | 로그인 실패 횟수 |
| is_locked | boolean | 계정 잠금 여부 |
| created_at | timestamp | 생성일시 |
| updated_at | timestamp | 수정일시 |

---

## sms_verifications

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| phone | varchar | 전화번호 |
| code | varchar | 인증 코드 |
| is_used | boolean | 사용 여부 |
| expired_at | timestamp | 만료일시 |
| created_at | timestamp | 생성일시 |

---

## stadiums

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| name | varchar | 경기장 이름 |
| address | varchar | 주소 |
| map_image_url | varchar | 지도 이미지 URL |

---

## teams

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| name | varchar | 팀 이름 |
| logo_url | varchar | 로고 이미지 URL |
| home_stadium_id | varchar | FK → stadiums.id |

---

## games

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| home_team_id | varchar | FK → teams.id |
| away_team_id | varchar | FK → teams.id |
| stadium_id | varchar | FK → stadiums.id |
| start_time | timestamp | 경기 시작일시 |
| ticket_open_time | timestamp | 티켓 오픈일시 |
| status | varchar | 경기 상태 |
| created_at | timestamp | 생성일시 |
| updated_at | timestamp | 수정일시 |

---

## seat_zones

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| stadium_id | varchar | FK → stadiums.id |
| zone_name | varchar | 구역명 |
| price | int | 구역 가격 |
| total_seats | int | 총 좌석 수 |

---

## seats

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| zone_id | varchar | FK → seat_zones.id |
| row | varchar | 열 |
| number | varchar | 좌석 번호 |
| status | varchar | 좌석 상태 |

---

## seat_locks

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| seat_id | varchar | FK → seats.id |
| user_id | varchar | FK → users.id |
| game_id | varchar | FK → games.id |
| lock_token | varchar | 잠금 토큰 |
| expires_at | timestamp | 잠금 만료일시 |
| created_at | timestamp | 생성일시 |

---

## queue_tokens

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| user_id | varchar | FK → users.id |
| game_id | varchar | FK → games.id |
| token | varchar | 대기열 토큰 값 |
| position | int | 대기 순번 |
| status | varchar | 대기 상태 |
| expires_at | timestamp | 만료일시 |
| created_at | timestamp | 생성일시 |

---

## payments

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| user_id | varchar | FK → users.id |
| order_id | varchar | 주문 ID |
| pg_payment_id | varchar | PG사 결제 ID |
| payment_method | varchar | 결제 수단 |
| total_amount | int | 총 금액 |
| discount_amount | int | 할인 금액 |
| final_amount | int | 최종 결제 금액 |
| status | varchar | 결제 상태 |
| paid_at | timestamp | 결제 완료일시 |

---

## reservations

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| user_id | varchar | FK → users.id |
| game_id | varchar | FK → games.id |
| payment_id | varchar | FK → payments.id |
| reservation_number | varchar | 예매 번호 |
| ticket_type | varchar | 티켓 유형 |
| status | varchar | 예매 상태 |
| created_at | timestamp | 생성일시 |
| updated_at | timestamp | 수정일시 |

---

## tickets

| 컬럼명 | 타입 | 설명 |
|--------|------|------|
| id | varchar | PK |
| reservation_id | varchar | FK → reservations.id |
| seat_id | varchar | FK → seats.id |
| qr_code | varchar | QR 코드 값 |
| status | varchar | 티켓 상태 |

---

## 테이블 관계 (Relations)

| 관계 | 설명 |
|------|------|
| teams → stadiums | 팀은 하나의 홈구장을 가짐 (N:1) |
| games → teams | 경기는 홈/어웨이 팀을 가짐 (N:1) |
| games → stadiums | 경기는 하나의 경기장에서 열림 (N:1) |
| seat_zones → stadiums | 구역은 하나의 경기장에 속함 (N:1) |
| seats → seat_zones | 좌석은 하나의 구역에 속함 (N:1) |
| seat_locks → seats | 잠금은 하나의 좌석에 연결 (N:1) |
| seat_locks → users | 잠금은 하나의 유저에 연결 (N:1) |
| seat_locks → games | 잠금은 하나의 경기에 연결 (N:1) |
| queue_tokens → users | 대기열 토큰은 유저에 연결 (N:1) |
| queue_tokens → games | 대기열 토큰은 경기에 연결 (N:1) |
| payments → users | 결제는 하나의 유저에 연결 (N:1) |
| reservations → users | 예매는 하나의 유저에 연결 (N:1) |
| reservations → games | 예매는 하나의 경기에 연결 (N:1) |
| reservations → payments | 예매는 하나의 결제에 연결 (N:1) |
| tickets → reservations | 티켓은 하나의 예매에 연결 (N:1) |
| tickets → seats | 티켓은 하나의 좌석에 연결 (N:1) |