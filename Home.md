# 注意！
本プロジェクトは**DOTween**を使用しているため、DOTweenをご自身でインポートしていただくまでコンパイルエラーが出ます！

![safe_mode](https://user-images.githubusercontent.com/3529208/169727763-141cc9e8-ace3-4f30-91d4-34cd48a9d498.png)

プロジェクトを開く際 上記ダイアログが出ると思うので、「Enter Safe Mode」で一度開き、**[DOTween](https://assetstore.unity.com/packages/tools/animation/dotween-hotween-v2-27676)** をインポートすることでエラーが出なくなります。

## その他 必要アセット（すべて無料）
* キャラクター: [Dog Knight PBR Polyart](https://assetstore.unity.com/packages/3d/characters/animals/dog-knight-pbr-polyart-135227)
* 背景: [Remake - Stylized Meadows Mega Art Pack
](https://assetstore.unity.com/packages/3d/vegetation/trees/remake-stylized-meadows-mega-art-pack-123574)
* 宝箱: [Stylized Fantasy Chest (PBR)](https://assetstore.unity.com/packages/3d/props/stylized-fantasy-chest-pbr-154229)

キャラクター、背景、宝箱のアセットは`DemoScene`にのみ使っているものであるため、`SampleScene`でスクリプトの動作を試すだけであれば不要です。

**いずれもリポジトリには含めていないため、ご自身でインポートしてください**

# 概要

本リポジトリは下記Qiita記事のデモプロジェクトを入れたものです。

<img width="513" alt="qiita" src="https://user-images.githubusercontent.com/3529208/169714992-e5a4d024-4be2-4474-8779-dc7b6ea853c5.png">


https://qiita.com/flankids/items/0a4f70c9bfb6d20f20eb

# 操作方法
`SampleScene` と `DemoScene` 両方で動作を試すことができます。

* キャラクターの移動: 上下左右キー、WASD
* アイテムを見るカメラワーク切り替え: Spaceキー
* エイムモードのカメラワーク切り替え: Enterキー
* カメラの回転: マウス操作（アイテムを見ているとき以外）

**シーンを実行後にGameビューを一度クリックしないと、各種キーやマウス操作が効かないことがあります**
