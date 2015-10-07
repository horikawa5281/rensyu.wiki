# H1見出し
## H2見出し
### H3見出し

・見出し
MarkdowwnはSetextとatxという、二つの形式をサポートしています。

・箇条書き
X無しでJava使うだけなら openjdk-7-jre-headless が最小限で良い
apt-get upgrade しない
build-essentialsとかビルド後に必要無いパッケージがあればremove && autoremove
apt使い終わったら最後に apt-get -y clean しとく
ここまでを && でつないでイメージのレイヤーに落とさない -- devicemapperだと効果無いかも(要調査)
updateとinstallで時間差が生まれるケースを考慮して、apt-get updateをinstallと同時に1つのRUNで呼ぶ方が良い。 -- apt-get update -y && apt-get install pkgname

・段落番号
段落は1つ以上の連続したテキストであり、空行によって分けられる。
通常の段落をスペースやタブでインデントしてはならない。

・箇条書きと段落のネスト
行頭に「*」をつけると箇条書きになる
「*」の直後に半角スペースかタブが必要
箇条書きの前後に空行が必要
階層は半角スペース4つかタブ1つで表現
* 階層1
    * 階層1-1
    * 階層1-2
* 階層2
* 階層3
    * 階層3-1


rensyu  
rensyu

・太字
**太字**を使うには __ か ** で囲みます。

