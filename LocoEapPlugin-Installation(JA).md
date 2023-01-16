# 導入マニュアル

## 対応バージョン

本プラグインを利用可能なOSのバージョンはAndroidOS6.0〜13.0となっております。   

## LocoEapPluginをご利用頂くには

## 目次

## LocoEapPlugin forAndroid使用方法

LocoEapPlugin(以下プラグイン)の使用方法を説明します。

プラグインはAAR形式となっています。  
ご使用するプロジェクトにインポートするには以下の手順でインポートして下さい。

### 手動でのAARのインポート   
1. ご利用になるプロジェクトのsrcと同階層にLibsディレクトリを作成します  
![2018-01-15 15 34 02](https://user-images.githubusercontent.com/3189751/34929844-93c4e46c-fa09-11e7-9e6e-32a203ac61e7.png)
2. 作成したLibsディレクトリにaarファイルを格納してください   
3. プロジェクトのアプリケーションのbuild.gradleを開きdependenciesブロックに以下を追加して下さい。
```java
dependencies {
    ///  
    implementation files('libs/loco_eap.aar')
} // ←dependeciesはここまで

repositories{
    flatDir{
        dirs 'libs'
    }
}
```

上記にてプラグインを使用する事が可能となります。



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
6. EAP設定を端末から削除   
プラグインのremoveEapメソッドを使用してEAP情報を端末から削除します   

```java
btn_eap_del.setOnClickListener(v -> {
    mbclEapManager.removeEap(this);
});
``` 
上記メソッドを実行するとBCLEapManagerEventListenerで設定されたコールバックへレスポンスが返ります
```java
@Override
public void onDeleteEap(BCLEapConnectResponse response) {
    Log.d("Loco_EAP", response.getMessage());
　　　　　　　//TODO
}
```
## EAP設定追加時の許可ダイアログについて
### Android10の場合   
Android10ではEAP設定登録直後ではなく、対象のWifiへ接近した際に下記の画像の様に通知ドロワーにサイレント通知として表示されます   
通知のvをタップして「はい」を選択する様にして下さい   
 
![android10_通知1](https://user-images.githubusercontent.com/19451124/206651867-7518d08a-5635-42c6-9094-6436c1ff369a.png)


### Android11以降の場合   
EAP設定を端末へ登録するとWifiへの接続を許可するかどうかのダイアログが表示されます   
このダイアログは１度だけ表示され許可する事によりWifiへの接続が可能となります   

![Screenshot_20221206-161914resize](https://user-images.githubusercontent.com/19451124/206646726-9b51464b-ddab-4803-9779-c8022a68f56e.png)

これらの設定は１度許可を選択すると次回以降は表示されません   
許可をしない場合はWifiへの接続が出来なくなり、また復帰させるには多少複雑な手順を行わなければならない為   
アプリ内に許可を促すアナウンスを表示して下さい   

### 通知が表示されない、または許可ダイアログで「いいえ」や「許可しない」を選択した場合   
通知が確認できない場合、アプリによるWi-Fiの通知が許可されていない可能性があります   
また、確認時に「いいえ」（「許可しない」）を選択された場合、２回目以降にWi-Fi接続可能なエリアに入っても、接続確認通知は表示されません   
再度表示させるためには、Wi-Fiの管理をアプリに許可させる必要があります   

#### 以下にWi-Fiの管理をアプリに許可させる手順を記します   
※全ての端末で同様の操作とはなりません、こちらではPixel４での例になります  

1.設定＞アプリを選択します   
![Screenshot_20221206-163823-1resize](https://user-images.githubusercontent.com/19451124/208035008-fa9500e3-a42b-4085-aed3-c288c56f47f2.png)

2.特別なアプリアクセスを選択します   
![Screenshot_20221206-163835resize](https://user-images.githubusercontent.com/19451124/208035051-16cb6f4d-b52e-433b-9cd7-d8609bef7a5a.png)

3.Wi-fiの管理を選択します   
![Screenshot_20221206-163846resize](https://user-images.githubusercontent.com/19451124/208035074-389ebd46-75f6-401d-abc1-0a3639aba557.png)

4.対象のアプリを選択します   
![Screenshot_20221206-163929resize](https://user-images.githubusercontent.com/19451124/208035123-60563909-a90e-4a2b-baa8-38227b4eb213.png)

5.Wi-fiの管理をアプリに許可を有効にします   
![Screenshot_20221206-163920resize](https://user-images.githubusercontent.com/19451124/208035146-3fe570e8-6777-4b11-9b97-3d4557cb2ec7.png)
