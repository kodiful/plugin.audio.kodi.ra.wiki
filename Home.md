## Kodiアドオン：ネットラジオクライアント

[NHKラジオ](http://www.nhk.or.jp/radio/)、[民放ラジオ（radiko.jp）](http://radiko.jp)ほかが提供するインターネットラジオ放送局を聴いたり、番組単位でファイル保存できるKodiアドオンです。
あらかじめ設定されたインターネットラジオ放送局のほか、追加設定することで世界中のインターネットラジオ放送を聴くことができます。

### Kodi v17 Krypton での利用

Kodi v17 Kryptonで利用する場合は、デフォルトで無効とされている二つのアドオン _InputStream Adaptive_ と _RTMP Input_ をそれぞれ有効にしてください。

### Kodi v18 Leia での利用

Kodi v18 Leiaで利用する場合は、二つのアドオン InputStream Adaptive (inputstream.adaptive) と RTMP Input (inputstream.rtmp) のインストールが必要です。
各OS用のアドオンは[こちら](https://mirrors.kodi.tv/addons/leia/)からダウンロードできます。


### 番組表示

現在時刻の番組情報が自動的に取得され、画面が更新されます。
番組情報が定時から0分〜数分遅れて配信されているために、画面の更新も引きずられて遅れることがあります。

### 番組保存

番組保存は、NHKラジオおよび民放ラジオ（radiko.jp）について配信される番組情報に基づいて、番組を単位としてファイルに保存します。
開始／終了時間を指定した保存には対応してしません。

番組保存は、WindowsまたはmacOSのみ対応します。
事前に[こちら](Home#外部プログラムのインストール)にしたがって _ffmpeg_ をインストールしてください。
番組保存をしない場合はインストールは不要です。

番組保存は、

* [放送中番組一覧のコンテクストメニュー](1.放送中番組一覧（起動画面）#放送中番組一覧のコンテクストメニュー)から保存を選択する
* [放送中番組一覧のコンテクストメニュー](1.放送中番組一覧（起動画面）#放送中番組一覧のコンテクストメニュー)から保存キーワードを設定する
* [アドオン設定（保存キーワード）](6.アドオン設定（保存キーワード）)から保存キーワードを設定する

によって設定します。

保存キーワードを設定することで、番組名や詳細情報に設定したキーワードが含まれる番組を自動的に保存します。
保存キーワードに加えて、曜日や放送局で絞り込んだ設定もできます。
また、保存済み番組と、番組名や詳細情報が同じものは保存しない設定も可能です。
これにより、再放送番組など同一内容の番組を重複して保存することを避けることができます。

### 外部プログラムのインストール

番組保存を行う場合は、事前に _ffmpeg_ をインストールしてください。
以下のページからダウンロードできます。

* [ffmpeg.org](https://ffmpeg.org)

民放ラジオ（radiko.jp）の番組保存のために、 _ffmpeg_ がrtmpe入力に対応している必要があります。
_ffmpeg_ が対応するプロトコルにrtmpeが含まれることを、
<pre>
ffmpeg -protocols
</pre>
によって確認してください。
インストール後、[アドオン設定（番組保存）](5.アドオン設定（番組保存）)で _ffmpeg_ のパスを設定してください。

### RSSの生成

保存済み番組のファイル情報を記述したポッドキャスト形式のRSSを生成することができます。
[サンプル](img/rss.xml)のようなファイルが、番組が保存されるフォルダにrss.xmlとして生成されます。
RSSは番組保存が完了する毎に自動的に更新されます。

番組が保存されるフォルダをHTTPでアクセスできるようにすることで、このRSSを介してiTunesなどのポッドキャストクライアントとのファイル共有が容易になります。

上記は、Kodiと同じLANに接続された端末からのアクセスを想定しています。
番組保存したファイルを、不特定の端末からアクセスできる状態におくことは、著作権法に抵触する恐れがありますのでご注意ください。

### 番組表示／番組保存の実行

アドオンを起動すると、番組情報をウォッチするプロセスが起動します。
番組情報に応じたファイル保存も、このプロセスが担っています。
番組情報が更新されるたびに、既存のプロセスが終了し、新たなプロセスが起動します。

もし、番組情報が定時から５分過ぎても更新されない場合は、何らかの理由でこのプロセスが止まっている可能性があります（この場合、番組保存も行われません）。
このような場合は、[放送中の番組一覧のコンテクストメニュー](1.放送中番組一覧（起動画面）#放送中番組一覧のコンテクストメニュー)から番組情報を更新してください。

### コミュニティラジオ放送局一覧

[インターネットサイマルラジオ（jcbasimul.com）](http://www.jcbasimul.com/)の以下の放送局があらかじめ設定されています。
これ以外のインターネットラジオ放送局も、放送局名と配信ストリームのURLを登録することで、他の放送局と同様に画面から選択して利用できます。
詳しくは[アドオン設定（放送局）](4.アドオン設定（放送局）#その他のラジオ)をご覧ください。

#### 　v 6 . * （118局）
|地域|放送局|
|:---|:---|
|北海道|[FMはな](http://fmhana.jp)|
|北海道|[エフエムもえる](http://www.moeru.fm/)|
|北海道|[Airてっし](http://www.nayoro.fm/)|
|青森県|[FM AZUR](http://www.fmazur.jp/)|
|青森県|[アップルウェーブ](http://www.applewave.co.jp/)|
|岩手県|[FMONE](http://fm-one.net/)|
|宮城県|[エフエムいわぬま](http://www.fm779.com/)|
|宮城県|[H＠！FM](http://hat-fm.net/)|
|山形県|[ラジオ モンスター](http://www.fm762.co.jp/)|
|山形県|[エフエムNCV](http://fm834.jp/)|
|山形県|[えふえむい～じゃんおらんだらじお](http://oranda-radio.jp/)|
|山形県|[ハーバーラジオ](http://www.sakatafm.com/)|
|福島県|[ウルトラFM](http://ultrafm868.jp/)|
|福島県|[FMポコ](http://www.fm-poco.co.jp/)|
|福島県|[エフエムきたかた](http://www.fm-kitakata.co.jp/)|
|茨城県|[FMだいご](http://www.town.daigo.ibaraki.jp/page/page000779.html)|
|茨城県|[FMかしま](http://www.767fm.com/)|
|群馬県|[ラジオ高崎](http://www.takasaki.fm/)|
|群馬県|[エフエム太郎](http://www.fmtaro.co.jp/)|
|群馬県|[FM OZE](http://www.fm-oze.co.jp/)|
|群馬県|[ラヂオななみ](http://www.fm773.co.jp/)|
|埼玉県|[FMチャッピー](http://www.fmchappy.jp/)|
|埼玉県|[発するＦＭ](http://fm840.com/)|
|千葉県|[市川うららＦＭ(I&amp;U-LaLaFM)](http://www.fmu.co.jp/)|
|千葉県|[かずさエフエム](http://www.kazusafm.net/)|
|千葉県|[ラジオ成田](http://narita.fm/)|
|千葉県|[ふくろうFM](http://296.fm/)|
|東京都|[FMえどがわ](http://www.fm843.co.jp/)|
|東京都|[むさしのFM](http://www.musashino-fm.co.jp/)|
|東京都|[FMしながわ](https://www.fm-shinagawa.co.jp/)|
|神奈川県|[FMブルー湘南](http://www.yokosukafm.com/)|
|神奈川県|[鎌倉FM](http://www.kamakurafm.co.jp/)|
|神奈川県|[FM湘南ナパサ](http://www.fmshonan783.co.jp/)|
|神奈川県|[FMおだわら](http://fm-odawara.com/)|
|神奈川県|[湘南マジックウェイブ](http://fm-smw.jp/)|
|神奈川県|[FMやまと](http://www.fmyamato.co.jp/)|
|神奈川県|[レディオ湘南](http://www.radioshonan.co.jp/index.php)|
|神奈川県|[FMサルース](http://www.fm-salus.jp/index.php)|
|山梨県|[エフエム甲府](http://www.fm-kofu.co.jp/)|
|山梨県|[FMふじやま](http://fujiyama776.jp/)|
|山梨県|[エフエム　ふじごこ](http://www.fm2255.jp/)|
|山梨県|[ＦＭ八ヶ岳](http://www.yatsugatake.ne.jp/)|
|新潟県|[ラジオチャット・ＦＭにいつ](http://www.chat761.com/index.html)|
|新潟県|[FMうおぬま](http://www.fm-u814.sakura.ne.jp/)|
|新潟県|[エフエムながおか](http://www.fmnagaoka.com/)|
|新潟県|[エフエムしばた](http://www.agatt769.co.jp/)|
|新潟県|[FM KENTO](http://www.fmkento.com/)|
|新潟県|[ＦＭゆきぐに](http://www.fm762.jp/)|
|新潟県|[FM-J エフエム上越](http://www.fmj761.com/)|
|長野県|[LCV FM](http://lcvfm769.jp/)|
|長野県|[FM軽井沢](http://www.fm-karuizawa.co.jp/)|
|岐阜県|[FMPiPi](http://www.fmpipi.co.jp/)|
|岐阜県|[FMわっち](http://www.fm-watch.jp/)|
|岐阜県|[Hits FM](http://www.hidanet.ne.jp/~hitsfm/)|
|静岡県|[FM Haro！](http://www.fmharo.co.jp/)|
|静岡県|[FM IS](http://fmis.jp/)|
|静岡県|[g-sky76.5](http://www.gsky765.jp/)|
|静岡県|[富士山GOGOFM](http://www.863.fm/)|
|静岡県|[ボイスキュー](http://777fm.com/)|
|静岡県|[マリンパル](http://www.mrn-pal.com/)|
|静岡県|[FM-Hi！](http://www.fmhi.co.jp/)|
|静岡県|[Radio-f](http://radio-f.jp/index.html)|
|静岡県|[COAST－FM76.7MHｚ](http://www.coast-fm.com/)|
|静岡県|[エフエムなぎさステーション](https://www.fmito.com/)|
|愛知県|[エフエム　ななみ](http://www.clovernet.co.jp/nanami/)|
|愛知県|[United North](http://842fm.jp/)|
|愛知県|[RADIO SANQ](http://845.fm/)|
|愛知県|[i-wave](http://iwave765.com/)|
|三重県|[いなBee](http://fm861.com/)|
|富山県|[富山シティエフエム株式会社](http://www.city-fm.co.jp/)|
|富山県|[エフエムとなみ](http://www.fmtonami.jp/)|
|富山県|[ラジオたかおか](http://www.radiotakaoka.co.jp/)|
|石川県|[ラジオこまつ](http://www.radio-komatsu-new.com/)|
|石川県|[ラジオななお](http://www.radionanao.co.jp/)|
|石川県|[ラジオかなざわ](http://www.radiokanazawa.co.jp/)|
|滋賀県|[えふえむ草津](http://www.fm785.jp/)|
|京都府|[FMいかる](http://www.fmikaru.jp/)|
|京都府|[FMうじ](https://www.fmuji.com/)|
|京都府|[FMまいづる](http://775maizuru.jp)|
|京都府|[FM845](http://www.fm-845.com/)|
|大阪府|[FM千里](http://www.senri-fm.jp/)|
|大阪府|[FMちゃお](http://792.jp/)|
|大阪府|[ウメダFM Be Happy!789](http://www.be-happy789.com/)|
|大阪府|[FM-HANAKO 82.4MHz](http://fmhanako.jp/)|
|大阪府|[タッキー816みのおエフエム](http://fm.minoh.net/)|
|兵庫県|[エフエムいたみ](http://www.itami.fm/)|
|兵庫県|[ハミングFM宝塚](http://835.jp/)|
|兵庫県|[さくらFM](http://sakura-fm.co.jp/)|
|兵庫県|[エフエムみっきぃ](http://www.fm-miki.jp/)|
|兵庫県|[805たんば](http://805.tanba.info/)|
|奈良県|[なら どっと FM](http://narafm.jp/)|
|奈良県|[エフエムハイホー](http://www.fm814.co.jp/)|
|奈良県|[FM五條](http://www.shousuien.or.jp/fm_gojo/)|
|和歌山県|[バナナエフエム](http://877.fm/)|
|和歌山県|[FM TANABE](https://www.fm885.jp/index.php)|
|和歌山県|[FMはしもと](http://816.fm/)|
|和歌山県|[FMビーチステーション](https://www.fm764.com/)|
|岡山県|[レディオ モモ](http://www.fm790.co.jp/)|
|岡山県|[エフエムくらしき](http://www.fmkurashiki.com/)|
|広島県|[FMふくやま](http://fm777.co.jp/pc/index.html)|
|広島県|[エフエムおのみち](http://www.fmo.co.jp/)|
|広島県|[ＦＭちゅーピー](http://chupea.fm/)|
|広島県|[FMはつかいち](http://www.761.jp/)|
|広島県|[FM東広島](http://fmhigashi.jp/)|
|広島県|[FOR　LIFE　RADIO](https://www.fm-mihara.jp/index.html)|
|山口県|[COME ON ! FM](http://www.c-fm.co.jp/index.php)|
|山口県|[しゅうなんFM](http://www.fms784.co.jp/index.php)|
|鳥取県|[RADIO BIRD](http://www.radiobird.net/)|
|愛媛県|[FMラヂオバリバリ](http://www.baribari789.com/)|
|愛媛県|[FMがいや](http://www.gaiya769.jp/)|
|愛媛県|[Hello! NEW 新居浜 FM](http://www.heartnetwork.jp/)|
|福岡県|[DreamsFM](http://www.dreamsfm.co.jp/)|
|福岡県|[FM八女](http://www.fmyame.jp/)|
|佐賀県|[FMからつ](http://www.fmkaratsu.com/)|
|熊本県|[Kappa　FM](http://www.kappafm.com/)|
|熊本県|[FM791](http://fm791.jp/)|
|大分県|[ゆふいんラヂオ局](http://874.fm/)|
|大分県|[NOASFM](http://789.fm/)|

#### v 5 . * （100局）
|地域|放送局|
|:---|:---|
|北海道|[FMはな](http://fmhana.jimdo.com/)|
|北海道|[エフエムもえる](http://www.moeru.fm/)|
|北海道|[Airてっし](http://www.nayoro.fm/)|
|青森県|[アップルウェーブ](http://www.applewave.co.jp/)|
|岩手県|[FMONE](http://fm-one.net/)|
|宮城県|[エフエムいわぬま](http://www.fm779.com/)|
|宮城県|[H＠！FM](http://hat-fm.net/)|
|山形県|[ラジオ モンスター](http://www.fm762.co.jp/)|
|山形県|[エフエムNCV](http://fm834.jp/)|
|山形県|[えふえむい～じゃんおらんだらじお](http://oranda-radio.jp/)|
|山形県|[ハーバーラジオ](http://www.sakatafm.com/)|
|福島県|[FMポコ](http://www.fm-poco.co.jp/)|
|福島県|[エフエムきたかた](http://www.fm-kitakata.co.jp/)|
|茨城県|[FMだいご](http://www.town.daigo.ibaraki.jp/page/page000779.html)|
|茨城県|[FMかしま](http://www.767fm.com/2016/)|
|群馬県|[ラジオ高崎](http://www.takasaki.fm/)|
|群馬県|[エフエム太郎](http://www.fmtaro.co.jp/)|
|群馬県|[FM　OZE](http://www.fm-oze.co.jp/)|
|埼玉県|[FMチャッピー](http://www.fmchappy.jp/)|
|埼玉県|[発するＦＭ](http://fm840.com/)|
|千葉県|[市川うららＦＭ(I&amp;U-LaLaFM)](http://www.fmu.co.jp/)|
|千葉県|[かずさエフエム](http://www.kazusafm.net/)|
|千葉県|[ラジオ成田](http://narita.fm/)|
|千葉県|[ふくろうFM](http://296.fm/)|
|東京都|[FMえどがわ](http://www.fm843.co.jp/)|
|東京都|[FM西東京](http://842fm.west-tokyo.co.jp/)|
|東京都|[むさしのFM](http://www.musashino-fm.co.jp/)|
|神奈川県|[FMブルー湘南](http://www.yokosukafm.com/)|
|神奈川県|[鎌倉FM](http://www.kamakurafm.co.jp/)|
|神奈川県|[FM湘南ナパサ](http://www.fmshonan783.co.jp/)|
|神奈川県|[FMおだわら](http://fm-odawara.com/)|
|神奈川県|[湘南マジックウェイブ](http://fm-smw.jp/)|
|神奈川県|[FMやまと](http://www.fmyamato.co.jp/)|
|新潟県|[エフエムながおか](http://www.fmnagaoka.com/)|
|新潟県|[エフエムしばた](http://www.agatt769.co.jp/)|
|新潟県|[FM KENTO](http://www.fmkento.com/)|
|新潟県|[ＦＭゆきぐに](http://www.fm762.jp/)|
|新潟県|[FM-J エフエム上越](http://www.fmj761.com/)|
|富山県|[富山シティエフエム株式会社](http://www.city-fm.co.jp/)|
|富山県|[エフエムとなみ](http://www.fmtonami.jp/)|
|富山県|[ラジオたかおか](http://www.radiotakaoka.co.jp/)|
|石川県|[ラジオこまつ](http://www.radio-komatsu-new.com/)|
|石川県|[ラジオななお](http://www.radionanao.co.jp/)|
|石川県|[ラジオかなざわ](http://www.radiokanazawa.co.jp/)|
|山梨県|[エフエム甲府](http://www.fm-kofu.co.jp/)|
|山梨県|[FMふじやま](http://fujiyama776.jp/)|
|山梨県|[エフエム　ふじごこ](http://www.fm2255.jp/)|
|長野県|[いいだエフエム](http://www.iida.fm/)|
|長野県|[LCV FM](http://lcvfm769.jp/)|
|岐阜県|[FMPiPi](http://www.fmpipi.co.jp/)|
|岐阜県|[FMわっち](http://www.fm-watch.jp/)|
|岐阜県|[Hits FM](http://www.hidanet.ne.jp/~hitsfm/)|
|静岡県|[FM Haro！](http://www.fmharo.co.jp/)|
|静岡県|[FM IS](http://fmis.jp/)|
|静岡県|[g-sky76.5](http://www.gsky765.jp/)|
|静岡県|[富士山GOGOFM](http://www.863.fm/)|
|静岡県|[ボイスキュー](http://777fm.com/)|
|静岡県|[マリンパル](http://www.mrn-pal.com/)|
|静岡県|[FM-Hi！](http://www.fmhi.co.jp/)|
|静岡県|[Radio-f](http://radio-f.jp/index.html)|
|静岡県|[COAST－FM76.7MHｚ](http://www.coast-fm.com/)|
|愛知県|[エフエム　ななみ](http://www.clovernet.co.jp/nanami/)|
|愛知県|[United North](http://842fm.jp/)|
|愛知県|[RADIO SANQ](http://845.fm/)|
|愛知県|[i-wave](http://iwave765.com/)|
|三重県|[いなBee](http://fm861.com/)|
|三重県|[ＦＭなばり](http://www.advanscope.jp/fm/index.html)|
|滋賀県|[えふえむ草津](http://www.fm785.jp/)|
|京都府|[FMいかる](http://www.fmikaru.jp/)|
|京都府|[FMうじ](https://www.fmuji.com/)|
|京都府|[FMまいづる](http://775maizuru.jp)|
|大阪府|[FMちゃお](http://792.jp/)|
|大阪府|[うめだFM Be Happy!789](http://www.be-happy789.com/)|
|大阪府|[FM-HANAKO 82.4MHz](http://fmhanako.jp/)|
|兵庫県|[ハッピーエフエムいたみ](http://www.itami.fm/)|
|兵庫県|[ハミングFM宝塚](http://835.jp/)|
|兵庫県|[さくらFM](http://sakura-fm.co.jp/)|
|奈良県|[なら どっと FM](http://narafm.jp/)|
|奈良県|[エフエムハイホー](http://www.fm814.co.jp/)|
|奈良県|[FM五條](http://www.shousuien.or.jp/fm_gojo/)|
|和歌山県|[バナナエフエム](http://877.fm/)|
|岡山県|[レディオ モモ](http://www.fm790.co.jp/)|
|岡山県|[エフエムくらしき](http://www.fmkurashiki.com/)|
|広島県|[レディオBINGO](http://fm777.co.jp/pc/index.html)|
|広島県|[エフエムおのみち](http://www.fmo.co.jp/)|
|広島県|[ＦＭちゅーピー](http://chupea.fm/)|
|広島県|[FMはつかいち](http://www.761.jp/)|
|広島県|[FM東広島](http://fmhigashi.jp/)|
|山口県|[COME ON ! FM](http://www.c-fm.co.jp/index.php)|
|山口県|[しゅうなんFM](http://www.fms784.co.jp/index.php)|
|愛媛県|[FMラヂオバリバリ](http://www.baribari789.com/)|
|愛媛県|[FMがいや](http://www.gaiya769.jp/)|
|愛媛県|[Hello! NEW 新居浜 FM](http://www.heartnetwork.jp/)|
|福岡県|[DreamsFM](http://www.dreamsfm.co.jp/)|
|福岡県|[FM八女](http://www.fmyame.jp/)|
|佐賀県|[FMからつ](http://www.fmkaratsu.com/)|
|熊本県|[Kappa　FM](http://www.kappafm.com/)|
|熊本県|[FM791](http://fm791.jp/)|
|大分県|[ゆふいんラヂオ局](http://874.fm/)|
|大分県|[NOASFM](http://789.fm/)|