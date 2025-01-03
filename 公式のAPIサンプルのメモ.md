# BasicAuth ミドルウェアを使う
- https://gin-gonic.com/ja/docs/examples/using-basicauth-middleware/
  - 本当に昔のBasic認証を使うDEMO
  - geminiくんが回答の共有ができなかったため、リンクはなし

# body を異なる構造体にバインドするには
- https://gin-gonic.com/ja/docs/examples/bind-body-into-dirrerent-structs/
  - https://chatgpt.com/share/677543e5-d030-8008-85e7-0a9b44fe8b6d
  - リクエストの本文を使う系では1回しか取得できないという話
    - 対象：JSON、XML、...
    - 対象外：Formとか
# cookieの設定と取得
- https://gin-gonic.com/ja/docs/examples/cookie/
  - 使う方法はシンプルに見える
  - 使うような、使わないような。。。
  - 使うなら自作関数 or ライブラリ探しかなぁ

# GET,POST,PUT,PATCH,DELETE,OPTIONS メソッドを使う
- https://gin-gonic.com/ja/docs/examples/http-method/
  - シンプル
  - 特筆点
    - デフォルトポートは8080
    - 環境変数PORTが優先
    - `router.Run(":3000") `でハードコーディング可能

# Let's Encrypt のサポート
- https://gin-gonic.com/ja/docs/examples/support-lets-encrypt/
  - https://chatgpt.com/share/6775481c-eab4-8008-886b-0009fc17365e
  - Renderで使う？
  - 使うなら参考になるかも？

# Multipart/Urlencoded されたデータをバインドする
- https://gin-gonic.com/ja/docs/examples/multipart-urlencoded-binding/
- https://chatgpt.com/share/67754968-2da0-8008-b2e2-22bf767030b6
  - 要するに、「Multipart/Urlencode」のFormも、構造体へ簡単にマッピングできるという話

# Multipart/Urlencoded フォーム
- https://gin-gonic.com/ja/docs/examples/multipart-urlencoded-form/
- https://chatgpt.com/share/67754a50-c3c0-8008-8f8a-00b666a229b3
  - 要するに1個ずつFormを取る話
  - 通常：`c.PostForm("key")`
  - デフォルト値を入れれる：`c.DefaultPostForm("key", "defaultValue")`

# PureJSON
- https://gin-gonic.com/ja/docs/examples/pure-json/
  - `c.JSON(,)`は**HTML文字をエスケープ**する
  - `c..PureJSON`だと、エスケープせずにやってくれる

# SecureJSON
- https://gin-gonic.com/ja/docs/examples/secure-json/
- https://chatgpt.com/share/67754d21-ff04-8008-97a2-c6174bd6912b
  - JSON ハイジャックの話。具体的には↑
  - まとめると「変なサイトを踏んだ人が、正規のAPIアクセスをしたうえで自分の情報等を外部に送ってしまう」という話
  - CORSやオブジェクトのレスポンスをしないなら、**使うべきかも**

# URLをバインドする
- https://gin-gonic.com/ja/docs/examples/bind-uri/
- URLのパスパラメータを**構造体にbindする**ときに、`c.ShouldBindUri(&person)`を使うという話

# ルーティングをグループ化する
- https://gin-gonic.com/ja/docs/examples/grouping-routes/
- 「/v1」、「/v2」の下は、このルーティングみたいなことができる

# カスタム HTTP 設定
- https://gin-gonic.com/ja/docs/examples/custom-http-config/
  - HTTPのタイムアウトとかを自分で設定したいときとかに使う

# カスタムバリデーション
- https://gin-gonic.com/ja/docs/examples/custom-validators/
- その名の通り。
  - ↓みたいな雰囲気
```go
func bookableDate(
	v *validator.Validate, topStruct reflect.Value, currentStructOrField reflect.Value,
	field reflect.Value, fieldType reflect.Type, fieldKind reflect.Kind, param string,
) bool
```

