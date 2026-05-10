# 📡 API 명세서

## 공통

- **Base URL**: `http://localhost:8080`
- **인증**: `Authorization: Bearer {accessToken}`
- **응답 형식**:
```json
{ "success": true, "code": 200, "message": "OK", "data": { ... } }
```

---

## Auth API

### 회원가입
```
POST /api/auth/signup
Body: { "email", "username", "passwd"(8자+), "phonenum", "address"(선택) }
Response 201: { "data": null }
Error: 409 EMAIL_ALREADY_EXISTS
```

### 로그인
```
POST /api/auth/login
Body: { "email", "passwd" }    ← "password" 아님 주의
Response 200: { "data": { "accessToken", "refreshToken", "expiresIn": 3600 } }
Error: 401 INVALID_CREDENTIALS
```

### 토큰 갱신
```
POST /api/auth/refresh
Header: Authorization: Bearer {refreshToken}
Response 200: { "data": { "accessToken", "expiresIn": 3600 } }
```

### 로그아웃
```
POST /api/auth/logout
Header: Authorization: Bearer {accessToken}
Response 200: { "data": null }
```

---

## Game API (인증 불필요)

### 경기 목록 조회
```
GET /api/games?date=2025-05-10&teamId=xxx&page=0&size=10
Response 200: { "data": { "content": [ { "gameId", "homeTeam", "awayTeam",
              "stadium", "startTime", "status", "remainingSeats" } ] } }
```

### 경기 상세 조회
```
GET /api/games/{gameId}
Response 200: { "data": { "gameId", "homeTeam", "awayTeam", "stadium",
              "startTime", "ticketOpenTime", "status",
              "seatZones": [ { "zoneId", "zoneName", "price", "remainingSeats" } ] } }
```

---

## Queue API (인증 불필요)

### 대기열 진입
```
POST /api/queue/enter
Body: { "gameId" }
Response 200: { "data": { "queueToken", "position", "estimatedWaitSeconds", "expiresAt" } }
```

### 순번 조회 (폴링)
```
GET /api/queue/status/{queueToken}
Response 200: { "data": { "position", "estimatedWaitSeconds",
              "status": "WAITING|ALLOWED|EXPIRED", "entryAllowed": bool } }
```

### 대기열 이탈
```
DELETE /api/queue/exit/{queueToken}
Response 200: { "data": null }
```

---

## Seat API (인증 필요)

### 좌석 배치도 조회
```
GET /api/games/{gameId}/seats?zoneId={zoneId}
Response 200: { "data": { "zones": [ { "zoneId", "zoneName", "price",
              "seats": [ { "seatId", "rowNum", "number",
              "status": "AVAILABLE|RESERVED|LOCKED" } ] } ] } }
```

### 좌석 선점 (핵심)
```
POST /api/games/{gameId}/seats/lock
Body: { "seatIds": ["s001", "s002"] }   ← 최대 4개
Response 200: { "data": { "lockToken", "expiresAt", "seats", "totalAmount" } }
Error: 409 SEAT_ALREADY_LOCKED
```

---

## Payment API (인증 필요)

### 결제 준비
```
POST /api/payments/prepare
Body: { "lockToken", "paymentMethod": "CARD" }
Response 200: { "data": { "orderId", "amount", "status": "READY" } }
```

### 결제 확정
```
POST /api/payments/confirm
Body: { "orderId", "pgPaymentId" }
Response 200: { "data": { "pgPaymentId", "status": "DONE" } }
```

---

## Reservation API (인증 필요)

### 예매 생성
```
POST /api/reservations
Body: { "lockToken", "gameId" }
Response 200: { "data": { "reservationId", "homeTeam", "awayTeam",
              "stadiumName", "startTime", "zoneName", "rowNum",
              "number", "price", "status", "createdAt" } }
```

### 예매 목록 조회
```
GET /api/reservations
Response 200: { "data": [ { ...ReservationResponse } ] }
```

### 예매 취소
```
DELETE /api/reservations/{reservationId}
Response 200: { "data": null }
```
