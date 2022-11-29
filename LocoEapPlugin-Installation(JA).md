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