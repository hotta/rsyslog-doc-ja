************
テンプレート
************

説明
===========

テンプレートはrsyslogの主要機能です。ユーザーが望むあらゆる形式を指定可能にします。
動的なファイル名生成にも使用されます。rsyslogのあらゆる出力はテンプレートを使用します。
ファイル出力、ユーザーメッセージなど全てに当てはまります。データベースライターは、
そのテンプレートが適切なSQL文であることを要求します。したがって、これも高度にカスタマイズ可能です。
では、テンプレートが全く指定されていない場合、どのように動作するのか疑問に思うかもしれません。
良い質問ですね ;)。答えは単純です。標準のsyslogdフォーマットと互換性のあるテンプレートが
rsyslogdにハードコードされているためです。テンプレートが指定されていない場合、
これらのハードコードされたテンプレートのいずれかを使用します。
rsconf.c内で「template\_」を検索すると、ハードコードされたテンプレートが見つかります。

テンプレートはtemplate()オブジェクトで指定されます。
また、$templateレガシーステートメントを介しても指定できます。

.. note::

   注記: テンプレートの主要要素は rsyslog プロパティです。利用可能なプロパティの一覧については、
   :doc:`rsyslog プロパティリファレンス <properties>` を参照してください。

テンプレートの処理
===================

ログ形式に関する標準化が不十分なため、テンプレートを指定する際には、
`RFC5424 <https://datatracker.ietf.org/doc/html/rfc5424>`_
で定義されているHEADERを含める必要があります。

この点を常に念頭に置くことが非常に重要であり、また 
`rsyslogの解析方法 <http://www.rsyslog.com/doc/syslog_parsing.html>`_
を理解することも不可欠です。

例えば、MSGフィールドが「this:is a message」に設定され、HOSTNAMEもTAGも指定されていない場合、
送信側パーサーはメッセージを以下のように分割します：

.. code-block:: none

   TAG:this:
   MSG:is a message


template() オブジェクト
========================

template() オブジェクトはテンプレートの定義に使用されます。これは **静的** オブジェクトで
あることに注意してください。つまり、すべてのテンプレートはrsyslogが設定ファイルを読み込む際に定義されます。
したがって、テンプレートはif文や設定のネストの影響を受けません。

テンプレートオブジェクトの基本構造は以下の通りです：

.. code-block:: none

   template(パラメータ)

この簡潔な構文に加え、リストテンプレート（後述）は拡張構文をサポートします：

.. code-block:: none

   template(パラメータ) { list-descriptions }

各テンプレートには、テンプレート名を指定する **name** パラメータと、テンプレートタイプを
指定する **type** パラメータがあります。nameパラメータは一意である必要があり、
そうでない場合、動作は予測できません。 **type** パラメータは異なるテンプレートタイプを指定します。
異なるタイプは単にテンプレート内容を指定する方法を変更するだけです。
テンプレートタイプは（出力）プラグインがそれに対して行える処理内容には **影響しません**。
したがって、設定記述の観点から、ご自身のニーズに最も適したタイプを使用してください。
利用可能なタイプは以下の通りです：

-  list
-  subtree
-  string
-  plugin

様々なタイプについては後述します。

List
----

この場合、テンプレートは定数と変数のステートメントのリストによって生成されます。
これらは中括弧内のテンプレート仕様に従います。このタイプは主に構造認識型出力（ommongodbなど）
での使用を想定しています。ただしテキストベースの出力でも完全に機能します。
より複雑なプロパティ置換が必要な場合にはこのモードの使用を推奨します。
その場合、リストベースのテンプレート構文は単純な文字列ベースのものよりはるかに明瞭です。

リストテンプレートにはテンプレートヘッダー（ **type="list"** 付き）が含まれ、
その後に **constant** および **property** ステートメントが続きます。
これらは所属するテンプレートステートメントを示すため中括弧で囲まれます。
名称が示す通り、 **constant** ステートメントは定数テキストを記述し、
**property** はプロパティアクセスを記述します。 **property** には多くのオプションがあり、
後述します。これらのオプションの大半は、プロパティ内容の一部のみを抽出したり、
取得したテキストを修正したり（例えば大文字/小文字への変換など）するために使用されます。

概念を理解するための実際のサンプルは以下の通りです：


.. code-block:: none

   template(name="tpl1" type="list") {
        constant(value="Syslog MSG is: '")
        property(name="msg")
        constant(value="', ")
        property(name="timereported" dateFormat="rfc3339" caseConversion="lower")
        constant(value="\n")
        }

このサンプルは主に通常のリソース出力（ファイルベース出力）を想定しています。

Constant ステートメント
^^^^^^^^^^^^^^^^^^^^^^^^

