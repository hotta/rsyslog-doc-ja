***********************************
omkafka: Apache Kafka に書き込む
***********************************

===========================  ===========================================================================
**Module Name:**             **omkafka**
**Author:**                  `Rainer Gerhards <https://rainer.gerhards.net/>`_ <rgerhards@adiscon.com>
**Available since:**         v8.7.0
===========================  ===========================================================================


目的
=======

omkafkaプラグインはApache Kafkaのプロデューサーを実装し、
rsyslogがKafkaにデータを書き込むことを可能にします。


構成パラメータ
========================

.. note::

   パラメータ名は大文字小文字を区別しません。


Action パラメータ
----------------------

omkafkaは一部で *Array* 型パラメータをサポートしています。
パラメータ名は1回のみ設定可能ですが、単一のパラメータで複数の値を設定できます。
詳細は :ref:`omkafka-examples-label` セクションを参照してください。

Broker
^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "array", "localhost:9092", "no", "none"

使用するブローカ（複数可）を指定する。


Topic
^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "string", "none", "yes", "none"

生成するトピックを指定します。


Key
^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "word", "none", "no", "none"

すべてのメッセージに使用するKafkaキー。

キーが指定され、かつ partitions.auto="on" が設定されている場合、
すべてのメッセージはキーに基づいてパーティションに割り当てられます。


DynaKey
^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive", "Available since"
   :widths: auto
   :class: parameter-table

   "binary", "off", "no", "none", v8.1903

設定された場合、キーパラメータはパーティショニングの基盤となるキーのテンプレートとなります。


DynaTopic
^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "binary", "off", "no", "none"

設定すると、topicパラメータはメッセージを生成するトピックのテンプレートとなります。
HUP受信時にキャッシュはクリアされます。


DynaTopic.Cachesize
^^^^^^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "integer", "50", "no", "none"

設定されている場合、ダイナトピックキャッシュに保持されるトピックの数を定義します。


Partitions.Auto
^^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "binary", "off", "no", "none"

Librdkafkaは自動パーティショニング機能を提供し、
生成されたメッセージをそのトピック用に設定された全パーティションに自動的に分散します。

使用するには、partitions.auto="on" を設定してください。
これは、プロデューサー側でパーティション数を指定する代わりに、
クラスタ全体のKafka設定でトピックごとのパーティション数を変更する方が、
rsyslog経由でKafkaに接続する各マシンごとに設定するよりも容易であるためです。

キーが設定されていない場合、メッセージはパーティション間でランダムに分散されます。
これにより、すべてのパーティションに非常に均等な負荷がかかりますが、
メッセージ間の順序は保持されません。

キーが設定されている場合、それに基づいてパーティションが自動的に選択されます。
同じキーを持つすべてのメッセージは、その順序を保持したまま同じパーティションにソートされます。
例えば、キーをホスト名に設定すると、
特定のホストからのメッセージは1つのパーティションに書き込まれ順序付けられますが、
異なるノードからのメッセージは異なるパーティションに分散されます。
この分散は本質的にランダムですが安定しています。
異なるキーの数がトピック上のパーティション数を大幅に上回る場合、負荷はほぼ均等に分散されます。

設定された場合、他のパーティション分割方式の設定を上書きします。

Partitions.number
^^^^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "integer", "none", "no", "none"

設定すると、存在するパーティションの数を指定し、 **かつ** それらの間で負荷分散を有効化します。
メッセージはパーティション間でほぼ均等に分散されます。指定する数値は正確である必要があります。
さもないと、エラーが発生したり、一部のパーティションがデータを受信しなくなる可能性があります。


Partitions.useFixed
^^^^^^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "integer", "none", "no", "none"

設定されている場合、データが生成されるパーティションを指定します。
すべてのデータはこのパーティションに送信され、この操作では他のパーティションは一切関与しません。

errorFile
^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "word", "none", "no", "none"

設定されている場合、送信に失敗しエラーが発生したメッセージが指定されたファイルに書き込まれます。
このファイルはJSON形式で、エラー状態のメッセージごとに1つのレコードが書き込まれます。
各エントリには完全なメッセージに加え、Kafkaエラー番号と理由文字列が含まれます。

エラーファイルの考え方は、管理者が定期的にスクリプトを実行し、
エラーファイルを読み取って対応できるようにするものです。
なお、エラーファイルは最初のエラー発生時からrsyslogが終了するかHUP信号を受信するまで開いたままになります。


statsFile
^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "word", "none", "no", "none"

