# エラーコード

## エラーコード表

### WEB API関連エラー

|番号 |エラー|説明|
|:---|:---|:---|
|10000|API Error.|APIエラー(エラー詳細)|
|10001|API key is not specified.|APIキーが指定されていません|
|10002|Invalid API key.|無効なAPIキーです|

### Bluetooth/GPS関連エラー

|番号 |エラー|説明|
|:---|:---|:---|
|20000|Location Service Error.|ロケーションエラー(エラー詳細)|
|20001|Bluetooth is not enabled.|Bluetoothが有効になっていません|
|20002|Bluetooth is not supported.|お使いの端末ではBluetoothがサポートされていません|
|20003|GPS is not enabled.|GPSが有効になっていません（Androidのみ）|
|20004|GPS is not supported.   |お使いの端末ではGPSがサポートされていません（Androidのみ）|
|20005|GPS activation failed.|GPS起動に失敗しました（Androidのみ）|
|20006|Location service is not available.|位置情報サービスが使用できません|

### 通信関連エラー

|番号 |エラー|説明|
|:---|:---|:---|
|30000|Communication Error.|通信エラー(エラー詳細)|
|30001|Device is offline.|オフライン状態です|
|30002|Could not connect to the server.|サーバーへの接続に失敗しました|
|30003|API server error.|API Server エラー|
|30004|Failed to parse JSON.|JSONのパースに失敗しました|
|30005|JSON parsing of the action key failed.|ActionキーのJSONパースに失敗しました|
|30006|JSON parsing of Data key failed.|DataキーのJSONパースに失敗しました|
|30007|JSON parse of Locales key failed.|LocalesキーのJSONパースに失敗しました|
|30008|JSON parsing of Clusters key failed.|ClustersキーのJSONパースに失敗しました|
|30009|JSON parsing of Regions key failed.|RegionsキーのJSONパースに失敗しました|
|30010|JSON parsing of Beacons key failed.|BeaconsキーのJSONパースに失敗しました|

### LOG関連エラー

|番号 |エラー|説明|
|:---|:---|:---|
|40000|Logging Error.|LOGGINGエラー(エラー詳細)|
|40001|BeaconLog generation failed|BeaconLogの生成に失敗しました|
|40002|EventLog generation failed|EventLogの生成に失敗しました|
|40003|BatteryLog generation failed|BatteryLogの生成に失敗しました|
|40004|DeviceLog generation failed|DeviceLogの生成に失敗しました|
|40005|RegionLog generation failed|RegionLogの生成に失敗しました|
|40006|BeaconLog transmission interval must be 1 through 3600.|BeaconLogの送信間隔は1〜3600の範囲で設定して下さい。|
|40007|EventLog transmission interval must be 1 through 3600.|EventLogの送信間隔は1〜3600の範囲で設定して下さい。|
|40008|BatteryLog transmission interval must be 1 through 3600.|BatteryLogの送信間隔は1〜3600の範囲で設定して下さい。|
|40009|RegionLog transmission interval must be 1 through 3600.|RegionLogの送信間隔は1〜3600の範囲で設定して下さい。|
|40010|BeaconLog buffer size must be 1000 through 100000.|BeaconLogの保持件数は1000〜100000の範囲で設定して下さい。|
|40011|EventLog buffer size must be 1000 through 100000.|EventLogの保持件数は1000〜100000の範囲で設定して下さい。|
|40012|BatteryLog buffer size must be 1000 through 100000.|BatteryLogの保持件数は1000〜100000の範囲で設定して下さい。|
|40013|RegionLog buffer size must be 1000 through 100000.|RegionLogの保持件数は1000〜100000の範囲で設定して下さい。|
|40014|EventLog Key must be not greater than 255 characters.|EventLogのkeyは255文字以内で設定して下さい。|
|40015|EventLog Value must be not greater than 255 characters.|EventLogのvalueは255文字以内で設定して下さい。|
|40016|DeviceLog transmission interval must be 1 through 3600.|DeviceLogの送信間隔は1〜3600の範囲で設定して下さい|
|40017|DeviceLog buffer size must be 1000 through 100000.|DeviceLogの保持件数は1000〜100000の範囲で設定して下さい|
|40018|PositionLog generation failed.|PositionLogの生成に失敗しました|
|40019|PositionLog transmission interval must be 1 through 3600.|PositionLogの送信間隔は1〜3600の範囲で設定して下さい|
|40020|PositionLog buffer size must be 1000 through 100000.|PositionLogの保持件数は1000〜100000の範囲で設定して下さい|


### DATABASE(Realm)関連エラー

|番号 |エラー|説明|
|:---|:---|:---|
|60000|Database error.|データベースエラー(エラー詳細)|
|60001|Database operation failed. (clusters)|Clustersテーブルの操作に失敗しました|
|60002|Database operation failed. (beacons)|Beaconsテーブルの操作に失敗しました|
|60003|Database operation failed. (actions)|Actionsテーブルの操作に失敗しました|
|60004|Database operation failed. (regions)|Regionsテーブルの操作に失敗しました|
|60005|Database operation failed. (locales)|Localesテーブルの操作に失敗しました|
|60006|Database operation failed. (loco params)|LocoParamsテーブルの操作に失敗しました|
|60007|Database initialize failed.|データベースの初期化に失敗しました|
|60008|Database migration failed.|データベースのマイグレーションに失敗しました|
|60009|Failed to delete old database-related files.|古いデータベース関連ファイルの削除に失敗しました|


### HTTPS関連エラー

|番号 |エラー|説明|
|:---|:---|:---|
|70004|HTTPS transmission failed. (beacon log)|BeaconLogの送信に失敗しました|
|70005|HTTPS transmission failed. (event log)|EventLogの送信に失敗しました|
|70006|HTTPS transmission failed. (battery log)|BatteryLogの送信に失敗しました|
|70007|HTTPS transmission failed. (device log)|DeviceLogの送信に失敗しました|
|70008|HTTPS transmission failed. (region log)|RegionLogの送信に失敗しました|
|70009|HTTPS transmission failed. (position log)|PositionLogの送信に失敗しました|

### その他のエラー

|番号 |エラー|説明|
|:---|:---|:---|
|90000|Unknown error.|不明なエラー(エラー詳細)|