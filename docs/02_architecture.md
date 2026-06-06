# 02. システムアーキテクチャ

```mermaid
flowchart TB
    subgraph HW["ハードウェア（検知）"]
        LC["ロードセル＋HX711"] --> UNO["Arduino Uno<br/>21g減を閾値判定・デバウンス"]
    end
    subgraph APP["macOSアプリ（Swift / メニューバー常駐）"]
        SER["シリアル受信<br/>/dev/cu.usbmodem* @115200"]
        subgraph COL["コレクタ層（プラガブル）"]
            C1["git / コマンド履歴"]
            C2["Claude Codeログ / アクティブアプリ"]
            C3["(任意) 画面OCR / ブラウザ / Slack / GitHub"]
        end
        STUCK["詰まり検出エンジン<br/>(ヒューリスティクス)"]
        LLM["AI生成<br/>Ollama / Claude haiku → JSON"]
        PUSH["プッシュ配信<br/>ポップアップ / アプリ内 / Slack"]
        VOICE["(任意) 音声フィードバック"]
        STORE["蓄積 Markdown + JSONL"]
        SETUP["連携設定画面"]
    end

    UNO -->|USB 'EAT'| SER
    SER --> COL --> STUCK --> LLM --> PUSH --> STORE
    VOICE -.訂正.-> STORE
    SETUP -.有効化/権限.-> COL

    style UNO fill:#2b2a26,color:#fff,stroke:#ffcc00
    style PUSH fill:#fff8e1,color:#1a1a1a,stroke:#ffcc00,stroke-width:2px
    style STORE fill:#2b2a26,color:#fff,stroke:#ffcc00
```

## レイヤと責務

| レイヤ | 責務 | 備考 |
|---|---|---|
| HW（Arduino） | 重量読取・閾値判定・イベント送信 | 判定はここで完結。macOSは確定イベントだけ受ける |
| シリアル受信 | ポート接続/再接続・行パース | 抜き差し耐性 |
| コレクタ層 | データソースを共通I/Fで収集 | `collect(since:) -> [Event]`、プラグイン式 |
| 詰まり検出 | ログから詰まりシグナル推定 | 純関数（テスト可能） |
| AI生成 | 4要素JSON生成 | Ollama/Claude切替 |
| 配信 | ポップアップ/アプリ内/Slack | 主＝ポップアップ |
| 蓄積 | 履歴・週次集計 | Markdown+JSONL |
| 設定 | コネクタ/権限/プライバシー | 連携設定画面 |

## データフロー（食べた1回）
1. Arduinoが`EAT,<delta>,<ts>`を送信。
2. アプリが「作業ブロック」の開始時刻を決定（前回イベント以降 or 直近N分）。
3. コレクタが各ソースから期間内Eventを集約。
4. 詰まり検出が`stuck_points`候補を付与。
5. AIが4要素JSONを生成。
6. ポップアップ提示 → 蓄積。任意で音声訂正。

## テスト戦略
- コレクタ・詰まり検出は**純関数**にして、固定ログ→期待JSONでユニットテスト。
- AI生成はスキーマ検証（必須キー・型）でガード。
- HWはシリアルのモック（`EAT`文字列流し込み）でアプリ側を単体検証。
