## 目次
- [LocoSDK Ver2.7.0からの注意点](#locosdk270からの変更点)
- [Android14からの注意点](#Android14からの注意点)
- [LocoSDK Ver2.6.XからLocoSDK Ver2.7.0への移行方法](#locosdk-ver26Xからlocosdk-ver270への移行方法)

## LocoSDK Ver2.7.0からの変更点   
・LocoSDK2.7.0からログの送信をMQTTからHTTPSへの通信に変更しました。  
・Wakelockの制御をAlarmManagerからWorkManagerへ変更しました。   
※android14以降ではAlarmMangerを使用する際の権限（SCHEDULE_EXACT_ALARM)は特殊な権限となりデフォルトでは非許可となりました
その為、WorkManagerを使用する様に変更しました。  
 
LocoSDK Ver2.6.3などをAndroid14に合わせる為にSCHEDULE_EXACT_ALARMの許可を取る様に既にしている場合はLocoSDk Ver2.7.0からは不要となりますので
お手数ですが当該のロジックを削除して下さい。   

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

その為ご使用のアプリを以前と同じ様に動作させるには、ビーコンのスキャンをForeground Serviceを使用して行う事を強く推奨致します。
 
ForegroundServiceを実行するには以下の制約がAndroidの規定としてあります   
・サービス実行中の通知アイコンを表示する    
・通知一覧にサービス実行中である旨を記した文言を表示する   
 
LocoではBeaconの検出を安定的に行う為にsetUseForegroundServiceメソッドをご用意しています。   
また、通知アイコンや通知メッセージを設定出来るメソッドもご用意しています。  
  
こちらのメソッドを使用してForegroundで動作させて下さい。  
https://github.com/beacrewjp/loco-sdk-android-distribution/wiki/Ver.2.7.0-Installation(JA)#%E3%82%A2%E3%83%97%E3%83%AA%E3%81%ABloco%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B  

※アプリケーションでForeground Serviceを実行していれば、Loco側でForeground Serviceを実行する必要はありません

## LocoSDK Ver2.6.xからLocoSDK Ver2.7.0以降への移行方法   
ご使用するプロジェクトのアプリケーションのbuild.gradleを開きandroidブロック及びdependenciesブロックを以下の通り追加・削除して下さい  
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
    Implementation 'jp.beacrew:loco:2.6.3@aar' → Implementation 'jp.beacrew:loco:2.7.0@aar'へ変更
    
    Implementation ('org.altbeacon:android-beacon-library:2.19.5’){ → 2.19から2.19.5へ変更
        exclude module: 'support-v4'
    }
    Implementation ('com.squareup.okhttp3:okhttp:3.14.9'){
        exclude module: 'support-v4'
    }
    implementation "com.squareup.okhttp3:logging-interceptor:3.14.9"

    implementation "com.github.hannesa2:paho.mqtt.android:3.3.8"　→ 削除
　　 implementation "androidx.work:work-runtime:2.8.1" → 追加

    implementation ('com.google.code.gson:gson:2.8.5') {
        exclude module: 'support-v4'
    }

    implementation 'androidx.legacy:legacy-support-v4:1.0.0'
}
```

