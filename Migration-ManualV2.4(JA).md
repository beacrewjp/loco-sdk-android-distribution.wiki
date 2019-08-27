## 目次
- [LocoSDK2.3.0からの注意点](#locosdk230からの注意点)
- [LocoSDK Ver1.xからLocoSDK Ver2.3.0以降への移行方法](#locosdk-ver1xからlocosdk-ver230への移行方法)
- [LocoSDK Ver2.0.0またはVer.2.1.0からLocoSDK Ver2.3.0への移行方法](#locosdk-ver200またはver210からlocosdk-ver230への移行方法)
- [LocoSDK Ver2.2.0からLocoSDK Ver2.3.0への移行方法](#locosdk-ver220からlocosdk-ver230への移行方法)
- [Loco2.1.0からのGradleを使用したLocoSDKインストール方法](#loco210からのgradleを使用したlocosdkインストール方法)

## LocoSDK2.3.0からの注意点  
LocoSDK2.3.0から内部で使用しているRealm（データベース）のバージョンを5.7.1に変更しました。  
その為、以下の環境でビルドを行わないとビルド時にRealmでビルドエラーが発生します。  
・　AndroidStudio3.1.4以降  
・　Gradle3.1.3以降（Gradle３.1.3以降を使用するにはAndroidStudio３.Xが必要です）  

アプリケーションでRealmを使用している場合は、Realm5.7.1を使用してください。  
※下位バージョンのRealmの依存関係があるとLoco側のRealmでエラーが発生します。

## LocoSDK Ver1.xからLocoSDK Ver2.3.0以降への移行方法

1. 該当プロジェクトのbuild.gradleを開きます。
2. jdeferredとbouncy castleの使用を廃止しましたので、dependenciesブロックの対象の行を削除します。
 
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
    compile (group: 'org.bouncycastle', name: 'bcprov-jdk16', version: '1.46'){ //削除対象行
        exclude module: 'support-v4'
    } //削除対象行
    compile 'com.android.support:support-v4:24.0.0'
}
```

```java
// LocoSDK Ver2
dependencies {
    Implementation 'jp.beacrew:loco:2.4.0@aar'
    Implementation ('org.altbeacon:android-beacon-library:2.15.2’){
        exclude module: 'support-v4'
    }
    Implementation ('com.squareup.okhttp3:okhttp:3.9.0'){
        exclude module: 'support-v4'
    }
    Implementation ('org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.1.1'){
        exclude module: 'support-v4'
    }
    Implementation ('org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'){
        exclude module: 'support-v4'
    }
    //V2.3.0の場合
    Implementation 'com.android.support:support-v4:28.0.0'

    //V2.4.0の場合
    implementation 'androidx.legacy:legacy-support-v4:1.0.0'
}
```
3. Gsonを使用する様になりましたので、dependenciesブロックに対象の行を追加します。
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
    compile (group: 'org.bouncycastle', name: 'bcprov-jdk16', version: '1.46'){ //削除対象行
        exclude module: 'support-v4'
    } //削除対象行
    compile 'com.android.support:support-v4:24.0.0'
}
```

```java
// LocoSDK Ver2
dependencies {
    Implementation 'jp.beacrew:loco:2.4.0@aar'
    Implementation ('org.altbeacon:android-beacon-library:2.15.2’){
        exclude module: 'support-v4'
    }
    Implementation ('com.squareup.okhttp3:okhttp:3.9.0'){
        exclude module: 'support-v4'
    }
    Implementation ('org.eclipse.paho:org.eclipse.paho.client.mqttv3:1.1.1'){
        exclude module: 'support-v4'
    }
    Implementation ('org.eclipse.paho:org.eclipse.paho.android.service:1.1.1'){
        exclude module: 'support-v4'
    }
    Implementation ‘com.google.code.gson:gson:2.8.5’ //追加対象行

    //V2.3.0の場合
    Implementation 'com.android.support:support-v4:28.0.0'

    //V2.4.0の場合
    Implementation 'androidx.legacy:legacy-support-v4:1.0.0'
}
```
4. Realm5.7.1を使用する様になりましたので、プロジェクトルートのbuild.gradleの対象の行を変更します。
```java
// LocoSDK Ver1
buildscript {
    repositories {
        jcenter()
        google()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.3'
        classpath 'io.realm:realm-gradle-plugin:2.3.2' //編集対象行
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}
```

```java
// LocoSDK Ver2
buildscript {
    repositories {
        jcenter()
        google()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.3'
        classpath 'io.realm:realm-gradle-plugin:5.7.1'
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}
```




### LocoSDK Ver2でのBCLManagerの生成   

LocoSDK Ver1ではBCLManagerをServiceとして起動していましたが、LocoSDK Ver2では通常のインスタンスを取得する形へ変更となりました。

1. Intent呼び出しを廃止しましたので、対象の行を削除します。
2. LocoSDK Ver2ではBCLManagerを通常のインスタンスとして生成しますので、BCLManager型の変数にBCLManagerのgetInstanceを呼び出してインスタンスを取得してください。
getInstanceの引数はApplicationContextになります。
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
        
        mBCLManager = BCLManager.getInstance(getApplicationContext()); //追加対象行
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

## LocoSDK Ver2.0.0またはVer.2.1.0からLocoSDK Ver2.3.0への移行方法

1. 該当プロジェクトのbuild.gradleを開きます。
2. android-beacon-libraryの利用バージョンを変更しましたので、dependenciesブロックの対象の行を編集します。
Ver2.0.0→Ver2.3.0
```java
// LocoSDK Ver2.0.0
dependencies {
    implementation ('org.altbeacon:android-beacon-library:2.12.2'){ //編集対象行
        exclude module: 'support-v4'
    }
```

```java
// LocoSDK Ver2.3.0
dependencies {
    implementation ('org.altbeacon:android-beacon-library:2.15.2’){
        exclude module: 'support-v4'
    }
```
Ver2.1.0→Ver2.3.0
```java
// LocoSDK Ver2.1.0
dependencies {
    implementation ('org.altbeacon:android-beacon-library:2.13.1’){ //編集対象行
        exclude module: 'support-v4'
    }
```

```java
// LocoSDK Ver2.3.0
dependencies {
    implementation ('org.altbeacon:android-beacon-library:2.15.2’){
        exclude module: 'support-v4'
    }
```

## LocoSDK Ver2.2.0からLocoSDK Ver2.3.0への移行方法

1. 該当プロジェクトのbuild.gradleを開きます。
2. android-beacon-libraryの利用バージョンを変更しましたので、dependenciesブロックの対象の行を編集します。

Ver2.2.0→Ver2.3.0
```java
// LocoSDK Ver2.2.0
dependencies {
    implementation ('org.altbeacon:android-beacon-library:2.15’){ //編集対象行
        exclude module: 'support-v4'
    }
```

```java
// LocoSDK Ver2.3.0
dependencies {
    implementation ('org.altbeacon:android-beacon-library:2.15.2’){
        exclude module: 'support-v4'
    }
```
3. BCLManagerの生成方法が変わりましたので以下の様に編集してください
```java
//LocoSDK Ver2.0.0またはVer2.1.0
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        mBCLManager = new BCLManager(getApplicationContext()); /編集対象行
        mBCLManager.setListener(this);
    }
}
```  

```java
//LocoSDK Ver2.3.0
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        mBCLManager = BCLManager.getInstance(getApplicationContext()); 
        mBCLManager.setListener(this);
    }
}
```  
4. Realm5.7.1を使用する様になりましたので、プロジェクトルートのbuild.gradleの対象の行を変更します。
```java
// LocoSDK Ver2.x.x
buildscript {
    repositories {
        jcenter()
        google()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.3'
        classpath 'io.realm:realm-gradle-plugin:2.3.2' //編集対象行
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}
```

```java
// LocoSDK Ver2.3.0
buildscript {
    repositories {
        jcenter()
        google()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.1.3'
        classpath 'io.realm:realm-gradle-plugin:5.7.1'
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}
```

## Loco2.1.0からのGradleを使用したLocoSDKインストール方法
LocoSDK2.1.0からGradleを使用したインストールが可能になりました   
詳しい設定方法は[Ver.2.3.0 Installation(JA)](https://github.com/beacrewjp/loco-sdk-android-distribution/wiki/Ver.2.3.0-Installation(JA))を参照して下さい。

※Gradleを使用したLocoSDKのインストールを行う場合はすでにご使用のプロジェクトのLibsディレクトリに格納されているloco.aarは除外して下さい