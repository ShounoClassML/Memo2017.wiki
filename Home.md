2017 年度プログラミング言語実験の適当なメモ

# はまりそうな箇所

## git, github 関連
* ssh で鍵を作る際の pass phrase を入力してもコンソールに文字がでてきません．
  → そういうものです．　端末でパスワードを聞かれる場合は，キーボードを押しても文字はでません．でも表示されてないだけで入力はされています．

* github から clone しても落ちてこない

  * Proxy を設定していますか? していない場合は、Proxy を設定してください，IED はプライベートネットの内側にいるので proxy を使って越える必要があります。

    ```shell
    setenv http_proxy http://proxy.uec.ac.jp:8080
    setenv https_proxy http://proxy.uec.ac.jp:8080
    ```

    を行う必要があるみたいです．

  * ssh コピーでURLをコピーしてますか？ https コピーだと落ちてきません。
    ``git remote -v`` とかで， ssh 経由でダウンロードしているかをまず調べましょう

      * ``origin git@github.com:ShounoClassML/...`` という感じであれば， ssh でダウンロードしています．

      * ``origin https://github.com/ShounoClassML/...`` とかであれば https でダウンロードしているので， たぶん，別のディレクトリ掘って新しくクローンし直したほうが早そうです．

    それでも駄目なら ssh 接続を確認してください． ``ssh -T git@github.com`` とやって接続を直接確かめてください．
    鍵が設定されていれば，　``Hi (アカウント名)! You've successfully authenticated, but...`` とかいう軽いノリの自動返信がかえってきます．
    上手く設定されていないと ``Permission denied(publickey)`` というそっけない返事が帰ってくるので，この場合は鍵の登録をやり直してください．
 
* push がうまくできない

  * 作業しているディレクトリは正しいですか?  **現在作業しているディレクトリ** で ``git remote -v`` を行うことでで、github と紐づけられているか確認してください。正しく紐づけられていれば、上記のような ``origin git@github....`` という表示が得られるはずです。

  * public key が permission denied といって拒否される場合は、鍵の登録を ``ssh -T git@github.com`` で確認をしてください。登録が今使っている端末で設定されていれば、軽いノリの自動返信が返ってきます(上記参照)

  * github に push しようとしたら、fast-forward で push できないと言われる場合 ``![rejected] master->master(non-fast-foward)`` は、正しくは Non-Fast-Forward Push しないといけないのですが([ここらへん](http://linux.keicode.com/prog/git-resolve-non-fast-forward-push-problem.php)参照)、正直めんどうです。


    * この問題は、github 上でブランチがすでにあるのに、もう一度ブランチを切ってしまった場合などにおこります。
      なので、一つの解決方法としては、github 上にあるものをブランチまでを指定してcloneして、そこから作業始めればよいことになります。ブランチをしていするには
      ```git clone -b ブランチ名 コピーしたURL``` をすれば良いです。

    * もう一つの方法は、現在作業しているブランチ名をかえるか、github の方のブランチを消して、最初からやりなおす方法です。場合によっては、この方が楽かも知れません。この場合は github の branch ボタンをおして、コンフリクトしているブランチを消してしまう(ゴミ箱アイコンを押す) という操作をすると良いかもしれません。 もちろん自分の行った変更を反映したファイルはとっておくことは、重要です。

