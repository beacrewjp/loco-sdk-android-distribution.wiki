# 導入マニュアル

## 対応バージョン

本Pluginを利用可能なOSのバージョンはAndroidOS6.0〜13.0となっております。   

## LocoEapPluginをご利用頂くには

## 目次

## LocoSDK forAndroid使用方法

LocoEapPlugin(以下プラグイン)の使用方法を説明します。

プラグインはAAR形式となっています。  
ご使用するプロジェクトにインポートするには以下の手順でインポートして下さい。

### 手動でのAARのインポート

## アプリにプラグインを追加する

プラグインを起動するには以下の様にします。   
1. インポート  
プラグインモジュールをActivityサブクラスかApplicationサブクラスにインポートします。  
```java
import jp.beacrew.loco_eap.BCLEapConnectResponse;
import jp.beacrew.loco_eap.BCLEapManager;
import jp.beacrew.loco_eap.BCLEapManagerEventListener;
```
2. プラグイン起動   
通常はonCreate メソッド内に記述します。  
```java
public class MainActivity extends Activity implements BCLManagerEventListener, BCLEapManagerEventListener {
　　　　　　　　private BCLManager mBCLManager;
    private BCLEapManager mBCLEapManager;
    /** 中略 **/
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
	mBCLManager = BCLManager.getInstance(getApplicationContext());
        mBCLManager.setListener(this);

        mBCLEapManager = new BCLEapManager();
        mBCLEapManager.setBCLManager(mBCLManager);
        mBCLEapManager.setEapListener(this);

    }
    /** 中略 **/
}
```  
3. Locoの初期化メソッドを実行  
プラグインではEAP情報を生成する際にLocoのDeviceIDを使用します  
その為プラグインを使用するにはLocoの初期化メソッドを実行して下さい  

```java
mBCLManager.initWithApiKey(api_key, true);  
```  

4. Loコード・Loパスワードの設定   
プラグインではEAP情報を生成する際にサーバーへの認証が必要になります   
認証を行うにはLoコードとLoパスワードを必要とします、この２つの文字列はLocoのダッシュボード画面から確認する事が出来ます

![スクリーンショット_2022-12-01_17_03_39](https://user-images.githubusercontent.com/19451124/205009643-a3ebbe58-ede1-4fcb-a7cf-3a6870080a9e.png)


確認したLoコードとLoパスワードはプラグインのaddEapメソッドのパラメータとして渡して下さい   
```java
mBCLEapManager.addEap(this, lo_cd, lo_password);
```

5. EAP設定を端末へ登録   
プラグインのaddEapメソッドを使用してEAP情報を端末へ登録します   
これにより対象のWifiスポットへ近づいた際に端末がWifiへ接続します

```java
btn_eap_add.setOnClickListener(v -> {
    mBCLEapManager.addEap(this, lo_cd, lo_password);
});
``` 
上記メソッドを実行するとBCLEapManagerEventListenerで設定されたコールバックへレスポンスが返ります
```java
 @Override
 public void onSetEap(BCLEapConnectResponse response) {
     Log.d("Loco_EAP", response.getMessage());
     //TODO
 }
```