# muse-relay

Muse のスペース内に置いたリンクから、サイドチャットやスペースへ飛ぶための中継ページです。

## なぜ要るか

スペースは埋め込みフレームで表示されるため、スペース内の `hatch://` リンクは反応しません。
https のリンクは枠の外（アプリ内ブラウザ）で開き、そこでは `hatch://` が発火します。
そこで、リンク先をこのページにしておき、ここから `hatch://` へ自動ジャンプさせます。

## 使い方

GitHub Pages で公開した URL に、クエリパラメータを付けて使います。

- チャットを開く: `https://sapphiree300m-dot.github.io/muse-relay/?t=<チャットのUUID>`
- スペースを開く: `https://sapphiree300m-dot.github.io/muse-relay/?s=<スペースのスラッグ>`

パラメータは形式を検証し、不正な値のときはアプリのホームへ飛ばします。
ページ自体に UUID やスラッグは含まれていません。

## 仕様

- 端末で飛び先を切り替えます。スマホ（iPhone / iPad / Android）では `hatch://thread/<UUID>` / `hatch://s/<スラッグ>`、PC では Web版の `https://muse.ai/thread/<UUID>` / `https://muse.ai/s/<スラッグ>` へ飛びます（`hatch://` は PC のブラウザでは開けないため）。
- 0.6 秒後に自動ジャンプ。自動で開かない場合のためにボタンも置いてあります。
- 静的ファイル1枚のみ。データ収集はしません（noindex 指定つき）。
