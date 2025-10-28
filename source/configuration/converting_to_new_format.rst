古いフォーマットから |FmtAdvancedName| フォーマットへの変換
==============================================================

まず第一に、古い形式の変換は厳密には必要ありません。
すべての形式は混在させることができ、互いに問題なく動作します。

それでも古い形式を変換する理由はいくつかあります：

* 既存の単純な構造を強化し、より複雑にする必要がある場合
* 将来の拡張を支援するため
* 意図しない副作用が発生しないようにするため
* rsyslog.conf の記述方法を統一するため

変換を過剰に行わないでください
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

注記: ファイルへの書き込みをトリガーする単純な機能と重大度ベースのフィルターは、
実際には |FmtBasicName| で非常にうまく表現できます。したがって、次のようなものがある場合::

    mail.info   /var/log/maillog

変換せずに現状のままにしておくことをお勧めします。
同様に、上記のようないくつかの新しいルールを追加しても問題ないと考えています。
それでも変換したい場合は、行は以下のように見えるかもしれません（完全に新しい形式で）::

    if prifilt("mail.info") then {
         action(type="omfile" file="/var/log/maillog")
    }

よりコンパクトに、次のように記述することもできます::

    if prifilt("mail.info") then action(type="omfile" file="/var/log/maillog")

古いセレクタ形式のフィルターはよく知られているため、以下のように記述することも可能です::

    mail.info action(type="omfile" file="/var/log/maillog")

他にも十分な可能性があります。一貫性を保つことをお勧めします。

Module Load を変換する
~~~~~~~~~~~~~~~~~~~~~~~~~~
これは非常に単純明快です。|FmtObsoleteName| 形式では以下を使用します::

    $ModLoad module-name

これは非常に簡単に変換されます::

    module(load="module-name")

モジュールはグローバル設定を提供する場合があります。
|FmtObsoleteName| 形式では、これらは \$ModLoad の **後** に個別の行で指定されます。
|FmtAdvancedName| 形式では、モジュールオブジェクト内に記述されます。
これにより、どのモジュールに属するかが明確になり、実際にグローバルパラメータであることがわかります
（アクション単位やリスナー単位のパラメータとは対照的です）。典型的な例は `imtcp`::

   $ModLoad imtcp
   $InputTCPMaxSession 500

これは以下のように変換されます::

   module(load="imtcp" maxSessions="500")

注: |FmtObsoleteName| 形式では、グローバルパラメータを複数回指定することが可能です。
この場合、実際に適用されるパラメータが不明確になります。例::

   $ModLoad imtcp
   $InputTCPMaxSession 500
   ...
   *.* /var/log/messages
   ...
   $InputTCPMaxSession 200

モジュール全体のパラメータがインクルードファイル内で複数回使用される場合、これは特に問題となります。

|FmtAdvancedName| 形式では、これはもはや不可能です。
モジュールグローバルパラメータは、モジュールがロードされた時に一度だけ適用できます。
その後で変更しようとするとエラーメッセージが発生し、無視されます。
エラーメッセージは複数の設定を見つけ修正するのに役立ちます。
上記の設定スニペットで実際に意図されている設定が「200」であると仮定しましょう。
すると、それは次のように変換されます::

   module(load="imtcp" maxSessions="200")
   ...
   *.* /var/log/messages
   ...


アクションを変換する
~~~~~~~~~~~~~~~~~~~~~~
一般的に、次のような行があります::

    filter action

*filter* は任意のフィルタであり、 *action* は...実行されるアクションです。
前述の通り、アクションを変換するためにフィルタを変更する必要は必ずしも **ありません**。
すべてのフィルタは、あらゆる設定形式でも動作します。
既存のフィルタは、少なくとも変換作業中はそのままにしておくのが最善です
（一度に多くの変更を加えないでください）。

以下の表は、従来のアクション構文と、それを新しいスタイルの ``action()`` 
オブジェクトに変換する方法を一覧表示しています。リンクをクリックすると詳細なドキュメントに移動します。
これらの詳細ドキュメントでは、すべてのパラメータが記載されています。また、どの |FmtObsoleteName|
ディレクティブが |FmtAdvancedName| プロパティに対応するかも指定されています。
この表は網羅的ではありませんが、最も一般的に使用されるアクションをカバーしています。

