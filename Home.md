## BiT RNA-seq WFのテスト実行手順

１）テストデータをGalaxy環境にコピー

２）import_dataにディレクトリのシンボリックリンクを作成

* Tips
    * DataLibraryはシンボリックリンクの場合、ディレクトリごとの指定しかできない。
    * 前提として各ファイルはDataTypeを登録する必要がある
        * fastqは「fastqsanger」を指定しないとツール側が読み込んでくれないので、GUIで選択できなくなる。
        * DataLibraryはAutoでDataTypeを判別してくれる機能がある。しかしfastqはAutoだと「fastq」になってしまう。
    * 数が多い場合、上記の理由からアダプター配列やリファレンス配列(.fasta)をfastqと一緒のディレクトリに置かない方がよい。

３）Galaxyにadminユーザーを登録する（省略）

４）ログイン ※管理用ユーザーと実行ユーザーを兼ねるという想定です

５）上部メニュー＞User＞API Keys を選択し、API_KEYを作成する

６）DataLibraryにテストデータを登録する

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest01.png)

７）テストデータをヒストリーにインポートする

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest02.png)

８）published WFをインポートする

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest03.png)

９）WFその1を実行する

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest04.png)

１０）実体ファイルのパス取得ツールを実行する

１１）WFその2を実行する

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest05.png)
