# README・SEOと公開設定

## 公開URLと生成物

移行先の公開URLは`https://perfectsync.utage.studio/`。旧公開URLは`https://perfectsync.utage.games/`。新ドメインをPages・DNSへ追加済み。旧ホストから新ホストへの301転送を設定済み。公開URLのメタ情報は新ドメインで生成する。`https://perfectsync-attacher.pages.dev/`もユーザーにより公開済み。日英READMEと、モデルを含まない待機画面の例を用意する。

本番ビルドでは次の静的ページを生成する。画面は共通で、言語ごとの初期HTML・title・descriptionを翻訳する。

| URL | 表示 |
| --- | --- |
| `/` | 初期HTMLは日本語。起動後は保存済み選択またはブラウザー設定を使用 |
| `/ja/` | 日本語 |
| `/en/` | 英語 |
| `/ko/` | 韓国語 |
| `/zh-Hant/` | 繁体字中国語 |
| `/zh-Hans/` | 簡体字中国語 |

言語別URLは保存済み選択やブラウザー設定より優先する。言語切替は履歴に言語別URLを追加し、モデル・Worker・スライダー値を維持する。「戻る」「進む」でも表示を切り替える。

各ページに自己参照のcanonical、5言語相互のhreflang、ルートを指すx-defaultを設定する。OGPはtitle・description・URL・localeと1200×630の共有画像、X向けはsummary_large_imageを設定する。画像は独自の文字・図形だけで、モデルや第三者の画像を含まない。

`robots.txt`と6URLの`sitemap.xml`を生成する。トップレベルの`404.html`を配置し、Cloudflare Pagesで不明なURLをアプリへフォールバックさせない。言語別ページは各ディレクトリーの`index.html`として出力し、Cloudflare Pagesの通常の静的配信を利用する。

## ビルド・配信設定

Node.jsは`.node-version`に指定した26.12.1を使用する。本番・プレビューの`NODE_VERSION`との整合確認と更新手順は[Node.jsの運用](node-runtime.md)を参照。

Cloudflare Pagesのビルドコマンドは`npm run build`、出力先は`dist`、本番ブランチは`master`を想定する。カスタムドメインとして`perfectsync.utage.studio`を追加する。ユーザーによる公開後、両ドメインのHTTP 200とCSP・Referrer-Policy・nosniffを確認した。GTMは既存の`GTM_ID`設定を維持する。

公開URLの既定値は`config/site.js`で管理する。別ドメインで公開する場合は、ファイルを変更するかビルド環境の`SITE_URL`で上書きする。HTTPSのoriginのみを受け付け、パス・認証情報・query・fragmentを含む値ではビルドを停止する。環境変数全体をブラウザーへ公開する仕組みは追加しない。

```sh
npm run build
# 別ドメインへのビルド
SITE_URL=https://your-domain.example npm run build
# 公開URLを使用しない検証ビルド
SITE_URL='' npm run build
```

公開URLが空のビルドはnoindexと`Disallow: /`を設定し、canonical・hreflang・サイトマップを生成しない。開発サーバーのHTMLにもnoindexを設定する。

Cloudflareが`CF_PAGES_BRANCH`を設定し、その値が`master`以外なら、URLの設定があってもnoindexと`Disallow: /`を設定し、サイトマップを生成しない。本番ブランチを変更する場合は`vite.config.js`の判定も変更する。ローカルの通常ビルドは本番向けとなるため、検索対象外の外部検証環境へ配置する場合は上記の検証ビルドを使用する。

本番の公開後、実URLのレスポンス・言語別HTML・canonical・hreflang・共有画像・robots.txt・sitemap.xml・不明URLの404を確認する。CloudflareのHTTPS・CSP等の配信ヘッダーは本番レスポンスで確認する。Search Consoleを利用する場合はドメインを確認し、サイトマップを登録する。検索順位・インデックス登録やSNSの画像反映は保証しない。

## 保守と検証

`tools/seo.mjs`が初期HTMLの翻訳とメタ情報生成を担当する。`data-i18n`対象は子要素を含まない文言用要素にし、子要素がある場合は専用spanへ分ける。本文の翻訳はアプリと同じ辞書を使う。

`assets/og.svg`を編集し、`node tools/generate-og.mjs`で`public/og.png`を更新できる。ローカルChromeが必要で、`PLAYWRIGHT_CHROME_PATH`で実行ファイルを指定できる。

単体検証はURL制限、5言語の初期HTML・canonical・hreflang、サイトマップ、検索対象外ビルドと404生成を確認する。Chrome操作検証はJavaScript実行前の翻訳HTML、URLの優先順位、言語切替・戻る操作と調整値の保持を含む。通常・URLなし・Cloudflare開発ブランチの本番ビルドも確認する。公開後、両ドメインのHTTP応答と配信ヘッダーを読み取り確認した。GTM対応の配信後は、設定に応じた新しいヘッダーと実コンテナーの通信を確認する。

