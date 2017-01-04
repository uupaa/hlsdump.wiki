
hlsdump は HLS ストリームをローカルにファイルとして保存し、再現するための開発者向けツールです。

このツールは Video Player で上手く再生できないストリームを調査し改善するといった目的で利用できます。当然ではありますが、**著作権者に無断でコンテンツを保存するといった目的での利用は禁止します。**

利用には node.js, npm, WebModule, Electron のインストールと設定が必要です。Electron, node.js, Chrome で動作します。

## Electron

コマンドラインから `$ npm run el` をタイプすることで Electron 用のフロントエンドが起動します。

playlist(m3u8)やmedia segment(ts)ファイルの保存と、aac, mp4, pcm 化したファイルも同時に保存することができます。

![](https://gyazo.com/d1f1537c06760cbabf48b18f26dd775d.png)


## Node.js


コマンドラインから `$ node index.js --help` をタイプすることでヘルプを表示します。Electron と同様のオプションを利用できます。

```
    Usage:
        node index.js [-h or --help]
                      [-v or --verbose]
                      [-d output-dir]
                      [-aac]
                      [-mp4]
                      [-pcm]
                      playlist.m3u8      # http://example.com/playlist.m3u8

    Example:
        node index.js https://devimages.apple.com.edgekey.net/streaming/examples/bipbop_4x3/bipbop_4x3_variant.m3u8

    See:
        https://github.com/uupaa/hlsdump/wiki/
```

## Browser

コマンドラインから `$ npm run browser` をタイプすることで ブラウザが起動しフロントエンドページを表示します。

ブラウザの制限により各種ファイルの保存はできません。動作確認は Chrome で行っています。


