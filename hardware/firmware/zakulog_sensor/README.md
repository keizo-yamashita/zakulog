# zakulog_sensor（Arduino Uno ファームウェア）

ロードセル＋HX711で重量を読み、21g減を閾値判定して `EAT` をUSBシリアル送信する。

- 仕様: [`../../../docs/04_hardware.md`](../../../docs/04_hardware.md)
- ボード: `arduino:avr:uno` / ボーレート 115200

実装フェーズで `zakulog_sensor.ino` を追加する。

```bash
arduino-cli compile --fqbn arduino:avr:uno .
arduino-cli upload  --fqbn arduino:avr:uno -p <PORT> .
arduino-cli monitor -p <PORT> -c baudrate=115200
```
