# PlayDrop Studio

AIプロンプトでブラウザゲームを作り、遊び、URLで共有できる静的Webサイトです。

## できること

- Home：プリセットゲームと保存した自作ゲームを一覧表示
- Create：OpenAI APIを使って単一HTMLゲームを生成
- Play：ゲームをiframe内で実行
- Share：ゲームデータをURLの `#game=` に圧縮して共有
- ブラウザ内に自作ゲームとAPIキーを保存

## 公開方法（GitHub Pages）

1. GitHubにログインし、新しいリポジトリを作成します。
2. リポジトリ名を `playdrop-studio` などにします。
3. Publicを選び、リポジトリを作成します。
4. **Add file → Upload files** を選びます。
5. このフォルダ内の `index.html`、`README.md`、`.nojekyll` をアップロードします。
6. **Commit changes** を押します。
7. リポジトリの **Settings → Pages** を開きます。
8. **Build and deployment** の **Source** を `Deploy from a branch` にします。
9. **Branch** を `main`、フォルダを `/(root)` にして **Save** を押します。
10. 数分待つと、同じPages画面に公開URLが表示されます。

通常のURL形式は `https://あなたのGitHubユーザー名.github.io/playdrop-studio/` です。
実際に表示されるURLを使ってください。

## AI生成について

AI生成機能はブラウザからOpenAI APIへ直接リクエストします。利用には有効なAPIキーとAPI利用枠が必要です。API料金が発生する場合があります。

**重要：** GitHub Pagesは静的ホスティングです。APIキーを入力して使う方式は、利用者自身のブラウザからキーを送信する方式です。キーを公開リポジトリのファイルに書き込まないでください。共有URLにもAPIキーは含まれません。共有URLはゲームHTMLを含むため、長いゲームではURL制限に達する場合があります。

## 保存データについて

自作ゲームとAPIキーは各ユーザーのブラウザの `localStorage` に保存されます。GitHubや別端末へ自動同期されません。端末を変える場合は共有URLを利用してください。

## ファイル構成

- `index.html`：サイト本体
- `README.md`：この説明
- `公開手順.md`：初心者向け公開ガイド
- `.nojekyll`：GitHub PagesのJekyll処理を無効化
