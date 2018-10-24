redux-pluto では入力フォームの制御やバリデーションに [redux-form](https://github.com/erikras/redux-form) を使用してます。  
[redux-form](https://github.com/erikras/redux-form) を使用して入力フォームを作成し、入力した値をAPIに送信してみましょう。

# モックAPIの準備
まずは form で入力した情報の送信先であるところの API 定義から作成していきましょう。

## agreed に post リクエスト用のAPIを用意
path が '/hello' method が post のAPIを追加しましょう。

**spec/agreed/hello/postComment.js**
```diff
+module.exports = {
+  request: {
+    path: "/hello",
+    method: "POST",
+    body: {
+      text: "{:text}", // request body 内の text 
+    },
+    values: {
+      text: "hello",
+    },
+  },
+  response: {
+    body: {
+      results: {
+        id: "{randomString:id}", // random な id
+        text: "{:text}", // request で送られてきた text
+      },
+    },
+  },
+};
```

次に定義したファイルを agreed.js ファイルに追加し、export させます。
  
**spec/agreed/agreed.js**
```diff
   "./hello/getComments.js",
+  "./hello/postComment.js",
 ];
```

# BFFの service に送信用の処理を追加
```diff
-import { read } from "./utils";
+import { read, create } from "./utils";

~~~
   read(req, resource, params = {}, config) {
     return read(this.axios, this.name, this.pathname, params, {});
   }
+  // create method を追加
+  create(req, resource, params, body, config) {
+    return create(this.axios, this.name, this.pathname, body, params, {});
+  }
 }
```

# 入力値をAPIに送信する処理の作成
## BFF の API に値を送信する処理の追加
step4 と同様に リクエストを飛ばす処理を作成するので、  
リクエスト送信・成功・失敗それぞれの Action type, ActionCreater, Reducer を作成します。 

**src/shared/redux/modules/hello.js**
```diff
-import { fetchrRead } from "redux-effects-fetchr";
+import { fetchrRead, fetchrCreate } from "redux-effects-fetchr";
~~~
+// comment 送信用のAction type 定義
+const [
+  HELLO_POST_COMMENT_REQUEST,
+  HELLO_POST_COMMENT_SUCCESS,
+  HELLO_POST_COMMENT_FAIL,
+] = createAsyncActionTypes(`${HELLO}/post/comments`);
+
+// comment 送信用のActionCreater 定義
+export const postCommentRequest = createAction(HELLO_POST_COMMENT_REQUEST);
+export const postCommentSuccess = createAction(HELLO_POST_COMMENT_SUCCESS);
+export const postCommentFail = createAction(HELLO_POST_COMMENT_FAIL);
+
+export function postComment(body: { text: string }) { // formから送信された値を body として受け取る
+  return steps(
+    postCommentRequest({ resource: "hello", body }),
+    ({ payload }) => fetchrCreate(payload), // name が hello の service の create メソッドを呼び出す
+    [postCommentSuccess, postCommentFail],
+  );
+}
~~~

export default handleActions(
~~~

+    [HELLO_POST_COMMENT_REQUEST]: state => ({
+      ...state,
+      loading: true,
+      loaded: false,
+    }),
+    [HELLO_POST_COMMENT_SUCCESS]: (state, action) => {
+      const {
+        payload: {
+          data: {
+            results: { id, text },
+          },
+        },
+      } = action;
+      // リクエスト成功時には comments 配列に、response されたコメントを追加する。
+      return {
+        ...state,
+        comments: [...state.comments, { id, text }],
+        loading: false,
+        loaded: true,
+      };
+    },
+    [HELLO_POST_COMMENT_FAIL]: (state, action) => {
+      const { error } = action;
+      return {
+        ...state,
+        error,
+        loading: false,
+        loaded: false,
+      };
+    },
```

# フォームの作成
reducer の準備が整ったので、次は画面上で値を入力するフォームを作成していきます

## component に reduxForm を追加する

**organisms/Hello/index.js**
```diff
 import { asyncLoader } from "redux-async-loader";
 import { changeVisibility, getComments } from "../../../redux/modules/hello";
+import { reduxForm } from "redux-form";
 import Hello from "./Hello";

 export default compose(
 ~~~
 
       onChangeVisibility: () => dispatch(changeVisibility()),
     }),
   ),
+  reduxForm({
+    form: "hello", // reduxForm に 'hello' という名前をつけて HOC 追加する
+  }),
 )(Hello);
```

**organisms/Hello/Hello.js**
```diff
 /* @flow */
 import React from "react";
+import { Field } from "redux-form";
~~~

       </button>
+      <div>
+        <Field name="text" component="input" type="text" />
+      </div>
     </div>
   );
 }
```

### 動作確認
store を見ると、form.hello としてフォームが追加されており、  
テキストフィールドに入力することでその値が store に反映されている事がわかります。  

![](https://github.com/hiro-ueda/redux-pluto/wiki/images/step4_confirm_devtool.png)  


## submit処理を追加する
### form を追加する
Redux Form から値を取得するために、form タグ を追加し、入力値を handleSubmit で処理するように変更します。  
  
Container component  
reduxForm 内に handleSubmit が発火した際に form の値を Store に dispatch するonSubmit(values, dispatch)関数を定義します。  
第１引数の values には form 内に定義した field の values オブジェクトが入ります。  

**organisms/Hello/index.js**
```diff
 import { asyncLoader } from "redux-async-loader";
-import { changeVisibility, getComments } from "../../../redux/modules/hello";
+import {
+  changeVisibility,
+  getComments,
+  postComment, // postComment をインポート
+} from "../../../redux/modules/hello";
~~~

   reduxForm({
     form: "hello",
+    onSubmit(values, dispatch) {
+      dispatch(postComment(values));
+    },
   }),
 )(Hello);
```

Presentational component  
form と submit 用の button を追加します。  

**organisms/Hello/Hello.js**
```diff
~~~

type Props = {
   isVisible: boolean,
   comments: Array<{ id: string, text: string }>,
   onChangeVisibility: Function,
+  handleSubmit: Function,
 };

 export default function Hello(props: Props) {
-  const { isVisible, onChangeVisibility, comments } = props;
+  const { isVisible, onChangeVisibility, comments, handleSubmit } = props;
~~~

       </button>
-      <div>
-        <Field name="text" component="input" type="text" />
-      </div>
+      <form onSubmit={handleSubmit}>
+        <div>
+          <Field name="text" component="input" type="text" />
+          <button type="submit">submit</button>
+        </div>
+      </form>
     </div>
   );
 }
```

# 動作確認
テキストを入力して submit ボタンをクリックすると API に値が送信され、そのレスポンスにより画面が書き換わります。
![](https://github.com/hiro-ueda/redux-pluto/wiki/images/step4_after_post.png)  

[このSTEPのソースコード](https://github.com/hiro-ueda/redux-pluto/commit/1165e0448649a05a6d92ddde243b87fe230112c8)