---
title: yosida95 の 2026 年まとめ
postCategory: Diary
postTags: [Year in Review]
date: 2026-12-31T12:00:00+09:00
---

こんばんは、 yosida95 です。1年ぶり17回目のまとめをやります。


## セルフホスト元年

もちろんこれまでも色々やってきたけれど、ことしは Home Assistant 、 Navidrome 、 Dawarich などを次々宅内に建てて、それまで使っていたサービスやアプリケーションからから乗り換えて、ちゃんと日常の中に組み込むことをしたという点で気分的には元年だった。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Matter 経由で操作していた SwitchBot デバイスをすべて BLE に寄せて、 Hub 2 と Hub mini を撤去した。そして Hub 2 のボタンの代わりに Hue Dimmer Switch を置いた。物理ボタンはフィードバックがあって気持ちよい。</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2137192389941039351?ref_src=twsrc%5Etfw">December 27, 2026</a></blockquote>
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Nature Remo はもうまったく使っていなかったんだけれど、 HTTP で JSON を送ると任意の IR シグナルを送ってくれるどうにかしている機能のおかげで、むしろ SwitchBot Hub をすべて撤去することになった https://t.co/f0rJiTWsDE</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2137504714766057638?ref_src=twsrc%5Etfw">December 28, 2026</a></blockquote>
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">ずっと困ったままだったけれど、重い腰を上げて Dawarich を立てて Google Maps タイムラインをインポートするところまでやった</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2115826185397743888?ref_src=twsrc%5Etfw">October 29, 2026</a></blockquote>