これは定数テキストを指定する方法を提供します。テキストは文字通りに使用されます。
主にテキストベースの出力向けに設計されており、定数テキストを含めることが可能です。
例えば、ファイル出力用に複雑なテンプレートを構築する場合、通常は改行で終了させる必要がありますが、
これは constant ステートメントで導入できます。以下はrsyslogテストベンチからの実際の使用例です：

::

    template(name="outfmt" type="list") {
        property(name="$!usr!msgnum")
        constant(value="\n")
    }

定数テキスト内では以下のエスケープシーケンスが認識されます:

-  \\\\ - 単一のバックスラッシュ
-  \\n - LF
-  \\ooo - (3桁の8進数) - この8進数値を持つ文字を表します（例：\\101 は 「A」 に相当）。
   3桁の8進数を指定する必要がある点に注意してください（1～3桁が有効な言語とは対照的です）。
   8進表記をサポートしていますが、より広く知られているため16進表記の使用を推奨します。
-  \\xhh - (h は 16 進数桁) - この 16 進数値を持つ文字を表します（例：\\x41 は 「A」 に相当）。
   2 桁の 16 進数指定が必要であることに注意してください（1 桁または 2 桁が有効な言語とは対照的です）。
-  ... その他 ... リストを拡張する必要あり

注：バックスラッシュの後にサポートされていない文字が続く場合、これはエラーとして扱われます。
この場合、動作は予測できません。

テキストベースの出力と構造化出力の両方で同じテンプレートを使用しやすくするため、
構造化出力用の名前/値ツリーを作成する際、「outname」パラメータのない定数テキストは無視されます。
したがって、例えばMongoDBに定数テキストを供給したい場合は、以下に示すようにoutnameを含める必要があります：

.. code-block:: none

    template(name="outfmt" type="list") {
        property(name="$!usr!msgnum")
        constant(value="\n" outname="IWantThisInMyDB")
    }

jsonフィールドを生成するには、以下のように `format` パラメータを使用できます。

.. code-block:: none

   template(name="outfmt" type="list" option.jsonf="on") {
             property(outname="message" name="msg" format="jsonf")
             constant(outname="@version" value="1" format="jsonf")
   }

このケースにおける constant ステートメントは `"@version":"1"` を生成します。
これを行うには、 `value` パラメータと `format` パラメータの両方を指定する必要があることに注意してください。

"constant" ステートメントは次のパラメータをサポートします：

- value - 使用する定数値
- outname - 出力フィールド名（構造化出力用）
- format - 空か `jsonf` のいずれか

Property ステートメント
^^^^^^^^^^^^^^^^^^^^^^^

このステートメントはプロパティ値を含めるために使用されます。すべてのプロパティにアクセス可能です。
また、オプションによりプロパティの一部のみを選択したり変更したりすることもできます。
以下のパラメータをサポートします：

-  **name** - アクセスするプロパティの名前

-  **outname** - 出力フィールドの名前 (構造化出力のため)

-  **dateformat** - 使用する日付形式（日付関連プロパティのみ）。
   `こちら <property_replacer.html#property-options>`_ で全プロパティオプションの一覧を確認できます。
   **TODO:** 現時点では、プロパティ置換ツールのドキュメントには文字列テンプレート用のプロパティ形式
   オプションのみが記載されています。非文字列テンプレートの形式は異なります。
   例えば、文字列テンプレート内の日付フォーマットオプションは「date-」で始まりますが、
   property ステートメント内ではそうではありません（例：「date-year」対 単に「year」）。
   この技術的な理由は、文字列テンプレート内ではオプションが適用対象を含まねばならないのに対し、
   明示的なフォーマットではそれがパラメータ名の一部となるためです。

   カスタマイズされた形式を作成するには、複数のプロパティオプションを組み合わせて使用できます。
   次の例は **YYYY-MM-DD** を生成します：

.. code-block:: none

    property(name="timereported" dateformat="year")
    constant(value="-")
    property(name="timereported" dateformat="month")
    constant(value="-")
    property(name="timereported" dateformat="day")

-  **date.inUTC** - 日付はUTCで表示されます（必要な変換により、若干のパフォーマンス低下が
   生じることにご注意ください）。バージョン8.18.0以降で利用可能です。

-  **caseconversion** - テキストの大文字小文字変換を許可します。
   サポートされる値は「lower」と「upper」です。

-  **controlcharacters** - 制御文字の処理方法を指定します。
   サポートされる値は、制御文字をエスケープする「escape」、
   制御文字を単一のスペースに置換する「space」、
   制御文字を文字列から単純に削除する「drop」です。

