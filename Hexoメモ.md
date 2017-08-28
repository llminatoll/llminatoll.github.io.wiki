## 記事を消す時、リネームする時

まず普通にmasterブランチで `source/_posts`内の記事ファイル（.md）を消すなりリネームするなりする。

そのあと

```
hexo clean
hexo generate
```

で、git pushして完了。

参考：
https://azriton.github.io/2017/01/09/Hexo%E3%81%AE%E6%8A%95%E7%A8%BF%E8%A8%98%E4%BA%8BURL%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B/

## RSS対応する方法
```
npm update
npm install hexo-generator-feed
```
ちゃんとRSSが吐き出されるようになったか見てみる。
```
hexo generate
hexo server
```
ローカルで確認してみる。
http://localhost:4000/atom.xml
ちゃんとRSSの中身が表示されてたら、git pushで完了。

参考：
http://qiita.com/f_prg/items/c5a465c79a9980b98495

## OGP
テーマの中の_config.ymlに書けばOK
https://hexo.io/docs/helpers.html#open-graph

## 記事にタグを関連づけたい
https://i.gyazo.com/68d539251311fd7ce7843ab9bf66dae9.png