.. csv-table::
   :header: "|FmtBasicName|", "|FmtAdvancedName|"
   :widths: auto
   :class: parameter-table

   "file path (`/var/log/...`)", "action(type="":doc:`omfile <modules/omfile>`"" file=""/var/log.../"" ...)"
   "UDP forwarding (`@remote`)", "action(type="":doc:`omfwd <modules/omfwd>`"" target=""remote"" protocol=""udp"" ...)"
   "TCP forwarding (`@@remote`)", "action(type="":doc:`omfwd <modules/omfwd>`"" target=""remote"" protocol=""tcp"" ...)"
   "user notify (``:omusrmsg:user``)", "action(type="":doc:`omusrmsg <modules/omusrmsg>`"" users=""user"" ...)"
   "module name (``:omxxx:..``)", "action(type="":doc:`omxxx <modules/idx_output>`"" ...)"

具体的な例をいくつか挙げると::

  OLD: :hostname, contains, "remote-sender" @@central
  NEW: :hostname, contains, "remote-sender" action(type="omfwd" target="central" protocol="tcp")

  OLD: if $msg contains "error" then @central
  NEW: if $msg contains "error" then action(type="omfwd" target="central" protocol="udp")

  OLD: *.emerg :omusrmsg:*
  NEW: *.emerg action(type="omusrmsg" users="*")

**注記:** 一部のアクションには |FmtBasicName| 形式の設定行がありません。
これらは ``action()`` 構文でのみ呼び出せます。同様に、ごく一部のアクション（主にサードパーティ製）は
``action()`` 構文をサポートしておらず、 |FmtBasicName| および |FmtObsoleteName| 経由でのみ設定可能です。
詳細はモジュールのドキュメントを参照してください。


複数のパラメータを持つアクション
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
多くの場合、アクションには追加のパラメータがあり、これらも変換する必要があります。
|FmtObsoleteName| 形式では、アクションパラメータは実際のアクション呼び出しの前に指定されます。
このような構文を変換するには、すべての |FmtObsoleteName| パラメータを |FmtAdvancedName| 
パラメータにマッピングする必要があります。
これらを参照するには、以下の3つの異なるドキュメントページを参照する必要があります：

* :doc:`action オブジェクト <actions>` 自体
* アクション内で呼び出される :doc:`出力モジュール <modules/idx_output>` （例: omfwd）
* :doc:`queue ドキュメント <../rainerscript/queue_parameters>` (action queue が使われる場合)

該当するパラメータを見つけるには、これらのページでブラウザのオンページ検索を実行することもできます。
多くの場合、 `rsyslog ドキュメント検索エンジン <https://www.rsyslog.com/doc/master/search.html?q=>`_ 
を使用するのが非常に便利です:
検索ボックスに |FmtObsoleteName| 形式の記述を入力します。
ほとんどの場合、最初の検索結果の1つが該当するオブジェクトの説明ドキュメントページです。

アクションチェインを変換する
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

アクションはアンパサンド文字（'``&``'）で連結できます。
|FmtAdvancedName| フォーマットでは、これはブロックに置き換えられています。例::

   *.error /var/log/errorlog
   &       @remote

は、こうなります::

   *.error {
           action(type="omfile" file="/var/log/errorlog")
	   action(type="omfwd" target="remote" protocol="udp")
   }

後者は理解しやすく、拡張してもエラーが発生しにくいです。

一般的な構成として、メッセージの内容に基づいてリモートホストにメッセージを送信し、
その後それ以上処理しない方法があります。これには ``stop`` ステートメント
（または非常に古い時代の同等物であるチルダ(''``~``'')）が関与します。以下のように指定できます::

   :msg, contains, "error" @remote
   & ~

これは以下と同等です::

   :msg, contains, "error" @remote
   & stop

この形式は、より新しいディストリビューションの rsyslog.conf でよく見られます。
これもまた、以下と完全に同等です::

   :msg, contains, "error" {
	   action(type="omfwd" target="remote" protocol="udp")
           stop
   }

そして、まさにその点を証明するために、これもまったく同じです::

   if $msg contains "error" then {
	   action(type="omfwd" target="remote" protocol="udp")
           stop
   }
