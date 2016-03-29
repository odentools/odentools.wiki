# CodingStyle

[CodingStyle](コーディングスタイル)

## Perl

### 特にグローバルである必要がない変数は、必ずmyをつけて宣言する
myをつけることでレキシカル変数としましょう。

    my $foo;

### レキシカル変数の名前は、小文字とアンダーバーのみ
JavaScriptと同様です。

    my $user_name;

### パッケージ変数/定数の名前は、大文字とアンダーバーのみ

    our $OBJECT_COUNT;

### 関数/メソッドの名前(複合語)は基本的に、小文字＋アンダーバーのスネークケース

perlにおいて、これについてはJavaScriptと対照的に、スネークケースを用います。

* search_event
* to_string

### strictプラグマとwarningsプラグマ
strictプラグマとwarningsプラグマを最初に記述することで、perlの文法チェック機能を厳しくすることができます。

    use strict;
    use warnings;

### 文法の基本を真似る

http://github.com/kraih/mojo/blob/master/lib/Mojo/URL.pm

    if ($hoge) { # if の直後にはスペース、( )の中にはスペースを入れない
        
    }

### インデントはタブを用いる

なるべく、スペースではなく、タブを使ってインデントします。
これは、私(Masanori)の趣味です（＞＜；

### コメントによるサブルーチンの説明は1行に抑える
    # hoge($arg) - ほげほげする関数 (return:1)
    sub hoge {
        〜〜〜
    }

### open関数は3引数とする ＆ レキシカル変数を使う ＆ エラー処理を行う
    
    my $fh; # レキシカル変数の宣言
    open("./hoge.txt", "<", $fh) or die("Cannot open $file : $!"); #3引数 および エラー処理

### foreach文にはレキシカル変数を宣言する

foreach文には、myを使ってレキシカル変数を宣言しましょう。

    my @students = ('taro', 'kenji', 'naoya');
    foreach my $student (@students) {
        # 処理
    }

### サブルーチンにおける引数の受け取り
引数が1つであるときは、shiftで受け取りをします。

    sub func {
        my $file = shift;
    }

引数が複数である関数は、@_で受け取りをします。

    sub func {
        my ($file, $option) = @_;
    }

### エラーを伝えるときはundefを戻り値として返却するのではなくdieにする

    sub func {
        if ($error) {
            die "Error";
        return $val
    }

サブルーチンを呼び出す側：

    eval { func() };
    if ($@) {
        # エラー発生時の処理
    }

このように、evalをつけて呼び出すことで、Javaでいうcatch文のようなことができます。エラーが発生した場合は、特殊変数 $@にエラー内容が代入されます。

### モジュールの関数をインポートするときは明示する
モジュールをuseするときに、インポートする関数を明示しましょう。

    use Encode qw/ encode decode/;
    
    encode(〜〜)

もしくは、関数をインポートせずに使いましょう。

    use Encode;
    
    Encode->encode(〜〜〜);

### デフォルト変数 $_ は禁止！

$_は一見してコードがシンプルになりますが、他の言語を使っている者にとっても、コードの可読性という意味でも、これはわかりづらいものです。

mapとgrep関数以外は、$_を使わないようにしましょう。
### do-while / goto / redo は禁止

* do whileを使わないようにしましょう。(whileだけを使いましょう。)
* gotoは使わないようにしましょう。
* redoは構文的にもややこしくなります。使わないようにしましょう。

### プロトタイプ は禁止！

Perlでは、サブルーチンにプロトタイプを使った型指定ができますが、これは使わないようにしましょう。まず型指定をしないようにしましょう。

    # プロトタイプを使った例 (×)
    sub func ($@){
        
    }
    # プロトタイプを使わない例 (○)
    sub func {
    
    }

----

[CodingStyle](コーディングスタイル)