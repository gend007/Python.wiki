■説明<br>
Oracle DBへ接続し、引数に設定されたSQLファイルに記述されたSELECT文を実行する<br>

■実行方法<br>
connect_oracle_db.py <sqlファイル名><br>

■引数内容<br>
.sqlファイルを指定する<br>
※.sqlファイルに記述するSQL文は複数記述可能

■その他<br>
connect_oracle_db.pyの以下のDB接続用変数について、適切に設定すること
```
host_name = <サーバIP/ホスト名>
port = <ポート番号>
ora_sid = <SID>
usr_id = <ユーザ名>
paswd = <パスワード>
```

