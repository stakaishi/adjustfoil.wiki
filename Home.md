Welcome to the adjustfoil wiki!<br>
（ぜんぜんよくわからないのですが。。。) [cristappj様のadjustfoil](https://github.com/cristappj/adjustfoil) を使いたいと思ったもののうまくいかず、なんやかややりまして、それっぽいものが私の環境でもできたのでメモしたく。<br><br>

私の環境が、Ubuntu 14.04 (64)で、ホスト・x86-64 win7 のVirtualBox環境です。<br><br>

D言語ということで、dmd を、debian用の物でdmdのHPからダウンロード、ubuntuソフトウェアセンターで開いて、そこからインストールしました。
dmd ; https://dlang.org/download.html <br><br>

コンパイルやビルドやよく分かりません。が、下の方のブログを参考に動くようになりました。<br>
D言語でHello would ; http://flyinghighagain.hatenablog.com/entry/2014/04/05/123158 <br>
.d プログラムを入れたディレクトリにプロンプトで入って。dmd adjustfoil で、実行形式ファイルが出来て。<br>
のち、sudo make install で、他のディレクトリに入ってからも、adjustfoil で起動できるようになりました。<br><br>

HOME直下のbinにあるためか、HOME直下につくったファイルにいれたためか、vi ~/.profileのほうで、PATH="$HOME/bin:$PATH"　で、パスが通ってまして？、とくにパスを通さなくちゃ等でつまずくことはありませんでした。。。

（make をプロンプトで打ったところ、makeは、いらないよとのメッセージでした...。...?）<br><br>

フォークさせてもらって、少しかえさせて頂きました、うまくいかなくて。。。（そのたびにdmd adjustfoil をやりました...。）<br><br>

なので、オリジナル座標txtにて、あらかじめ空白行を消すのと、座標表記開始前のナンバリングを消すのが必要になってます。<br><br>


![左が座標txtオリジナル、右が変換後です](https://scontent.xx.fbcdn.net/v/t1.0-9/13335717_1353846297964491_8177036913697214386_n.jpg?oh=ca18422f719f7329850c3f707f1b042d&oe=57CEBB8D)
左がオリジナル座標テキスト。右が変換後のテキストです。（ここは画像が小さいのですね。。どうやったら大きい画像をあげられるのだろう。。あ、画像引用のHTMLを打つのですね。そのうち...。）大サイズの画像をこちらに上げます。https://scontent.xx.fbcdn.net/v/t1.0-9/13335717_1353846297964491_8177036913697214386_n.jpg?oh=ca18422f719f7329850c3f707f1b042d&oe=57CEBB8D　<br><br>


テストはWORTMANN FX 049-915 AIRFOIL　。[UIUC Airfoil Data Siteさんから。](http://m-selig.ae.illinois.edu/ads/coord_database.html#F)です。オリジナル表記 0.0 - 1.0 ; 0.0 - 1.0 だとうまく変換できて。他はいくつかためしたところうまくいかず。ただランダムのような文字だけが出てしまうので、そこき気づくまでいくらかかかってしまいました。前記型だとうまくできそうだ、というところです。