-  **securepath** - dynafileテンプレートで使用するのに適したパス名を作成するために使用されます。
   サポートされる値は「drop」と「replace」です。

-  **format** - フィールドごとに形式を指定します。サポートされる値は以下の通りです：

   -  "`csv <property_replacer.html#csv>`_\ " CSV データを生成する際に使います
   -  "`json <property_replacer.html#json>`_\ " 適切な形式のJSONコンテンツ
      （ただしフィールドヘッダーなし）
   -  "`jsonf <property_replacer.html#jsonf>`_\ " 完全なJSONフィールド
   -  "`jsonr <property_replacer.html#jsonr>`_\ " 値の二重エスケープは回避されるため、
      JSONフィールドとして安全に扱えるようになります。
   -  "`jsonfr <property_replacer.html#jsonfr>`_\ " "jsonf" と "jsonr" の組み合わせ
   
-  **position.from** - 指定された位置（1が最初の位置）から始まる部分文字列を取得する

-  **position.to** - この位置までの部分文字列を取得します。
   バージョン 8.2302.0 以降で利用可能な特別な拡張機能として、
   `position.to` の値は負の数 (-n) でも指定できます。この場合、 `position.from` 
   から実際のプロパティ文字列の末尾までの全文字から、最後の n 文字を除いた部分が抽出されます。
   これにより、長さが変動する文字列の先頭と末尾を簡単に除去できます。
   文字列 `「[abc]」` から角括弧を除去したい場合を考えてみましょう。この場合、
   `property()`オブジェクト内で `position.from="2" position.to="-1"` を使用します。
   これにより、テンプレート処理後に文字列 `"[abc]"` が生成されます。これは特に、
   `STRUCTURED-DATA` メッセージプロパティを囲む中括弧を削除したい場合に有用です。

-  **position.relativeToEnd** - 開始位置と終了位置は、通常の文字列の先頭ではなく、
   文字列の末尾を基準とします。（rsyslog v7.3.10 以降で利用可能）

-  **fixedwidth** - position.to の動作を変更し、ソース文字列が短い場合にスペースで埋め、
   position.to の値まで延長します。
   「on」 または 「off」 (デフォルト) (rsyslog v8.13.0 以降で利用可能)

-  **compressspace** - 文字列内の複数のスペース（US-ASCII の SP 文字）を単一のスペースに圧縮します。
   この圧縮は処理の非常に遅い段階で発生します。最も重要なのは、部分文字列抽出の後に行われるため、
   **position.from** および **position.to** の位置は、このオプションの影響を **受けません**
   （v8.18.0以降で利用可能）。

-  **field.number** - このフィールドマッチを取得する

-  **field.delimiter** - フィールド抽出用の区切り文字の小数部値

-  **regex.expression** - 使用する式

-  **regex.type** - ERE または BRE

-  **regex.nomatchmode** - マッチしない場合の動作

-  **regex.match** - 使用するマッチ

-  **regex.submatch** - 使用するサブマッチ

-  **droplastlf** - 末尾に LF があれば削除

-  **mandatory** - フィールドを必須として指定します。「on」に設定すると、
   このフィールドは空であっても、構造化出力に渡されるデータに常に含まれます。
   「off」（デフォルト）の場合、空のフィールドは構造化出力に渡されません。
   これは動的スキーマをサポートする出力（ommongodbなど）で特に有用です。

-  **spifno1stsp** - RFC3164テンプレート処理のエキスパートオプション

-  **datatype** - 「jsonf」形式専用。データ型の設定を許可。
   ログメッセージはネイティブで文字列データ型として記録されます。
   したがってrsyslog内のすべてのプロパティは文字列ベースです。
   ただし、一部のエンドシステムでは数値やブール値など異なるデータ型が必要となる場合があります。
   この設定はjsonfモードにおいて、希望のデータ型を構成することを許可します。
   サポートされるデータ型は以下の通りです：

   - number - 値はJSON数値として扱われ、引用符で囲まれません。
     プロパティが空の場合、値0が生成されます。
   - string - 値は文字列であり、引用符で囲まれています
   - auto - 数値の場合は数値として、それ以外の場合は文字列として扱われます。
     混乱を避けるため、現在の実装では整数のみを数値として扱います。
   - bool - 値はブール値として扱われます。空または0の場合、「false」を生成し、
     それ以外は「true」を生成します。

   指定がない場合、『string』 データ型が想定されます。
   これは rsyslog 8.1905.0 以降の機能です。

-  **onEmpty** - 「jsonf」形式専用。空の値の処理方法を指定します。
   可能な値は以下の通りです：

   - keep - 空の要素を出力する
   - skip - 要素を無視し、何も出力しない
   - null - JSON の 'null' 値を出力する

   指定がない場合、デフォルトで「keep」が使用されます。これは rsyslog 8.1905.0 以降の機能です。


