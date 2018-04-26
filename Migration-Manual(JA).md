## 目次

- [LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法](#locosdk-ver1.xからlocosdk-ver2への移行方法)
- [LocoSDK Ver2.0.0からLocoSDK Ver2.0.1への移行方法](#locosdk-ver2.0.0からlocosdk-ver2.0.1への移行方法)

## LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法

1. 該当プロジェクトのbuild.gradleを開きます。
2. jdeferredの使用を廃止しましたので、dependenciesブロックの対象の行を削除します。
 
```java
// LocoSDK Ver1
dependencies {
    compile project(':loco')
    compile ('org.altbeacon:android-beacon-library:2.12.2'){
        exclude module: 'support-v4'
    }
    compile ('com.squareup.okhttp3:okhttp:3.9.0'){ 
        exclude module: 'support-v4'
    }
    compile ('org.jdeferred:jdeferred-android-aar:1.2.6'){ //削除対象行
        exclude module: 'support-v4' //削除対象行
    } //削除対象行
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

```java
// LocoSDK Ver2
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

3. bouncycastleのバージョンを変更しましたので対象の行を修正します。

```java
// LocoSDK Ver1
compile (group: 'org.bouncycastle', name: 'bcprov-jdk16', version: '1.46'){ // 編集対象行
        exclude module: 'support-v4'
}
```

```java
// LocoSDK Ver2
compile('org.bouncycastle:bcpkix-jdk15on:1.58') {
        exclude module: 'support-v4'
}
```

### LocoSDK Ver2でのBCLManagerの生成   

LocoSDK Ver1ではBCLManagerをServiceとして起動していましたが、LocoSDK Ver2では通常のインスタンスを生成する形へ変更となりました。

1. Intent呼び出しを廃止しましたので、対象の行を削除します。
2. LocoSDK Ver2ではBCLManagerを通常のインスタンスとして生成しますので、BCLManager型の変数にNewしてインスタンスを生成してください。
BCLManagerのコンストラクタの引数はApplicationContextになります。
3. setActivityIntentメソッドは廃止になりましたので対象の行を削除してください。

```java
//LocoSDK Ver1
public class MainActivity extends Activity implements BCLManagerEventListener { 
　　　　　　　　private BCLManager mBCLManager;
/** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        Intent intent = new Intent(this,BCLManager.class); //削除対象行
        startService(intent); //削除対象行
        Context appContext = this.getApplicationContext(); //削除対象行
        mBCLManager.setActivityIntent(appContext); //削除対象行
        mBCLManager.setListener(this); 
    }
}
```   

```java
//LocoSDK Ver2
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        mBCLManager = new BCLManager(getApplicationContext()); //追加対象行
        mBCLManager.setListener(this);
    }
}
```  

### LocoSDKの終了

LocoSDK Ver1ではLoco終了時にBCLManagerのServiceを終了していましたが、LocoSDK Ver2からはServiceではなくなったので対象の行を削除してください。

```java
//LocoSDK Ver1
@Override
protected void onDestroy() {
    super.onDestroy();
    mBCLManager.terminateService(); 
    Intent intent = new Intent(this,BCLManager.class); stopService(intent);// 削除対象行
}
```

```java
//LocoSDK Ver2
@Override
protected void onDestroy() {
    super.onDestroy();
     
    mBCLManager.terminateService();
}
```

## LocoSDK Ver1.xからLocoSDK Ver2.0.1への移行方法

1. 該当プロジェクトのbuild.gradleを開きます。
2. android-beacon-libraryの利用バージョンを変更しましたので、dependenciesブロックの対象の行を編集します。

```java
// LocoSDK Ver2.0.0
dependencies {
    compile project(':loco')
    compile ('org.altbeacon:android-beacon-library:2.12.2'){ //編集対象行
        exclude module: 'support-v4'
    }
```

```java
// LocoSDK Ver2.0.1
dependencies {
    compile project(':loco')
    compile ('org.altbeacon:android-beacon-library:2.13.1'){
        exclude module: 'support-v4'
    }
```
