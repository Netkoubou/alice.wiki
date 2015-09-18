* [authenticateUser](#authenticateUser)
* [pickMenuItemsForSearchPane](#pickMenuItemsForSearchPane)
* [searchCandidates](#searchCandidates)
* [registerOrder](#registerOrder)
* [searchOrders](#searchOrders)

# <a name="authenticateUser">authenticateUser
### 概要

ログイン時のユーザ認証。
認証結果のコードと、(認証が通っていれば) 認証されたユーザの情報を返す。


### 入力 - POST

    {
        account:    String,
        passphrase: String
    }


### 出力
    {
        status: Int,    // 認証結果 (を示すコード) *1
        user: {            // *2
            code:       String,    // ユーザコード (ID)
            account:       String,    // ユーザアカウント (表示用)
            is_admin:   Bool,    // *3
            is_medical:    Bool,      // このユーザは薬剤の発注権限を持っているか?
            is_urgency:    Bool,      // このユーザは緊急発注権限を持っているか?
            is_approval:   Bool,      // このユーザは承認権限を持っているか?
        }
    ｝

1. 以下の何れかの値を取る
    * 'SUCCESS' : 認証成功
    * 'FAILED'  : 認証失敗
2. 認証失敗時には、値は空で良い
3. 以下の値を取る
    * 'PRIVILEGE': 特権ユーザ
    * 'ORDINARY': 一般ユーザ


### 動作

説明するまでもないので割愛。


# <a name="pickMenuItemsForSearchPane">pickMenuItemsForSearchPane
### 概要

通常 / 緊急 / 薬剤発注ページの検索ペインにある、
以下の 3 つのプルダウンメニューの作成用。

1. 部門診療科(department)
2. 品目 (category)
3. 販売元 (trader)

それぞれのメニューの項目を返す。


### 入力 - GET

なし


### 出力

    {
        status: Int,
        departments: [{
            code: String,    // 個々の部門診療科に割り当てられたコード
            name: String     // その部門診療科の名称 (表示用)
        }],

        categories: [{ 
            code: String,    // 個々の品目に割り当てられたコード
            name: String     // その品目の名称 (表示用)
        }],

        traders: [{
            code: String,    // 個々の販売元に割り当てられたコード
            name: String     // その販売元の名称 (表示用)
        }]
    }


### 動作

以下のようにして、出力する値それぞれを決定する。

##### departments

ログインしているユーザの所属する部門診療科 (ユーザの所属が SPD 以外)、
若しくは発注を代理できる部門診療科 (ユーザの所属が SPD の場合) の、
ID (code) と名前 (name)。

##### categories

ログインしているユーザの所属する部署が発注できる (部署に紐付いた)、
全物品それぞれの品目の ID (code) と名前 (name)。

##### traders

ログインしているユーザが所属する部署が、
(これから) 購入する (であろう) 物品の発注先となる、
全販売元の ID (code) と名前 (name)。


# <a name="searchCandidates">searchCandidates
### 概要

発注候補となる物品の検索。
検索条件に合致する一群の物品を、発注候補一覧として返す。


### 入力 - POST

    {
        order_type:      String,    // 発注種別 *1
        department_code: String,    // 物品を発注可能な部門診療科のコード
        category_code:   String,    // 物品の品目のコード
        trader_code:     String,    // 物品の販売元のコード
        search_text:     String     // 物品を自由に検索するためのテキスト
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注
    * 'MEDS_ORDER': 薬剤発注

### 出力

     {
         status: Int,
         candidates: [{
             product_code: String,    // 発注候補である物品のコード
             product_name: String,    // 発注候補である物品の品名 (表示用)
             maker: String,      // 発注候補である物品のメーカ (表示用)
             price: Float,       // 発注候補である物品の単価
             trader_code: String,    // 発注候補である物品の販売元のコード
             trader_name: String,    // 発注候補である物品の販売元の名前 (表示用)
         }],
    }


### 動作

以下の条件全てに合致する (つまり AND で結合される) 物品を検索して、返す。

1. order_type の発注形態で取り扱うことができ、
2. 且つ department_code が示す部門診療科が発注可能で、
3. 且つ category_code が示す品目に所属し、
4. 且つ trader_code が示す販売元が取り扱っていて、
5. 更に search_text のテキストを (データの何れかに) 含んでいる

条件が空の場合は、検索条件から外れる。


# <a name="registerOrder">registerOrder
### 概要

新規作成した発注を DB に登録する。


### 入力 - POST

    {
        type:            String,    // 発注種別*1
        department_code: String,    // 発注元 (支払い元) となる部門診療科
        trader_code:     String,    // 発注先となる販売元
        products: [{
            code:     String,  // 発注する物品のコード
            quantity: Int,     // 発注する物品の数量
        }]
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注
    * 'MEDS_ORDER': 薬剤発注


### 出力
    {
        status:      Int,
    }


### 動作

DB への登録に成功したら status は 0。
その場合、description は省略しても良い。

何らかの理由で失敗した場合、status は非 0、
descirption に失敗した理由 (を説明する文字列) が入る。


# <a name="searchOrders">searchOrders
### 概要

発注の検索。
検索条件に合致する一群の発注を一覧として返す。


### 入力 - POST

    {
        start_date: String,     // 起案日の検索範囲の開始日 *1
        end_date:   String,     // 起案日の検索範囲の終了日 *1
        state: {
            is_requesting: Bool,   // 発注が依頼中
            is_approving:  Bool,   // 発注が承認待ち
            is_denied:     Bool,   // 発注は否認された
            is_approved:   Bool,   // 発注は承認済み
            is_nullified:  Bool,   // 発注は無効
            is_completed:  Bool    // 発注は完了
        }
    }


1. フォーマットは YYYY/MM/DD


### 出力
    {
     status: Int,
     orders: [{
        order_code:     String,     // 起案番号
        order_type:     String,     // 発注区分 *1
        drafting_date:  String,     // 起案日
        last_edit_date: String,     // 最終更新日 *2
        originator_code: String,   // 起案者のユーザコード
        originator_account: String    // 起案者のアカウント
        last_editor_code: String,   // 最後に発注内容を変更したユーザのコード
        last_editor_account: String    // 最後に発注内容を変更したユーザのアカウント
        department_code: String,   // 発注元 部門診療科のコード
        department_name: String    // 発注先 部門診療科の名前
        trader_code: String,   // 発注先 販売元のコード
        trader_name: String    // 発注先 販売元の名前
        products: [{       // 発注物品一覧
            product_code: String,   // 物品のコード
            product_name: String,   // 物品の品名
            maker:    String,           // 物品のメーカの名前
            price:    Float,            // 物品の単価
            quantity: Int,              // 物品の発注数量
            product_state:    String,           // 個々の物品の発注の状態 *3
            last_change_date: String,   // 発注数量を最後に更新した日 *2
        }],
        order_state: String,                  // 発注の状態 *4
        last_modified_date: String,     // 最後に発注の状態を変更した日
        last_modifier_code: String,   // 最後に発注を何かしら変更したユーザのコード
        last_modifier_account: String,   // 最後に発注を何かしら変更したユーザのアカウント
        }
    }]
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注
    * 'MEDS_ORDER': 薬剤発注
2. フォーマットは YYYY/MM/DD
3. 以下の何れかの値を取る
    * 'PROCESSING': 処理中
    * 'ORDERED': 発注済み
    * 'CANCELED': キャンセル
    * 'DELIVERED': 納品済み
4.  以下の何れかの値を取る
    * 'REQUESTING': 依頼中
    * 'APPROVING': 承認待ち
    * 'DENIED': 否認
    * 'APPROVED': 承認済み
    * 'NULLIFIED': 無効
    * 'COMPLETED': 完了

### 動作

以下の条件全てに合致する (つまり AND で結合される） 発注を検索して、返す。

1. ログインしているユーザが取り扱うことができ、
2. 且つ起案日が start_date と end_date の間で、
3. 更に state で真となっている何れかの状態である