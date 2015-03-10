## BiT RNA-seq WFのテスト実行手順

### １）テストデータをGalaxy環境にコピー

### ２）import_dataにディレクトリのシンボリックリンクを作成  
* Tips
    * DataLibraryはシンボリックリンクの場合、ディレクトリごとの指定しかできない。
    * アダプター配列やリファレンス配列(.fasta)をfastqと一緒のディレクトリに置かない方がよい。
    * 理由
        * 前提として各ファイルはDataTypeを登録する必要がある
        * fastqは「fastqsanger」を指定しないとツール側が読み込んでくれないので、GUIで選択できなくなる。
        * DataLibraryはAutoでDataTypeを判別してくれる機能があるが、fastqは一律「fastq」になってしまう。
        * インポートの際に"fastqsanger"を指定すると配下のファイルすべてを同一のDataTypeとみなして登録してくれる。

### ３）Galaxyにadminユーザーを登録する（省略）

### ４）ログイン ※管理用ユーザーと実行ユーザーを兼ねるという想定です

### ５）上部メニュー＞User＞API Keys を選択し、API_KEYを作成する

### ６）DataLibraryにテストデータを登録する  
  ① Upload directory of files を選択  
  ② 必要に応じてFile Foremat(DataType)を設定。配下のファイルすべてに適用されるので注意。  
  ③ シンボリックリンクをはったDirを指定  
  ④ 重要！必ず**Link to withput copying...**を選択する  
  ⑤ 実行  

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest01.png)

### ７）テストデータをヒストリーにインポートする

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest02.png)

### ８）published WFをインポートする  
上部メニュー＞Shared Data＞Published Workflows
![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest03.png)

９）WFその1を実行する

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest04.png)

１０）実体ファイルのパス取得ツールを実行する

１１）WFその2を実行する

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest05.png)