サブツリー
--------------

rsyslog 7.1.4 以降で利用可能

この場合、テンプレートは完全な（CEE）サブツリーに基づいて生成されます。このタイプのテンプレートは、
ommongodbのように階層構造を処理する方法を知っている出力に最も有用です。このタイプでは、
使用するサブツリーを指定するパラメータ **subtree** を必ず指定する必要があります。
例えば、template(name="tpl1" type="subtree" subtree="$!") は全ての CEE データを含みますが、
template(name="tpl2" type="subtree" subtree="$!usr!tpl2") は $!usr!tpl2 から始まるサブツリー
のみを含みます。
このタイプのテンプレート使用における核心的な考え方は、実際のデータが set および unset スクリプト文に
よって事前に構築され、その結果として生成された構造がテンプレート内で使用されることです。
完全なサブツリーをオブジェクトのルートに*直接*配置する必要がある場合、この方法を使用しなければなりません。
他のすべてのテンプレートタイプでは、サブコンテナのみが生成可能です。注記：サブツリー型は omfile 
のようなテキストベースの出力でも使用可能です。
ただし、固定テキストを指定する機能はなく、改行を含めることができません。
したがって、テキスト出力にこのテンプレート型を使用するのは、通常デバッグや
非常に特殊なケース（後で JSON パーサーによって解釈されるテキストなど）に限られます。


ユースケース
^^^^^^^^^^^^^^^^

典型的な使用例としては、まずカスタムサブツリーを作成し、
それをテンプレートに含める方法があります。以下に例を示します:


.. code-block:: none

   set $!usr!tpl2!msg = $msg;
   set $!usr!tpl2!dataflow = field($msg, 58, 2);
   template(name="tpl2" type="subtree" subtree="$!usr!tpl2")

ここでは、$msgが様々なフィールドを含むものと仮定し、あるフィールドからのデータは、メッセージと共に、
フィールドの内容として抽出・保存されるものとします。

String
------

これは従来のテンプレートステートメントに非常に似ています。必須のパラメータ **string** を持ち、
適用されるテンプレート文字列を保持します。テンプレート文字列は、定数テキストと置換変数
（プロパティ置換参照）の組み合わせです。これらの変数は、プラグインに渡される最終文字列が生成される際に、
メッセージやその他の動的コンテンツから取得されます。文字列ベースのテンプレートは、特にプロパティへの
複雑な操作が不要な場合に、テキストコンテンツを指定する優れた方法です。

以下は string ベースのテンプレートのサンプルです:

.. code-block:: none

   template(name="tpl3" type="string"
            string="%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n"
           )

パーセント記号('%')で囲まれたテキストは、rsyslogの :doc:`プロパティ置換機能 <property_replacer>`
によって解釈されます。端的に言えば、使用するプロパティと、フォーマットや
さらなる処理のためのオプションを含みます。これはリストテンプレート内の
``property`` オブジェクトの動作と非常に似ています（実際には、ほぼ同じことを表現する
異なる言語に過ぎません）。

パーセント記号の外側はすべて固定テキストです。
上記の例では、プロパティ値の間に主にスペースが入っています。
文字列の末尾にはエスケープシーケンスが使用されています。

エスケープシーケンスは非表示文字を指定するために使用されます。
その動作はC言語や他の多くの言語におけるエスケープシーケンスと非常に似ています。
バックスラッシュ文字で始まり、実際の文字を指定する1つ以上の文字が続きます。
例えば \\7 はUS-ASCIIのベル文字であり、 \\n は改行を表します。
サポートされる文字セットはCやPerlと類似していますが、若干制限があります。


プラグイン
------------

この場合、テンプレートはプラグインによって生成されます（このプラグインは「strgen」または
「文字列生成器」と呼ばれます）。フォーマットはコード化されているため固定されています。
柔軟性に欠けますが、優れたパフォーマンスを提供するため、この理由でよく使用されます
（「通常の」テンプレートが遅いわけではありませんが、非常に要求の厳しい環境では「最後のわずかな差」
が重要になる場合があります）。詳細はプラグインのドキュメントを参照してください。
このタイプでは、 **plugin** パラメータを指定し、プラグインが自身を識別する名前を含める必要があります。
プラグインはテンプレート内で使用される前にロードされている必要があることに注意してください。
設定例：

   ``template(name="tpl4" type="plugin" plugin="mystrgen")``

オプション
^^^^^^^^^^^^^^

