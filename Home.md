![](https://beacrew.jp/content/themes/child-theme/shared/img/service/loco/logo.png)
# v2.9.0での変更点  
v2.9.0では、SDKが自動生成するデバイスログを抑制する機能が追加されています Locoダッシュボードのアプリ詳細画面の「テバイスログ設定 ( 生成タイプ / 生成間隔)」設定で「常に」、「1日1回」、「間を開けて」の３つからデバイスログが記録されるタイミングを選択する事ができます

常に：SDKの初期化時（initWithAPIKey実行時）に必ずデバイスログを記録します   
1日1回：その日既にデバイスログを記録している場合は記録を行いません   
間を開けて：最後にデバイスログを記録した日時より指定した分を経過するまで記録を行いません  

## GooglePlayポリシー変更とAndroid17への対応
2025年11月からのGooglePlayへの公開時に施行されるForeground Service（バックグラウンドでの位置情報取得）に関するポリシー変更に対応いたしました   
具体的にはLocoSDKが内部で使用しているAndroidManifest上の位置情報およびForeground Service関連のパーミッション・Service定義について、SDK側で一律に組み込む形から、各アプリ側で必要な設定のみを明記して頂く形に変更しております
あわせてAndroidOS17（APIレベル37）への対応も行っております

・Android17(API37)へ対応いたしました.  
・android-beacon-libraryのバージョンを2.21.2へ変更しました.  
・最低対応OSバージョンをAndroid8.0(API26)に変更いたしました（Android6.0/7.0は本バージョンより非対応となります）.  
・位置情報およびForeground Service関連のパーミッション・Service定義について、SDK側からアプリ側のAndroidManifest.xmlへ記述して頂く形に変更いたしました.  
・setUseForegroundServiceメソッドのデフォルト値をfalse（未使用）に変更いたしました.  

**LocoSDK Android wiki page**

<br>

### License

© Beacrew Inc.