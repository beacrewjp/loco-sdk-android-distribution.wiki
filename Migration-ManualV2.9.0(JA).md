## 目次
- [LocoSDK Ver2.9.0からの変更点](#locosdk290からの変更点)
- [AndroidManifestの変更点](#androidmanifestの変更点)
- [Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)
- [Android14からの注意点](#Android14からの注意点)
- [LocoSDK Ver2.7.2からLocoSDK Ver2.9.0への移行方法](#locosdk-ver272からlocosdk-ver290への移行方法)

## LocoSDK Ver2.9.0からの変更点   

1. Ver2.9.0からはAndroidStudioでAndroid17のAndroidSDKを使用する為に  
対応バージョンを引き上げています  
その為、Ver2.9.0のLocoSDK(Android17対応版）ではcompileSdk/targetSdk、AGPやGradleVersion、android-beacon-libraryの引き上げを行なっています  
   
・compileSdk/targetSdkを37へ   
・Android Gradle Pluginのバージョンを8.13.2へ   
・android-beacon-libraryのバージョンを2.21.2へ   

	対応方法
	・プロジェクトのBuild.gradleを開き以下を変更   
	dependencies {   
    　　    classpath 'com.android.tools.build:gradle:8.13.2'   
	}   

・Gradle Versionを8.13へ   
	
	対応方法
	・AndroidStudioでプロジェクトを開き、File>Project Stracture>ProjectのGradle Versionを8.13へ変更   
	または`gradle/wrapper/gradle-wrapper.properties`のdistributionUrlを以下の様に変更   
	distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-bin.zip

2. Ver2.9.0からは最低対応SDKバージョンを23（Android6.0）から26（Android8.0）に引き上げました

・minSdkVersionを26へ   
・Android6.0/7.0（APIレベル23〜25）の端末には本バージョンのSDKをインストールする事が出来なくなりました   
・Android6.0/7.0への対応が必要な場合は、旧バージョンのSDKをご利用下さい   

	対応方法
	・プロジェクトのBuild.gradleを開き以下を変更   
	defaultConfig {   
	    minSdk 26   
	}   

3. Ver2.9.0からはGoogle Playの権限に関するポリシー変更に対応するため、LocoSDK側のAndroidManifest.xmlから位置情報のパーミッションおよびForeground Service関連のパーミッション・Service定義を削除しました

・これに伴い、これらの記述はホストアプリ側のAndroidManifest.xmlへ追記して頂く必要があります   
・詳細は[AndroidManifestの変更点](#androidmanifestの変更点)を参照して下さい   

4. Ver2.9.0からはsetUseForegroundServiceメソッドのデフォルト値をtrueからfalseに変更しました

・Google PlayのForeground Serviceに関するポリシー強化を踏まえた変更です   
・詳細は[Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)を参照して下さい   


## AndroidManifestの変更点

Ver2.9.0以前は、位置情報のパーミッションおよびForeground Service関連のパーミッション・`<service>`定義はLocoSDK側のAndroidManifest.xmlに含まれており、ホストアプリ側で記述する必要はありませんでした。

Ver2.9.0からはGoogle Playの権限に関するポリシー変更に対応するため、これらをLocoSDK側のAndroidManifest.xmlから削除しました。移行にあたっては、以下の内容をホストアプリ側のAndroidManifest.xmlへ追記して下さい。設定を忘れると、ランタイムパーミッションのリクエストに失敗したり、ビーコンスキャンが動作しない場合があります。

### 常に追記が必要な設定

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

`tools:node="replace"`を使用するため、`<manifest>`タグに`xmlns:tools`の宣言も必要です。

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

### Foreground Serviceを使用する場合（setUseForegroundService(true)）に追記が必要な設定

Ver2.7.2以前からsetUseForegroundService(true)でForeground Serviceを使用されていた場合は、上記に加えて以下の追記が必要です。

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

※`<service>`定義は上記2種類を両方記述することはできません（同じService名を重複して定義できないため）。実際に使用する方のみを記述して下さい。

記述例の詳細は[Ver.2.9.0-Installation(JA)](https://github.com/beacrewjp/loco-sdk-android-distribution/wiki/Ver.2.9.0-Installation(JA))の「アプリのAndroidManifestへの追記」を参照して下さい。

## Foreground ServiceとGoogle Playポリシー変更について

**Ver2.9.0におけるLocoSDKの大きな変更点です。既存のアプリでForeground Serviceを使用されている場合は、必ずご確認下さい。**

Ver2.7.2以前は、Android8以降でビーコンスキャンを安定してバックグラウンドで継続するための手段としてForeground Service（以下FGS）の利用を強く推奨してきました。

Ver2.9.0では、Google Playにおける継続的な位置情報の取得を伴うFGS（`foregroundServiceType="location"`）の利用について、下記のようなポリシー・審査要件が強化されている状況を踏まえ、一律の推奨をやめています。

・アプリの中核機能としてバックグラウンドでの継続的な位置情報取得が必須であることの説明が求められる   
・利用目的をユーザーに明確に開示すること（Prominent Disclosure）が求められる   
・実際の利用実態と合わない権限宣言（使用していないのに宣言している等）は審査で指摘・却下される場合がある   

この為、Ver2.9.0よりsetUseForegroundServiceメソッドのデフォルト値をfalse（Foreground Serviceを使用しない）に変更しました。既存のアプリでこの設定を明示的に呼び出していない場合、Ver2.9.0への移行によりFGSの動作が変わりますのでご注意下さい。

### 既存アプリがsetUseForegroundService(true)を呼び出している場合

そのままVer2.9.0へ移行してもFGSは引き続き使用されますが、[AndroidManifestの変更点](#androidmanifestの変更点)に記載のパーミッション・Service定義の追記が必要です。あわせて、Google Playへの申請時にはその時点の最新のポリシー（Foreground Service Permissions等）に沿った対応・開示を行って頂くようお願いします。

### 既存アプリがsetUseForegroundServiceを呼び出していない場合

Ver2.7.2以前はデフォルト値がtrueだった為、明示的に呼び出していなくてもFGSが使用されていました。Ver2.9.0へ移行するとデフォルト値がfalseに変わる為、何もしなければFGSが使用されなくなります。

・これまで通りFGSを使用したい場合は、明示的に`BCLManager.setUseForegroundService(true);`を呼び出し、[AndroidManifestの変更点](#androidmanifestの変更点)のFGS用の設定を追記して下さい。   
・FGSを使用しない場合は、[Android14からの注意点](#Android14からの注意点)に記載の挙動をご確認の上でご利用下さい。   

## Android14からの注意点
※Android14以降ではAndroid13以前に比べ、よりBackground Serviceの実行にシステムからの制限が掛かり、以下の条件満たした際に端末の状態によってはシステムからスキャンの停止が行われてしまいます   
1.Foreground Serviceをアプリで実行していない、またはLocoのsetUseForegroundServiceメソッドをFalseに設定している   
2.アプリをバックグラウンドへ移行している   
3.端末が充電状態ではない   
4.端末画面が暗転し、ロック状態である   

※アプリがフォアグラウンドの状態で1,3,4の条件になった場合はスキャンは行われますが通信をシステムに遮断されている為   
ログの送信が出来ません（ロックが解除されれば通信が可能になり、Loco内部に貯めたログが送信されます）   

使用時の例としては以下が考えられます   
・アプリ立ち上げ後、バックグラウンドへアプリを移行してポケットやカバンなどにしまう   
・アプリをバックグラウンドへ移行して机の上に放置して画面が暗転している   
この様なシチュエーションの場合に不確定な時間でシステムによりスキャン停止などが行われてしまいます   

Foreground Serviceを使用すれば上記の制限を受けにくくなりますが、Ver2.9.0からはFGSの利用可否をGoogle Playのポリシーを踏まえてアプリ開発者様にご判断頂く必要があります。判断基準や設定方法については[Foreground ServiceとGoogle Playポリシー変更について](#foreground-serviceとgoogle-playポリシー変更について)を参照して下さい。   

FGSを使用しない場合は、バックグラウンドでの検知精度が重要な場面ではアプリをフォアグラウンドへ復帰させる、通知でユーザーに再起動を促す等、アプリ側の運用でカバーして頂く事をご検討下さい。   

※アプリケーションでForeground Serviceを実行していれば、Loco側でForeground Serviceを実行する必要はありません

## LocoSDK Ver2.7.2からLocoSDK Ver2.9.0への移行方法   
ご使用するプロジェクトのアプリケーションのbuild.gradleを開きandroidブロック及びdependenciesブロックを以下の通り変更して下さい  
```java
android {
    ・・・
    compileSdk 36 → compileSdk = 37 へ変更

    defaultConfig {
        minSdk 23 → minSdk 26 へ変更
        targetSdk 36 → targetSdk = 37 へ変更
    }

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
    Implementation 'jp.beacrew:loco:2.7.2@aar' → Implementation 'jp.beacrew:loco:2.9.0@aar'へ変更
    
    Implementation ('org.altbeacon:android-beacon-library:2.21.1’){ → 2.21.1から2.21.2へ変更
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

プロジェクトのbuild.gradleを開きbuildscriptブロックを以下の通り変更して下さい  
```java
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.9.0' → 8.13.2へ変更
        classpath 'io.realm:realm-gradle-plugin:10.19.0' （変更なし）
    }
}
```

Gradle Wrapperのバージョンを以下の通り変更して下さい（`gradle/wrapper/gradle-wrapper.properties`）  
```
distributionUrl=https\://services.gradle.org/distributions/gradle-8.11.1-bin.zip
→
distributionUrl=https\://services.gradle.org/distributions/gradle-8.13-bin.zip
```

最後に、[AndroidManifestの変更点](#androidmanifestの変更点)を参照し、ホストアプリ側のAndroidManifest.xmlへ位置情報のパーミッションおよび`<service>`定義（Foreground Serviceを使用する場合は関連パーミッションも）を追記して下さい。この対応を忘れると、ビーコンスキャンが正常に動作しませんのでご注意下さい。
