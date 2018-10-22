http://localhost:3000/hello としてアクセスできる画面を追加してみましょう。  
  
  
  
  
redux-protoではUIデザイン手法に[atomic design](http://bradfrost.com/blog/post/atomic-web-design/)を採用しています。  
  
>[atomic design](http://bradfrost.com/blog/post/atomic-web-design/)    
>サイトの構成に使用するコンポーネントを以下の粒度で最小単位まで分解し、それらを組み合わせることでより大きなコンポーネントやページを作成する手法    
> - ATOMS: 画面を構成する要素の最少単位 ラベルやインプット項目など    
> - MOLECULES: Atomsを組み合わせて作成された要素　検索フォームなど    
> - ORGANISMS: 複数のMoleculesやAtomsを組み合わせたもの、ヘッダーやフッターなど    
> - TEMPLATES: 複数のOrganisms等を組み合わせたデータの入っていない画面の雛形　ワイヤーフレームとなるもの    
  
## コンポーネントを追加する  
redux-protoではコンポーネント作成に[React.js](https://facebook.github.io/react/)を使って行います。Reactになじみのない方は先に[Reactチュートリアル](https://reactjs.org/tutorial/tutorial.html)を一読してみてください。  
  
>[React.js](https://facebook.github.io/react/)    
>コンポーネントを作成し、それらを組み合わせて複雑な画面を構築するライブラリ    
>コンポーネントはツリー構造になっており、親は子に「props」として読込専用の値を渡すことができる    
>Virtual DOMという仮想的なDOMでDOM構造を管理しており、描画までの計算コストが低い    
  
ここではまず、organismsコンポーネントを作成してみましょう。  
上の説明では organismsは「複数のMoleculesやAtomsを組み合わせたもの」と書きましたが、今回作成するのは単純に「Hello!」と表示するだけのシンプルなコンポーネントです。  
atoms（原子）や molecules（分子）は基本的に単体で画面表示に使われることはなく organisms（有機物）になって初めて templates（画面）に利用されます。  
今回は、作成したページがすぐに画面から確認できるように簡単な organisms を作っていきます。  
  
今から作成するorganismsは下の画像の青い枠で囲った箇所に利用します。  
  
ASG フロントエンド > step2_画面を追加する > スクリーンショット 2017-11-20 16.37.19.png  
  
organisms の利用箇所を設定している templates/DefaultLayout のコードを見てみると以下のように header, footer, main を props として受け取って表示する構造になっています。  
今回作っていくコンポーネントはこの中で header と footer に挟まれた main の部分として利用されます。  
  
```---  
function DefaultLayout(props) {  
  const { header, main, footer } = props;  
  return (  
    <div className={local('root')}>  
      <div className={local('header')}>  
        {header}  
      </div>  
      <div className={local('main')}>  
        {main}  // 今から作るのはここで使われるコンポーネント  
      </div>  
      <div className={local('footer')}>  
        {footer}  
      </div>  
      <div className={local('alert')}>  
        <Alert />  
      </div>  
      <div className={local('indicator')}>  
        <GlobalIndicator />  
      </div>  
    </div>  
  )  
}  
---  
```
  
それでは早速コンポーネントを作成していきましょう。  
  
/app/components/organisms 配下に Hello フォルダを作り以下の index.js を作成します。  
  
import React from 'react'; // React のコンポーネントなので react をインポート  
  
export default function Hello(props) {  
  return (  
    <div>Hello!</div>  
  );  
}  
JSX を使用できるようになっているので、JS のコード内に HTML ライクに出力内容を直接記述することができます。  
  
ルーターにルートを追加する  
通常のWebアプリケーションでは，ページ遷移時にサーバへアクセスしコンテンツをロードしますが、  
redux-protoで構築されるWebアプリケーションはSPA（Single Page Application）と呼ばれるもので、画面の切り替えはJavaScriptのDOM操作で行います。  
  
ここでいう「ルーティング」とは、リクエストされたURLに応じて表示されているDOMをJavaScriptで書き換え、ページ遷移を擬似的に再現することを指します。  
  
ルーティングの設定はredux-proto/src/shared/routesを編集して行います。  
まずは先ほど作成したComponentを main.js にimportしましょう。  
  
export { default as Hello } from '../components/organisms/Hello';  
次にroutes/index.jsに /hello を叩くと Hello.js を表示できるようにルートを追加します。  
  
redux-protoではルーティングにreact-routerを利用しています。  
  
react-router  
  
react-routerを使ったルーティングでは、アプリケーションのurlの階層構造をネストされた<Route/>タグで定義し、各<Route/>のcomponentにReactのコンポーネントを紐付ける形式で記述していく。  
ネストされたコンポーネントは親コンポーネントに props.children として渡る。  
  
先ほど確認したDefaultLayout の props.main にあたる Main コンポーネントは自身の children を描画するだけのコンポーネントなので、  
Mainコンポーネント配下にネストする形で Hello コンポーネントを追加すれば templates/DefaultLayout の main の中で描画されます。  
  
import {  
  App,  
  Error,  
  Footer,  
  Header,  
  Home,  
  Main,  
  NotFound,  
  DefaultLayout,  
  Hello, // 作成した Component をimportする。  
} from './main';  
---  
export default function getRoutes(store) {  
  return (  
    <Route path="/" component={App}>  
      <Route component={DefaultLayout}> // templates/DefaultLayout  
        <Route components={{ header: Header, main: Main, footer: Footer }}> // 上の DefaultLayout の props  
        ---  
          <Route path="/hello" component={Hello} />  // /hello で Hello が表示されるように追加  
        ---  
      </Route>  
    </Route>  
  </Route>  
);  
動作確認  
新規ページ作成に必要な手順はこれだけです、ここまできたら実際に動かして確認してみましょう。  
コンソール上でredux-protoディレクトリに移動し以下を入力しましょう。  
$ yarn start  
ASG フロントエンド > step2_画面を追加する > スクリーンショット 2017-09-04 14.17.08.png  
  
画面を表示することができました！  
  
   
  
   
  
次の step  
  
step3_reduxのstoreから値を受け取り表示する