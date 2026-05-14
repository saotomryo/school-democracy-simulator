# 学園自治シミュレーター

AIで仮想学園の生徒の声を生成し、課題抽出、施策検討、施策結果シミュレーション、年度末レポートまでを進めるWebアプリケーションのプロトタイプです。

プレイヤーは生徒会として、1学期に1つの施策を実行します。予算、キャッシュ、生徒支持、成績、参加率などの見える指標に加えて、信頼の蓄積、分断リスク、制度疲労、長期公共性などの内部評価を持ちます。内部評価は通常は非公開で、年度末レポートで総合評価に反映されます。

![学園自治シミュレーターの画面](docs/assets/dashboard.png)

## 現在できること

- 学園状態の簡易・詳細ダッシュボード表示
- 生徒の代表発話と、収集した声の分析
- 課題候補の選択とチャットによる深掘り
- 施策案の生成、表示、チャットによる修正
- 施策実行後の指標・財務・属性メモリー反映
- 1年3学期分の進行と年度末レポート
- IndexedDBへのローカル保存
- JSONファイルでのエクスポート・インポート
- AI接続設定
- ローカル専用のCodex App Server連携

## 動作環境

- Node.js 18以上
- Python 3
- Codex CLI、Codex App Server連携を使う場合のみ
- インターネット接続、ECharts CDNを読み込むため。オフライン運用する場合はEChartsのローカル配置が必要です

このリポジトリは現時点ではビルド工程のない静的Webアプリです。`index.html`、`src/`、`data/` をHTTPサーバーで配信して動作します。

## ローカル起動

```bash
npm run dev
```

ブラウザで次を開きます。

```text
http://127.0.0.1:4173/
```

`file://` で直接 `index.html` を開くと、JSONデータやスキーマの読み込みがブラウザ制約で失敗することがあります。必ずHTTPサーバー経由で起動してください。

## プレイヤーの進行フロー

プレイヤーは生徒会として、各学期に次の流れで学園運営を進めます。

```mermaid
flowchart TD
    A["ダッシュボードで学園の状況を確認"] --> B["声の分析と確認"]
    B --> C["チャットで生徒の声や論点を深掘り"]
    C --> D["取り組む課題を決定"]
    D --> E["AIが叩き台となる施策を提示"]
    E --> F["チャットで施策をブラッシュアップ"]
    F --> G["施策を実行"]
    G --> H["施策の実行結果を確認"]
    H --> I{"3学期終了？"}
    I -- "いいえ" --> J["次の学期へ"]
    J --> A
    I -- "はい" --> K["年度末レポートを作成"]
    K --> L["年間の運営結果・指標推移・生徒の声・内部評価を振り返る"]
```

## 基本的な使い方

### 1. AI設定

`AI設定` で利用するProviderを選びます。まず動作確認する場合は `固定サンプル`、ローカルのCodexを使う場合は `Codex App Server`、外部APIを使う場合はAPIキーを入力します。

![AI設定画面](docs/assets/ai-settings.png)

### 2. 初期化とダッシュボード確認

必要に応じて `AIで初期化` を押し、学園の初期指標、生徒の声、課題候補を生成します。`ダッシュボード` では予算、キャッシュ、生徒支持、成績、参加率などの見える指標を確認します。詳細表示では季節イベント、属性別反応、内部評価の存在も確認できます。

![ダッシュボード画面](docs/assets/dashboard.png)

### 3. 声の分析

`声の分析` で代表発話、意見クラスター、階層クラスタリングを見ながら、どの声が課題候補につながっているかを確認します。

![声の分析画面](docs/assets/voices.png)

### 4. 課題設定

`課題設定` で今学期に扱う課題を選びます。候補を選ぶと、チャットで背景や優先度を深掘りできます。

![課題設定画面](docs/assets/issues.png)

### 5. 施策検討

`施策検討` で施策案を作成します。実施内容、想定効果、懸念点、メリットを受ける属性、メリットが薄い属性を見ながら、チャットで案を修正します。

![施策検討画面](docs/assets/policy.png)

