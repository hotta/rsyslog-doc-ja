rsyslog における GELF フォワーディング
=========================================

*Written by Florian Riedl*

状況
---------

現在の構成では、rsyslogを中央syslogサーバーとするシステムと、
ログメッセージの保存および分析にGraylogを使用するシステムがあります。
GraylogはログメッセージがGELF（Graylog拡張ログ形式）で到着することを想定しています。

デフォルトのログフォーマットを GELF に変更する
----------------------------------------------------

rsyslogがGELFを送信するには、基本的にカスタムテンプレートを作成する必要があります。
このテンプレートは、ログメッセージがGraylogに送信される形式を定義します。

::

    template(name="gelf" type="list") {
        constant(value="{\"version\":\"1.1\",")
        constant(value="\"host\":\"")
        property(name="hostname")
        constant(value="\",\"short_message\":\"")
        property(name="msg" format="json")
        constant(value="\",\"timestamp\":")
        property(name="timegenerated" dateformat="unixtimestamp")
        constant(value=",\"level\":\"")
        property(name="syslogseverity")
        constant(value="\"}")
    }

これは、Graylogが期待するすべての必要なフィールドとフォーマット定義を備えた、リスト形式の典型的な表現です。

syslog のアクションにテンプレートを適用する
-------------------------------------------------

次のステップは、出力アクションにテンプレートを適用することです。
ログメッセージをGraylogに転送するため、これは通常syslog送信アクションとなります。

::

    # syslog forwarder via UDP
    action(type="omfwd" target="graylogserver" port="12201" protocol="udp" template="gelf")

syslog転送アクションが追加されました。これはomfwdモジュールを使用します。
なお、上記の設定はUDPトランスポートでのみ有効です。
TCPを使用する場合、Graylogはメッセージ区切り文字としてNullバイトを期待します。
したがって、TCPを使用するには、
`TCP_FrameDelimiter <../configuration/modules/omfwd.html#tcp-framedelimiter>`_ 
オプションで区切り文字を変更する必要があります。

::

    # syslog forwarder via TCP
    action(type="omfwd" target="graylogserver" port="12201" protocol="tcp" template="gelf" TCP_FrameDelimiter="0" KeepAlive="on")

結論
----------

この迅速かつ簡単な設定により、Graylogに適切なログメッセージ形式を供給し、その機能を有効にできます。
この手法は様々なシナリオにも適用可能ですが、テンプレートを変更する必要があります。

このドキュメントは `rsyslog <http://www.rsyslog.com/>`_ プロジェクトの一部です。