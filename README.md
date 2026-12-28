# DAY BY DAY
2027年の生活ルーティーン記録アプリ。外部ライブラリなし。個人の記録は localStorage のみに保存。

## GitHub Pages
1. GitHubで新規リポジトリ（例 `day-by-day`）を作る。無料プランでPagesを使う場合は公開リポジトリを選ぶ。公開されるのはアプリのコード・アイコンで、日々の記録はアップロードしない。
2. ZIPを展開し、`index.html`、`manifest.webmanifest`、`sw.js`、3枚のアイコンをリポジトリのルートにアップロードする。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main / (root) → Save。
4. Pagesに表示される公開URLをiPhoneのSafariで開く。共有 → ホーム画面に追加 → Webアプリとして開く → 追加。
5. ホーム画面のアイコンから起動。初回はオンラインで開き、オフライン動作を確認。

## iPhone連携
- 20時通知：リマインダーで毎日20:00の繰り返し通知を作成（HTMLからOSへの定時通知はできない）。
- スクリーンタイム：ショートカットを `DAY BY DAY Screen Time` という名前で作成し、URL `prefs:root=SCREEN_TIME` → URLを開く。アプリ内の確認リンクから呼び出す。設定URLは非公開仕様のため端末・OSによって動作しない場合は手動確認。
- 保存場所は閲覧環境ごとに異なる。旧版や別ブラウザから移行するときはバックアップJSONを出力→新しいアプリで復元。
- 祝日自動判定は2026年と2027年。以降は土日判定・手動切替。
- 活動距離は1km刻み、達成／非達成は手動で独立して記録する。