設定されている場合、
librdkafkaの完全な統計情報を含むJSONオブジェクトの内容が指定されたファイルに書き込まれます。
ファイルは、統計情報の更新間隔を示すconfparam値 statistics.interval.ms に基づいて更新されます。
このconfparam値も設定する必要があります。


ConfParam
^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "array", "none", "no", "none"

Kafkaオプションを指定するための許可。Kafkaパラメータに対応する無数の設定を提供する代わりに、
あらゆるKafkaパラメータを設定する手段としてこの設定を提供します。
これにより、新リリースで追加されるKafkaパラメータを即座に使用できるという大きな利点があります。

Kafka接続にはlibrdkafkaを使用しているため、パラメータは実際にはlibrdkafkaがサポートするものです。
当社の理解では、これはネイティブKafkaパラメータのスーパーセットです。


TopicConfParam
^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "array", "none", "no", "none"

本質的には *confParam* と同じですが、Kafkaトピック向けです。


Template
^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "word", "テンプレートモジュールのパラメータで設定されたテンプレートセット", "no", "none"

このアクションで使用するテンプレートを設定します。


closeTimeout
^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "integer", "2000", "no", "none"

kafka-handle（librdkafka 提供）に送信されたメッセージをドレインするまでの待機時間をミリ秒単位で設定します。
この値を超えると、メッセージは破棄されます。

すべてのomkafkaアクションインスタンスで共通に使用されるcloseTimeoutの最大値は、
モジュールをアンロードする際に（シャットダウン時など）、
librdkafkaのアンロードタイムアウトとして使用されます。


resubmitOnFailure
^^^^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "binary", "off", "no", "none"

.. versionadded:: 8.28.0

有効にすると、Kafkaがメッセージを再度送信可能になった際に、失敗したメッセージが自動的に再送信されます。
メッセージの損失を防ぐため、このオプションを有効にすることを推奨します。

**注記:** 設定された最大メッセージサイズを超過したためにKafkaによって拒否されたメッセージは、
自動的に破棄されます。これらのエラーは再試行できません。

KeepFailedMessages
^^^^^^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "binary", "off", "no", "none"

有効にすると、失敗したメッセージは保存され、シャットダウン/起動時に読み込まれ、
Kafkaサーバーが再びメッセージを受信可能になった場合に起動後に再送信されます。
この設定には、resubmitOnFailureも有効にする必要があります。


failedMsgFile
^^^^^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "word", "none", "no", "none"

.. versionadded:: 8.28.0

失敗したメッセージを保存するファイル名。
keepFailedMessagesが有効な場合に設定する必要があります。設定しない場合、失敗したメッセージは保存されません。


statsName
^^^^^^^^^

.. csv-table::
   :header: "type", "default", "必須", "|FmtObsoleteName| directive"
   :widths: auto
   :class: parameter-table

   "word", "none", "no", "none"

.. versionadded:: 8.2108.0

このアクションインスタンス固有の統計情報に割り当てられた名前。
このアクションインスタンスで追跡されるサポート対象の統計情報は、
**submitted** 、 **acked** 、 **failures** です。
詳細は :ref:`statistics-counter_label` セクションを参照してください。

.. _statistics-counter_label:

統計カウンタ
=================

このプラグインは、omkafka のグローバル :doc:`統計 <../rsyslog_statistic_counter>` を維持し、
すべてのアクションインスタンスを累積します。統計のオリジンは "omafka" と命名され、以下のカウンターを持ちます：

- **submitted** - omkafkaに処理のために送信されたメッセージの数（ブローカーへの配信が確認されたもの、およびomkafkaからlibrdkafkaへの配信失敗または再送信されたものを含む）。

- **maxoutqsize** - 出力キューサイズの上限値

- **failures** - librdkafkaが配信に失敗したメッセージの数。この数値はさまざまな種類の失敗件数に分類されます。

- **topicdynacache.skipped** - 既存のトピックを見つけ、
  新しいトピックの作成をスキップする動的トピックキャッシュの検索回数をカウントします。

- **topicdynacache.miss** - 既存のトピックが見つからず、
  新規トピックを作成する結果となった動的トピックキャッシュの検索回数のカウント。

- **topicdynacache.evicted** - 動的トピックキャッシュエントリ除去のカウント。

- **acked** - Kafkaブローカーによって確認されたメッセージの件数。
  Kafkaブローカーは、topicConfParamに応じて2段階の配信確認を提供します：
  デフォルト（acks=1）はリーダーへの配信のみを意味し、
  acks=-1はリーダーへの配信に加え、全ブローカーへのレプリケーションを意味します。

