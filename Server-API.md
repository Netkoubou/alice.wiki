# authenticateUser
## 目的

ログイン時のユーザ認証。

## 入力

    {
        account:    String,
        passphrase: String
    }

## 出力
    {
        status: String,    // 認証結果 (を示すコード) *1
        user: {            // *2
            account:    String,    // ユーザアカウントに対応する一意な ID
            department: String,    // このユーザが所属する部署の一意な ID
            permission: String,    // *3
            medical:    Bool,      // このユーザは薬剤の発注権限を持っているか?
            urgency:    Bool,      // このユーザは緊急発注権限を持っているか?
            approval:   Bool,      // このユーザは承認権限を持っているか?
        }
    ｝

1. 以下の値を取る
    * `SUCCESS` : 認証成功
    * `FAILED`  : 認証失敗
2. 認証失敗時には、値は空で良い
3. 以下の値を取る
    * `privilige': 特権ユーザ
    * `ordinary': 一般ユーザ
