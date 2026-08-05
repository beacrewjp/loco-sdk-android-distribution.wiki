# 導入マニュアル

## 対応バージョン

本SDKを利用可能なOSのバージョンはAndroidOS8.0〜17.0となっております。

※Version2.9.0より、対応OSの範囲がAndroid8.0（APIレベル26）〜Android17.0（APIレベル37）に変更されました。
minSdkVersionが23から26へ引き上げられているため、Android6.0/7.0（APIレベル23〜25）の端末には本バージョンのSDKをインストールすることができません。Android6.0/7.0への対応が必要な場合は、旧バージョンのSDKをご利用ください。

## LocoSDKをご利用頂くには

LocoSDKをご利用頂くには、Locoの利用契約が必要となっております。
また、契約後に管理画面を解放致しますので、そちらを利用してビーコン等の設定が必要になります。

## 目次
- [GradleでのAARのインポート](#gradleでのaarのインポート)
- [手動でのAARのインポート](#手動でのaarのインポート)
- [手動でのAARのインポート2](#手動でのaarのインポートで上手く動かない場合は以下の方法でaarを使用してください)
- [アプリにLocoを追加する](#アプリにlocoを追加する)
- [Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)
- [アプリのAndroidManifestへの追記](#アプリのandroidmanifestへの追記)
- [アプリがバックグラウンド時の省電力設定](#アプリがバックグラウンド時の省電力設定)
- [スキャン停止による省電力](#スキャン停止による省電力)
- [LocoSDKの終了](#locosdkの終了)
- [位置情報サービスの許可](#位置情報サービスの許可)
- [BLE検出の許可](#BLE検出の許可)
- [通知の許可](#通知の許可)
- [位置情報サービスの有効化](#位置情報サービスの有効化)
- [LocoSDK使用時のProguard設定](#locosdk使用時のproguard設定)
- [Activityの回転を許可している場合の設定](#activityの回転を許可している場合の設定)
- [アプリケーションでRealmを使用する場合の設定](#アプリケーションでRealmを使用する場合の設定)
- [データセーフティーについて ](#データセーフティーについて )
- [ForegroundServiceにおけるAndroid13の変更点](#ForegroundServiceにおけるAndroid13の変更点)
- [Android14からの注意点](#Android14からの注意点)
- [SDKの実装例1 - Rangingで検知されたビーコンの情報を取得する](#sdkの実装例1---rangingで検知されたビーコンの情報を取得する)
- [SDKの実装例2 - Region MonitoringでリージョンへのIn/Out情報を取得する](#sdkの実装例2---region-monitoringでリージョンへのinout情報を取得する)
- [SDKの実装例3 – EventLogを活用して任意の情報を記録する](#sdkの実装例3--EventLogを活用して任意の情報を記録する)
## LocoSDK forAndroid使用方法

LocoSDK forAndroid(以下SDK)の使用方法を説明します。

SDKはAAR形式となっています。  
ご使用するプロジェクトにインポートするには以下の手順でインポートして下さい。   

また、以前のバージョンをお使いの場合は下記にマイグレーションマニュアルをご用意しましたので、参照して下さい。   

https://github.com/beacrewjp/loco-sdk-android-distribution/wiki/Migration-ManualV2.7(JA)



### GradleでのAARのインポート

1. ご使用するプロジェクトをAndroidStudioで開いて下さい
2. ご使用するプロジェクトのアプリケーションのbuild.gradleを開き以下を追記して下さい
```
repositories {
    maven {
        url 'https://github.com/beacrewjp/loco-sdk-android-distribution/raw/master/maven/maven-repo'
    }
}
```
3. ご使用するプロジェクトのアプリケーションのbuild.gradleを開きandroidブロック及びdependenciesブロックに以下を追加して下さい  
```java
android {
    ・・・
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    //kotlinの場合こちらも
    kotlinOptions {
        jvmTarget = "1.8"
    }
}
dependencies {
    Implementation 'jp.beacrew:loco:2.9.0@aar'
    Implementation ('org.altbeacon:android-beacon-library:2.21.2’){
        exclude module: 'support-v4'
    }
    Implementation ('com.squareup.okhttp3:okhttp:3.14.9'){
        exclude module: 'support-v4'
    }
    implementation "com.squareup.okhttp3:logging-interceptor:3.14.9"

    implementation "androidx.work:work-runtime:2.8.1"
    implementation ('com.google.code.gson:gson:2.8.5') {
        exclude module: 'support-v4'
    }

    implementation 'androidx.legacy:legacy-support-v4:1.0.0'
    constraints {
        implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.8.0") {
            because("kotlin-stdlib-jdk7 is now a part of kotlin-stdlib")
        }
        implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.8.0") {
            because("kotlin-stdlib-jdk8 is now a part of kotlin-stdlib")
        }
    }
}
```

4. プロジェクトのbuile.gradleを開きdependenciesとallprojectに以下を追記します   
※realm10.19.0を使用するにはgradleバージョンを7以降にする必要がある為、8.13.2を指定して下さい   
また、repositoriesにmavenCentralの記述がない場合は追記して下さい
```java
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.13.2'
        classpath 'io.realm:realm-gradle-plugin:10.19.0'
    }
}

 ・・・
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }

    }
}
```
※Android17（APIレベル37）に対応するにはAndroid Gradle Plugin(AGP)を8.13.2以降、Gradle Wrapperを8.13以降にする必要があります。   
既存のプロジェクトのGradle Wrapperのバージョンを確認・変更するには `gradle/wrapper/gradle-wrapper.properties` の `distributionUrl` を以下のように変更して下さい。
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-bin.zip
```

5. ご使用するプロジェクトのアプリケーションのbuild.gradleを開きapplyを以下の様に追加して下さい。
```java
apply plugin: 'realm-android'
```
6. build.gradleのSyncNowをクリックして同期を行って下さい
<img width="1228" alt="2018-05-31 11 48 49" src="https://user-images.githubusercontent.com/19451124/40758543-cd599e00-64c8-11e8-925e-0daba3f69eaf.png">

7. 同期が完了するとプロジェクトのExternalLibrariesにLocoがインポートされます
<img width="413" alt="2018-05-31 11 53 57" src="https://user-images.githubusercontent.com/19451124/40758650-5efef54e-64c9-11e8-9455-4d5b6e767f7a.png">

上記にてLocoSDKを使用する事が可能となります。

※Andoroid10に対応するにはSupportLibraryをAndroidXにする必要があります   
既存のプロジェクトをAndroidXに対応するには以下のリンクを参照して下さい   
https://developer.android.com/jetpack/androidx/migrate?hl=ja   


### 手動でのAARのインポート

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
5. プロジェクトのbuile.gradleを開きdependenciesとallprojectに以下を追記します   
※realm10.19.0を使用するにはgradleバージョンを7以降にする必要がある為、8.13.2を指定して下さい   
また、repositoriesにmavenCentralの記述がない場合は追記して下さい
```java
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.13.2'
        classpath 'io.realm:realm-gradle-plugin:10.19.0'
    }
}

 ・・・
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }

    }
}
```
※Android17（APIレベル37）に対応するにはAndroid Gradle Plugin(AGP)を8.13.2以降、Gradle Wrapperを8.13以降にする必要があります。

6. ご使用するプロジェクトのアプリケーションのbuild.gradleを開きapplyを以下の様に追加して下さい  
```java
apply plugin: 'realm-android'
```
7. ご使用するプロジェクトのアプリケーションのbuild.gradleを開きandroidブロック及びdependenciesブロックに以下を追加して下さい  
```java
android {
    ・・・
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    //kotlinの場合こちらも
    kotlinOptions {
        jvmTarget = "1.8"
    }
}
dependencies {
    Implementation project(':loco')
    Implementation ('org.altbeacon:android-beacon-library:2.21.2’){
        exclude module: 'support-v4'
    }
    Implementation ('com.squareup.okhttp3:okhttp:3.14.9'){
        exclude module: 'support-v4'
    }
    implementation "com.squareup.okhttp3:logging-interceptor:3.14.9"

    implementation "androidx.work:work-runtime:2.8.1"
    implementation ('com.google.code.gson:gson:2.8.5') {
        exclude module: 'support-v4'
    }

    implementation 'androidx.legacy:legacy-support-v4:1.0.0'
    constraints {
        implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.8.0") {
            because("kotlin-stdlib-jdk7 is now a part of kotlin-stdlib")
        }
        implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.8.0") {
            because("kotlin-stdlib-jdk8 is now a part of kotlin-stdlib")
        }
    }
}
```

上記にてLocoSDKを使用する事が可能となります。  

※Andoroid10に対応するにはSupportLibraryをAndroidXにする必要があります   
既存のプロジェクトをAndroidXに対応するには以下のリンクを参照して下さい   
https://developer.android.com/jetpack/androidx/migrate?hl=ja   


### 「手動でのAARのインポート」で上手く動かない場合は以下の方法でAARを使用してください

1. ご利用になるプロジェクトのsrcと同階層にLibsディレクトリを作成します  
![2018-01-15 15 34 02](https://user-images.githubusercontent.com/3189751/34929844-93c4e46c-fa09-11e7-9e6e-32a203ac61e7.png)
2. 作成したLibsディレクトリにaarファイルを格納してください
3. プロジェクトのbuile.gradleを開きdependenciesとallprojectに以下を追記します
※realm10.19.0を使用するにはgradleバージョンを7以降にする必要がある為、8.13.2を指定して下さい
また、repositoriesにmavenCentralの記述がない場合は追記して下さい
```java
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.13.2'
        classpath 'io.realm:realm-gradle-plugin:10.19.0'
    }
}

 ・・・
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }

    }
}
```
※Android17（APIレベル37）に対応するにはAndroid Gradle Plugin(AGP)を8.13.2以降、Gradle Wrapperを8.13以降にする必要があります。

4. アプリケーションのbuild.gradleを開きapplyを以下の様に追加して下さい。
```java
apply plugin: 'realm-android'
```
5. プロジェクトのアプリケーションのbuild.gradleを開きdependenciesブロックに以下を追加して下さい。
```java
dependencies {
    Implementation(name:'loco', ext:'aar')
    Implementation ('org.altbeacon:android-beacon-library:2.21.2’){
        exclude module: 'support-v4'
    }
    Implementation ('com.squareup.okhttp3:okhttp:3.14.9'){
        exclude module: 'support-v4'
    }
    implementation "androidx.work:work-runtime:2.8.1"

    implementation ('com.google.code.gson:gson:2.8.5') {
        exclude module: 'support-v4'
    }

    
    implementation 'androidx.legacy:legacy-support-v4:1.0.0'
    constraints {
        implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk7:1.8.0") {
            because("kotlin-stdlib-jdk7 is now a part of kotlin-stdlib")
        }
        implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk8:1.8.0") {
            because("kotlin-stdlib-jdk8 is now a part of kotlin-stdlib")
        }
    }
} // ←dependeciesはここまで

repositories{
    flatDir{
        dirs 'libs'
    }
}
```

上記にてLocoSDKを使用する事が可能となります。

※Andoroid10に対応するにはSupportLibraryをAndroidXにする必要があります   
既存のプロジェクトをAndroidXに対応するには以下のリンクを参照して下さい   
https://developer.android.com/jetpack/androidx/migrate?hl=ja   


## アプリにLocoを追加する

LocoSDKを起動するには以下の様にします。

1. インポート  
LocoモジュールをActivityサブクラスかApplicationサブクラスにインポートします。  
```java
import jp.beacrew.loco.BCLManager;
import jp.beacrew.loco.BCLManagerEventListener;
```

2. SDK起動  
通常はonCreate メソッド内に記述します。Foreground Serviceを使用するかどうかで記述内容が異なります。使用有無の判断基準は[Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)を参照して下さい。  
※どちらの場合も、AndroidManifest.xmlへの追記が必要です。詳細は[アプリのAndroidManifestへの追記](#アプリのandroidmanifestへの追記)を参照して下さい。

### Foreground Serviceを使用しない場合（デフォルト）

```java
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        mBCLManager = BCLManager.getInstance(getApplicationContext());
        mBCLManager.setListener(this);
    }
    /** 中略 **/
}
```  
※バージョン2.9.0よりsetUseForegroundServiceのデフォルト値はfalseのため、呼び出し自体を省略できます。明示的に記述したい場合は、getInstanceでBCLManagerオブジェクトを取得する前に`BCLManager.setUseForegroundService(false);`を呼び出して下さい。   
※この場合でも、AndroidManifest.xmlへ`<service>`定義（`foregroundServiceType`なし）の追記が常に必要です。設定を忘れるとビーコンスキャンが正常に動作しません。詳細は[アプリのAndroidManifestへの追記](#アプリのandroidmanifestへの追記)の「常に必要な設定」を参照して下さい。

### Foreground Serviceを使用する場合

```java
public class MainActivity extends Activity implements BCLManagerEventListener {
    private BCLManager mBCLManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        BCLManager.setUseForegroundService(true);（注1)
        BCLManager.setNotificationIcon(Notificationに使用するアイコンのリソースID);（注2）
        BCLManager.setNotificationTitle("LocoDemoApp");(注３）   
        BCLManager.setNotificationMessage("Beaconを探しています");(注４）   
        mBCLManager = BCLManager.getInstance(getApplicationContext());
        mBCLManager.setListener(this);
    }
    /** 中略 **/
}
```  
※注1
Android8以降でビーコンのスキャンにForeground Serviceを使用するかを設定します。   
**バージョン2.9.0よりデフォルト値がfalse（Foreground Serviceを使用しない）に変更されました。**   
Foreground Serviceを使用したい場合は、getInstanceでBCLManagerオブジェクトを取得する前にこのメソッドでtrueを設定して下さい。   
※Foreground Serviceを利用するかどうかの判断基準については[Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)を参照して下さい。

※注2
ビーコンのスキャンをForegroundで実行する場合のNotificationアイコンを設定します。   
※このメソッドを使用せずにForgroundで実行するとLocoのデフォルトアイコン（Bマーク）が表示されます      

アイコンはAndroidStudioに付属するImageAssetStudioを使用すると簡単に作成できます   
https://developer.android.com/studio/write/image-asset-studio?hl=JA   

※注３
ビーコンのスキャンをForegroundで実行する場合のNotificationタイトルを設定します。   
※このメソッドを使用せずにForegroundで実行するとデフォルトで”BeaconService”というタイトルが表示されます   

※注4
ビーコンのスキャンをForegroundで実行する場合のNotificationメッセージを設定します。   
※このメソッドを使用せずにForegroundで実行するとデフォルトで”BeaconService is running.”というメッセージが表示されます   

※この場合、AndroidManifest.xmlへ`<service>`定義（`foregroundServiceType="location"`付き）と関連パーミッションの追記が必要です。設定を忘れるとForeground Serviceが正常に起動しません。詳細は[アプリのAndroidManifestへの追記](#アプリのandroidmanifestへの追記)の「Foreground Serviceを使用する場合の追加設定」を参照して下さい。

* Android8以降ではBackground Serviceの実行に制限がかかる為、状況によってはビーコンのスキャンが安定しない場合があります。
* Android14以降ではAndroid13以前に比べ、よりBackground Serviceの実行にシステムからの制限がかかります。詳細は[Android14からの注意点](#Android14からの注意点)を参照して下さい。   
※アプリケーションでForeground Serviceを実行していれば、Loco側でForeground Serviceを実行する必要はありません
* Foreground Serviceとして起動すると初期化メソッドでのAutoScan実行時またはアプリ起動時の最初のScanStartでNotificationが発生します。この通知はForegroundServiceを使用する際のAndroidOSによる制約になります


3. 初期化メソッドを実行  
initWithApiKeyメソッドにAPIKEYをパラメータとして渡してください。  
パラメータのAutoScanをTrueにすることによりレンジングの開始までをワンメソッドで行えます。  
```java
mBCLManager.initWithApiKey(api_key, true);  
```  

上記の手順によりサーバから必要な情報が取り込まれ、ビーコンの検知（Beacon RangingおよびRegion Monitoring）とロギングが自動的に開始されます。

## Foreground ServiceとGoogle Playポリシー変更について

**Version2.9.0におけるLocoSDKの大きな変更点です。ビーコンスキャンの安定性に関わる設定のため、必ずご確認下さい。**

Android8以降、ビーコンスキャンをバックグラウンドで安定して継続するための手段としてForeground Service（以下FGS）を提供しており、これまで本マニュアルではFGSの利用を推奨してきました。

一方、Google Playでは継続的な位置情報の取得を伴うFGS（`foregroundServiceType="location"`）の利用について、下記のようなポリシー・審査要件が強化されています。

* アプリの中核機能としてバックグラウンドでの継続的な位置情報取得が必須であることの説明が求められる
* 利用目的をユーザーに明確に開示すること（Prominent Disclosure）が求められる
* 実際の利用実態と合わない権限宣言（使用していないのに宣言している等）は審査で指摘・却下される場合がある

こうした審査リスクを踏まえ、本SDKでは一律にFGSの利用を推奨する事をやめ、Version2.9.0よりsetUseForegroundServiceメソッドのデフォルト値をfalse（Foreground Serviceを使用しない）に変更しました。FGSを利用するかどうかは、以下を参考にアプリ開発者様ご自身でご判断下さい。

### Foreground Serviceの利用を検討してよいケース

* アプリの中核機能として、バックグラウンドでの継続的なビーコン検知が必須である
* 上記の利用目的をユーザーに開示できる（プライバシーポリシーやアプリ内の説明などを用意できる）

この場合は`BCLManager.setUseForegroundService(true)`を設定した上で、[アプリのAndroidManifestへの追記](#アプリのandroidmanifestへの追記)を参照し、AndroidManifest.xmlへ必要なパーミッションとServiceの定義を追加して下さい。あわせて、実際にGoogle Playへ申請される際は、その時点の最新のGoogle Playポリシー（Foreground Service Permissions等）に沿った対応・開示を行って頂くようお願いします。

### Foreground Serviceの利用を見送った方がよいケース

* 上記に該当しない場合（バックグラウンドでの継続的な検知が必須ではない、目的の開示が難しい等）

この場合はデフォルト設定（false）のままご利用下さい。ただし[Android14からの注意点](#Android14からの注意点)に記載の通り、端末の状態によってはバックグラウンドでのスキャンがシステムにより一時的に停止される場合があります。バックグラウンドでの検知精度が重要な場合は、アプリをフォアグラウンドへ復帰させる、通知でユーザーに再起動を促す等、アプリ側の運用でカバーして頂く事をご検討下さい。

## アプリのAndroidManifestへの追記

**バージョン2.9.0より、Google Playの権限に関するポリシー変更に対応するため、LocoSDK側のAndroidManifest.xmlから通知のパーミッション、位置情報のパーミッションおよびForeground Service関連のパーミッション・Service定義を削除しました。**  
これに伴い、以下の内容はホストアプリ側のAndroidManifest.xmlに明記して頂く必要があります。設定を忘れると、ランタイムパーミッションのリクエストに失敗したり、ビーコンスキャンが動作しない場合があります。  
なお、Foreground Serviceを利用するかどうかの判断基準については[Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)を参照して下さい。

### 常に必要な設定

位置情報のパーミッションは、Foreground Serviceの使用有無に関わらず常にアプリ側のAndroidManifest.xmlへ追記して下さい。

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

また、AltBeaconライブラリのBeaconServiceに対して`longScanForcingEnabled`のmeta-dataを設定するため、以下の`<service>`定義も常に追記が必要です。  
`tools:node="replace"`を使用するため、`<manifest>`タグに`xmlns:tools`の宣言が必要です。

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
```

```xml
<service android:name="org.altbeacon.beacon.service.BeaconService"
    tools:node="replace">
    <meta-data android:name="longScanForcingEnabled" android:value="true"/>
</service>
```

### Foreground Serviceを使用する場合（setUseForegroundService(true)）の追加設定

`BCLManager.setUseForegroundService(true)`を設定してビーコンスキャンをForeground Serviceで実行する場合は、上記に加えて以下のパーミッションと`<service>`定義（`android:foregroundServiceType="location"`付き）が必要です。

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

```xml
<service android:name="org.altbeacon.beacon.service.BeaconService"
    tools:node="replace"
    android:foregroundServiceType="location">
    <meta-data android:name="longScanForcingEnabled" android:value="true"/>
</service>
```

※`<service>`定義は「常に必要な設定」のものとFGS利用時のものを両方記述することはできません（同じService名を重複して定義できないため）。実際に使用する方（trueならFGS用、falseなら通常版）のみを記述して下さい。

### 記述例

FGSを使わない場合（デフォルト）と、使う場合（コメントアウトで用意しておく例）を併記したサンプルです。実際にはどちらか一方のみを有効にして下さい。

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />

    <!-- Foreground Serviceを使用する場合（setUseForegroundService(true)）は以下のコメントを外して下さい
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
    -->

    <application
        android:name=".App"
        android:allowBackup="true"
        android:icon="@mipmap/icon"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">

        <!-- 中略：Activity定義など -->

        <!-- Foreground Serviceを使用する場合（setUseForegroundService(true)）は下のserviceをコメントアウトし、こちらを有効にして下さい
        <service android:name="org.altbeacon.beacon.service.BeaconService"
            tools:node="replace"
            android:foregroundServiceType="location">
            <meta-data android:name="longScanForcingEnabled" android:value="true"/>
        </service>
        -->
        <service android:name="org.altbeacon.beacon.service.BeaconService"
            tools:node="replace">
            <meta-data android:name="longScanForcingEnabled" android:value="true"/>
        </service>
    </application>

</manifest>
```

### アプリ側で追記不要なもの

以下のパーミッションおよび機能宣言はこれまで通りLocoSDK側のAndroidManifest.xmlに含まれており、ホストアプリ側での追記は不要です。

* `android.permission.BLUETOOTH` / `android.permission.BLUETOOTH_ADMIN`（API 30以下）
* `android.permission.BLUETOOTH_CONNECT` / `android.permission.BLUETOOTH_SCAN`（API 31以上）
* `android.permission.INTERNET`
* `android.permission.WAKE_LOCK`
* `android.permission.ACCESS_NETWORK_STATE`
* `android.permission.POST_NOTIFICATIONS`
* `<uses-feature android:name="android.hardware.bluetooth_le" android:required="true"/>`

なお、ランタイムパーミッションのリクエスト自体は従来通りアプリ側での実装が必要です。[位置情報サービスの許可](#位置情報サービスの許可)、[BLE検出の許可](#BLE検出の許可)、[通知の許可](#通知の許可)を参照して下さい。

## アプリがバックグラウンド時の省電力設定

LocoSDKでは、バックグラウンド動作中に iBeaconのスキャン頻度を下げる（毎秒→5秒おき）ことによりBLEの駆動時間を減らす事で、電池消費をある程度抑制することが可能です。   
※スキャン頻度を下げることで、バックグラウンドでのiBeacon検知率は低下しますことをご了承ください。   
※この機能を利用する事により抑制できる消費割合は機種ごとに異なります。   

この機能を有効にするにはアプリケーションにApplicationクラスを作成し以下の様に設定して下さい。   
```java
import org.altbeacon.beacon.powersave.BackgroundPowerSaver;

public class App extends Application {
    private BackgroundPowerSaver backgroundPowerSaver;

    @Override
    public void onCreate() {
        super.onCreate();
        backgroundPowerSaver = new BackgroundPowerSaver(this);
    }
}
```
## スキャン停止による省電力   
LocoSDKではスキャン状態（autoScanで開始した場合も含む）である場合は、電池を消費します。   
ビーコンのスキャンが必要ないシチュエーションではスキャンを停止する事を推奨します   
スキャンの停止は以下のメソッドを使用して下さい。
```java
mBCLManager.scanStop()   
```
スキャンを再開する場合は以下のメソッドを使用して下さい。
```java
mBCLManager.scanStart()
```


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

※Android12以降でMainActivityを戻るキーで終了させてもonDestroyが呼ばれなくなりました   
https://developer.android.com/about/versions/12/behavior-changes-all#back-press   

上記の場合でonDestroyを発生させるには以下の様にします
```java
@Override
protected void onCreate(Bundle savedInstanceState) {

   OnBackPressedCallback callback = new OnBackPressedCallback(true) {
        @Override
        public void handleOnBackPressed() {
               
            finish();
        }
    };
    getOnBackPressedDispatcher().addCallback(this, callback);

}
```

この様にする事で対象アクティビティでのバックキー押下のイベントを取得してfinishすることでonDestroyを呼び出すことが可能となります   

onDestroyを起こしたくない場合は以下の様にします
```java
@Override
protected void onStart() {
    super.onStart();
    if (mbclManager == null) {
        mbclManager = BCLManager.getInstance(this);
        mbclManager.setListener(this);
        mbclManager.initWithApiKey(APIKEY, autoScan);
    }  
```
onStartでBCLManagerのインスタンス生成、初期化を行うようにします   

```java
@Override
public void onBackPressed() {
    super.onBackPressed();
    mbclManager.terminateService();
    mbclManager = null;
}
```
onBackPressedでTerminateServiceを行い、BCLManagerのインスタンスを破棄します   
  
この様にする事でonDestroyを起こさずに終了を行う事が出来ます   
※BCLManagerの破棄を行わないとエラーとなる可能性がある為、必ず破棄をして下さい   
## 位置情報サービスの許可

AndroidではOSバージョン6.0からセンサーなどを使用する際に  
ユーザーに対して使用する許可を求める必要があります。  
RuntimePermissionという仕組みを使用して許可を得て下さい。  

Android10以降では位置情報のパーミッションがバックグラウンドとフォアグラウンドで別々のパーミッションとなりました。   
その為、バックグラウンドでもパーミッションを有効にする必要があります。   

サンプルの取得コードではAndroid6以上かつAndroid10以上と行った処理分けを行いリクエストするパーミッションを変えています   
また、Android10以降からパーミッションの許可が以下の３つに分けられました   
*　常に許可する   
*　アプリ使用時のみ許可する   
*　許可しない   
Locoではバックグラウンド（Kill状態ではない）でもビーコンを取得する為にパーミッションを常に許可するを選択して頂く必要があります。   
サンプルのonRequestPermissionsResultではAndroid10以降であればバックグラウンドのパーミッションが取れているか判定し   
未取得の場合はシステム設定の画面へ遷移させ許可を有効にするように誘導しています。   

※LocoではBLEを使用する為に位置情報のパーミッションを取得します。  
※バージョン2.9.0以降は、[アプリのAndroidManifestへの追記](#アプリのandroidmanifestへの追記)に記載の通り、位置情報のパーミッションをアプリ側のAndroidManifest.xmlへ追記していないとここで解説するランタイムパーミッションのリクエスト自体が失敗しますのでご注意下さい。

サンプルとして次のページにRuntimePermissionの取得コードを記述します。
```java
    private void permissionCheck() {

        if (Build.VERSION.SDK_INT > 23) {

            boolean permissionAccessFineLocationApproved =
                    checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION)
                            == PackageManager.PERMISSION_GRANTED;

            if (permissionAccessFineLocationApproved) {

                if (Build.VERSION.SDK_INT >= 29) {
                    boolean backgroundLocationPermissionApproved =
                            checkSelfPermission(Manifest.permission.ACCESS_BACKGROUND_LOCATION)
                                    == PackageManager.PERMISSION_GRANTED;

                    if (backgroundLocationPermissionApproved) {
                        // App can access location both in the foreground and in the background.
                        // Start your service that doesn't have a foreground service type
                        // defined.
                    } else {
                        // App can only access location in the foreground. Display a dialog
                        // warning the user that your app must have all-the-time access to
                        // location in order to function properly. Then, request background
                        // location.
                        requestPermissions(new String[]{
                                        Manifest.permission.ACCESS_BACKGROUND_LOCATION},
                                1000);
                    }
                }
            } else {
                if (Build.VERSION.SDK_INT >= 29) {
                    // App doesn't have access to the device's location at all. Make full request
                    // for permission.
                    requestPermissions(new String[]{
                                    Manifest.permission.ACCESS_FINE_LOCATION,
                                    Manifest.permission.ACCESS_BACKGROUND_LOCATION
                            },
                            1000);
                } else {
                    requestPermissions(new String[]{
                                    Manifest.permission.ACCESS_FINE_LOCATION
                            },
                            1000);
                }
            }
        }
    }

    @TargetApi(Build.VERSION_CODES.M)
    @Override
    public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
        if (requestCode == 1000) {

            if (Build.VERSION.SDK_INT >= 29) {
                if (grantResults.length == 2 && grantResults[0] == PackageManager.PERMISSION_GRANTED && grantResults[1] == PackageManager.PERMISSION_GRANTED) {
                    // success!
                    Log.d("LocoServiceAppMain", "Backgroundパーミッション許可");

                } else {
                    // Permission was denied or request was cancelled
                    Log.d("LocoServiceAppMain", "Backgroundパーミッション拒否");
                    new AlertDialog.Builder(this)
                            .setTitle("注意")
                            .setMessage("本アプリは位置情報を常に使用します、設定画面から位置情報の許可を常に使用するにして下さい")
                            .setPositiveButton(
                                    "OK",
                                    new DialogInterface.OnClickListener() {
                                        @Override
                                        public void onClick(DialogInterface dialog, int which) {

                                            // システムのアプリ設定画面
                                            Intent intent = new Intent(android.provider.Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.parse("package:" + getPackageName()));
                                            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                                            startActivity(intent);
                                        }
                                    })
                            .show();
                }
            } else {
                if (grantResults.length == 1 && grantResults[0] == PackageManager.PERMISSION_GRANTED ) {
                    // success!
                    Log.d("LocoServiceAppMain", "パーミッション許可");

                } else {
                    // Permission was denied or request was cancelled
                    Log.d("LocoServiceAppMain", "パーミッション拒否");
                    new AlertDialog.Builder(this)
                            .setTitle("注意")
                            .setMessage("本アプリは位置情報を常に使用します、設定画面から位置情報の許可を常に使用するにして下さい")
                            .setPositiveButton(
                                    "OK",
                                    new DialogInterface.OnClickListener() {
                                        @Override
                                        public void onClick(DialogInterface dialog, int which) {

                                            // システムのアプリ設定画面
                                            Intent intent = new Intent(android.provider.Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.parse("package:" + getPackageName()));
                                            intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                                            startActivity(intent);
                                        }
                                    })
                            .show();
                }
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

## BLE検出の許可
Android12以降の端末では位置情報に加えてBLE検出を許可することで
BLEを使用したBeaconのスキャンが可能となります。    
位置情報と同様にRuntimePermissionを使用して許可を取ります

サンプルとして次にRuntimePermissionの取得コードを記述します。
```java
 @RequiresApi(api = Build.VERSION_CODES.M)
    private void blePermissionCheck() {
        if (checkSelfPermission(Manifest.permission.BLUETOOTH_CONNECT) == PackageManager.PERMISSION_GRANTED &&
                checkSelfPermission(Manifest.permission.BLUETOOTH_SCAN) == PackageManager.PERMISSION_GRANTED) {
            Toast.makeText(this, "Permissions are already granted.", Toast.LENGTH_SHORT).show();
        } else {
            requestPermissions(new String[]{Manifest.permission.BLUETOOTH_CONNECT, Manifest.permission.BLUETOOTH_SCAN}, 1001);
        }
    }
```
作成するアプリケーションの最初に実行されるClassにpermissionCheckメソッドを作成して、同ClassのonStartなどでblePermissionCheckを呼び出す様にして下さい。

例）アプリケーションのonStartで実行

```java
@Override
protected void onStart() {
    super.onStart();
    permissionCheck();
    if (Build.VERSION.SDK_INT >= 31) {
        blePermissionCheck();
    }
}
```
blePermissionCheckが実行されると以下のダイアログが表示され、ユーザーにBLE検出の使用許可を求めることが出来ます。   
![ble](https://user-images.githubusercontent.com/19451124/142566713-d05e538e-f3fc-4df1-a196-0d0602126f49.png)

## 通知の許可   
Android13以降の端末では通知を行う際にパーミッションが必要となりました   
LocoでのビーコンスキャンをForegroundServiceで行う際も通知の許可が必要となります  
こちらも位置情報と同様にRuntimePermissionを使用して許可を取ります  
※`POST_NOTIFICATIONS`パーミッションの宣言はこれまで通りLocoSDK側のAndroidManifest.xmlに含まれているため、アプリ側での追記は不要です。ランタイムパーミッションのリクエストのみアプリ側で実装して下さい。

サンプルとして次にRuntimePermissionの取得コードを記述します。   
```java
private void notifyPermissionCheck() {
        if (checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS) == PackageManager.PERMISSION_GRANTED) {
            Toast.makeText(this, "NotifyPermission are already granted.", Toast.LENGTH_SHORT).show();
        } else {
            requestPermissions(new String[]{Manifest.permission.POST_NOTIFICATIONS}, 1002);
        }
    }
```
作成するアプリケーションの最初に実行されるClassにpermissionCheckメソッドを作成して、同ClassのonStartなどでblePermissionCheckを呼び出す様にして下さい。

例）アプリケーションのonStartで実行
```java
    @Override
    protected void onStart() {
        super.onStart();
        permissionCheck();
        if (Build.VERSION.SDK_INT >= 31) {
            blePermissionCheck();
        }
        if (Build.VERSION.SDK_INT >= 33) {
            notifyPermissionCheck();
        }
    }
```
![Screenshot_20221025-174302](https://user-images.githubusercontent.com/19451124/197731774-e639de44-132d-4307-ba8d-d49b76b27ae2.png)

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
![2018-01-15 16 13 59](https://user-images.githubusercontent.com/3189751/34930894-2df911b0-fa0f-11e7-9ed0-33cd7321e601.png)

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

```

こちらの設定でProguardで暗号化から除外するClassなどを指定しています。

## Activityの回転を許可している場合の設定

アプリの画面方向が固定されていない場合でLocoのインスタンスを生成したActivityが回転を行うと
Activityのライフサイクルによって必ずonDestroyに遷移します。
その様になってしまうと、生成したLocoのインスタンスが消滅してしまいますので、回転後に再生成をしなくてはなりません。

その現象を回避するには、アプリのAndroidManifestに以下の設定を行ってください。
```java
<activity ・・・対象のActivity
android:configChanges="orientation|screenSize"
```
この様にすることにより、onDestroyを発生させずに、画面回転を行うことが可能となります。

## アプリケーションでRealmを使用する場合の設定

LocoSDKではビーコン情報や各種ログの格納先としてRealmを使用しています。  
その為、開発するアプリケーションでRealmを使用する際にはRealm ModuleをRealmのコンフィグに設定して下さい  
Realm Moduleの設定をするとDBファイルのスキーマを限定する事が出来ます。  
※Realm Moduleを設定しなくても問題は無いのですが、Locoで定義しているスキーマがアプリケーションのDBファイルのスキーマに使用されてしまう等の不具合が起きる可能性があるので設定をする事を推奨致します

Realm Moduleの設定方法  
・Realm Moduleを定義するClassを作成します（Classesには使用するRealmObjectを指定して下さい  
```java
@RealmModule(library = true,
        classes = {DBMAction.class,
                DBMBatteryLog.class,
                DBMBeacon.class,
                DBMBeaconLog.class,
                DBMCluster.class,
                DBMDeviceLog.class,
                DBMEventLog.class,
                DBMLocoParams.class,
                DBMParam.class,
                DBMRegion.class,
                DBMRegionLog.class})
class DBMLocoModule {
}

```
・作成したClassをRealmConfigへ設定します  
```java
RealmConfiguration.Builder configBuilder = new RealmConfiguration.Builder();
            configBuilder.schemaVersion(0);
            configBuilder.migration(new BCLMigration());
            configBuilder.modules(new DBMLocoModule());
            configBuilder.name("test.realm");

            RealmConfiguration config = configBuilder.build();
```
・この様にすることでtest.realm（DBファイル）に作成されるスキーマがRealmModuleで指定したRealmObjectのみになります  

・deleteRealmIfMigrationNeededメソッドについて  
Realmのマイグレーション時にrealmファイルを削除するかどうかを設定します。  
LocoSDKではRealmをデータベースとして使用していますが、お客様でもRealmを使用していた場合、スキーマ定義が双方のrealmファイルに入ってしまいマイグレーション処理が上手くいかなくなる場合が有ります。  
その様な場合にはgetInstanceでBCLManagerオブジェクトを取得する前にこのメソッドでtrueを設定して下さい。  
LocoSDKで使用するrealmファイルが削除され、クリーンな状態にデータベースが初期化されます。  

*デフォルト値はFalseとなっています。  

## データセーフティーについて  
Locoを使用したアプリをGooglePlayへ公開する場合にデータセーフティーの入力はどの様にすれば良いのか？という疑問があると思います。  
以下のリンクにLocoに関連するデータセーフティーの入力項目を纏めたPDFがありますのでご参考にして下さい  
https://beacrewjp.github.io/loco-sdk-android-distribution/v2_6_0/20220608_Loco_DataSafety.pdf

## ForegroundServiceにおけるAndroid13以降の変更点   
Android13以降ではFGS(ForegroundServiceTaskManager)によりForegroundServiceをユーザーが任意に停止する事が可能となりました   
https://developer.android.com/guide/components/foreground-services#handle-user-initiated-stop   
この機能を使用してForegroundServiceを停止した場合、アプリケーションも終了されます。   

また通知ドロワーからForegroundServiceの通知をフリックして消した場合は、サービスは継続して実行されますがおよそ20時間後に前述したFGSにより   
ユーザーが任意に停止できる事を促す通知が表示されます。   

以上の事からアプリケーション実行中には上記の停止動作を行わないようにするアナウンスなどをアプリケーションに記載する事が望ましいと思われます。   

## Android14からの注意点
※Android14以降ではAndroid13以前に比べ、よりBackground Serviceの実行にシステムからの制限が掛かり、以下の条件の際に端末の状態によってはシステムからスキャンの停止が行われてしまいます   
・Foreground Serviceをアプリで実行していない、またはLocoのsetUseForegroundServiceメソッドをFalseに設定している   
・アプリをバックグラウンドへ移行している   
・端末が充電状態ではない   
・端末画面が暗転し、ロック状態である   
この条件の場合に不確定な時間でシステムによりスキャン停止などが行われてしまいます  

LocoではBeaconの検出を安定させる手段としてsetUseForegroundServiceメソッドを用意していますが、Foreground Serviceを利用するかどうかはGoogle Playのポリシーを踏まえてアプリ開発者様にご判断頂く必要があります。**バージョン2.9.0よりこのメソッドのデフォルト値はfalseに変更されています。** 判断基準や設定方法については[Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)を参照して下さい。  
- [アプリにLocoを追加する](#アプリにlocoを追加する)

※アプリケーションでForeground Serviceを実行していれば、Loco側でForeground Serviceを実行する必要はありません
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

## SDKの実装例3 – EventLogを活用して任意の情報を記録する

EventLogを用いると、アプリからSDKに対して好きなタイミングで  
任意の文字列を記録することが出来ますので、記録されたログを使用した分析などに活用できます。

ケース1. アプリ上での操作のログを記録することで、ビーコン・リージョンログと絡め、特定位置でのユーザー行動に活用する事が可能になります  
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

ケース2. アプリで管理しているユーザーIDをLocoのイベントログとして記録することでLocoのデバイスIDと共にログとして記録される為
アプリ側で保持しているユーザー属性とビーコン・リージョンログの情報を、アプリユーザーIDとLocoデバイスIDを使って付き合わせる事が可能になり
特定位置で活動しているユーザー属性の傾向などの分析に活用する事が可能になります  
```
LocoSDKの初期化が完了しており、アプリのユーザー情報が取得できる状態である事を前提に addEventLog:value: メソッドを使用してログを記録します
void loggingUserID（LocoSDKの初期化完了後、メイン画面のスタート時などに実行しておく） {
   // アプリのユーザーID取得
   String userId = （アプリのユーザーID取得処理）;

   // LocoのイベントログとしてアプリのユーザーIDを記録する
   mBCLManager.addEventLog(”APP_USER_ID”, userId);
}
```

記録されたEventLogはSDK内で蓄積し定期的にサーバに送信されるので、別途送信処理を実装する必要はありません。またサーバに蓄積されたEventLogはAPIから取得可能です。
	
その他SDKで利用可能なメソッドは[API Reference(JA)](https://beacrewjp.github.io/loco-sdk-android-distribution/v2_2_0/javadoc/)を参照して下さい。
