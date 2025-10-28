設定
=============

**Rsyslog Configuration Reference Manual Introduction**

この文書は、 `rsyslog <https://www.rsyslog.com>`_
を使用したシステムロギングの設定と管理に関する詳細なガイドとして機能し、広範な情報を提供します。
rsyslog 設定の様々な側面、具体的には構文、ステートメント、主要な概念などを網羅しており、
ユーザーが特定のニーズに応じてロギングインフラストラクチャをカスタマイズするのを支援することを目的としています。

rsyslog の主要な設定ファイルである `/etc/rsyslog.conf` は、ログ記録ルールを設定する中心的な役割を担います。
このファイルは入力モジュール、フィルタ、アクション、およびグローバルディレクティブを定義するために使用され、
ログの収集、フィルタリング、ルーティング、フォーマットといったプロセスを可能にします。

このドキュメントは現在、明瞭性、構造、アクセシビリティの向上を図るため、改訂作業中です。
この段階における皆様のご理解とご協力に感謝するとともに、
rsyslogに関する包括的で分かりやすいガイドを提供することをお約束します。

rsyslogの設定に関する詳細な情報については、下記のリンクを参照してください。
本マニュアルは、経験豊富なシステム管理者から初心者まで、
rsyslogの機能を最大限に活用するための貴重なリソースとなるよう設計されています。

オンラインの
`rsyslog configuration builder <http://www.rsyslog.com/rsyslog-configuration-builder/>`_ 
ツールを通して、 **設定は会話的にビルド可能です** 。

.. toctree::
   :maxdepth: 2

   conf_formats
   converting_to_new_format
   sysklogd_format
   basic_structure
   templates
   properties
   property_replacer
   filters
   ../rainerscript/index
   actions
   input
   parser
   timezone
   examples
   index_directives
   rsyslog_statistic_counter
   modules/index
   output_channels
   droppriv
   ipv6
   cryprov_gcry
   cryprov_ossl
   dyn_stats
   lookup_tables
   percentile_stats

`Configuration file examples can be found in the rsyslog
wiki <http://wiki.rsyslog.com/index.php/Configuration_Samples>`_. Also
keep the `rsyslog config
snippets <http://www.rsyslog.com/config-snippets/>`_ on your mind. These
are ready-to-use real building blocks for rsyslog configuration.

There is also one sample file provided together with the documentation
set. If you do not like to read, be sure to have at least a quick look
at :download:`rsyslog-example.conf <rsyslog-example.conf>`.

While rsyslogd contains enhancements over standard syslogd, efforts have
been made to keep the configuration file as compatible as possible.
While, for obvious reasons, :doc:`enhanced features <../features>` require
a different config file syntax, rsyslogd should be able to work with a
standard syslog.conf file. This is especially useful while you are
migrating from syslogd to rsyslogd.
