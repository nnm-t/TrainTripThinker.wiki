# Train Trip Thinker 説明書
Author: [Noname Kamisawa](https://github.com/nnm-t) ( [@nnm_t](https://twitter.com/nnm_t) )

## これは何?
鉄道旅行に特化した詳細な行程表を作成できるWindows用アプリケーションです。

詳しい特徴は[Features](Features)を参照。

![スクリーンショット](Images\TrainTripThinker.png)

## 動作環境
[Requirement](Requirement)を参照されたし。

## 入手
### GitHubから直接入手
GitHubでは、当面の間ソースコードのみ公開します。

MSBuildなどを用いてご自身でビルドして下さい。

### コミックマーケット93にて入手
~~[コミックマーケット93](http://www.comiket.co.jp/info-a/C93/C93info.html)にてビルド済のバイナリを頒布します。~~ \
C93は終了しました。[BOOTH](https://nnm-t.booth.pm/items/728872)にてダウンロード頒布中です。

- 2017年12月31日(3日目) 東S-12a ホンナムユーティナイ
- DLカード提供、1部400円

詳細な頒布情報は[作者のブログ](http://kamisawa.net/c93-menu/)をご覧下さい。

頒布するバイナリは特別版となり、ライセンスが異なります。GitHubで公開しない要素を今後追加する予定です。

## 使い方
[HowTo](HowTo)を参照。

## 更新履歴

### Ver0.6 (2018/03/03)
スクリーンショット撮影実装。

発時刻変更時に発時刻>着時刻である場合、着時刻が初時刻に追従。
着駅を記入すると、次の発着駅付き要素追加時に発駅に直前の着駅が追加。

### Ver0.3 (2018/01/23)
乗り物要素などに未実装であったMVVMパターンの実装。内部動作に変更なし。

#### Ver0.4 (2018/02/25)
Ver0.3でViewModel->Modelのデータ伝搬にバグがあったため修正。

### Ver0.2 (2017/12/25)
事実上の初版リリース。C93で頒布したバージョンはこれ。