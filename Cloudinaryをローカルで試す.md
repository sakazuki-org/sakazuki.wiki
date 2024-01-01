ローカルでの開発環境でCloudinaryを試す方法のメモ。
ローカルで`cl_image_tag`とかアップロード・削除とか試すときに便利。

## 注意

- Cloudinaryを試したらアップロードした画像は消すこと
  - SAKAZUKIアプリから消す、または、Cloudinaryのメディアライブラリから消す
- すでにある画像を消さない

## やり方

1. 画像に関する`Rails.env.production?`でチェックを外す
    - 画像アップローダー、`app/uploaders/image_uploader.rb`
    - Cloudinaryイニシャライザ、`config/initializers/cloudinary.rb`
    - 他にもあるかも
2. Cloudinaryに接続するクレデンシャルの作成
    - 開発者のみが知っているcloudinaryの秘密キーを設定する
        - コマンド`$ rails credentials:edit --environment development`
        - 書き方は`rails credentials:edit --enviroment production`を参考に
3. 起動すればCloudinaryにアップロードができるようになる