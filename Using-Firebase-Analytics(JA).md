# Firebase Analyticsの利用

## 概要

### Firebase Analyticsのインストール

以下Googleのインストールマニュアルを参照してください。

https://firebase.google.com/docs/analytics/android/start/?hl=ja

## 各イベントでのFirebase Analyticsへのイベント送信方法

### ビーコンレンジング時のイベント送信方法

``` Java
    @Override
    public void onBeaconDetected(final ArrayList<BCLBeacon> bclBeacons) {
        // Sending ranging event log to firebase
        Bundle params = new Bundle();
        params.putString("name", bclBeacons.get(0).getName());
        mFirebaseAnalytics.logEvent("Ranging", params);
    }
```

### リージョンIN時のイベント送信方法

``` Java
    @Override
    public void onRegionIn(final BCLRegion bclRegion) {
        // Sending region in event log to firebase
        Bundle params = new Bundle();
        params.putString("name", bclRegion.getName());
        mFirebaseAnalytics.logEvent("RegionIn", params);
    }
```

### リージョンOUT時のイベント送信方法

``` Java
    @Override
    public void onRegionOut(final BCLRegion bclRegion) {
        // Sending region out event log to firebase
        Bundle params = new Bundle();
        params.putString("name", bclRegion.getName());
        mFirebaseAnalytics.logEvent("RegionOut", params);
    }
```

### アクション発生時のイベント送信方法

``` Java
    @Override
    public void onActionDetected(final BCLAction bclAction, String s, Object o) {
        // Sending action event log to firebase
        Bundle params = new Bundle();
        params.putString("name", bclAction.getName());
        mFirebaseAnalytics.logEvent("Action", params);
    }
```