# カスタムミドルウェア
- https://gin-gonic.com/ja/docs/examples/custom-middleware/
- [ChatGPTの追加解説](https://chatgpt.com/share/677656ce-6028-8008-aa44-9a0c2ac0633e)
- 同じく、その名の通り。
  - Controllerが取得できるような値をcに仕込むこともできる

# カスタムログファイル
- https://gin-gonic.com/ja/docs/examples/custom-log-format/
- nginxみたいに、ログの形式等を変えれる

# クエリ文字列あるいはポストされたデータをバインドする
- https://gin-gonic.com/ja/docs/examples/bind-query-or-post/
- クエリパラメータのbindの話

# クエリ文字列のパラメータ
- https://gin-gonic.com/ja/docs/examples/querystring-param/
- 1個ずつ取得する方の話

# クエリ文字列のみバインドする
- https://gin-gonic.com/ja/docs/examples/only-bind-query-string/
- 通常の`c.ShoudBind`はJSON等を優先する
  - → `c.ShouldBindQuery(&person)`では、クエリ文字列のみをバインドして、ボディーを無視する
- クエリ文字列を使いたい場合は、基本コレでいいかもしれない。

# クエリ文字列やフォーム投稿によるパラメータをマッピングする
- https://gin-gonic.com/ja/docs/examples/map-as-querystring-or-postform/
- Map時の処理

# セキュリティ・ヘッダ
- https://gin-gonic.com/ja/docs/examples/security-headers/
  - ヘッダーの追加方法
- https://chatgpt.com/share/677789cc-8fd4-8008-a580-e4f59a0e48d0
  - ChatGPTによる設定内容の解説（設定の中身は少し緩めらしい）

# テンプレートを含めた1つのバイナリをビルドする
- https://gin-gonic.com/ja/docs/examples/bind-single-binary-with-template/
- https://chatgpt.com/share/67778a90-6788-8008-bdbe-26e7f29c0b42
  - 静的ファイルもバイナリに入れてしまおう！ という話らしい。

# パスに含まれるパラメータ
- https://gin-gonic.com/ja/docs/examples/param-in-path/
- https://chatgpt.com/share/67778b7d-3ed4-8008-9911-5a8f8f8ab7a6
  - ワイルドカードも使える という話？
  - ルーターの上から順に評価されていく。

# ファイルアップロード
- [単体](https://gin-gonic.com/ja/docs/examples/upload-file/single-file/)
- [複数](https://gin-gonic.com/ja/docs/examples/upload-file/multiple-file/)
  - MDNとかによると、**ファイル名はサーバー側のルールで書き換えるべし**らしい。

# フォーム投稿されたリクエストを構造体にバインドする
- https://gin-gonic.com/ja/docs/examples/bind-form-data-request-with-custom-struct/
- Ginでは、構造体のフィールドに`form`タグを用いることで、フォームデータを簡単にバインドできる。
- ネストされた構造体は`form`タグを利用可能だが、空の構造体や自己参照の構造体はサポート外。
- サンプルコードでは、複数の構造体（`StructB`、`StructC`、`StructD`）でネスト構造を使ったフォームデータのバインド例を示している。

# フォーム投稿によるクエリ文字列
- https://gin-gonic.com/ja/docs/examples/query-and-post-form/
- POSTのFormの処理例
  - クエリ文字列 & フォームデータの**両方**から取得するような例

# ミドルウェアを利用する
- https://gin-gonic.com/ja/docs/examples/using-middleware/
- ミドルウェアのカスタマイズや認証等をグルーピングで差し込む方法等

# ミドルウェア内の Goroutine
- https://gin-gonic.com/ja/docs/examples/goroutines-inside-a-middleware/
- GoroutineでAsync処理をするときは「**オリジナルのcontextを使用しない‼️**」
- 試してみた
  - [🔧ginのミドルウェアでgoroutine(async)な処理を試しに動かした](https://github.com/Shion-Serizawa/learnGin/commit/b97b93165e00f8906ffa3d5bef40c5a1c5a189da)

# モデルへのバインディングとバリデーションする
- https://gin-gonic.com/ja/docs/examples/binding-and-validation/
- Bindの種類
  - 「Must bind」→エラー時に自動で400をレスポンスをいれてしまう
  - 「Should bind」→開発者がerrでハンドリングする
- バリデーション
  - [バリデーションについてのドキュメント](https://pkg.go.dev/github.com/go-playground/validator/v10#hdr-Baked_In_Validators_and_Tags)

# リダイレクト
- https://gin-gonic.com/ja/docs/examples/redirects/
- 内部パス、外部URLの両方に対応

# ログファイルへ書き込むには
- https://gin-gonic.com/ja/docs/examples/write-log/
- 通常はコンソールなので、ファイルに変える方法

# 静的ファイルを返す
- https://gin-gonic.com/ja/docs/examples/serving-static-files/
- そのまま