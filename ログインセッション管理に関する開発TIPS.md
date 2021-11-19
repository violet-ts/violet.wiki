セキュリティポリシーについては[ログインセッション管理に関する方針](./ログインセッション管理に関する方針.md)を参照。

## 概要

- API の認証用のルート
  - `/api/auth/session:POST`: id token を渡して検証し、セッションをクッキーに (サインイン)
  - `/api/auth/session:DELETE`: セッションをクッキーから削除 (サインアウト)
  - `/api/auth/user:GET`: ユーザークレームを取得
    - これに関連付けたユーザ情報は、このユーザークレーム内の (`sub`) と関連付けたデータを DB に保存して、別のルート (`/api/user` など) で返してください
    - `sub` などはバックエンド側で `getUserClaims()`, `ensureUserClaims()` を使用してください。 (フロントエンドは経由しないでください、したとしたら上記と組み合わせて一致するか検証してください)
    - `get: ({ getUserClaims }) => {...}` のようにすることで `controller.ts` で使えます
  - 基本的には `/api/auth/` 以下は拡張しないでください


## GCIP にローカル環境から接続する

事前に PR を作成し `/deploy` をしておきます。 [Bot の使い方](./Bot-の使い方.md) も参照。

TODO

## サインアウトする

以下のいずれかの方法でサインアウトできます。

- `useAuth().signOut` を使用する。[http://localhost:3000/dev](http://localhost:3000/dev) か、とりあえず今は [http://localhost:3000](http://localhost:3000) からも行えます。
- `session` クッキーを削除する


## GitHub のログイン保存を破棄する

TODO

