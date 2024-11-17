ユーザーアイコンからログインして同期を実行。
ログイン情報は dcli で取得する。

```sh
dcli password Vivaldi
```

```sh
dcli password Vivaldi --output json | jq -r '.[0].note'
```