これを可能にしたのは去年、おもちゃとして [GMKTec NucBox G3 Plus を買った](/2025/12/31/year-in-review.html#nuc-box) からで、電力消費が小さくて静かで 24/7 で動いているマシンが手元にあるのは大きい。2013年に買ってここ数年はずっと火を入れずオブジェと化していた Xeon E3-1240 の HP ProLiant ML110 G7 は、ことし2台とも手放した。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">E3-1240 は当時高校生のわたしにとっては強い CPU のつもりだったのだけれど、 GIGA スクールで高校生がみんな持っている Chromebook にも載っている N100 の方が PassMark のスコアが上回っていてすごくいい時代</p>&mdash; よしだ (@yosida95) <a href="https://twitter.com/yosida95/status/1967127425202217132?ref_src=twsrc%5Etfw">September 14, 2025</a></blockquote>

## ことし買ったもの

### ThinkCentre M720s Small

中古の ThinkCentre M720s Small を 17,200 円で買った。去年、中古の [Lenovo IdeaPad Flex 3 Chrome を買って](/2025/12/31/year-in-review.html#chromebook) から、中古品を買うことに対する忌避感が薄れた気がする。中古の I350-T2 も買って、この ThinkCentre に載せている。

Debian に Kea DHCP や Unbound 、 Tailscale subnet router などを入れて素朴なルータとし、自宅の Edgerouter ER-X を置き換えた。オーバースペック。2019年2月からずっと ER-X を使ってきたけれど、 EdgeOS の機能に対する細かい不安や、 Ubiquiti が UniFi に重心を置く中での継続性に対する懸念が年々蓄積されていた。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">自宅の EdgeRouter を素の Debian 機で置き換えたんだけれど、  NetDev.Kind = ip6tnl, Tunnel.Mode = ipip6 を書くだけで systemd-networkd が DS-Llite を張ってくれた　森羅万象担当大臣、 systemd</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2089258428594274468?ref_src=twsrc%5Etfw">August 17, 2026</a></blockquote>

### MikroTik CSS326-24G-2S+RM

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">my new gear… https://t.co/U2fElbpuzX</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2108110014321922333?ref_src=twsrc%5Etfw">October 8, 2026</a></blockquote>

ルーターを置き換えたら興が乗ってしまい、スイッチも置き換えた。 8U ラックもあわせて買った。

去年から NETGEAR 製品 (GS308EP と WAX210) の不具合をたくさん踏んでうんざりしたので、初めて MikroTik 製品を買ってみた。 SwitchOS の Web UI は20年前からタイムスリップしてきたような趣があるものの、安定していて余計なことをしないという一点のみで評価が高くなってしまう。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">NETGEAR の GS308EP スイッチはかなり派手で、ランダムな VLAN タグを付けて NTP リクエストを送ってくる　NTP だけでなくてスイッチディスカバリ (UPnP) も同様　ファームウェアは最新の V2.0.0.11 https://t.co/FG5AIPgErw</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2090401884083515581?ref_src=twsrc%5Etfw">August 20, 2026</a></blockquote>

[GS308EP sends management traffic outside configured Management VLAN](https://community.netgear.com/discussions/business-smart-plus-click-switches/gs308ep-sends-management-traffic-outside-configured-management-vlan/2481457)

### Stream Deck MK.2

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">my new gear… https://t.co/jnh9uw1it1</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2028778350505005272?ref_src=twsrc%5Etfw">March 3, 2026</a></blockquote>

3月に買ったはよいものの、ずっと持て余してきた。大抵のことはキーボード操作で済んでしまう。

そんな中、12月に Black Friday で Philips Hue を気まぐれに買ったことをきっかけに、それまで主に使っていた SwitchBot とあわせて Home Assistant で統合管理することにした。この Home Assistant の操作盤として、持て余していた Stream Deck が役に立っている。雑に作った HTTP POST を投げるプラグインから Home Assistant の Webhook を呼び出すことで、電灯が点いたり消えたり、カーテンが開いたり閉じたりする。

### その他

滅多に買わないものとしては、ほかに UPS 、ラベルプリンター、シュレッダーなども買った。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">UPS のバッテリ交換ブザーが3時間くらいの間隔で鳴るせいで睡眠を破壊された　説明書にはブザーを止めたら次は4週間後だと書いてあるのに……　仕方がないのでブザー機能を無効化したけれど、次回交換時に気づけずにおしまいになる未来しか見えない</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2073993062951645670?ref_src=twsrc%5Etfw">July 6, 2026</a></blockquote>
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">7月に続いて別の UPS のバッテリー交換アラートが出たんだけれど、2013年に買った本体がもうとっくに交換時期なので本体ごと替えた　この1ヶ月、パソコンやら液晶ディスプレイやらラベルプリンターやらを買っていたところに UPS まで買ってしまったので素寒貧</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2095417226887409732?ref_src=twsrc%5Etfw">September 3, 2026</a></blockquote>
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">brother のラベルプリンター P-TOUCH CUBE 、無印良品のメイクボックス 1/2 に入れるとピッタリだった https://t.co/B4K6RaxjYD</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2112053189239623952?ref_src=twsrc%5Etfw">October 19, 2026</a></blockquote>
<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">中学一年の時におこづかいで買ってから使い続けてきた電動シュレッダーを買い換えた　クレジットカードも裁断できて便利</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2134880330318496178?ref_src=twsrc%5Etfw">December 21, 2026</a></blockquote>


## イベント

2024年の水ヨナ祭りに引き続いて、ことしもヨナトカ祭りに行った。とても楽しかったけれど、惜しむらくは霞さんの本が手に入らなかったこと。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">#ヨナトカ祭り (@ サイエンスホール in 千代田区, Tōkyō) https://t.co/TT7ztzWLKo</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2032683379775475839?ref_src=twsrc%5Etfw">March 14, 2026</a></blockquote>


## 仕事

ずっと開発と運用を担当していた[レンタルサーバーサービスが終了](https://support.gehirn.jp/information/2025/01/15/rs2plus-sunset/)してしまった。これに伴って、このブログも GitHub Pages に移した。寂しい。

レンタルサーバーに加えて、これまた開発と運用を担当していた[認証局サービス](https://www.sakura.ad.jp/corporate/information/announcements/2026/01/14/1968222842/)も新規受付を停止した。

社では引き続きコンテナ仮想化、 DNS 、SMTP 、 OAuth 、 WebAuthn 、 HTTP 、 gRPC なんかの周りでパソコンカタカタをしている。ことしの後半は完全仮想化と Web PKI には触っていない。

このほか、社内ネットワークの管理、セキュリティポリシーの策定と運用などソフトウェア開発以外のことも去年に続けてやっている。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">ことしの仕事納めは新しいプリンターを二人がかりで持ち上げて設置することでした</p>&mdash; よしだ (@yosida95) <a href="https://x.com/yosida95/status/2136401138970968570?ref_src=twsrc%5Etfw">December 25, 2026</a></blockquote>


## ことし寄付した先

ことし寄付した先は次の 4 団体だった。

### 南極観測70周年記念募金

ことしは、初めて大学共同利用機関法人情報・システム研究機構 国立極地研究所「南極観測70周年記念募金に寄付した。[日本極地研究振興会が刊行している「極地」](https://base.kyokuchi.or.jp/categories/3255668)もあわせて何冊か買った。

2018年に「宇宙よりも遠い場所」を観てから、極地研の活動をなんとなく追いかけている。

### 日本赤十字社

ことしも日本赤十字社に運営費を通常寄付した。日本赤十字社特別社員2年目。

### Mozilla Foundation

去年までは毎月一回の定期寄付を続けてきたけれど、ことしからはわたしの誕生月である6月にまとめて寄付することにした。6月に設定を切り替えたので、ことしは合計で17ヶ月分寄付した。

### Wikimedia Foundation

Mozilla Foundation と同様に、毎月の寄付を年一回の寄付に切り替えて、合計17ヶ月分の寄付をした。


## これまでのまとめ

- [2010 年](/2010/12/31/115758.html)
- [2011年が終わるね！！](/2011/12/31/235927.html)
- [2012 年にぼくがさせていただいたこと](/2013/01/01/005050.html)
- [yosida95 の2013年を振り返る](/2013/12/31/111207.html)
- [yosida95 の 2014 年まとめ](/2014/12/29/130000.html)
- [yosida95 の 2015 年まとめ](/2015/12/31/yearly_report.html)
- [yosida95 の 2016 年まとめ](/2016/12/31/yearly_report.html)
- [yosida95 の 2017 年まとめ](/2017/12/31/greetings.html)
- [yosida95 の 2018 年まとめ](/2018/12/31/year-in-review.html)
- [yosida95 の 2019 年まとめ](/2019/12/31/year-in-review.html)
- [yosida95 の 2020 年まとめ](/2020/12/31/year-in-review.html)
- [yosida95 の 2021 年まとめ](/2021/12/31/year-in-review.html)
- [yosida95 の 2022 年まとめ](/2022/12/31/year-in-review.html)
- [yosida95 の 2023 年まとめ](/2023/12/31/year-in-review.html)
- [yosida95 の 2024 年まとめ](/2024/12/31/year-in-review.html)
- [yosida95 の 2025 年まとめ](/2025/12/31/year-in-review.html)
