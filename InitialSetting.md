# 初期設定
## サーバー起動前に行う設定

1. サーバー・メーラーの設定を行う。
  - サーバー設定: production.rb とか
  - メーラー設定: setting.local.yml のやつ
2. rails db:seed を行う（seed.rbにデフォルトのAdminUserをDBに追加するスクリプトが書かれている）。

## サーバー起動後に行う設定

### Admin User登録

1. email: admin@example.com, password: adminuserでsakazukiにログインする
2. ユーザ情報編集ページにてメールアドレスとパスワードの変更を行う

### Bartender登録

1. AdminUserは、ユーザ追加ボタンを押して、メールアドレスを入力し、「招待メールを送信」ボタンをクリックする。
2. Sakazukiは、指定されたメールアドレスに招待メールを送信する。
3. 招待されたユーザは、メール内リンクをクリックすることでメールアドレスの認証を行う。
4. 招待されたユーザは、パスワード設定を行う。
