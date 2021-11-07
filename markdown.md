# vscodeの拡張
- Paste Image
- Markdown All In One


# 画像スクショ
- Paste Imageをインストール
  - https://zenn.dev/ktechb/articles/968ff79f8f9c46a26ee5
- 下記をsettingsに追加

    "pasteImage.namePrefix": "${currentFileNameWithoutExt}_",// デフォルトのファイル名の頭にmarkdown名をつける
    "pasteImage.path": "${currentFileDir}/img",//(markdownファイルのディレクトリ内)/img内に画像を保存
    "pasteImage.prefix":"./", //pathの調整
    "pasteImage.showFilePathConfirmInputBox":true,// ペースト時にファイル名を変更する
    "pasteImage.filePathConfirmInputBoxMode":"onlyName",

- 使い方
    1. 使いたい画像をスクショ(Cmd+Shift+5)
    2. 張りたい場所にCmd+alt+V
    3. 設定したフォルダに画像が保存され，そのパスへの参照が挿入される

![](./img/markdown_2021-11-07-17-00-56.png)


