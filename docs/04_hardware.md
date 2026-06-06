# 04. ハードウェア（検知デバイス）

## 構成
- **Arduino Uno**（USBでmacOSに接続）
- **ロードセル**（バー型, 1〜5kg）＋ **HX711**（24bit ADC モジュール）
- ブレッドボード＋ジャンパ
- トレイ（ブラックサンダーを載せる台）

## 配線（HX711 ↔ Arduino Uno）
| HX711 | Arduino Uno |
|---|---|
| VCC | 5V |
| GND | GND |
| DT (DOUT) | D3 |
| SCK | D2 |

ロードセル（4線）→ HX711 の E+/E-/A+/A- へ。一般的な配線：
| ロードセル線 | HX711 |
|---|---|
| 赤 (E+) | E+ |
| 黒 (E-) | E- |
| 白 (A-) | A- |
| 緑 (A+) | A+ |

> 配色はロードセルの製品により異なる。データシートで要確認。

## ファームウェア仕様
- ライブラリ: `HX711`（bogde/HX711 など、`arduino-cli lib install "HX711 Arduino Library"`）
- 起動時に風袋引き（tare）→ `READY` 送信。
- ループでロードセルを読み、移動平均で平滑化。
- **食べた判定**: 「直近の安定重量」から **減少量が閾値（≈21g, 許容幅±数g）** を超え、その後 **一定時間（デバウンス）値が安定** したら `EAT,<delta>,<ts>` を送信。
- デモ用に現在重量を `W,<grams>` で定期送信（例 5Hz）。
- macOSから `TARE\n` を受けたら再較正。

### シリアルプロトコル（再掲・正典は 01_spec.md §3）
| メッセージ | 意味 |
|---|---|
| `READY` | 起動・較正完了 |
| `W,<grams>` | 現在重量ストリーム |
| `EAT,<delta_g>,<ts_ms>` | 食べた確定イベント |
| `TARE` | 再較正通知 |

ボーレート: **115200 bps**。

## BOM（買い物・手持ち確認）
| 品 | 状態 | 概算 |
|---|---|--:|
| Arduino Uno | 手持ちあり | — |
| ロードセル（1〜5kg バー型） | 要確認 | 数百円〜 |
| HX711 モジュール | 要確認 | 350円前後 |
| ブレッドボード・ジャンパ | 手持ちあり | — |
| トレイ／台 | 要調達 | — |

> ロードセル＋HX711が未入手なら、秋月「AE-HX711-SIP」＋バー型ロードセル、または半田付け回避の組立済みキットでも可。調達中。

## キャリブレーション手順
1. 何も載せない状態で tare（ゼロ点）。
2. 既知重量（例: ブラックサンダー1個=21g、または分銅）を載せて係数を算出。
3. 係数をスケッチ定数 or EEPROMに保存。

## 検証（フィードバックループ）
```bash
arduino-cli compile --fqbn arduino:avr:uno hardware/firmware/zakulog_sensor
arduino-cli upload  --fqbn arduino:avr:uno -p <PORT> hardware/firmware/zakulog_sensor
arduino-cli monitor -p <PORT> -c baudrate=115200
# トレイから1個取って EAT が飛ぶか確認
```
