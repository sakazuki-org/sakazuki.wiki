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

## やり方のdiff

いま現在も動くかは不明なので使うときに要確認

```diff
diff --git a/app/uploaders/image_uploader.rb b/app/uploaders/image_uploader.rb
index 06ead31b..fb5fb9fe 100644
--- a/app/uploaders/image_uploader.rb
+++ b/app/uploaders/image_uploader.rb
@@ -1,27 +1,20 @@
 class ImageUploader < CarrierWave::Uploader::Base
-  if Rails.env.production?
-    include Cloudinary::CarrierWave
-  else
-    include CarrierWave::MiniMagick
-    storage :file
-  end
+  include Cloudinary::CarrierWave

-  process(resize_to_limit: [4032, 4032], convert: "avif", quality: "auto", ocr: "adv_ocr:ja") if Rails.env.production?
+  process(resize_to_limit: [4032, 4032], convert: "avif", quality: "auto", ocr: "adv_ocr:ja")

   version :thumb do
     # HACK: 1:1でスマホで２つ並んでも潰れないサイズ
     process(convert: "webp", resize_to_fill: [600, 600])
   end

   version :large_twitter_card do
-    if Rails.env.production?
-      cloudinary_transformation(format: "webp", crop: :thumb, width: 600, height: 300, sign_url: true,
-                                gravity: :ocr_text)
-    end
+    cloudinary_transformation(format: "webp", crop: :thumb, width: 600, height: 300, sign_url: true,
+                              gravity: :orc_text)
   end

   def store_dir
     "uploads/#{model.class.to_s.underscore}/#{mounted_as}/#{model.id}"
   end

   def extension_allowlist
diff --git a/config/initializers/cloudinary.rb b/config/initializers/cloudinary.rb
index eb50b4cb..2f01bf90 100644
--- a/config/initializers/cloudinary.rb
+++ b/config/initializers/cloudinary.rb
@@ -1,15 +1,9 @@
 Cloudinary.config do |config|
   config.secure = true

-  if Rails.env.production?
-    config.cloud_name = Rails.application.credentials.cloudinary[:cloud_name]
-    config.api_key = Rails.application.credentials.cloudinary[:api_key]
-    config.api_secret = Rails.application.credentials.cloudinary[:api_secret]
-    config.enhance_image_tag = Rails.application.credentials.cloudinary[:enhance_image_tag]
-    config.static_file_support = Rails.application.credentials.cloudinary[:static_file_support]
-  else
-    # HACK: cloud_nameに空文字列を指定しておけば、
-    # Cloudinaryを使用しない開発環境でもcl_image_tagメソッドを使える。
-    config.cloud_name = ""
-  end
+  config.cloud_name = Rails.application.credentials.cloudinary[:cloud_name]
+  config.api_key = Rails.application.credentials.cloudinary[:api_key]
+  config.api_secret = Rails.application.credentials.cloudinary[:api_secret]
+  config.enhance_image_tag = Rails.application.credentials.cloudinary[:enhance_image_tag]
+  config.static_file_support = Rails.application.credentials.cloudinary[:static_file_support]
 end
```
