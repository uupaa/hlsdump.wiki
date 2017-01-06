
hlsdump は HLS ストリームをローカルにファイルとして保存し、再現するための開発者向けツールです。

- Live と VOD の両方のストリームに対応しています
- 上手く再生できないストリームを保存しておき、入念な調査や不具合の再現テストを実施することができます
- **著作権に配慮してご利用ください**

## 必要なソフトウェア

- node.js and npm
- WebModule
- Electron 

## 動作環境

Electron, node.js, Chrome で動作します。

Chrome ではブラウザの制限によりローカルにファイルを保存することができませんが、ストリームの動作確認ができます。

### Electron

コマンドラインから `$ npm run el` とタイプすることで Electron 用のフロントエンドが起動します。

playlist(playlist.m3u8) や media segment(*.ts) の保存と、 ts を dumux し作成した aac, mp4, pcm ファイルも作成します。

![](https://gyazo.com/d1f1537c06760cbabf48b18f26dd775d.png)

tsファイルは連番で作成されます。

[作成された連番のファイルの結合や抜き出しは ffmpeg をご利用ください](http://qiita.com/uupaa/items/c76c76cb149470bf89f2)。

### Node.js


コマンドラインから `$ node index.js --help` とタイプすることでヘルプを表示します。

```
    Usage:
        Dump(store hls files to local):
            node index.js [-h or --help]                # show help
                          [-v or --verbose]             # verbose mode
                          [-d or --dir <output-dir>]    # output dir
                          [-aac]                        # create aac files
                          [-mp4]                        # create mp4 files
                          [-pcm]                        # create pcm files
                          playlist.m3u8                 # dump target playlist eg: http://example.com/playlist.m3u8

        Server(reproduce hls file):
            node index.js [-s or --server]              # run hls server
                          [-p or --port <number>]       # port number. default 8888
                          [-t or --start-time <number>] # start time (sec). default 0.0
                          [-l or --live-loop]           # loop playback in live

    Example:
        node index.js https://devimages.apple.com.edgekey.net/streaming/examples/bipbop_4x3/bipbop_4x3_variant.m3u8

    See:
        https://github.com/uupaa/hlsdump/wiki/
```

`node index.js <playlist.m3u8>` で HLS ストリームをローカルに保存できます。ストリームの保存先は `-d <output-dir>` で指定します。

保存したストリームを再現するには、 `node index.js -s -p 8888` でサーバを起動し、ブラウザ 又は Electron で `http://localhost:8888/<ストリームを保存したディレクトリ>/playlist.m3u8` にアクセスします。

- `-t` で再生開始時間を指定できます
- `-l` でループ再生します。一度 playlist が 404 になった後でサーバ内部の再生時間がリセットされ、先頭(または -t で指定した時間)から再生が始まります

## Browser

コマンドラインから `$ npm run browser` とタイプすることで ブラウザを起動します。

ブラウザの制限により各種ファイルの保存はできません。 動作確認は Chrome で行っています。



