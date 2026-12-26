# Claude Translate

英語と日本語を相互に翻訳する、自分の PC で動かす Web アプリです。翻訳には Claude API を使います。

A small web app that runs on your own machine and translates between English and Japanese with the Claude API. The UI and this README are in Japanese.

![英語の文章を日本語に翻訳した画面](docs/screenshot.png)

## 特徴

- 入力した文章が英語か日本語かを自動で判定し、もう一方の言語に翻訳します。
- 訳文は生成されたところから順に表示し、文字数と経過時間も出します。
- 改行や箇条書きなどの書式を保ちます。
- 質問や指示を含む文章も、答えたり従ったりせずに翻訳するよう Claude に指示しています。
- ビルドは不要です。直接使う依存パッケージは Express と Anthropic SDK の 2 つだけです。

## 必要なもの

- Node.js 22 以降
- [Yarn](https://classic.yarnpkg.com/) 1.x
- Claude API の API キー（[作り方](https://platform.claude.com/docs/en/get-api-key)）

翻訳するたびに、API の利用料が使った分だけかかります（[料金表](https://platform.claude.com/docs/en/about-claude/pricing)）。

## 使い方

1. リポジトリを取得して、依存パッケージを入れます。

   ```bash
   git clone https://github.com/shoya140/claude-translate.git
   cd claude-translate
   yarn install
   ```

2. 設定ファイルを作り、`ANTHROPIC_API_KEY=` の後ろに API キーを書きます。

   ```bash
   cp .env.example .env
   ```

3. 起動します。

   ```bash
   yarn start
   ```

4. <http://localhost:3000> を開き、文章を入力して Translate ボタンを押します。⌘ + Enter か Ctrl + Enter でも翻訳できます。

## 設定

`.env` に書きます。変更したら `yarn start` をやり直してください。

| 変数 | 既定値 | 説明 |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | （必須） | Claude API の API キー |
| `TRANSLATE_MODEL` | `claude-opus-5-6` | 翻訳に使う[モデル](https://platform.claude.com/docs/en/models/overview)の ID |
| `TRANSLATE_EFFORT` | `medium` | Claude がかける手間の度合い（[effort](https://platform.claude.com/docs/en/build-with-claude/effort)）。`low`、`medium`、`high`、`xhigh`、`max` の順に、時間と費用がかかりやすくなります |
| `PORT` | `3000` | 待ち受けるポート番号 |

- 速さや安さを優先するなら、`TRANSLATE_MODEL=claude-haiku-5-5` や `TRANSLATE_EFFORT=low` を試してください。
- effort に対応していないモデル（Claude Haiku 4.5 など）は使えません。
- シェルに同じ名前の環境変数があると、`.env` の値より優先されます。

## 仕組み

- `public/index.html`: 画面です。言語の判定もここで行います。かなと漢字の数が英単語の数の 2 倍を超えると日本語、それ以外は英語とみなします。
- `server.js`: 画面を配信し、`POST /api/translate` で受け取った文章を Claude API に渡します。訳文は 1 行に 1 つの JSON（NDJSON）で順に返します。

起動時に、指定されたモデルを Models API で確認します。モデルの ID や API キーが間違っていれば、そこで終了します。モデルが [server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback)（ベータ版）に対応していれば有効にし、安全上の理由で翻訳が断られたときに別のモデルが引き継げるようにします。

## 注意

- 認証の仕組みはありません。`127.0.0.1` だけで待ち受けるので、ほかの端末からは開けません。悪意のある Web ページに API キーを使われないよう、`localhost` と `127.0.0.1` 以外のホスト名で届いたリクエストも 403 で断ります。
- トンネルやリバースプロキシで外部に公開しないでください。Host ヘッダーを `localhost` に書き換える設定だと、開いた人が誰でもあなたの API キーで翻訳できてしまいます。
- 入力した文章は Claude API に送られます。このアプリ自体は、入力も訳文も保存しません。
- 既定の Claude Opus 5.6 は、Anthropic 側で 30 日間のデータ保持が必要なモデルです（[API とデータ保持](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)）。機密の文章を翻訳する前に確認してください。
- 一度に送れる文章は約 1 MB までです。出力は Claude の思考の分も含めて 64,000 トークンまでで、超えると訳文が途中で切れ、その旨を表示します。
- 個人が作ったもので、Anthropic の公式プロジェクトではありません。

## ライセンス

[MIT License](LICENSE)