<options>部分はオプションです。テンプレート全体に影響を与えるオプションを保持し、
テンプレートパラメータの一部です。詳細は以下を参照してください。
テンプレートオプションとプロパティオプションを混同しないように注意してください。
後者はプロパティ置換処理によって処理され、単一のプロパティにのみ適用されます（テンプレート全体ではありません）。
テンプレートオプションは大文字小文字を区別しません。現在定義されているのは以下の通りです：

**option.sql** - MariaDB/MySQL 形式の SQL 文に適した形式に文字列を整形します。
これにより、各フィールド内の単一引用符("'")とバックスラッシュ文字が、
それぞれバックスラッシュエスケープされた対応文字("\\" および "\\\\")に置換されます。
このフォーマットを機能させるには、MySQL設定で ``NO_BACKSLASH_ESCAPES`` モードを無効にする
必要があることにご注意ください（デフォルトは有効です）。

**option.stdsql** - SQL文を標準準拠のSQLサーバーに送信するのに適した形式に文字列をフォーマットします。
これにより、各フィールド内の単一引用符（"'"）が２個の単一引用符（"''"）に置換されます。
MySQLの設定で ``NO_BACKSLASH_ESCAPES`` が有効になっている場合、
stdsqlはMySQLと組み合わせて使用する必要があります。

**option.json** - field.文字列をJSONステートメントに適した形式にフォーマットします。
これにより、各フィールド内のシングルクォート("'")が二重シングルクォート("''")に置換されます。

**option.jsonf** - format the string as JSON object. This means a leading
and trailing curly brace "{" will be added as well as a comma between all
non-terminal properties and constants.

**option.casesensitive** - プロパティ名参照を大文字小文字を区別するモードで扱う。
デフォルトは "off" であり、テンプレート定義時にすべてのプロパティ名参照が最初に小文字に変換される。
このオプションを "on" に設定すると、プロパティ名はテンプレートで定義された通りに検索されます。
大文字を含むJSON（``$!*``）、ローカル（``!.*``）、グローバル（``$!\\*``）
プロパティを使用する場合にこのオプションを使用してください。
通常のRsyslogプロパティは大文字小文字を区別しないため、
これらのプロパティを正しく参照するにはこのオプションは必要ありません。

**option.sql** 、 **option.stdsql** 、および **option.json** オプションの使用は相互排他的です。
複数を同時に使用すると、予期しない動作を引き起こす可能性があります。

データベースへの書き込みにテンプレートを使用する際は、 **sql** または **stdsql**
オプションのどちらかを必ず指定してください。さもないと SQL インジェクションが発生する可能性があります。
残念ながら、複数のベンダーが SQL 標準に違反し独自のエスケープ手法を導入しているため、
単一のオプションですべてを処理することは不可能です。
したがって、正しい形式を使用していることを自身で確認する必要があります。
**誤ったオプションを選択した場合、SQLインジェクションの脆弱性が残存します。**
データベース書き込み処理は、テンプレート内にsqlオプションが存在するかどうかを *チェック* します。
存在しない場合、データベース書き込みアクションは無効化されます。
これは、オプション設定の誤った省略によるSQLインジェクションの脆弱性を防ぐための保護策です。
sqlオプションはファイル処理にも有用です。特にパフォーマンス上の理由で
別のマシン上のデータベースへインポートする場合に有効です。ただし、
真に必要でない場合は使用しないでください。処理時間に多少の負荷がかかります。
大した量ではありませんが、非常に負荷の高いシステムでは
影響が顕著になる可能性があります。

データベース書き込みアクションのデフォルトテンプレートにはsqlオプションが設定されています。
現在MariaDB/MySQLのみをサポートしており、sqlオプションがデフォルトのMariaDB/MySQL設定に一致するため、
これは適切な選択です。ただし、MySQL設定で ``NO_BACKSLASH_ESCAPES`` を有効にしている場合は、
stdsqlオプション付きのテンプレートを指定する必要があります。
そうしないと、SQLインジェクションの脆弱性が生じます。

.. code-block:: none

   template (name="TraditionalFormat" type="string"
   string="%timegenerated% %HOSTNAME% %syslogtag%%msg%\\n")


使用例
========

ファイル出力用の標準テンプレート
--------------------------------------

.. code-block:: none

    template(name="FileFormat" type="list") {
        property(name="timestamp" dateFormat="rfc3339")
        constant(value=" ")
        property(name="hostname")
        constant(value=" ")
        property(name="syslogtag")
        property(name="msg" spifno1stsp="on" )
        property(name="msg" droplastlf="on" )
        constant(value="\n")
        }

以下も同等の文字列テンプレートです:

.. code-block:: none

    template(name="FileFormat" type="string"
             string= "%TIMESTAMP% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n"
            )


.. note::

   テンプレート文字列自体は単一行である必要があります。