- **failures_msg_too_large** - ブローカーがメッセージが大きすぎると判断したため、
  librdkafkaがブローカーへの配信に失敗した際にドロップしたメッセージの件数。
  なお、omkafkaはresubmitOnFailureオプションの設定に応じて、
  librdkafkaへの再送信を試行する場合があることに注意してください。

- **failures_unknown_topic** - ブローカーがトピックを認識しないため、
  librdkafkaがブローカーへの配信に失敗した際にドロップしたメッセージの数。

- **failures_queue_full** - librdkafkaのキューが満杯になった際にドロップされたメッセージの件数。
  librdkafkaキューのデフォルトサイズは100,000メッセージであることに注意してください。

- **failures_unknown_partition** - ブローカーがパーティションを認識しないため、
  librdkafkaが配信に失敗したメッセージの数。

- **failures_other** - 上記のいずれの失敗カテゴリにも該当しない、残りのすべての失敗の件数。

- **errors_timed_out** - librdkafkaがタイムアウト内に配信できなかったメッセージの数。
  これらのエラーはアクションを一時停止させますが、再試行オプションに応じてメッセージは再試行可能です。

- **errors_transport** - librdkafkaがトランスポートエラーにより配信できなかったメッセージの数。
  これらのメッセージは、再試行オプションに応じて再試行可能です。

- **errors_broker_down** - librdkafkaがブローカーにアクセスできないと判断したため配信できなかったメッセージの数。
  これらのメッセージは設定オプションに応じて再試行可能です。

- **errors_auth** - librdkafkaが認証エラーにより配信できなかったメッセージの数。
  これらのメッセージは設定オプションに応じて再試行可能です。

- **errors_ssl** - SSLエラーによりlibrdkafkaが配信できなかったメッセージの数。
  これらのメッセージは設定オプションに応じて再試行可能です。

- **errors_other** - librdkafkaのその他のエラーの件数。

- **rtt_avg_usec** - 全ブローカーの平均ブローカー往復時間（マイクロ秒単位）。
  これは、librdkafkaのstatistics.interval.msパラメータで指定された統計コールバックウィンドウに基づいています。
  平均値は、往復時間が100マイクロ秒未満のブローカーを除外します。

- **throttle_avg_msec** - 全ブローカーの平均スロットリング時間（ミリ秒単位）。
  これもlibrdkakfkaが提供するウィンドウ統計の一部です。
  平均値はスロットリング時間がゼロのブローカーを除外します。

- **int_latency_avg_usec** - 内部librdkafkaプロデューサーキューのレイテンシ（マイクロ秒単位）
  を全ブローカーで平均化した値。これはウィンドウ統計の一部でもあり、
  平均値は内部レイテンシがゼロのブローカーを除外している。

複数のクライアントでは、3つのウィンドウ統計カウンタは安全ではないことに注意してください。
例えば、statics.callback.ms=60000 のように統計コールバックを有効にすると、
omkafka は対応する omkafka アクションについて毎分内部ログメッセージを生成します：

.. code-block:: none

	2018-03-31T01:51:59.368491+00:00 app1-1.example.com rsyslogd: statscb_window_stats:
	handler_name=collections.rsyslog.core#producer-1 replyq=0 msg_cnt=30 msg_size=37986 msg_max=100000
	msg_size_max=1073741824 rtt_avg_usec=41475 throttle_avg_msec=0 int_latency_avg_usec=2943224 [v8.32.0]

統計コールバックを使用する複数のアクションについては、
指定されたウィンドウ期間後に各アクションごとに1件のレコードが生成されます。
統計コールバック値の詳細については、 https://github.com/edenhill/librdkafka/wiki/Statistics 
を参照してください。

使用例
========

.. _omkafka-examples-label:

配列型パラメータを使う
--------------------------

単一値をセットする
^^^^^^^^^^^^^^^^^^^^^^^

たとえば "snappy" 圧縮を選択する場合、以下を指定します:

.. code-block:: none

   action(type="omkafka" topic="mytopic" confParam="compression.codec=snappy")


これは以下と同じです:

.. code-block:: none

   action(type="omkafka" topic="mytopic" confParam=["compression.codec=snappy"])


複数値をセットする
^^^^^^^^^^^^^^^^^^^

複数の値を指定するには、角括弧表記を使用し、以下に示すように
カンマ区切りの値のリストを作成します：

.. code-block:: none

   action(type="omkafka" topic="mytopic"
          confParam=["compression.codec=snappy",
	             "socket.timeout.ms=5",
		     "socket.keepalive.enable=true"]
         )


