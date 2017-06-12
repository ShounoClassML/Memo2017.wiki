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

  * ssh コピーでURLをコピーしてますか？ https コピーだと落ちてきません

    ``git remote -v`` とかで， ssh 経由でダウンロードしているかをまず調べましょう

    ``origin git@github.com:ShounoClassML/...`` という感じであれば， ssh でダウンロードしています．

    ``origin https://github.com/ShounoClassML/...`` とかであれば https でダウンロードしているので， たぶん，別のディレクトリ掘って新しくクローンし直したほうが早そうです．

    それでも駄目なら ssh 接続を確認してください． ``ssh -T git@github.com`` とやって接続を直接確かめてください．

    鍵が設定されていれば，　``Hi (アカウント名)! You've successfully authenticated, but...`` とかいう軽いノリの自動返信がかえってきます．

    上手く設定されていないと ``Permission denied(publickey)`` というそっけない返事が帰ってくるので，この場合は鍵の登録をやり直してください．
 
* push がうまくできない

  * 

