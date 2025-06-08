Welcome to the arbitrage-trading wiki!

# REST API 와 WebSocket 
## REST API 와 WebSocket 비교

항목 | REST API | WebSocket
-- | -- | --
✅ 주문 실행 속도 | 매매는 REST로만 가능 | ❌ 매매 불가 (조회용 전용)
✅ 시장정보 수신 속도 | 느릴 수 있음 (폴링 주기 필요) | 훨씬 빠름 (서버 푸시, 거의 실시간)
✅ 적합한 용도 | 주문 실행, 계좌 정보 요청 | 실시간 가격, 체결, 오더북 감시
✅ 속도 | 요청-응답 왕복 지연 있음 (ping/pong 포함) | 레이턴시 20~100ms 이내 (빠를수록 수익 ↑)

## 2. ✅ 실시간 데이터 조회: WebSocket이 월등히 빠름
항목 | REST (pull) | WebSocket (push)
-- | -- | --
가격 확인 | /ticker/price 호출 | @ticker, tickers.* 스트림
체결 감지 | /trades 반복 호출 | aggTrade, trades 스트림
오더북 감시 | /depth 호출 | depth@100ms 등
평균 지연 | 200~400ms + 요청 간격 | 10~50ms, 거의 즉시

## 우리의 전략: WebSocket + REST 병용
* WebSocket: 빠른 데이터 감지 (가격, 체결, 오더북)
* REST: 실제 주문 처리

📉 가격 변동 감지 (WebSocket) → 💰 조건 충족 시 주문 전송 (REST)
