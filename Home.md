Welcome to the adjustfoil wiki!
（ぜんぜんよくわからないのですが。。。）cristappj様のadjustfoilを使いたいと思ったもののうまくいかず、なんやかややりまして、それっぽいものが私の環境でもできたのでメモしたく。

私の環境が、Ubuntu 14.04 (64)で、ホスト・x86-64 win7 のVirtualBox環境です。

D言語ということで、dmd を、debian用の物でdmdのHPからダウンロード、ubuntuソフトウェアセンターで開いて、ここからインストールしました。
dmd ; https://dlang.org/download.html

コンパイルやビルドやよく分かりません。が、下の方のブログを参考に動くようになりました。
D言語でHello would ; http://flyinghighagain.hatenablog.com/entry/2014/04/05/123158
.d プログラムを入れたディレクトリにプロンプトで入って。dmd adjustfoil で、実行形式ファイルが出来て。
のち、sudo make install で、他のディレクトリからもadjustfoil で起動しました。

（make は、いらないよとのメッセージでした...。...?）

