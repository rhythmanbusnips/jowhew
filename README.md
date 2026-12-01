> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# 🪰 FlyTrader — biomimetic trading agent

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)

**FlyTrader** is an innovative trading agent built on a biomimetic model of the spiking neural network of the mushroom body of the fruit fly *Drosophila melanogaster*. The project models sensory processing of the market and associative learning via dopaminergic reward prediction error (RPE) signals, and compares two strategies: **FlyA** (pure reinforcement) and **FlyB** (with a punishment peptide).

---

## 🏗 Architecture

```
[ Market data (OHLCV) ]
            │
            ▼
   [ Feature Encoder ] ──(Rate Coding)──► [ Sensory neurons (64) ]
                                                   │
                                           (Fixed Projections)
                                                   ▼
                                        [ Kenyon Cells (KC, 256) ]
                                                   │
                                          (Plastic Synapses)
                                                   ▼
                                          [ MBON neurons (16) ]
                                                   │
                                           (Linear Readout)
                                                   ▼
               ┌───────────────────────────────────┴───────────────────────────────────┐
               ▼                                                                       ▼
     [ Trading decision ]                                                    [ Dopamine RPE system ]
     (HOLD / BUY / SELL)                                                     (PAM / PPL1 neurons)
               │                                                                       │
               ▼                                                                       ▼
     [ Paper Trader P&L ] ───────────────────────────────────────────► [ Update KC→MBON weights ]
```

---

## Biological basis

- **Kenyon Cells (KC):** A sparse-coding representation (~top-20 of 256 active neurons) that acts as a nonlinear classifier of market patterns.
- **MBON (Mushroom Body Output Neurons):** Feature integrators that generate the signal for making trading decisions.
- **Dopamine system (DA / RPE):** An analog of PAM (reward) and PPL1 (punishment) neurons. KC→MBON synapses are plastic and are trained by a Hebbian rule modulated by reward prediction error (RPE).
- **FlyA vs FlyB:** 
  - **FlyA:** Learns only from positive reinforcement (reward).
  - **FlyB:** Actively punished on negative RPE (the punishment peptide suppresses the synapses of erroneous actions), demonstrating biological risk regulation.

---

## Installation

Clone the repository and install the dependencies:

```bash
pip install -r requirements.txt
```

> **⚠️ macOS note:** On macOS, the default Python may emit a `NotOpenSSLWarning` when downloading data — this is not a bug in the project but a peculiarity of the system Python build. Ignore it or use `python3` from Homebrew.

---

## Data

The project expects CSV files with historical OHLCV data in the `data/` folder:
Column format: `timestamp,open,high,low,close,volume`.

You can download real data from Binance using the built-in script:
```bash
python scripts/download_data.py --symbol BTCUSDT --interval 1h --limit 1000
```

---

## Запуск

Запуск симуляции и сравнения двух мух (FlyA и FlyB):

```bash
python main.py
```

При запуске автоматически поднимается фоновый Flask-сервер для приема вебхуков от TradingView по адресу `http://0.0.0.0:5001/webhook`.

---

## Интеграция с TradingView

1. Откройте TradingView и добавьте скрипт из файла `pinescript/fly_signal.pine` в ваш график.
2. Настройте параметры индикатора (Fast/Slow EMA, RSI) и укажите `secretKey` (`flytrader_secret_2026`).
3. Создайте оповещение (*Alert*) в TradingView на срабатывание сигнала индикатора.
4. В поле **Webhook URL** укажите адрес вашего сервера: `http://<YOUR_SERVER_IP>:5001/webhook`.
5. В теле оповещения (Message) индикатор автоматически формирует JSON-пейлоад с действием (`BUY`/`SELL`), ценой и секретным ключом.

> **Примечание для macOS:** порт 5001 выбран, потому что 5000 занят системной службой AirPlay Receiver. Если и 5001 занят — смените в `tradingview_server.py` и `main.py`.

---

## Веб-дашборд

При запуске проекта автоматически поднимается веб-интерфейс (дашборд) по адресу `http://localhost:5001`. На нем в реальном времени отображаются:
- Текущий капитал портфеля и уровень дофамина (DA).
- Таблица входящих вебхук-сигналов от TradingView.
- Телеметрия спайковой нейросети мозга мухи (Kenyon Cells и MBON).

---

## Результаты

### BTCUSDT (Binance, 1h, 1000 свечей)
FlyA: +11.54%, WinRate 55.6%, сделок 169 (Побед 94, Поражений 75), Пик: $117.20
FlyB: +11.64%, WinRate 56.0%, сделок 168 (Побед 94, Поражений 74), Пик: $118.10

### Известные ограничения

**XAUUSD не поддаётся текущей архитектуре.** В тестах на 5000 часовых свечей (Twelve Data) муха показала отрицательную доходность (-8.5%). Причина: золото демонстрирует устойчивые многомесячные тренды, а спайковый агент с оконным z-score и обучением с нуля торгует контртрендово. Для золота нужна отдельная архитектура с momentum-логикой, trend-following стратегией и учётом макроэкономического контекста. Текущий проект сфокусирован только на BTC.

### Данные

Данные BTC скачиваются через скрипт:
    python scripts/download_data.py --symbol BTCUSDT --interval 1h --limit 1000

---

## Что дальше

- **Расширение на другие активы:** поддержка XAUUSD (золото), EURUSD, индексов — с адаптацией Feature Encoder под разные волатильности и режимы рынка.
- Интеграция вебхуков реального времени в торговый цикл агента.
- Подключение реального брокера (например, Binance Futures API / Alpaca).
- Внедрение полноценной STDP (Spike-Timing-Dependent Plasticity) для синапсов KC→MBON.

---

## Лицензия

Этот проект распространяется под лицензией MIT — см. файл [LICENSE](LICENSE).
Свободно используйте, форкайте и модифицируйте с указанием авторства.


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