リモートホストにフォワードする標準テンプレート (RFC3164 モード)
----------------------------------------------------------------

.. code-block:: none

    template(name="ForwardFormat" type="list") {
        constant(value="<")
        property(name="pri")
        constant(value=">")
        property(name="timestamp" dateFormat="rfc3339")
        constant(value=" ")
        property(name="hostname")
        constant(value=" ")
        property(name="syslogtag" position.from="1" position.to="32")
        property(name="msg" spifno1stsp="on" )
	property(name="msg")
        }

以下も同等の文字列テンプレートです:

.. code-block:: none

    template(name="forwardFormat" type="string"
             string="<%PRI%>%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogtag:1:32%%msg:::sp-if-no-1st-sp%%msg%"
            )

.. note::

   テンプレート文字列自体は単一行である必要があります。


MariaDB/MySQL データベースへの書き込み用の標準テンプレート
-----------------------------------------------------------

.. code-block:: none

    template(name="StdSQLformat" type="list" option.sql="on") {
            constant(value="insert into SystemEvents (Message, Facility, FromHost, Priority, DeviceReportedTime, ReceivedAt, InfoUnitID, SysLogTag)")
            constant(value=" values ('")
            property(name="msg")
            constant(value="', ")
            property(name="syslogfacility")
            constant(value=", '")
            property(name="hostname")
            constant(value="', ")
            property(name="syslogpriority")
            constant(value=", '")
            property(name="timereported" dateFormat="mysql")
            constant(value="', '")
            property(name="timegenerated" dateFormat="mysql")
            constant(value="', ")
            property(name="iut")
            constant(value=", '")
            property(name="syslogtag")
            constant(value="')")
            }

以下も同等の文字列テンプレートです:

.. code-block:: none

    template(name="stdSQLformat" type="string" option.sql="on"
             string="insert into SystemEvents (Message, Facility, FromHost, Priority, DeviceReportedTime, ReceivedAt, InfoUnitID, SysLogTag) values ('%msg%', %syslogfacility%, '%HOSTNAME%', %syslogpriority%, '%timereported:::date-mysql%', '%timegenerated:::date-mysql%', %iut%, '%syslogtag%')"
            )

.. note::

   テンプレート文字列自体は単一行である必要があります。


JSON を生成する
---------------------

これは特に、例えばElasticSearchが提供するようなRESTful APIにおいて有用です。

このテンプレートが

.. code-block:: none

    template(name="outfmt" type="list" option.jsonf="on") {
             property(outname="@timestamp" name="timereported" dateFormat="rfc3339" format="jsonf")
             property(outname="host" name="hostname" format="jsonf")
             property(outname="severity" name="syslogseverity" caseConversion="upper" format="jsonf" datatype="number")
             property(outname="facility" name="syslogfacility" format="jsonf" datatype="number")
             property(outname="syslog-tag" name="syslogtag" format="jsonf")
             property(outname="source" name="app-name" format="jsonf" onEmpty="null")
             property(outname="message" name="msg" format="jsonf")

     }

以下のような出力を生成します

.. code-block:: none

    {"@timestamp":"2018-03-01T01:00:00+00:00", "host":"172.20.245.8", "severity":7, "facility":20, "syslog-tag":"tag", "source":"tag", "message":" msgnum:00000000:"}

見やすくすると、以下のようになります

.. code-block:: none

    {
      "@timestamp": "2018-03-01T01:00:00+00:00",
      "host": "172.20.245.8",
      "severity": 7,
      "facility": 20,
      "syslog-tag": "tag",
      "source": "tag",
      "message": " msgnum:00000000:"
    }


.. note::

   出力は見やすくフォーマット **されていません** 。これはRESTful APIで使用する場合、
   リソースの無駄遣いになるためです。

"app-name" プロパティが空の場合、 `onEmpty=""null` パラメータが使用されるため、
JSON null 値が生成されます。

.. code-block:: none

    {"@timestamp":"2018-03-01T01:00:00+00:00", "host":"172.20.245.8", "severity":7, "facility":20, "syslog-tag":"tag", "source":null, "message":" msgnum:00000000:"}


omfile 用の動的ファイル名生成
--------------------------------------

テンプレートを使用すると、動的なファイル名を持つアクションを生成できます。
たとえば、異なるホストからのsyslogメッセージを別々のファイル（ホストごとに1つ）に分割したい場合、
以下のテンプレートを定義できます：

.. code-block:: none

   template (name="DynFile" type="string" string="/var/log/system-%HOSTNAME%.log")


予約済みテンプレート名
-----------------------

