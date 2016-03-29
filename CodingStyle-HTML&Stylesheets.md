# CodingStyle
[コーディングスタイル](CodingStyle)

## HTML & Stylesheets

### IDは単独の要素にのみ付与する
IDは重複しない単独の要素にのみ付けるようにします。

### IDおよびclassの名前は、一般的なものを用いる
ネーミングはシンプルに、一般的に用いられているものを参考にしましょう:

http://www.tagindex.com/stylesheet/basic/naming.html

### ID名は小文字＋大文字でキャメライズ

IDとして複合語を使う場合は、キャメライズ(ラクダ記法化)しましょう。
このような書き方を、ラクダ記法、キャメルケース、ローワーキャメルケースともいいます。(→[参照](http://www.weblio.jp/wkpja/content/%E3%82%AD%E3%83%A3%E3%83%A1%E3%83%AB%E3%82%B1%E3%83%BC%E3%82%B9_%E3%82%AD%E3%83%A3%E3%83%A1%E3%83%AB%E3%82%B1%E3%83%BC%E3%82%B9%E3%81%AE%E6%A6%82%E8%A6%81))

さらに、○○フォーム、○○ボタン...などのIDは、その種類(Form、Btn(Button))を最後につけましょう。

例:
* searchForm
* deleteBtn
* listPanel

### class名は小文字＋ハイフン

classとして複合語を使う場合は、チェインケースで記述しましょう。

例:
* thumbnail
* article-title

### class名は階層をあらわさずシンプルにする

classは、複数の要素に重複しても構いません。また、名前で階層を表す必要はありません。

例えば、次のように階層化された要素があるとします。

    <body>
        <header>
            <form class="searchForm">
                〜
                <input type="submit" class="btn" value="検索">
            </form>
        </header>

この場合、CSSやjQueryのセレクタを使えば、次のような記述で、検索ボタンにアクセスにアクセスできるのです：
    
    /* CSSで指定する場合 */ 
    header > .searchForm > .btn {
        〜〜〜
    }
    
    /* jQueryで指定する場合 */
    $("header > .searchForm > .btn");

単独のclassだけで要素をピンポイントに指定するのではなく、このように階層的に指定したほうが、あとから階層がつかみやすくなります。

### HTMLとCSSの要素定義順をあわせる
HTMLで上から記述されている順番になるべく沿うように、CSSのセレクタ定義を書いて行きましょう。

HTML:

    <body>
        <header>
            〜
        </header>
        <div class="hoge">
            〜
        </div>

CSS:

    body {
        〜
    }

    header {
        〜
    }
    
    .hoge{
        〜
    }

といった感じです。順番が同じなのがわかりやすいと思います。

### CSSのコメントは適切に
大項目ごとには区切りを入れた大きなコメントを。それぞれの項目ごとにも一行コメントを入れましょう。

    /* --------------------
     * ヘッダ
     * -------------------- */

    /* ヘッダ > タイトル */
    header > .title {
    　〜
    }

    /* ヘッダ > ロゴ */
    header > img {
    　〜
    }

### ファイル名：JavaScriptファイル
ページごとのJavaScriptコードは原則として、 ■■■-▲▲▲.js のようなファイル名とします。(■■■: プロジェクト名、▲▲▲: ページ名)

例:
* diagram.js　-　ダイアグラムの全体向けのJavaScript
* diagram-mypage.js　-　ダイアグラムのマイページ向けのJavaScript

（但し、外部製作のライブラリをそのまま利用する場合などはこれに該当しません。）

### ファイル名：CSSファイル
ページごとのCSSファイルは原則として、 ■■■-▲▲▲.css のようなファイル名とします。(■■■: プロジェクト名、▲▲▲: ページ名)

 例: 
* diagram.css　-　ダイアグラムの全体向けのCSS
* diagram-mypage.css　-　ダイアグラムのマイページ向けのCSS

（但し、外部製作のライブラリをそのまま利用する場合などはこれに該当しません。）

----

[コーディングスタイル](CodingStyle)