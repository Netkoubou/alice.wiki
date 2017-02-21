* [authenticateUser](#authenticateUser)
* [logout](#logout)
* [pickMenuItemsForSearchPane](#pickMenuItemsForSearchPane)
* [searchCandidates](#searchCandidates)
* [registerOrder](#registerOrder)
* [updateOrder](#updateOrder)
* [eraseOrder](#eraseOrder)
* [searchOrders](#searchOrders)
* [changeOrderState](#changeOrderState)
* [changePassword](#changePassword)
* [registerFooterMessage](#registerFooterMessage)
* [getFooterMessage](#getFooterMessage)
* [pickMenuItemsToApplyCost](#pickMenuItemsToApplyCost)
* [bookCost](#bookCost)
* [updateCost](#updateCost)
* [lookupCosts](#lookupCosts)
* [fixCost](#fixCost)
* [tellAvailableDepartments](#tellAvailableDepartments)
* [listUsers](#listUsers)
* [registerUser](#registerUser)
* [updateUser](#updateUser)
* [eraseUser](#eraseUser)
* [pickMenuItemsToManageProducts](#pickMenuItemsToManageProducts)
* [searchProducts](#searchProducts)
* [registerProduct](#registerProduct)
* [updateProduct](#updateProduct)
* [eraseProduct](#eraseProduct)
* [tellAllDepartments](#tellAllDepartments)
* [tellAllCategories](#tellAllCategories)
* [tellAllTraders](#tellAllTraders)
* [registerItem](#registerItem)
* [updateItem](#updateItem)
* [eraseItem](#eraseItem)
* [collectBudgetsAndIncomes](#collectBudgetsAndIncomes)
* [bookBudgetsAndIncomes](#bookBudgetsAndIncomes)
* [computeOutgoes](#computeOutgoes)
* [generateCSVs](#generateCSVs)
* [csvs.tgz](#csvs.tgz)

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
        status: Int,    // *1
        user: {         // *2
            name:   String, // ユーザの名前 (アカウントではなく本名)
            privileged: {   // 以下を全部門診療科に跨がって処理する特権
                administrate:     Bool,   // 予算、ユーザなどの管理権限
                draft_ordinarily: Bool,   // 通常発注の起案権限
                draft_urgently:   Bool,   // 緊急発注の起案権限
                process_order:    Bool,   // 発注の (納品などの) 処理権限
                approve:          Bool    // 発注 / 経費精算の承認権限
            },
            departments: [{
                code:             String, // ユーザが所属する部門診療科のコード
                administrate:     Bool,   // 当該部門診療科での予算、ユーザなどの管理権限
                draft_ordinarily: Bool,   // 当該部門診療科での通常発注起案権限
                draft_urgently:   Bool,   // 当該部門診療科での緊急発注起案権限
                process_order:    Bool,   // 当該部門診療科での承認済み発注の処理権限 (納品処理など)
                approve:          Bool    // 当該部門診療科での全発注 / 経費精算の承認権限
            }]
        }
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1: 認証失敗 (アカウントとパスワードが不一致)
    * 2-244: 予約
    * 255: サーバエラー
2. 認証失敗時には不要


### 動作

説明するまでもないので割愛。


# <a name="logout">logout
### 概要

現在ログインしているユーザのセッションを切断する。


### 入力 - GET

なし


### 出力
    {
        status: Int     // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-244: 予約
    * 255: サーバエラー


### 動作

説明するまでもないので割愛。


# <a name="pickMenuItemsForSearchPane">pickMenuItemsForSearchPane
### 概要

通常 / 緊急発注ページの検索ペインにある、
以下の 3 つのプルダウンメニューを作成するために、
それぞれのメニューの項目を返す。

1. 部門診療科(department)
2. 品目 (category)
3. 販売元 (trader)


### 入力 - POST

    {
        order_type: String  // 発注区分 *1
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注


### 出力

    {
        status: Int,        // *1
        departments: [{     // *2
            code: String,   // 個々の部門診療科に割り当てられたコード
            name: String    // その部門診療科の名称 (表示用)
        }],

        categories: [{      // *2
            code: String,   // 個々の品目に割り当てられたコード
            name: String    // その品目の名称 (表示用)
        }],

        traders: [{         // *2
            code: String,   // 個々の販売元に割り当てられたコード
            name: String    // その販売元の名称 (表示用)
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー

2. 成功しなかった場合には不要


### 動作

以下のようにして、出力する値それぞれを決定する。

##### departments

order_type が ORDINARY_ORDER で、且つログインしているユーザが privileged.draft_ordinarily 権限を持つ場合、全部門診療科の ID (code) と名前 (name) が返る。

order_type が URGENCY_ORDER で、且つログインしているユーザが privileged.draft_urgently 権限を持つ場合、全部門診療科の ID と名前が返る。

そうでない場合、ログインしているユーザが所属しており、且つ order_type の発注権限を持つ部門診療科のID と名前が返る。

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
        order_type:      String,    // 発注区分 *1
        department_code: String,    // 物品を発注可能な部門診療科のコード
        category_code:   String,    // 物品の品目のコード
        trader_code:     String,    // 物品の販売元のコード
        search_text:     String     // 物品名で自由に検索するためのテキスト
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注


### 出力

    {
        status: Int,                // *1
        reason: String,             // *2 正規表現誤りの理由
        candidates: [{              // *3
            product_code: String,   // 発注候補である物品のコード
            product_name: String,   // 発注候補である物品の品名 (表示用)
            maker: String,          // 発注候補である物品のメーカ (表示用)
            min_price: Float,       // 発注候補である物品の発注単価の最安値
            cur_price: Float,       // 発注候補である物品の現在の発注単価
            max_price: Float,       // 発注候補である物品の発注単価の最高値
            trader_code: String,    // 発注候補である物品の販売元のコード
            trader_name: String     // 発注候補である物品の販売元の名前 (表示用)
            trader_communication: String    // 発注方法*4
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1: 予約
    * 2: 正規表現誤り
    * 3-254: 予約
    * 255: サーバエラー

2. 正規表現に誤りがない場合 (status != 2) は不要
3. 失敗時 (status != 0) は不要
4. 以下の何れかの値を取る
    * 'fax': FAX で発注
    * 'tel': 電話で発注
    * 'email': メールで発注
    * 'none': そもそも発注の必要がない (在庫から配布する場合など)


### 動作

以下の条件全てに合致する (つまり AND で結合される) 物品を検索して、返す。

1. order_type の発注区分で取り扱うことができ、
2. 且つ department_code が示す部門診療科が発注可能で (全部門診療科で購入可能な物品を含む)
3. 且つ category_code が示す品目に所属し、
4. 且つ trader_code が示す販売元が取り扱っていて、
5. 更に search_text のテキストを物品名に含んでいる

条件が空の場合は、検索条件から外れる。


# <a name="registerOrder">registerOrder
### 概要

新規作成した発注を DB に登録する。


### 入力 - POST

    {
        order_type:      String,    // 発注区分*1
        order_remark:    String,    // 備考・連絡欄
        department_code: String,    // 発注元 (支払い元) となる部門診療科
        trader_code:     String,    // 発注先となる販売元
        products: [{
            code:     String,   // 発注する物品のコード
            quantity: Int       // 発注する物品の数量
        }]
    }

1. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注


### 出力

    {
        status:        Int,     // *1
        order_id:      Int,     // 発注番号 (個々の発注でユニークな番号、DB 内部で利用) *2
        order_code:    String,  // 起案番号 *2
        order_version: Int      // (付与された) 発注のバージョン番号 *2
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要


### 動作

登録時に、発注の初期バージョン番号を付与して、出力の一部として返すこと。
それ以外は自明なので、特に説明は不要かと。


# <a name="updateOrder">updateOrder
### 概要

DB に登録されている既存の発注を更新する。


### 入力 - POST

    {
        order_id:        Int,       // 発注番号
        order_code:      String,    // 起案番号
        order_state:     String,    // 発注の状態*1
        order_remark:    String,    // 備考・連絡欄
        order_version:   Int,       // 発注のバージョン番号
        trader_code:     String,    // 発注先 販売元のコード
        products: [{
            code:           String, // 物品のコード
            price:          Float,  // 物品の現在の単価
            quantity:       Int,    // 物品の発注数量
            state:          String, // 物品の発注の状態*2
            billing_amount: Int     // 請求額
        }],
        completed_date:  String     // 発注の完了した日付け*3
    }

1. 以下の何れかの値を取る
    * 'REQUESTING': 依頼中
    * 'APPROVING': 承認待ち
    * 'APPROVED': 承認済み
    * 'NULLIFIED': 無効
    * 'COMPLETED': 完了
2. 以下の何れかの値を取る
    * 'UNORDERED': 未発注
    * 'ORDERED': 発注済み
    * 'CANCELED': キャンセル
    * /\d{4}\/\d{2}\/\d{2} \d+(\.\d+)?/: 納品済み (日付の後に請求単価)
3. 未だ発注が完了していない (全物品が納入されていない) 場合は空文字列


### 出力

    {
        status:        Int, // *1
        order_version: Int  // 更新された発注のバージョン番号 *2
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1: バージョン番号不一致
    * 2-254: 予約
    * 255: サーバエラー

2. 成功しなかった場合には不要


### 動作

order_code で識別される発注の、発注物品一覧 (products) 以外の以下の情報を更新する。
但し、order_version が一致しない場合は、情報を更新せずに status: 1 を返す。

* 発注のバージョン番号を order_version + 1 に
* 発注元 部門診療科を department_code へ
* 発注先 販売元を trader_code へ
* 最後に物品情報を編集した日 (last_edited_date 相当) をこの API が発行された日付へ
* 最後に物品情報を編集したユーザのコード (last_editor_code 相当) をログインしているユーザのコードへ

また、DB に登録されている当該発注の発注物品一覧を一旦消去して、products の内容で置き換える。


# <a name="eraseOrder">eraseOrder
### 概要

発注の消去。
起案番号 (order_code) に合致する発注を消去する (実際に DB から消去する必要はなく、以後検索対象から外れていれば良い)。


### 入力 - POST

    {
        order_id:      Int,       // 発注番号
        order_code:    String,    // 起案番号
        order_version: Int        // 発注のバージョン番号
    }


### 出力
    {
        status: Int,    // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1: バージョン番号不一致
    * 1-254: 予約
    * 255: サーバエラー

### 動作

実際に DB から消去するのではない場合、
発注のバージョン番号と order_version が一致している必要がある。
一致しない場合、データを一切変更せず、status: 1 を返す。

また、検索対象から外す時に発注のバージョン番号を order_version + 1 する。
それ以外の説明は、自明なので割愛。


# <a name="searchOrders">searchOrders
### 概要

発注の検索。
検索条件に合致する一群の発注を一覧として返す。


### 入力 - POST

    {
        start_date: String,     // 起案日の検索範囲の開始日 *1
        end_date:   String,     // 起案日の検索範囲の終了日 *1
        state: {
            is_requesting: Bool,    // 発注が依頼中
            is_approving:  Bool,    // 発注が承認待ち
            is_approved:   Bool,    // 発注は承認済み
            is_nullified:  Bool,    // 発注は無効
            is_vacant:     Bool,    // 発注は消去済み (欠番)
            is_completed:  Bool     // 発注は完了
        },
        order_code:  String,    // 発注の起案番号 (の文字列の一部)
        trader_code: String     // 発注先 販売元のコード
    }


1. フォーマットは YYYY/MM/DD


### 出力
    {
        status: Int,    // *1
        reason: String, // *2
        orders: [{      // *3
            order_id:             Int,      // 発注番号
            order_code:           String,   // 起案番号
            order_type:           String,   // 発注区分 *4
            order_state:          String,   // 発注の状態 *5
            order_remark:         String,   // 発注の備考 (否認の理由など）
            order_version:        Int,      // 発注のバージョン番号
            drafting_date:        String,   // 起案日*6
            drafter_code:         String,   // 起案者のユーザコード
            drafter_account:      String,   // 起案者のアカウント
            department_code:      String,   // 発注元 部門診療科のコード
            department_name:      String,   // 発注先 部門診療科の名前
            department_tel:       String,   // 発注先 部門診療科の外線番号
            trader_code:          String,   // 発注先 販売元のコード
            trader_name:          String,   // 発注先 販売元の名前
            trader_communication: String,   // 発注先への発注方法 *7
            products: [{                // 発注する物品の一覧
                code:      String,  // 物品のコード
                name:      String,  // 物品の品名
                maker:     String,  // 物品のメーカの名前
                min_price: Float,   // 物品の単価の最安値
                cur_price: Float,   // 物品の現在の単価
                max_price: Float,   // 物品の単価の最高値
                quantity:  Int,     // 物品の発注数量
                state:     String,  // 個々の物品の発注の状態 *8
                billing_amount: Int // 請求額
            }],
            last_modified_date:    String,  // 最後に発注の状態を変更した日 *6
            last_modifier_code:    String,  // 最後に発注の状態を変更したユーザのコード
            last_modifier_account: String,  // 最後に発注の状態を変更したユーザのアカウント
            completed_date:        String,
            is_alive:              Bool     // この発注は消去されていない
        }],
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1: 予約
    * 2: 正規表現誤り
    * 3-254: 予約
    * 255: サーバエラー
2. 正規表現に誤りがない場合 (status != 2) は不要
3. 失敗時 (status != 0) は不要
4. 以下の何れかの値を取る
    * 'ORDINARY_ORDER': 通常発注
    * 'URGENCY_ORDER': 緊急発注
5.  以下の何れかの値を取る
    * 'REQUESTING': 依頼中
    * 'APPROVING': 承認待ち
    * 'APPROVED': 承認済み
    * 'NULLIFIED': 無効
    * 'COMPLETED': 完了
6. フォーマットは YYYY/MM/DD
7. 以下の何れかの値を取る
    * 'fax': FAX で発注
    * 'tel': 電話で発注
    * 'email': e-mail で発注
    * 'none': 発注は不要
8. 以下の何れかの値を取る
    * 'UNORDERED': 未発注
    * 'ORDERED': 発注済み
    * 'CANCELED': キャンセル
    * /\d{4}\/\d{2}\/\d{2} \d+(\.\d+)?/: 納品済み (日付の後に請求単価)


### 動作

以下の条件全てに合致する (つまり AND で結合される） 発注を検索して、返す。

1. ログインしているユーザが取り扱うことができ、
2. 且つ起案日が start_date と end_date の間で、
3. 更に state で真となっている何れかの状態であり、
4. 発注の起案番号に order_code の文字列を含み (order_code が空文字列でない場合)
5. trader_code が示す販売元が発注先である (trader_code が空文字列でない場合)


# <a name="changeOrderState">changeOrderState
### 概要

order_code で指定された発注の状態 (order_state) と備考 (order_remark) を変更する。


### 入力 - POST

    {
        order_id:      Int,      // 発注番号
        order_code:    String,   // 起案番号
        order_state:   String,   // *1
        order_remark:  String,   // 備考
        order_version: Int       // 発注のバージョン番号
    }

1. 以下の何れかの値を取る
* 'REQUESTING': 依頼中
* 'APPROVING': 承認待ち
* 'APPROVED': 承認済み
* 'NULLIFIED': 無効
* 'COMPLETED': 完了


### 出力

    {
        status:        Int, // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

発注のバージョン番号と order_version が一致する場合のみ更新する。
更新時、発注のバージョン番号を order_version + 1 する。
それ以外の説明は、自明なので割愛。


# <a name="changePassword">changePassword
### 概要

現在のユーザのパスワードを変更する。


### 入力 - POST

    {
        old: String,
        new: String
    }


### 出力

    {
        status: Int,    // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1: old が登録されているパスワードと一致しない
    * 2-254: 予約
    * 255: サーバエラー


### 動作

old が登録されているパスワードと一致する場合、それを new で置き替える。


# <a name="registerFooterMessage">registerFooterMessage
### 概要

フッタに表示するメッセージを登録する。


### 入力 - POST

    {
        message: String
    }


### 出力

    {
        status: Int,    // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

説明するまでもないので割愛。


# <a name="getFooterMessage">getFooterMessage
### 概要

registerFooterMessage() で登録されたフッタに表示するメッセージを返す。


### 入力 - GET

なし  


### 出力

    {
        status:  Int,   // *1
        message: String
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

説明するまでもないので割愛。


# <a name="pickMenuItemsToApplyCost">pickMenuItemsToApplyCost
### 概要

経費精算申請起案ページのプルダウンメニュー作成用。
以下のプルダウンメニュー用の項目を返す。

* 部門診療科
* 勘定科目


### 入力 - GET

なし  


### 出力

    {
        status:  Int,   // *1
        departments: [{ // *2
            code: String,   // 個々の部門診療科に割り当てられたコード
            name: String    // その部門診療科の名称 (表示用)
        }],
        account_titles: [{  //*2
            code: String,   // 個々の勘定科目に割り当てられたコード
            name: String    // その勘定科目の名前 (表示用)
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要

### 動作

ログインしているユーザの所属する部門診療科の ID (code) と名前を departments として返す。
pickMenuItemsForSearchPane と異なり、ログインしているユーザが SPD 所属であっても返るのは自分の所属する部門診療科しか返らない。
これは、発注の申請と異なり、経費精算の代理申請は (システム上) 許していないからである。

また、全ての勘定科目の ID と名前を account_titles として返す。



# <a name="bookCost">bookCost
### 概要

経費の精算申請を登録する。


### 入力 - POST

    {
        department_code:    String, // 経費の請求先となる部門診療科
        account_title_code: String, // 勘定科目
        cost_remark:        String, // 備考・連絡欄
        breakdowns: [{
            article:  String,   // 経費で購入した品目
            date:     String,   // 品目を購入した日付 *1
            quantity: Int,      // 購入した品目の個数
            price:    Int,      // 購入した品目の単価
            note:     String    // 摘要 / 備考
        }]
    }

1. フォーマットは YYYY/MM/DD


### 出力

    {
        status:    Int,     // *1
        cost_code: String   // 経費の精算申請の起案番号 *2
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要

### 動作

説明するまでもないので割愛。


# <a name="updateCost">updateCost
### 概要

経費の精算申請を更新する。

### 入力 - POST

    {
        cost_code:          String, // 経費の精算申請の起案番号
        account_title_code: String, // 勘定科目
        cost_remark:        String, // 備考・連絡欄
        breakdowns: [{
            article:  String,   // 経費で購入した品目
            date:     String,   // 品目を購入した日付 *1
            quantity: Int,      // 購入した品目の個数
            price:    Int,      // 購入した品目の単価
            note:     String    // 摘要 / 備考
        }]
    }

1. フォーマットは YYYY/MM/DD


### 出力

    {
        status:    Int,     // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー

### 動作

説明するまでもないので割愛。



# <a name="lookupCosts">lookupCosts
### 概要

経費の精算申請を検索する。


### 入力 - POST

    {
        start_date: String,     // 起案日の検索範囲の開始日 *1
        end_date:   String,     // 起案日の検索範囲の終了日 *1
        state: {
            is_approving: Bool, // 経費の精算申請が承認待ち
            is_approved:  Bool, // 経費の精算申請が承認済み
            is_rejected:  Bool  // 経費の精算申請が却下済み
        }
    }

1. フォーマットは YYYY/MM/DD


### 出力

    {
        status:  Int,   // *1
        costs: [{       // *2
            cost_id:            Int,    // 経費の精算申請の番号
            cost_code:          String, // 経費の精算申請の起案番号
            cost_remark:        String, // 備考・連絡欄
            cost_state:         String, // 経費の精算申請の状態 *3
            department_code:    String, // 経費精算の申請元である部門診療科のコード
            department_name:    String, // 経費精算の申請元である部門診療科の名前
            drafting_date:      String, // 起案日 *4
            drafter_code:       String, // 起案者のユーザコード
            drafter_account:    String, // 起案者のアカウント
            drafter_name:       String, // 起案者の名前
            account_title_code: String, // 勘定科目のコード
            account_title_name: String, // 勘定科目の名前
            breakdowns: [{              // 購入した物品の詳細
                date:     String,   // 購入日*3
                article:  String,   // 購入した物品の品名
                quantity: Int,      // 購入した物品の個数
                price:    Int,      // 購入した物品の単価
                note:     String    // 摘要・備考
            }],
            fixed_date: String  // 承認日 *4
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要
3. 以下の何れかの値を取る
    * 'APPROVING': 承認待ち
    * 'APPROVED':  承認済み
    * 'REJECTED':  却下
4. フォーマットは YYYY/MM/DD


### 動作

ログインしているユーザの権限によって、検索対象が異なる。

* privileged.approve が真: 全経費精算申請が検索対象
* privileged.approve が偽
    * ログインしているユーザが起案した経費精算 及び
    * departments.approve が真となっている部門診療科の経費精算


# <a name="fixCost">fixCost
### 概要

経費の精算申請を承認 / 却下する。


### 入力 - POST

    {
        cost_id:     Int,       // 経費の精算申請番号
        cost_code:   String,    // 経費の精算申請の起案番号
        cost_remark: String,    // 備考・連絡欄
        cost_state:  String,    // 経費精算の状態の遷移先 (承認若しくは却下)*1
        fixed_date:  String     // 承認 / 却下日 *2
    }

1. 以下の何れかの値を取る
    * 'APPROVED': 承認済み
    * 'REJECTED': 却下
2. フォーマットは YYYY/MM/DD


### 出力

    {
        status:  Int,   // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

経費の精算申請の状態を cost_state に遷移させる。
また、この時の日付を確定日として記録しておく。


# <a name="tellAvailableDepartments">tellAvailableDepartments
### 概要

ログインしているユーザの管理対象である部門診療科の一覧を返す。


### 入力 - GET

なし


### 出力

    {
        status: Int,    // *1
        departments: [{ // *2
            code: String,   // 個々の部門診療科に割り当てられたコード
            name: String    // その部門診療科の名称 (表示用)
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要


### 動作

ログインしているユーザに user.privileged.administrate が立っている場合、全部門診療科を返す。
そうでなければ user.departments の administrate が立っている部門診療科を返す。


# <a name="listUsers">listUsers
### 概要

部門診療科に所属しているユーザの一覧を返す。


### 入力 - POST

    {
        department_code: String
    }


### 出力

    {
        status: Int,    // *1
        users: [{       // *2
            id:      Int,       // ユーザ番号 (個々のユーザでユニークな番号、DB 内部で利用)
            account: String,
            name:    String,
            email:   String,
            privileged: {
                administrate:     Bool,   // 予算、ユーザなどの管理権限
                draft_ordinarily: Bool,   // 通常発注の起案権限
                draft_urgently:   Bool,   // 緊急発注の起案権限
                process_order:    Bool,   // 承認済み発注の処理 (納品処理など) 権限
                approve:          Bool    // 全発注 / 経費精算の承認権限
            },
            departments: [{
                code:             String, // このユーザが所属する部門診療科のコード
                administrate:     Bool,   // 当該部門診療科での予算、ユーザなどの管理権限
                draft_ordinarily: Bool,   // 当該部門診療科での通常発注起案権限
                draft_urgently:   Bool,   // 当該部門診療科での緊急発注起案権限
                process_order:    Bool,   // 当該部門診療科での承認済み発注の処理権限 (納品処理など)
                approve:          Bool    // 当該部門診療科での全発注 / 経費精算の承認権限
            }]
        }]
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要

### 動作

説明するまでもないので割愛


# <a name="registerUser">registerUser
### 概要

新規ユーザを登録する。


### 入力 - POST

    {
        account:    String, // アカウント
        name:       String, // 氏名
        passphrase: String, // パスワード
        email:      String, // メールアカウント
        privileged: {   // 以下を全部門診療科に跨って処理する特権
            administrate:     Bool,     // 予算、ユーザなどの管理権限
            draft_ordinarily: Bool,     // 通常発注の起案権限
            draft_urgently:   Bool,     // 緊急発注の起案権限
            process_order:    Bool,     // 発注の (納品などの) 処理権限
            approve:          Bool      // 発注 / 経費生産の承認権限
        },
        departments: [{
            code:             String, // ユーザが所属する部門診療科のコード
            administrate:     Bool,   // 当該部門診療科での予算、ユーザなどの管理権限
            draft_ordinarily: Bool,   // 当該部門診療科での通常発注起案権限
            draft_urgently:   Bool,   // 当該部門診療科での緊急発注起案権限
            process_order:    Bool,   // 当該部門診療科での承認済み発注の処理権限 (納品処理など)
            approve:          Bool    // 当該部門診療科での全発注 / 経費精算の承認権限
        }]
    }


### 出力
    {
        status: Int     // *1
    }

1. 以下の何れかの値を取る
    * 0: 登録成功
    * 1: アカウント重複
    * 2-244: 予約
    * 255: サーバエラー


### 動作

アカウントが既に (eraseUser で) 消去したユーザと重複した場合も status: 1 を返すこと。
それ以外、特に説明するまでもないので割愛。


# <a name="updateUser">updateUser
### 概要

既存のユーザの情報を更新する。


### 入力 - POST

    {
        id:         Int,    // ユーザ番号 (個々のユーザでユニークな番号、DB 内部で利用)
        account:    String, // アカウント
        name:       String, // 氏名
        passphrase: String, // パスワード
        email:      String, // メールアカウント
        privileged: {   // 以下を全部門診療科に跨って処理する特権
            administrate:     Bool,     // 予算、ユーザなどの管理権限
            draft_ordinarily: Bool,     // 通常発注の起案権限
            draft_urgently:   Bool,     // 緊急発注の起案権限
            process_order:    Bool,     // 発注の (納品などの) 処理権限
            approve:          Bool      // 発注 / 経費生産の承認権限
        },
        departments: [{
            code:             String, // ユーザが所属する部門診療科のコード
            administrate:     Bool,   // 当該部門診療科での予算、ユーザなどの管理権限
            draft_ordinarily: Bool,   // 当該部門診療科での通常発注起案権限
            draft_urgently:   Bool,   // 当該部門診療科での緊急発注起案権限
            process_order:    Bool,   // 当該部門診療科での承認済み発注の処理権限 (納品処理など)
            approve:          Bool    // 当該部門診療科での全発注 / 経費精算の承認権限
        }]
    }


### 出力
    {
        status: Int     // *1
    }

1. 以下の何れかの値を取る
    * 0: 登録成功
    * 1-244: 予約
    * 255: サーバエラー


### 動作

account で識別されるユーザの情報を送信した内容に更新するのだが、以下の点に注意。

##### passphrase

中身が空文字列だった場合、DB に保存されたパスワードはそのままとする。
空文字列以外の場合、DB に保存されたパスワードを passphrase で置き換える。

##### departments

updateOrder の products と同様、DB に登録されている所属する部門診療科の情報を一旦消去して、departments の内容で置き換える。


# <a name="eraseUser">eraseUser
### 概要

登録されたユーザを消去 (されてしまったかのように) する


### 入力 - POST

    {
        id:      Int,    // ユーザ番号 (個々のユーザでユニークな番号、DB 内部で利用)
        account: String
    }


### 出力

    {
        status: Int     // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー

### 動作

説明するまでもないので割愛。


# <a name="pickMenuItemsToManageProducts">pickMenuItemsToManageProducts
### 概要

物品登録ページの、以下を選択するプルダウンメニューを作成するために、
それぞれのメニューの項目を返す。

1. 全ての部門診療科(department)
2. 全ての品目 (category)
3. 全ての販売元 (trader)


### 入力 - GET

なし

### 出力

    {
        status: Int,    // *1
        departments: [{     // *2
            code: String,   // 個々の部門診療科に割り当てられたコード
            name: String    // その部門診療科の名称 (表示用)
        }],

        categories: [{      // *2
            code: String,   // 個々の品目に割り当てられたコード
            name: String    // その品目の名称 (表示用)
        }],

        traders: [{         // *2
            code: String,   // 個々の販売元に割り当てられたコード
            name: String    // その販売元の名称 (表示用)
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー

2. 成功しなかった場合には不要


### 動作

pickMenuItemsForSearchPane と良く似ているが、
こちらはログインしているユーザの所属部門診療科に関係なく、
DB に登録されている全ての項目 (但し削除された項目を除く) を返す点が異なる。
それ以外は、入力も出力のデータ形式も同じ。


# <a name="searchProducts">searchProducts
### 概要

検索条件に合致する物品を返す。


### 入力 - POST

    {
        department_code: String,    // 物品を発注可能な部門診療科のコード
        category_code:   String,    // 物品の品目コード
        trader_code:     String,    // 物品の販売元のコード
        search_text:     String     // 物品名で自由に検索するためのテキスト
    }
        

### 出力

    {
        status: Int,    // *1
        reason: String  // 正規表現誤りの理由 *2
        products: [{    // *3
            code:             String,       // 物品のコード
            name:             String,       // 物品の品名
            category_code:    String,       // 物品の所属する品目のコード
            maker:            String,       // 物品の製造元
            is_common_item:   Bool,         // 全部門診療科で購入可能であることを示すフラグ
            department_codes: [ String ],   // 物品を購入できる部門診療科のコードの配列
            trader_code:      String,       // 物品の販売元のコード
            min_price:        Float,        // 最安単価
            cur_price:        Float,        // 現在単価
            max_price:        Float,        // 最高単価
            note:             String,       // 備考
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1: 検索件数過多 (1,000 件以上の場合)
    * 2: 正規表現誤り
    * 3-254: 予約
    * 255: サーバエラー

2. 正規表現に誤りがない場合 (status != 2) は不要
3. 失敗時 (status != 0) は不要

### 動作

以下の条件に合致する (つまり AND で結合される) 物品を検索して、返す。

1. 且つ department_code が示す部門診療科が発注可能で (全部門診療科で購入可能な物品を含む)
2. 且つ category_code が示す品目に所属し、
3. 且つ trader_code が示す販売元が取り扱っていて、
4. 更に search_text のテキストを物品名に含んでいる

条件が空の場合は、検索条件から外れる。


# <a name="registerProduct">registerProduct
### 概要

新規に物品を登録する。


### 入力 - POST

    {
        name:             String,       // この物品の品名
        category_code:    String,       // この物品の所属する品目のコード
        maker:            String,       // この物品の製造元
        is_common_item:   Bool,         // この物品が全部門診療科で購入可能であることを示すフラグ
        department_codes: [ String ],   // この物品を購入可能な部門診療科のコードの配列
        trader_code:      String,       // この物品の販売元のコード
        min_price:        Float,        // この物品の最安単価
        cur_price:        Float,        // この物品の現在単価
        max_price:        Float,        // この物品の最高単価
        note:             String,       // この物品の備考
    }

### 出力

    {
        status: Int // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

自明なので割愛


# <a name="updateProduct">updateProduct
### 概要

既に登録されている物品情報を更新する。


### 入力 - POST

    {
        code:             String,       // この物品のコード
        name:             String,       // この物品の品名
        category_code:    String,       // この物品の所属する品目のコード
        maker:            String,       // この物品の製造元
        is_common_item:   Bool,         // この物品が全部門診療科で購入可能であることを示すフラグ
        department_codes: [ String ],   // この物品を購入可能な部門診療科のコードの配列
        trader_code:      String,       // この物品の販売元のコード
        min_price:        Float,        // この物品の最安単価
        cur_price:        Float,        // この物品の現在単価
        max_price:        Float,        // この物品の最高単価
        note:             String,       // この物品の備考
    }

### 出力

    {
        status: Int // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

code で識別される物品の情報を、受信した情報で丸ごと置き換える。


# <a name="eraseProduct">eraseProduct
### 概要

指定された物品情報を消去する。


### 入力 - POST

    {
        code: String    // 消去する物品のコード
    }


### 出力

    {
        status: Int // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

自明なので割愛


# <a name="tellAllDepartments">tellAllDepartments
### 概要

DB に登録されている部門診療科を全て返す。


### 入力 - GET

なし


### 出力
    {
        status: Int,    // *1
        departments: [{ // *2
            code: String,   // 部門診療科のコード
            name: String,   // 部門診療科の名前
            abbr: String,   // 部門診療科の略称
            tel:  String    // 部門診療科の電話番号
        }]
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要


### 動作

自明なので割愛


# <a name="tellAllCategories">tellAllCategories
### 概要

DB に登録されている品目を全て返す。


### 入力 - GET

なし


### 出力
    {
        status: Int,    // *1
        categories: [{  // *2
            code: String,   // 品目のコード
            name: String    // 品目の名前
        }]
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要


### 動作

自明なので割愛


# <a name="tellAllTraders">tellAllTraders
### 概要

DB に登録されている販売元を全て返す。


### 入力 - GET

なし


### 出力
    {
        status: Int,    // *1
        traders: [{     // *2
            code:          String,  // 販売元のコード
            name:          String,  // 販売元の名前
            tel:           String,  // 販売元の電話番号
            fax:           String,  // 販売元の FAX 番号
            email:         String,  // 販売元の E-Mail アドレス
            communication: String   // 発注方法*3
        }]
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要
3. 以下の何れかの値を取る
    * 'fax': FAX で発注
    * 'tel': 電話で発注
    * 'email': e-mail で発注
    * 'none': 発注は不要

### 動作

自明なので割愛


# <a name="registerItem">registerItem
### 概要

入力で指定された、以下の何れかの項目を登録する。

* 部門診療科
* 品目
* 販売元


### 入力 - POST

##### 部門診療科を登録する場合

    {
        target: 'DEPARTMENTS',
        item:   {
            name: String,   // 部門診療科名
            abbr: String,   // 部門診療科の略称
            tel:  String,   // 部門診療科の電話番号
        }
    }

##### 品目を登録する場合

    {
        target: 'CATEGORIES',
        item:   {
            name: String,   // 品目名
        }
    }

##### 販売元を登録する場合

    {
        target: 'TRADERS',
        item:   {
            name:          String,   // 販売元名
            tel:           String,   // 販売元の電話番号
            fax:           String,   // 販売元の FAX 番号
            email:         String,   // 販売元の E-Mail アドレス
            communication: String,   // 発注方法*1
        }
    }

1. 以下の何れかの値を取る
    * 'fax': FAX で発注
    * 'tel': 電話で発注
    * 'email': e-mail で発注
    * 'none': 発注は不要


### 出力
    {
        status: Int,    // *1
        code:   String  // 登録時に付与されたユニークなコード*2
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要


### 動作

自明なので割愛


# <a name="updateItem">updateItem
### 概要

入力で指定された、以下の何れかの項目を更新する。

* 部門診療科
* 品目
* 販売元


### 入力 - POST

##### 部門診療科を更新する場合

    {
        target: 'DEPARTMENTS',
        code:   String,     // 更新する部門診療科のコード
        item:   {
            name: String,   // 部門診療科名
            abbr: String,   // 部門診療科の略称
            tel:  String,   // 部門診療科の電話番号
        }
    }

##### 品目を登録する場合

    {
        target: 'CATEGORIES',
        code:   String,     // 品目のコード
        item:   {
            name: String,   // 品目名
        }
    }

##### 販売元を登録する場合

    {
        target: 'TRADERS',
        code:   String,             // 販売元のコード
        item:   {
            name:          String,  // 販売元名
            tel:           String,  // 販売元の電話番号
            fax:           String,  // 販売元の FAX 番号
            email:         String,  // 販売元の E-Mail アドレス
            communication: String,  // 発注方法*1
        }
    }

1. 以下の何れかの値を取る
    * 'fax': FAX で発注
    * 'tel': 電話で発注
    * 'email': e-mail で発注
    * 'none': 発注は不要

### 出力
    {
        status: Int,    // *1
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー


### 動作

code で識別される項目 (部門診療科、品目若しくは販売元の何れか) を、
送信されてきたデータの item で (変更があるなしに係わらず) 置き換える。


# <a name="eraseItem">eraseItem
### 概要

入力で指定された、以下の何れかの項目を削除する。

* 部門診療科
* 品目
* 販売元


### 入力 - POST
    {
        target: String,     // *1
        code:   String      // 消去対象 (項目) のコード
    }

1. 以下の何れかの文字列をとる
    * 'DEPARTMENTS' (部門診療科を削除する場合)
    * 'CATEGORIES'  (品目を削除する場合)
    * 'TRADERS'     (販売元を削除する場合)


### 出力
    {
        status: Int //*1
    }

1. 以下の何れかの値を取る
    * 0: 認証成功
    * 1-244: 予約
    * 255: サーバエラー

### 動作

自明なので割愛


# <a name="collectBudgetsAndIncomes">collectBudgetsAndIncomes
### 概要

ログインしているユーザの所属する各部門診療科の、指定された年度の予算と、各月の収入の一覧を返す。


### 入力 - POST

    {
        year: Int   // 年度 (もちろん西暦)
    }


### 出力

    {
        status: Int,            // *1
        budgets_and_incomes: [{ // *2
            department_code: String,    // 部門診療科のコード
            department_name: String,    // 部門診療科の名前
            budget:          Int,       // 部門診療科に割り当てられた、入力で指定された年度の予算額
            incomes:         [Int]      // *3
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要
3. 4 月から翌年 3 月までの収入、即ち 12 個の整数値が並ぶ


### 動作

ログインしているユーザの権限が privileged.administrate == true の場合、
全部門診療科のデータが返る。
そうでない場合、ログインしているユーザの所属している部門診療科のデータだけが返る。

ある部門診療科が入力で指定された年度の途中で消去されていても、その部門診療科は返ることに注意 (翌年度からは消える)。
また、入力で指定された年度が、去年度以前であるのか、今年度であるのかで、返す部門診療科は以下のように異なる (場合がある)。

##### 去年度以前

データは fix されているものとして、記録された部門診療科のみ返す。


##### 今年度

年度の途中で新たに追加された (未だ記録されていない) 部門診療科があれば、その診療科も返す (この API が発行された時点では、その診療科を記録する必要はない。次の bookBudgetsAndIncomes で記録する)。
その時、予算と各月の収入は 0 で初期化する。


# <a name="bookBudgetsAndIncomes">bookBudgetsAndIncomes

### 概要

各部門診療科の、指定された年度の予算と、各月の収入の一覧を記録する。


### 入力 - POST

    {
        year: Int,                      // 年度
        budgets_and_incomes: [{
            department_code: String,    // 部門診療科のコード
            budget:          Int,       // その部門診療科のその年度の予算額
            incomes:         [Int]      // *1
        }]
    }

1. 4 月から翌年 3 月までの収入、即ち 12 個の整数値が並ぶ


### 出力

    {
        status: Int     // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー


### 動作

当該年度に、指定された部門診療科が既に記録されていれば、指定されたデータで上書きする。
存在しなければ、新たに記録する。


# <a name="computeOutgoes">computeOutgoes

### 概要

完了済みの発注と承認済みの経費申請から、ログインしているユーザの所属する部門診療科毎の、指定された年度の各月の出費を計算して返す。


### 入力 - POST

    {
        year: Int   // 年度
    }


### 出力
    {
        status: Int,    // *1
        outgoes: [{     // *2
            department_code: String,    // 部門診療科のコード
            department_name: String,    // 部門診療科の名前
            outgoes:         [{         // *3
                orders: Int,
                costs   Int
            }]
        }]
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー
2. 成功しなかった場合には不要
3. 4 月から翌年 3 月までの出費、即ち 12 個の構造体が並ぶ


### 動作

ログインしているユーザの権限が privileged.administrate == true の場合、
全部門診療科のデータが返る。
そうでない場合、ログインしているユーザの所属している部門診療科のデータだけが返る。

その他は、自明なので割愛。


# <a name="generateCSVs">generateCSVs

### 概要

サーバに、その時点での DB の (一部のデータの) CSV のアーカイブ (tgz ファイル) を新規に生成する。

### 入力 - GET

なし


### 出力
    {
        status: Int // *1
    }

1. 以下の何れかの値を取る
    * 0: 成功
    * 1-254: 予約
    * 255: サーバエラー

### 動作

説明するまでもないので割愛。


# <a name="csvs.tgz">csvs.tgz

### 概要

generateCSVs で生成した CSV のアーカイブ ファイルcsvs.tgz をダウンロードする。


### 入力 - GET

なし


### 出力

ファイル


### 動作

説明するまでもないので割愛。