### 6. 施策実行と結果確認

`施策を実行して結果を見る` を押すと、AIまたは固定サンプルが施策結果をシミュレーションし、指標、キャッシュ、属性別メモリーに反映します。`次学期へ進む` で次ターンに進み、3学期の施策実行後に年度末レポートを作成できます。

![結果画面](docs/assets/results.png)

### 7. 保存と再開

`保存` からブラウザ内保存、JSONエクスポート、JSONインポートを行えます。APIキーは保存データに含まれません。

![保存画面](docs/assets/save.png)

## AI設定

画面右上の `AI設定` からProviderを選びます。

| Provider | 用途 | APIキー |
| --- | --- | --- |
| 固定サンプル | 開発・fallback用 | 不要 |
| Codex App Server | ローカルのCodexでAI処理を行う | 不要 |
| OpenAI Responses | OpenAI Responses APIを使う | 必要 |
| OpenAI互換 Chat Completions | OpenAI互換APIをBase URL差し替えで使う | 必要 |

公開Webでは運営側APIキーを持たない前提です。ユーザーが自分のAPIキーを入力して使います。APIキーは保存ファイルには含めず、ブラウザのセッション内だけで保持します。

## Codex App Serverで使う

ローカルでCodexの認証状態を使う場合は、3つのプロセスを起動します。

1つ目のターミナルでWebアプリを起動します。

```bash
npm run dev
```

2つ目のターミナルでCodex App Serverを起動します。

```bash
npm run codex:app-server
```

3つ目のターミナルで、ブラウザから呼べるHTTPブリッジを起動します。

```bash
npm run codex:ai-bridge
```

その後、アプリの `AI設定` で次のように設定します。

```text
Provider: Codex App Server (local bridge)
Base URL: http://127.0.0.1:45124/codex-json
API Key: 空欄
```

内部的には次の流れで動きます。

```text
Web App
  -> http://127.0.0.1:45124/codex-json
  -> ws://127.0.0.1:45123
  -> Codex App Server
```

Codex App Serverはローカル専用です。公開されたWebページから、利用者のローカル `127.0.0.1` に接続できるかはブラウザ環境やセキュリティ設定に依存します。公開環境で安定して利用する場合は、OpenAI ResponsesまたはOpenAI互換Providerで利用者自身のAPIキーを入力する方式を想定してください。

詳細は [docs/local-ai.md](docs/local-ai.md) も参照してください。

## 保存とインポート

保存画面では以下を扱います。

- ブラウザ内保存: IndexedDBに現在の進行状態を保存
- JSONエクスポート: 進行状態をファイルとして保存
- JSONインポート: エクスポートしたファイルから再開

保存データには、指標、指標推移、施策結果、メモリー、代表発話、チャット履歴、年度末レポートを含みます。APIキーは含みません。

基本方針として、Webにアクセスした初期状態では新規開始します。前回状態を使う場合は、保存画面から復元またはインポートしてください。

## 開発用コマンド

```bash
npm run dev
npm run check
npm run codex:app-server
npm run codex:ai-bridge
```

`npm run check` は `src/app.js` の構文チェックを行います。

## ディレクトリ構成

```text
.
├── index.html
├── package.json
├── data/
│   ├── scenarios/school/dashboard.json
│   └── schemas/
├── docs/
├── src/
│   ├── app.js
│   └── styles.css
└── tools/
    └── codex-ai-bridge.mjs
```

## 関連ドキュメント

- [docs/school-simulator-requirements.md](docs/school-simulator-requirements.md)
- [docs/screen-draft.md](docs/screen-draft.md)
- [docs/development-plan.md](docs/development-plan.md)
- [docs/local-ai.md](docs/local-ai.md)

## 注意

現在はプロトタイプ段階です。AI出力はJSON Schemaで検証しますが、教育・政策判断の正解を提供するものではありません。表示される生徒、属性、指標、施策結果は仮想データです。

## ライセンス

MIT Licenseです。利用・改変・再配布に制限は設けませんが、著作権表示とライセンス表示は保持してください。
