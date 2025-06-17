## Binance vs. Bybit CCXT 핸들링 차이 정리

### 1. CCXT 객체 옵션

| 거래소     | defaultType | defaultSubType | 주요 의미                         |
| ------- | ----------- | -------------- | ----------------------------- |
| Binance | `future`    | 없음             | USDT 무기한 Futures Perpetual 로드 |
| Bybit   | `swap`      | `linear`       | USDT 무기한 Linear Swap 로드       |

> **팁:**
> Bybit에서 `future`로 설정하면 USDT Perp가 로드되지 않아 Spot 심볼로 매칭됩니다. 반드시 `swap + linear` 조합이어야 합니다.

---

### 2. 심볼 포맷 차이

| 구분      | 예시              | 비고                          |
| ------- | --------------- | --------------------------- |
| Binance | `BTC/USDT`      | 슬래시(`/`) 표준, `:USDT` 서픽스 없음 |
| Bybit   | `BTC/USDT:USDT` | `:USDT` 서픽스로 선형 스왑 표시       |

```python
# 동일 코인이라도 심볼이 다름
binance.market('BTC/USDT')   # type='future', contractType='PERPETUAL'
bybit.market('BTC/USDT:USDT')# type='swap', linear=True
```

---

### 3. 레버리지 설정 호출 방식

| 거래소     | 필수 파라미터                        | 예시 코드                                                           |
| ------- | ------------------------------ | --------------------------------------------------------------- |
| Binance | 없음                             | `binance.set_leverage(1, 'BTC/USDT')`                           |
| Bybit   | `params={'category':'linear'}` | `bybit.set_leverage(1, 'BTC/USDT:USDT', {'category':'linear'})` |

> **팁:**
> 동일한 레버리지를 다시 설정할 경우 Bybit는 `retCode 110043`을 반환합니다. 무시하려면 아래 설정 추가:
>
> ```python
> bybit.options['ignoreCodes'] = [110043]
> ```

---

### 4. 마진 모드 설정 방식

```python
# Binance
binance.set_margin_mode('ISOLATED', 'BTC/USDT')

# Bybit (category 필수)
bybit.set_margin_mode('ISOLATED', 'BTC/USDT:USDT', params={'category':'linear'})
```

---

### 5. REST API 가격/거래량 엔드포인트

| 거래소     | 엔드포인트                                | 필터              |
| ------- | ------------------------------------ | --------------- |
| Binance | `/fapi/v1/ticker/price`              | Futures Perp 전용 |
| Bybit   | `/v5/market/tickers?category=linear` | Linear Swap 전용  |

---

### 6. `convert_symbol()` 필터 차이

| 조건    | Binance                       | Bybit                 |
| ----- | ----------------------------- | --------------------- |
| 마켓 타입 | `future`                      | `swap + linear=True`  |
| 추가 필터 | `contractType == 'PERPETUAL'` | `linear=False`일 경우 제외 |

```python
# Bybit용 필터 로직 예시
if exchange.id == 'bybit' and market.get('linear') is False:
    continue
```

---

### 요약 정리

* **객체 옵션**: Binance = `future`, Bybit = `swap + linear`
* **심볼 포맷**: Bybit는 `:USDT` 붙음
* **API 호출**: Bybit는 항상 `params={'category':'linear'}` 필요
* **convert\_symbol 필터**: Bybit는 `linear=True` 필수, Spot 혼동 방지

> **팁:**
> 두 거래소 모두 `exchange.market(symbol)` 호출 시 `type`, `contractType`, `linear` 필드를 통해 올바른 마켓인지 즉시 확인할 수 있습니다. 디버깅 단계에서 적극 활용하세요.
