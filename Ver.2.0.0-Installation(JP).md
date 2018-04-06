# 導入マニュアル

## 対応バージョン

本SDKを利用可能なOSのバージョンはAndroidOS5.1.1〜8.1.0となっております。

<br>

## LocoSDK forAndroid使用方法

LocoSDK forAndroid(以下SDK)の使用方法を説明します。

SDKはAAR形式となっています。  
ご使用するプロジェクトにインポートするには以下の手順でインポートして下さい。

### AARのインポート

1. ご使用するプロジェクトをAndroidStudioで開いて下さい
2. AndroidStudioのFile->New->New Moduleを選択して下さい
3. Import .JAR/AAR Packageを選択してNextを押下します  
![2018-01-15 15 18 14](https://user-images.githubusercontent.com/3189751/34929497-8d2a9892-fa07-11e7-8ede-0cf3cd476bb9.png)  
AARファイルを選択して下さい  
※この時に指定するAARファイルは何処に置いてあっても問題ありません  
![2018-01-15 15 22 43](https://user-images.githubusercontent.com/3189751/34929574-f9f76428-fa07-11e7-9881-86ab599c77d7.png)  
![2018-01-15 15 21 13](https://user-images.githubusercontent.com/3189751/34929532-c4f0e934-fa07-11e7-9785-1152407e08a6.png)  
Finishを押下してインポートを完了して下さい。  
![2018-01-15 15 23 35](https://user-images.githubusercontent.com/3189751/34929599-1a8f84a4-fa08-11e7-856a-043726e7d3c3.png)
4. インポートが正常に終了するとプロジェクトの下にSDKが表示されます  
![2018-01-15 15 29 18](https://user-images.githubusercontent.com/3189751/34929731-e90afb10-fa08-11e7-9385-1b2ed2ee0d70.png)
5. ご使用するプロジェクトのアプリケーションのbuild.gradleを開きapplyを以下の様に追加して下さい  
```java
apply plugin: 'realm-android'
```
6. ご使用するプロジェクトのアプリケーションのbuild.gradleを開きdependenciesブロックに以下を追加して下さい  
```java
dependencies {
    compile project(':loco')
    compile ('org.altbeacon:android-beacon-library:2.12.2'){
        exclude module: 'support-v4'
    }
    compile ('com.squareup.okhttp3:okhttp:3.9.0'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.1.1'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'){
        exclude module: 'support-v4'
    }
    compile('org.bouncycastle:bcpkix-jdk15on:1.58') {
        exclude module: 'support-v4'
    }
    compile 'com.android.support:support-v4:24.0.0'
}
```

上記にてLocoSDKを使用する事が可能となります。  

### 「AARのインポート」で上手く動かない場合は以下の方法でAARを使用してください

1. ご利用になるプロジェクトのsrcと同階層にLibsディレクトリを作成します  
![2018-01-15 15 34 02](https://user-images.githubusercontent.com/3189751/34929844-93c4e46c-fa09-11e7-9e6e-32a203ac61e7.png)
2. 作成したLibsディレクトリにaarファイルを格納してください
3. プロジェクトのbuile.gradleを開きdependenciesに以下を追記します
```java
classpath 'io.realm:realm-gradle-plugin:2.3.2'
```
4. アプリケーションのbuild.gradleを開きapplyを以下の様に追加して下さい。
```java
apply plugin: 'realm-android'
```
5. プロジェクトのアプリケーションのbuild.gradleを開きdependenciesブロックに以下を追加して下さい。
```java
dependencies {
    compile(name:'loco-release', ext:'aar')
    compile ('org.altbeacon:android-beacon-library:2.12.2'){
        exclude module: 'support-v4'
    }
    compile ('com.squareup.okhttp3:okhttp:3.9.0'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.1.1'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'){
        exclude module: 'support-v4'
    }
    compile('org.bouncycastle:bcpkix-jdk15on:1.58') {
        exclude module: 'support-v4'
    }
    compile 'com.android.support:support-v4:24.0.0'
} // ←dependeciesはここまで

repositories{
    flatDir{
        dirs 'libs'
    }
}
```

上記にてLocoSDKを使用する事が可能となります。

## アプリにLocoを追加する

LocoSDKを起動するには以下の様にします。

1. インポート  
LocoモジュールをActivityサブクラスかApplicationサブクラスにインポートします。  
```java
import jp.beacrew.loco.BCLManager;
import jp.beacrew.loco.BCLManagerEventListener;
```

2. SDK起動
通常はonCreate メソッド内に記述します。  
```java
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        mBCLManager = new BCLManager(getApplicationContext());
        mBCLManager.setListener(this);
    }
    /** 中略 **/
}
```  

3. 初期化メソッドを実行  
initWithApiKeyメソッドにAPIKEYをパラメータとして渡してください。  
パラメータのAutoScanをTrueにすることによりレンジングの開始までをワンメソッドで行えます。  
```java
mBCLManager.initWithApiKey(api_key, true);  
```  

上記の手順によりサーバから必要な情報が取り込まれ、ビーコンの検知（Beacon RangingおよびRegion Monitoring）とロギングが自動的に開始されます。

## LocoSDKの終了

LocoSDKを終了するには terminateService()メソッドを呼び出してSDKを停止してください。  
特に、明示的にメインアクティビティを終了する場合には必ずこのメソッドを呼んでください。 
 
以下に例を示します。

```java
@Override
protected void onDestroy() {
    super.onDestroy();
     
    mBCLManager.terminateService();
}
```

アクティビティが存在しない状態になる場合に、このメソッドを呼ばないとサービスだけ存在してしまい誤動作の原因となります。

## 位置情報サービスの許可

AndroidではOSバージョン6.0からセンサーなどを使用する際に  
ユーザーに対して使用する許可を求める必要があります。  
RuntimePermissionという仕組みを使用して許可を得て下さい。  
※LocoではBLEを使用する為に位置情報のパーミッションを取得します。

サンプルとして次のページにRuntimePermissionの取得コードを記述します。
```java
private void permissionCheck() {
    if (Build.VERSION.SDK_INT < 23) {
        permissionCheckResult(
                2, new int[]{PackageManager.PERMISSION_GRANTED});
    } else {
        if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION)
                != PackageManager.PERMISSION_GRANTED) {
            // Request missing location permission.
            if(shouldShowRequestPermissionRationale(Manifest.permission.ACCESS_FINE_LOCATION)) {
                //拒否された時 Permissionが必要な理由を表示して再度許可を求めたり、機能を無効にしたりします。
                requestPermissions(new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 1000);
            } else {
                //まだ許可を求める前の時、許可を求めるダイアログを表示します。
                requestPermissions(new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 1000);
            }
        } else {
            // Location permission has been granted, continue as usual.;
            permissionCheckResult(
                    2, new int[]{PackageManager.PERMISSION_GRANTED});
        }
    }
}

public void permissionCheckResult(int requestCode, int[] grantResults) {
    if (requestCode == 2) {
        if(grantResults.length==1&&grantResults[0] == PackageManager.PERMISSION_GRANTED) {
            // success!
            Log.d("LocoSample", "パーミッション許可");
        } else {
            // Permission was denied or request was cancelled
            Log.d("LocoSample", "パーミッション拒否");
        }
    }
}
```

作成するアプリケーションの最初に実行されるClassにpermissionCheckメソッドを作成して、同ClassのonStartなどでpermissionCheckを呼び出す様にして下さい。

例）アプリケーションのonStartで実行

```java
@Override
protected void onStart() {
    super.onStart();
    permissionCheck();
}
```

permissionCheckが実行されると以下のダイアログが表示され、ユーザーに位置情報サービスの使用許可を求めることが出来ます。

![2018-01-15 16 05 37](https://user-images.githubusercontent.com/3189751/34930670-fce93994-fa0d-11e7-9a73-f877abc24fee.png)

## 位置情報サービスの有効化

Android6.0以降の端末では位置情報サービスを有効にする事で  
BLEを使用したBeaconのスキャンが可能となります。  
※位置情報サービスの許可とは別に端末の設定として必要となります  

位置情報サービスを有効にするには、下記の手順で行います  

手順1

1. 画面上部の通知バーを下方向にスワイプしてクイック設定ツール画面を表示します
2. クイック設定ツール画面の位置情報アイコンをタップして有効にします  
![2018-01-15 16 13 39](https://user-images.githubusercontent.com/3189751/34930887-28fe539c-fa0f-11e7-9a76-60b84b7cf8e9.png)

手順2

1. 画面上部の通知バーを下方向にスワイプしてクイック設定ツール画面を表示します
2. 歯車アイコンをタップして設定画面を開きます
3. 位置情報をタップして位置情報をONの状態にします  
※端末の種類によって位置情報サービスと表記されている場合があります。  
![2018-01-15 16 13 59](https://user-images.githubusercontent.com/3189751/34930894-2df011b0-fa0f-11e7-9ed0-33cd7321e601.png)

## LocoSDK使用時のProguard設定

Locoを使用したアプリケーションを作成し、リリースビルド時などにProguardを掛ける場合はproguard-rules.proへ以下のように設定します。

```java
-keepclassmembers public enum * {
      public static **[] values();
      public static ** valueOf(java.lang.String);
}

#Loco
-dontwarn jp.beacrew.loco.**
-keep class jp.beacrew.** { *; }

#AltBeacon
-dontwarn org.altbeacon.**
-keep class org.altbeacon.** { *; }
-keep interface org.altbeacon.** { *; }

#okHttp
-dontwarn java.nio.file.*
-dontwarn org.codehaus.mojo.animal_sniffer.IgnoreJRERequirement

#paho
-dontwarn org.eclipse.paho.**
-dontwarn org.slf4j.**
-keep class org.eclipse.paho.** { *; }
-keep interface org.eclipse.paho.** { *; }

#Realm
-keep class io.realm.annotations.RealmModule
-keep @io.realm.annotations.RealmModule class *
-keep class io.realm.internal.Keep
-keep @io.realm.internal.Keep class *
-dontwarn javax.**
-dontwarn io.realm.**

#supportv4
-dontwarn android.support.v4.**
-keep class android.support.** { *; }

#bouncycastle
-dontwarn org.bouncycastle.util.**
```

こちらの設定でProguardで暗号化から除外するClassなどを指定しています。

## LocoSDKv1からLocoSDKv2への移行

すでにLocoSDKv1を使用していて、LocoSDKv2へ以降する場合は以下の様にします。
1. プロジェクトのアプリケーションのbuild.gradleを開きdependenciesブロックを編集してください。
 
LocoSDKv1のbuild.gradle
```java
dependencies {
    compile project(':loco')
    compile ('org.altbeacon:android-beacon-library:2.12.2'){
        exclude module: 'support-v4'
    }
    compile ('com.squareup.okhttp3:okhttp:3.9.0'){ 
        exclude module: 'support-v4'
    }
    compile ('org.jdeferred:jdeferred-android-aar:1.2.6'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.1.1'){ 
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'){
        exclude module: 'support-v4'
    }
    compile (group: 'org.bouncycastle', name: 'bcprov-jdk16', version: '1.46'){ 
        exclude module: 'support-v4'
    }
    compile 'com.android.support:support-v4:24.0.0'
}
```
LocoSDKv2のbuild.gradle
```java
dependencies {
    compile project(':loco')
    compile ('org.altbeacon:android-beacon-library:2.12.2'){
        exclude module: 'support-v4'
    }
    compile ('com.squareup.okhttp3:okhttp:3.9.0'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.1.1'){
        exclude module: 'support-v4'
    }
    compile ('org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'){
        exclude module: 'support-v4'
    }
    compile('org.bouncycastle:bcpkix-jdk15on:1.58') {
        exclude module: 'support-v4'
    }
    compile 'com.android.support:support-v4:24.0.0'
}
```
1. jdeferredの使用を廃止しましたので対象の行を削除してください。

2. bouncycastleのバージョンを変更しましたので対象の行を修正してください。
```java
LocoSDKv1
compile (group: 'org.bouncycastle', name: 'bcprov-jdk16', version: '1.46'){ 
        exclude module: 'support-v4'
    }
```
```java
LocoSDKv2
compile('org.bouncycastle:bcpkix-jdk15on:1.58') {
        exclude module: 'support-v4'
    }
```
2. LocoSDKv2でのBCLManagerの生成   
LocoSDKv1ではBCLManagerをServiceとして起動していましたが、LocoSDKv2では通常のインスタンスとして生成してください。
```java
LocoSDKv1
public class MainActivity extends Activity implements BCLManagerEventListener { 
　　　　　　　　private BCLManager mBCLManager;
/** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Intent intent = new Intent(this,BCLManager.class); startService(intent);
        Context appContext = this.getApplicationContext();
        mBCLManager.setActivityIntent(appContext);
        mBCLManager.setListener(this); 
    }
```   

```java
LocoSDKv2
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        mBCLManager = new BCLManager(getApplicationContext());
        mBCLManager.setListener(this);
    }
}
```  
1. LocoSDKv1ではIntentでBCLManagerをServiceとして起動していましたが、LocoSDKv2ではServiceではなくなるので対象の行を削除してください。   
2. LocoSDKv2ではBCLManagerを通常のインスタンスとして生成しますので、BCLManager型の変数にNewしてインスタンスを生成してください。
BCLManagerのコンストラクタの引数はApplicationContextになります。
3. LocoV1で使用していたsetActivityIntentメソッドは廃止になりましたので対象の行を削除してください。

３. LocoSDKの終了
LocoSDKv1ではLoco終了時にBCLManagerのServiceを終了していましたが、LocoSDKv2からはServiceではなくなったので対象の行を削除してください。
```java
LocoSDKv1
@Override
protected void onDestroy() {
    super.onDestroy();
    mBCLManager.terminateService();
    Intent intent = new Intent(this,BCLManager.class); stopService(intent);
}
```
```java
LocoSDKv2
@Override
protected void onDestroy() {
    super.onDestroy();
     
    mBCLManager.terminateService();
}
```
## SDKの実装例1 - Rangingで検知されたビーコンの情報を取得する

アプリがフォアグラウンド時に動作可能なBeacon Rangingで検知されたビーコンの情報は、listenerへのcallbackを通して取得できます。
なおLocoのSDKで検知可能なビーコンは、管理画面に登録されているものに限られます。

1. 使用するクラスにBCLManagerEventListenerを追加
```java
public class MainActivity extends Activity implements BCLManagerEventListener {
```
2. 使用するクラス内で自身をlistenerとして指定
```java
mBCLManager.setListener(this);
```
3. 同クラス内に onBeaconDetected のcallbackメソッドを追加  
didRangeBeacons: の間隔は、iOSのCore Location Frameworkの Beacon Rangingと同様に毎秒単位となっています。
```java
@Override
public void onBeaconDetected(ArrayList<BCLBeaconbeacons) {
    for (final BCLBeacon beacon : beacons) {
        Log.d(“MainActivity”, “ranged: “ + beacon.getLocalName());
    }
}
```

## SDKの実装例2 - Region MonitoringでリージョンへのIn/Out情報を取得する

アプリがバックグラウンド時でも動作可能なRegion Monitoring でリージョンのIn/Out検知の結果はlistenerへのcallbackを通して取得できます。

1. 使用するクラスにBCLManagerEventListenerを追加
```java
public class MainActivity extends Activity implements BCLManagerEventListener {
```
2. 使用するクラス内で自身をlistenerとして指定
```java
mBCLManager.setListener(this);
```
3. 同クラス内に onRegionIn および onRegionOut のcallbackメソッドを追加
```java
@Override
public void onRegionIn(BCLRegion region) {
    // Region Monitoringで検知したRegion Inについての処理をここに実装
    // 例: ToastでRegion INメッセージを通知
    String message = region.getName() + ” にようこそ！”;
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show();
}

@Override
public void onRegionOut(BCLRegion region) {
    // Region Monitoringで検知したRegion Outについての処理をここに実装
}
```

## SDKの実装例3 – EventLogにアプリの操作ログを記録する

Rangingで自動的に得られるBeaconLogと、アプリ上での操作ログを紐付けることで  
ユーザが操作した時間に加えてロケーションと絡めた分析への応用が可能です。  
EventLogを用いると、アプリからSDKに対して好きなタイミングで任意の文字列を記録することができます。

1. ログを記録したい処理の中に addEventLog() メソッドを追加します
```java
cancelButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        // 通常の処理
        // this.cancelMethod();

        // 追加：Locoにキャンセル操作ログを記録する
        mBCLManager.addEventLog(”MainActivity”, ”cancel”);
    }
});
```

記録されたEventLogはSDK内で蓄積し定期的にサーバに送信されるので、別途送信処理を実装する必要はありません。またサーバに蓄積されたEventLogはAPIから取得可能です。
	
その他SDKで利用可能なメソッドは添付のJavaDocを参照して下さい。