"RSYSLOG\_" で始まるテンプレート名はrsyslog用に予約されています。
これらを使用しないでください。将来的に競合を引き起こす可能性があります
（しかも予測不可能な動作を招く恐れがあります）。
定義不要で使用できる事前定義済みテンプレートが少数用意されています：

**RSYSLOG_TraditionalFileFormat** - 「旧式」デフォルトログファイル形式（低精度タイムスタンプ付き）。

.. code-block:: none

   template(name="RSYSLOG_TraditionalFileFormat" type="string"
        string="%TIMESTAMP% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n")

**RSYSLOG_FileFormat** -従来のファイル形式に似たモダンなログファイル形式で、
高精度なタイムスタンプとタイムゾーン情報の両方を備えています。

.. code-block:: none

   template(name="RSYSLOG_FileFormat" type="list") {
        property(name="timereported" dateFormat="rfc3339")
        constant(value=" ")
        property(name="hostname")
        constant(value=" ")
        property(name="syslogtag")
        property(name="msg" spifno1stsp="on")
        property(name="msg" droplastlf="on")
        constant(value="\n")
   }

**RSYSLOG_TraditionalForwardFormat** - 従来の転送形式：低精度タイムスタンプ付き。
他のsyslogdやバージョン3.12.5未満のrsyslogdにメッセージを送信する場合に最も有用です。

.. code-block:: none

   template(name="RSYSLOG_TraditionalForwardFormat" type="string"
        string="<%PRI%>%TIMESTAMP% %HOSTNAME% %syslogtag:1:32%%msg:::sp-if-no-1st-sp%%msg%")

**RSYSLOG_SysklogdFileFormat** - sysklogd互換ログファイル形式。以下のオプションと併用した場合：
``$SpaceLFOnReceive on``,
``$EscapeControlCharactersOnReceive off``, ``$DropTrailingLFOnReception off``,
ログ形式はsysklogdログ形式に準拠します。


.. code-block:: none

   template(name="RSYSLOG_SysklogdFileFormat" type="string"
        string="%TIMESTAMP% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg%\n")

**RSYSLOG_ForwardFormat** - 従来のものと非常に似ているが、
高精度なタイムスタンプとタイムゾーン情報を持つ新しい高精度転送フォーマット。
rsyslog 3.12.5 以降にメッセージを送信する際に使用することが推奨される。

.. code-block:: none

   template(name="RSYSLOG_ForwardFormat" type="string"
        string="<%PRI%>%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogtag:1:32%%msg:::sp-if-no-1st-sp%%msg%")

**RSYSLOG_SyslogProtocol23Format** - IETFのインターネットドラフト「ietf-syslog-protocol-23」
で規定されたフォーマットであり、実際のsyslog標準 
`RFC5424 <https://datatracker.ietf.org/doc/html/rfc5424>`_
に非常に近いものです（RFC5424が承認されるまで長期間運用環境で使用されていたため、
このテンプレートを更新できませんでした）。このフォーマットにはいくつかの改良点が含まれています。
このフォーマットにはいくつかの改良点が含まれています。
比較的新しいバージョンのrsyslogやsyslogdでは、このフォーマットを使用できます。

.. code-block:: none

   template(name="RSYSLOG_SyslogProtocol23Format" type="string"
        string="<%PRI%>1 %TIMESTAMP:::date-rfc3339% %HOSTNAME% %APP-NAME% %PROCID% %MSGID% %STRUCTURED-DATA% %msg%\n")

**RSYSLOG_DebugFormat** - トラブルシューティング用の特別な形式です。
プロパティの問題を調査するために使用されます。
この形式はログファイルへの書き込みを目的としています。
本番環境やリモート転送には **使用しないでください** 。

.. code-block:: none

   template(name="RSYSLOG_DebugFormat" type="list") {
        constant(value="Debug line with all properties:\nFROMHOST: '")
        property(name="fromhost")
        constant(value="', fromhost-ip: '")
        property(name="fromhost-ip")
        constant(value="', HOSTNAME: '")
        property(name="hostname")
        constant(value="', PRI: '")
        property(name="pri")
        constant(value=",\nsyslogtag '")
        property(name="syslogtag")
        constant(value="', programname: '")
        property(name="programname")
        constant(value="', APP-NAME: '")
        property(name="app-name")
        constant(value="', PROCID: '")
        property(name="procid")
        constant(value="', MSGID: '")
        property(name="msgid")
        constant(value="',\nTIMESTAMP: '")
        property(name="timereported")
        constant(value="', STRUCTURED-DATA: '")
        property(name="structured-data")
        constant(value="',\nmsg: '")
        property(name="msg")
        constant(value="'\nescaped msg: '")
        property(name="msg" controlcharacters="drop")
        constant(value="'\ninputname: ")
        property(name="inputname")
        constant(value=" rawmsg: '")
        property(name="rawmsg")
        constant(value="'\n$!:")
        property(name="$!")
        constant(value="\n$.:")
        property(name="$.")
        constant(value="\n$/:")
        property(name="$/")
        constant(value="\n\n")
   }

