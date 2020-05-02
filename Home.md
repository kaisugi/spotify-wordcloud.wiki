## 特徴

- Flask + Heroku
- Spotify による認証認可
- Spotify API によるトップアーティストの取得
  - https://developer.spotify.com/documentation/web-api/reference/personalization/get-users-top-artists-and-tracks/
- Twitter による認証認可
- Twitter API による画像付きツイート
  - https://developer.twitter.com/ja/docs/media/upload-media/api-reference/get-media-upload-status
  - https://developer.twitter.com/en/docs/tweets/post-and-engage/api-reference/post-statuses-update
- ワードクラウドの作成
  - https://github.com/amueller/word_cloud
- セキュリティ
  - [flask-talisman](https://github.com/GoogleCloudPlatform/flask-talisman) による, CSP 等の HTTP ヘッダ関連のセキュリティ設定
  - [flask-seasurf](https://github.com/maxcountryman/flask-seasurf) による CSRF 対策
    - POST メソッドには自動で CSRF トークンが挿入される
- S3 への画像のアップロード
- DB に画像のアップロード時刻と URL を保存し, 閲覧・削除できるようにする