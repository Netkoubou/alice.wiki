* [authenticateUser](#authenticateUser)
* [pickMenuItemsForSearchPane](#pickMenuItemsForSearchPane)
* [searchCandidates](#searchCandidates)
* [registerOrder](#registerOrder)

# <a name="authenticateUser">authenticateUser
### 概要

ログイン時のユーザ認証。
認証結果のコードと、(認証が通っていれば) 認証されたユーザの情報を返す。


### 入力

    {
        account:    String,
        passphrase: String
    }


### 出力
    {
        status: String,    // 認証結果 (を示すコード) *1
        user: {            // *2
            account:    String,    // ユーザのアカウント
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

説明するまでもないので割愛。


# <a name="pickMenuItemsForSearchPane">pickMenuItemsForSearchPane
### 概要

通常 / 緊急 / 薬剤発注ページの検索ペインにある、
以下の 4 つのプルダウンメニューの作成用。

1. 分類 (class)
2. 品目 (category)
3. 診療科(department)
4. 販売元 (trader)

それぞれのメニューの項目を返す。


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

account で示されるユーザの所属する部署が発注できる (部署に紐付いた)、
全商品それぞれの分類の ID (code) と名前 (name)。

##### categories

account で示されるユーザの所属する部署が発注できる (部署に紐付いた)、
全商品それぞれの品目の ID (code) と名前 (name)。

##### departments

###### account で示されるユーザの所属部署が SPD の場合

発注を許可された全部署の ID (code) と名前 (name)。

###### account で示されるユーザの所属部署が SPD 以外の場合

account で示されるユーザの所属する部署の ID (code) と名前 (name)。
つまり、この場合要素数が 1 個の配列を返す。

##### traders

account で示されるユーザが所属する部署の発注先となる、
全販売元の ID (code) と名前 (name)。


# <a name="searchCandidates">searchCandidates
### 概要

発注候補となる商品の検索。
検索条件に合致する一群の商品を、発注候補一覧として返す。


### 入力

    {
        order_type:      String,    // 発注形態 *1
        class_code:      String,    // 商品の分類の ID
        category_code:   String,    // 商品の品目の ID
        department_code: String,    // 商品を発注可能な部署の ID
        trader_code:     String,    // 商品の販売元の ID
        search_text:     String     // 商品を自由に検索するためのテキスト
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注
    * 'MEDS_ORDER': 薬剤発注

### 出力

    [{
         goods: {
            code: String,    // 発注候補である商品の ID
            name: String,    // 発注候補である商品の名前 (表示用)
         },
         maker: String,      // 発注候補である商品のメーカ (表示用)
         price: Float,       // 発注候補である商品の単価
         trader: {
            code: String,    // 発注候補である商品の販売元の ID
            name: String,    // 発注候補である商品の販売元の名前 (表示用)
         }
    }]


### 動作

以下の条件全てに合致する (つまり AND で結合される) 商品を検索して、返す。

1. order_type の発注形態で取り扱うことができ、
2. 且つ class_code が示す分類で、
3. 且つ category_code が示す品目に所属し、
4. 且つ partment_code が示す部署が発注可能で、
5. 且つ trader_code が示す販売元が取り扱っていて、
6. 更に search_text のテキストを (データの何れかに) 含んでいる

条件が空の場合は、検索条件から外れる。


# <a name="registerOrder">registerOrder
### 概要

新規作成した発注を DB に登録する。


#### 入力

    {
        type:       String,    // *1
        originator: String,    // 作成者 (ユーザのアカウント)
        trader:     String,    // 発注先となる販売元
        finalists: [{
            code:     String,  // 発注する商品の ID
            quantity: Int,     // 発注する商品の数量
        }]
    }

1. 以下の何れかの値を取る
    * `ORDINARY_ORDER`: 通常発注
    * `URGENCY_ORDER`: 緊急発注
    * `MEDS_ORDER`: 薬剤発注


#### 出力
    {
        status: Bool,
        description: String
    }


#### 動作

DB への登録に成功したら status は 0。
その場合、description は省略しても良い。

何らかの理由で失敗した場合、status は非 0、
descirption に失敗した理由 (を説明する文字列) が入る。