## 参照した公式資料

- [Google：多言語・多地域サイトの管理](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)
- [Google：言語別ページとhreflang](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Cloudflare Pages：静的ページ・URL・404配信](https://developers.cloudflare.com/pages/configuration/serving-pages/)
- [Vite：HTML変換とプラグインAPI](https://vite.dev/guide/api-plugin.html)

## お問い合わせフォーム

ルートと5言語の初期HTMLに、言語に対応するフォームのリンクを生成する。`config/contact.js`をブラウザーとHTML生成で共有し、productは`PerfectSync Attacher`、versionはpackage.jsonから取得する。HTML属性内の`&`は`&amp;`へエスケープする。日英READMEのリンクはproductのみを渡す。

## utage.studioへの移行

`1.1.2-dev.1`で公開URLの既定値・README・関連テストを新ドメインへ変更した。2026年12月4日にcf CLIで既存Pagesへの新ドメイン追加と、`perfectsync-attacher.pages.dev`へのプロキシ付きCNAME追加を実施。HTTPSでルート・英語ページのHTTP 200を確認した。Pages・DNS・証明書検証はactive。既存の本番配信物は旧URLのcanonicalを保持している。その後、本番反映の依頼に基づき本番・プレビューのSITE_URLを新ドメイン、NODE_VERSIONを26.12.1へ更新した。

1. Cloudflare Pagesの既存プロジェクトの「Custom domains」から`perfectsync.utage.studio`を追加する。DNSだけを先に追加せず、Pagesへの関連付けを行う。外部DNSの場合は案内に従い、`perfectsync-attacher.pages.dev`へのCNAMEを設定する。
2. ドメインがActiveとなり、HTTPSでアクセスできることを確認する。
3. 本番環境の`SITE_URL`が旧ドメインを指定していれば、新ドメインへ変更するか削除して既定値を利用する。変更コードを本番へ反映・再ビルドする。
4. 新ドメインのルート・5言語ページ・canonical・hreflang・OGP・robots.txt・sitemap.xml・404と配信ヘッダーを確認する。
5. 旧ホストだけを対象にCloudflareのBulk Redirects等で新ドメインへの301転送を設定する。パスとクエリーを維持し、`/en/`などが同じパスへ転送されることを確認する。旧ドメインのDNS・TLSは転送用に維持する。ドメイン単位の転送にはPagesの`_redirects`を使わない。
6. 利用中ならSearch Consoleの新ドメイン確認・サイトマップ登録、GA4のWebストリームURL・GTMのホスト名条件を確認する。

ドメイン変更でlocalStorageは共有されないため、保存済みの言語選択・アクセス解析への同意は引き継がれない。新ドメインで改めて選択する。

公式手順：[Pagesのカスタムドメイン](https://developers.cloudflare.com/pages/configuration/custom-domains/)、[Bulk Redirects](https://developers.cloudflare.com/rules/url-forwarding/bulk-redirects/)、[Pagesのリダイレクト制約](https://developers.cloudflare.com/pages/configuration/redirects/)。

### 旧URLからの転送設定（2026年12月4日）

Cloudflare Single Redirectsの`http_request_dynamic_redirect`フェーズに、`http.host eq "perfectsync.utage.games"`だけを対象とするルールを作成した。転送先は`concat("https://perfectsync.utage.studio", http.request.uri.path)`、HTTPステータスは301、`preserve_query_string`はtrue。旧ホストのプロキシ付きDNSとPagesドメインを維持する。

HTTPSのルート・クエリー付き`/en/`、HTTPのクエリー付き`/ja/`で、新ホストの同じパス・クエリーへの301を確認。新ホストのルートと親サイト`https://utage.games/`のHTTP 200も確認した。

設定の識別情報：ルールセット`7cde2e83ffcd4352aef76a3582b691e8`、ルール`93da050df3a84df6bcdf297b6859ff74`。停止する場合はこのルールを無効化する。

### ブランド表記の統一

`1.1.2-dev.2`でフッターのリンク先を`https://utage.studio/`へ変更し、リンク表記・5言語の解析同意文・SNS共有画像を`UTAGE.STUDIO`へ統一した。続く`1.1.2-dev.3`で、ユーザー指定によりMITライセンスの著作権者名も`UTAGE.STUDIO`へ変更した。本番反映に向けて1.1.2を確定する。

### 1.1.2の本番反映

ユーザーの依頼に基づき、本番・プレビューの`SITE_URL`を`https://perfectsync.utage.studio`、`NODE_VERSION`を`26.12.1`へ更新した。既存の他の環境変数を維持する。変更前の正常な本番デプロイは`b4c48e74-c7b1-4d4b-aa52-6dd4b2ec5cf7`。GitHubのmaster向けPRをマージコミット方式で反映し、Pagesの本番ビルドと配信物を確認する。

Search Console・GA4・GTMの管理設定は未確認。利用中のサービスでは新ドメインの登録とホスト条件を別途確認する。
