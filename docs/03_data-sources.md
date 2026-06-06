# 03. 収集するデータ源（ティアA/B/C）

エンジニアの作業はほぼPC上にある。取得手段・権限・価値で整理し、**MVPはティアA（権限ゼロ）に絞る**。ティアB/Cは連携設定画面からオプトインで後付け。

## ティアA：権限ほぼゼロ（MVPの核）
| ソース | 取得方法 | 権限 | 価値 |
|---|---|---|:--:|
| git履歴（全リポ） | `git log --since --stat` / `git diff` / reflog | なし | ★★★ |
| zsh/bashコマンド履歴 | `~/.zsh_history`（`EXTENDED_HISTORY`で時刻付） | なし | ★★★ |
| **Claude Codeログ** | `~/.claude/projects/**/*.jsonl` | なし | ★★★ |
| アクティブアプリ名 | `osascript`（frontmost process） | なし | ★★ |
| 最近編集ファイル | `mdfind` / FSEvents | なし | ★★ |

> ⭐ **穴場＝Claude Codeのローカルログ**。「何をAIに聞き／どこで詰まり／どう判断したか」が時系列で残る＝振り返りの一次データとして最高品質。権限不要・ローカル完結。Cursorも `state.vscdb`(SQLite) にチャットを持つ。

### 各ソースの実装メモ
- **git**: ホームや作業ディレクトリ配下のリポを列挙し、各リポで期間指定ログ。著者フィルタは任意。
- **zsh履歴**: `setopt EXTENDED_HISTORY` 前提で `: <epoch>:<dur>;<cmd>` 形式をパース。未設定だと時刻が無い点に注意。
- **Claude Codeログ**: JSONLを行ごとにパース。ユーザー発話・ツール使用・ファイルパス・エラーを抽出。同一トピックの再質問＝詰まりシグナル。
- **アクティブアプリ**: バックグラウンドでサンプリングし、滞在時間を集計（どのアプリにどれだけ居たか）。ウィンドウタイトルはAccessibility権限が要るのでMVPでは取らない。

## ティアB：TCC権限が要る（オプトイン）
| ソース | 取得方法 | 権限 | 価値 |
|---|---|---|:--:|
| 画面定期キャプチャ＋OCR | ScreenCaptureKit＋Vision(`VNRecognizeText`)ローカルOCR | Screen Recording | ★★★ |
| ウィンドウタイトル/URL | Accessibility API | Accessibility | ★★ |
| Safari/Chrome履歴 | `History.db`(SQLite)直読み | Full Disk Access | ★★ |
| アプリ使用時間 | `knowledgeC.db` | Full Disk Access | ★★ |
| カレンダー予定 | EventKit | Calendar | ★★ |
| メール | Apple Mail `*.emlx` / Gmail API | FDA / OAuth | ★ |

> 画面キャプチャは価値最大だが常時録画はプライバシー・容量・権限の三重苦。定期キャプチャ＋ローカルOCR＋直近Nフレームのみ保持が現実解。FDAはプログラム付与不可＝System Settingsへ手動誘導。

## ティアC：外部OAuth API（クラウド送信前提）
| ソース | 取得方法 | 認証 | 価値 |
|---|---|---|:--:|
| GitHub（PR/レビュー/Issue） | REST/GraphQL / `gh` | OAuth/PAT | ★★★ |
| Slack履歴 | Web API `conversations.history` | OAuth | ★★ |
| Google Calendar / Gmail | 各API | OAuth | ★★ |
| Notion / Linear / Jira | 各API | OAuth/Token | ★★ |

## 共通インターフェース
```
protocol Collector {
    var id: String { get }          // "git", "zsh", "claude-code", ...
    var tier: Tier { get }          // A / B / C
    func isAvailable() -> Bool      // 権限/接続状態
    func collect(since: Date) -> [Event]
}

struct Event {
    let source: String
    let timestamp: Date
    let kind: String                // "commit", "command", "ai-turn", "app-focus", ...
    let summary: String
    let detail: [String: Any]       // 元データ（ファイルパス・差分・エラー等）
}
```
