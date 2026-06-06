# AGENTS.md — ザクログ 開発ハーネス

このファイルは、人間とAIエージェントがこのリポジトリで作業するための**単一の真実源**。作業を始める前に必ず読む。詳細は `docs/` にリンクする（本ファイルは肥大化させない）。

---

## 1. プロジェクト概要

ザクログは「ブラックサンダーを食べる＝立ち止まって振り返るスイッチ」にするSW×HWデバイス。
食べた瞬間をHWが検知 → macOSアプリが直前の作業ログを集約 → AIが**やった作業／次タスク／詰まり／改善アクション**を生成 → 本人に**プッシュ提示（読むだけ）**。

- **書かせない・作業させない**が鉄則。入力を求める場合のみ音声入力。
- 検知は**重量1点**（Arduino Uno + HX711）に絞る。
- 仕様・背景: [`docs/01_spec.md`](docs/01_spec.md)

---

## 2. リポジトリマップ

| パス | 役割 | 主言語 |
|---|---|---|
| `docs/` | 仕様・設計（**コードの前に更新する**） | Markdown |
| `hardware/firmware/zakulog_sensor/` | Arduino Uno スケッチ。ロードセル読取→閾値→`EAT\n`送信 | C++ (Arduino) |
| `app/` | macOSアプリ（メニューバー常駐、シリアル受信→収集→AI→提示） | Swift / SwiftUI |

各ディレクトリの詳細はそのディレクトリの `README.md`（または docs）を参照。

---

## 3. フィードバックループ（コマンド）

エージェントは**変更ごとに該当ループを回して検証する**。緑になるまで完了としない。

### ファームウェア（Arduino Uno）
```bash
# arduino-cli 前提。ボードFQBN: arduino:avr:uno
arduino-cli compile --fqbn arduino:avr:uno hardware/firmware/zakulog_sensor
arduino-cli upload  --fqbn arduino:avr:uno -p <PORT> hardware/firmware/zakulog_sensor
arduino-cli monitor -p <PORT> -c baudrate=115200   # EAT/重量値の確認
```
> `<PORT>` は `arduino-cli board list` で確認（例 `/dev/cu.usbmodem*`）。

### macOSアプリ（Swift）
```bash
cd app
swift build            # ビルド
swift test             # ユニットテスト（収集ロジック・詰まり検出は純関数で書きテスト可能に）
swift run              # 起動
```
> Xcodeプロジェクトを使う場合は `xcodebuild -scheme ZakuLog build` も可。

### ドキュメント
- 仕様を変えたら `docs/01_spec.md` を**先に**更新し、コードを追従させる。

---

## 4. 開発ワークフロー（フェーズゲート）

1. **仕様確定** → `docs/01_spec.md` をユーザーと合意してから実装に入る。
2. **UIデザイン確定** → pencil MCP で作成し `docs/05_ui-design.md` に反映。
3. **実装** → 細い1本（食べる→検知→提示）を最優先で通す。横に広げるのは後。

タスクは TaskCreate/TaskUpdate で管理。1タスク完了ごとに即 `completed` にする（バッチしない）。

---

## 5. 規約

- **言語**: ドキュメント・コミットメッセージ・コードコメントは日本語可。識別子は英語。
- **コミット**: 小さく・1論理変更1コミット。「なぜ」を書く。`docs:` `fw:` `app:` などのプレフィックス。
- **収集ロジックと詰まり検出は純関数**に切り出し、入力ログ→出力JSONの形でテストする。
- **AI出力はJSON構造化**（`{summary, next_task, stuck_points[], improvements[]}`）。スキーマは `docs/01_spec.md` に定義。
- 秘密情報（トークン・社内URL）はコミットしない。`.gitignore` を信頼しつつ `git add <file>` で明示追加する。

---

## 6. ガードレール（やってはいけない）

- ❌ **ユーザーにテキストを書かせるUIを作らない**（思想の核）。入力は音声のみ・任意。
- ❌ **MVPでTCC権限（Screen Recording / Full Disk Access / Accessibility）に依存しない**。デモで権限ダイアログに詰まる。収集はティアA（git/コマンド履歴/Claude Codeログ/アクティブアプリ＝権限ゼロ）に絞る。ティアB/Cは連携設定画面からのオプトインで後付け。
- ❌ **収集データを無断で外部送信しない**。既定はローカルAI(Ollama)。クラウド送信時はマスキング必須。
- ❌ 検知の閾値判定をmacOS側に持たない。HW側（Arduino）で判定し、macOSには確定イベントだけ送る。
- ❌ `git push --force` / `reset --hard` 等の破壊的操作、`--no-verify` は明示許可なしに行わない。

---

## 7. Definition of Done

- [ ] 該当フィードバックループ（compile / build / test）が緑。
- [ ] 仕様(`docs/01_spec.md`)と実装が一致している。
- [ ] 新しい収集・検出ロジックには純関数テストがある。
- [ ] プライバシー・権限のガードレール（§6）に違反していない。
- [ ] デモ導線（食べる→検知→提示）を壊していない。

---

## 8. 既知の前提・リスク

- 「食べる＝振り返りを促す」は独自仮説（学術的直接エビデンスなし）。主張は「実行率を上げる／再開を速くする」に置く。
- ロードセル21g検知は誤検知対策（キャリブレーション・閾値・デバウンス）が要る。
- 「詰まり」自動検出はヒューリスティクスで誤検出しうる。断定せず「〜のように見える」と提示する。
- 期限はハッカソン本番（2日）。細い1本を最優先、横展開は時間が許す範囲。
