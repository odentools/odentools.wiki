# CodingStyle
[コーディングスタイル](CodingStyle)

## JavaScript

### 文字列におけるクオーテーションの統一

文字列のクオーテーションにはシングルクオートを使用します。

例:

```js
window.alert('Hello World');
```

### Strict モードの使用

誤りを防ぐため、なるべく、Strict モードを使用するように心がけましょう。

例:
```js
(function() {
    'use strict';
    
})();
```

参照: https://developer.mozilla.org/ja/docs/Web/JavaScript/Strict_mode

### グローバルである必要がない変数は、varをつけて宣言

varをつけることでレキシカル変数としましょう。

    var user_name;

そうすれば、他のパッケージと重複して汚染することもありませんし、変数のスコープもわかりやすくなります。

### レキシカル変数の名前は、小文字とアンダーバーのみ

    var user_name;

ただし、jQueryオブジェクトである場合は、

    var $hoge_obj = $("#hoge");

のように$を先頭につけるようにします。

### 関数/メソッドの名前(複合語)は基本的に、小文字＋大文字でキャメライズ

関数/メソッドやメンバ変数の名前として複合語を使う場合は、キャメライズ(ラクダ記法化)しましょう。

* searchForm
* getElementById()
* backgroundColor

### 文末のセミコロンを必ずつける
JavaScriptは処理系(主にブラウザ)が多く存在します。セミコロンを省略すると、デバッグが困難な問題が発生する可能が高くなります。

### 配列(Array)の初期化 および 連想配列(Hash)の初期化には リテラルを使う
JavaScriptでは、配列をnew Array()で初期化することができますが、これは引数のとり方によって、ときに不具合の温床となります。

ですから、配列は次のようにリテラルを使って初期化をします。また、連想配列も一貫性のためにリテラルを使いましょう。

    // 配列(Array)
    var array = ["a","b","c"];
    
    // 連想配列(Hash)
    var hash = {
        a: 0,
        b: 1,
        c: 2
    };

### 配列(Array)の走査には forループを使う
次のようにforループで走査しましょう。 (配列の走査にfor-inループを使ってはいけません。)

    var array = ["a","b","c"];
    for (int i=0; i<array.length; i++) {
        alert(array[i]);
    }

### Privateのプロパティ/変数/メソッドの名前は、末尾に _ をつける

    var Class = function(){
        this.num_ = 0; // Privateプロパティ
        this.add_ = function(){ // Privateメソッド
            this.num_ = this.num_ + 1;
        };
        this.say = function(){ // Publicメソッド
            alert(this.num_);
            this.add_();
        };
    };
    

### 要素にHTMLを書き込むときは安全に
DOM要素に、変数を含むHTMLを書き込むときは、innerHTML()や、JQueryの$("")を使ってはいけません。これは、CSRFの脆弱性があります。

次のようにJQueryのparseHTML()を用いるか、適切なエスケープをしましょう。

    $("#container").parseHTML('<b>'+ data +'</b>');

### 配列(Array)を連想配列として使うことは禁止！
連想配列(Hash)はObjectで作成しましょう。

    var hash = {}; // このリテラルを使うことで、Object型で初期化されています。
    hash.a = "ABC";
    hash["a"] = "ABC"; // 代入は、こちらの書き方でも構いません。

### evalは原則として禁止！
evalは原則として禁止です。また、JSONをパースするときは、JSONパーサ(json.js または JQueryのJSONパーサ)を利用しましょう。

----

[コーディングスタイル](CodingStyle)