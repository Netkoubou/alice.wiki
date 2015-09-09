# authenticateUser
### 目的

ログイン時のユーザ認証。


### 入力

    {
        account:    String,
        passphrase: String
    }

### 出力
    {
        status: String,    // 認証結果 (を示すコード) *1
        user: {            // *2
            account:    String,    // ユーザアカウントに対応する一意な ID
            permission: String,    // *3
            medical:    Bool,      // このユーザは薬剤の発注権限を持っているか?
            urgency:    Bool,      // このユーザは緊急発注権限を持っているか?
            approval:   Bool,      // このユーザは承認権限を持っているか?
        }
    ｝

1. 以下の何れかの値を取る
    * `SUCCESS` : 認証成功
    * `FAILED`  : 認証失敗
2. 認証失敗時には、値は空で良い
3. 以下の値を取る
    * `privilige': 特権ユーザ
    * `ordinary': 一般ユーザ

### 動作

説明不要だろうから、割愛。


# pickMenuItemsForSearchPane

### 目的

通常 / 緊急 / 薬剤発注ページの検索ペインにある、
以下の 4 つのプルダウンメニューの作成で利用する。
ユーザが所属する部署や、
プルダウンメニューの選択によって項目が刻々と変化するのだが、
それに (準) リアルタイムに対応するための API。

1. 分類 (class)
2. 品目 (category)
3. 診療科(department)
4. 販売元 (trader)

### 入力

    { account: String }

### 出力

    {
        classes:    [{
            code: String,    // 個々の分類項目に割り当てられた ID
            name: String     // その分類項目の名称 (表示用)
        }],
        categories: [{ 
            code: String,    // 個々の品目に割り当てられた ID
            name: String     // その品目の名称 (表示用)
        }],
        departments: [{
            code: String,    // 個々の部署に割り当てられた ID
            name: String     // その部署の名称 (表示用)
        }],
        traders: [{
            code: String,    // 個々の販売元に割り当てられた ID
            name: String     // その販売元の名称 (表示用)
        }]
    }

### 動作

以下のようにして、出力する値それぞれを決定する。

##### classes

account で示されるユーザの所属する部署が発注できる、
全商品の分類の ID (code) と名前 (name)。

##### categories

account で示されるユーザの所属する部署が発注できる、
全商品の品目の ID (code) と名前 (name)。

##### departments

###### account で示されるユーザの所属部署が SPD の場合

発注を許可された全部署の ID (code) と名前 (name)。

###### account で示されるユーザの所属部署が SPD 以外の場合

account で示されるユーザの所属する部署の ID (code) と名前 (name)。
つまり、この場合要素数が 1 個の配列が返ることになる。