**RSYSLOG_WallFmt** - ホストとメッセージ生成時刻に関する情報を含み、末尾にsyslogタグとメッセージ本体が続く。

.. code-block:: none

   template(name="RSYSLOG_WallFmt" type="string"
        string="\r\n\7Message from syslogd@%HOSTNAME% at %timegenerated% ...\r\n%syslogtag%%msg%\n\r")

**RSYSLOG_StdUsrMsgFmt** - syslogタグとそれに続くメッセージが返されます。

.. code-block:: none

   template(name="RSYSLOG_StdUsrMsgFmt" type="string"
        string=" %syslogtag%%msg%\n\r")

**RSYSLOG_StdDBFmt** - MariaDB/MySQLデータベースのSystemEventsテーブルに、
メッセージプロパティを含む挿入コマンドを生成します。

.. code-block:: none

   template(name="RSYSLOG_StdDBFmt" type="list") {
        constant(value="insert into SystemEvents (Message, Facility, FromHost, Priority, DeviceReportedTime, ReceivedAt, InfoUnitID, SysLogTag)")
        constant(value=" values ('")
        property(name="msg")
        constant(value="', ")
        property(name="syslogfacility")
        constant(value=", '")
        property(name="hostname")
        constant(value="', ")
        property(name="syslogpriority")
        constant(value=", '")
        property(name="timereported" dateFormat="date-mysql")
        constant(value="', '")
        property(name="timegenerated" dateFormat="date-mysql")
        constant(value="', ")
        property(name="iut")
        constant(value=", '")
        property(name="syslogtag")
        constant(value="')")
   }

**RSYSLOG_StdPgSQLFmt** - pgsql データベースの SystemEvents テーブルに、
メッセージプロパティを含む挿入コマンドを生成します。

.. code-block:: none

   template(name="RSYSLOG_StdPgSQLFmt" type="string"
   string="insert into SystemEvents (Message, Facility, FromHost, Priority, DeviceReportedTime,
        ReceivedAt, InfoUnitID, SysLogTag) values ('%msg%', %syslogfacility%, '%HOSTNAME%',
        %syslogpriority%, '%timereported:::date-pgsql%', '%timegenerated:::date-pgsql%', %iut%,
        '%syslogtag%')")

**RSYSLOG_spoofadr** - 送信者のIPアドレスのみを含むメッセージを生成します。

.. code-block:: none

   template(name="RSYSLOG_spoofadr" type="string" string="%fromhost-ip%")

**RSYSLOG_StdJSONFmt** - メッセージのプロパティを含むJSON構造を生成します。

.. code-block:: none

   template(name="RSYSLOG_StdJSONFmt" type="string"
        string="{\"message\":\"%msg:::json%\",\"fromhost\":\"%HOSTNAME:::json%\",\"facility\":
                \"%syslogfacility-text%\",\"priority\":\"%syslogpriority-text%\",\"timereported\":
                \"%timereported:::date-rfc3339%\",\"timegenerated\":
                \"%timegenerated:::date-rfc3339%\"}")



レガシーな \$template ステートメント
========================================

レガシー形式は機能が限定されていますが、今でも頻繁に使用されています。
そのため、少なくともそれらを理解できる必要があるでしょう。レガシー形式は
比較的単純なテンプレートにも適しています。

レガシーでは、文字列テンプレートのみがサポートされています。完全な形式は以下の通りです：

.. code-block:: none

   $template myname,<string-template>

ここで、 *myname* はテンプレートの名前です（現代的なテンプレート形式における
*name="myname"* プロパティと同様です）。 *<string-template>* は、現代的なテンプレート形式における
*string* プロパティとまったく同じものです。

例えば、次の現代的なテンプレートオブジェクトを考えてみましょう：

.. code-block:: none

   template(name="tpl3" type="string"
            string="%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n"
           )


これは、以下の従来のテンプレート文に相当します:

.. code-block:: none

   $template tpl3,"%TIMESTAMP:::date-rfc3339% %HOSTNAME% %syslogtag%%msg:::sp-if-no-1st-sp%%msg:::drop-last-lf%\n"



See Also
--------

-  `How to bind a
   template <http://www.rsyslog.com/how-to-bind-a-template/>`_
-  `Adding the BOM to a
   message <http://www.rsyslog.com/adding-the-bom-to-a-message/>`_
-  `How to separate log files by host name of the sending
   device <http://www.rsyslog.com/article60/>`_

