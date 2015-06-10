_このページは、もともと内部向けに編集を始めたもののため、わかりにくい部分が存在するかもしれません。わかりにくい部分がなくなるように少しずつ更新予定です。_

## BiT RNA-seq WFのテスト実行手順

### 事前準備

**１）テストデータをGalaxy環境にコピー**  
* 例
    * [ここ](http://q-brain.riken.jp/vm/)から ***Galaxy workflow test data***をダウンロードします。
    *  /usr/local/galaxy 以下に展開します。展開するとgalaxy_test_data というディレクトリを作られ、そこにテストデータがはいっています。  

**２）import_dataに１でコピーしたデータがあるディレクトリのシンボリックリンクを作成**  
* 例
    *  /usr/local/galaxy/import_data というディレクトリの中に１でコピーしたデータへのシンボリックリンク  
    * ln -s /usr/local/galaxy/galaxy_test_data /usr/local/galaxy/import_data/  

* Tips
    * DataLibraryはシンボリックリンクの場合、ディレクトリごとの指定しかできない。
    * アダプター配列やリファレンス配列(.fasta)をfastqと一緒のディレクトリに置かない方がよい。
    * 理由
        * 前提として各ファイルはDataTypeを登録する必要がある
        * fastqは「fastqsanger」を指定しないとツール側が読み込んでくれないので、GUIで選択できなくなる。
        * DataLibraryはAutoでDataTypeを判別してくれる機能があるが、fastqは一律「fastq」になってしまう。
        * インポートの際に"fastqsanger"を指定すると配下のファイルすべてを同一のDataTypeとみなして登録してくれる。  

**３）Galaxyにadminユーザーを登録する（省略）**  
* 例
    * /usr/local/galaxy/galaxy-dist/universe_wsgi.ini の中の admin_usersを編集する。その後galaxyを再起動  

**４）ログイン ※管理用ユーザーと実行ユーザーを兼ねるという想定です**  
**５）上部メニュー＞User＞API Keys を選択し、API_KEYを作成する**  
**６）DataLibraryにテストデータを登録する**  
  準備-1 Admin(ページ上部)＞Manage Data libraries(左ペイン)＞画面右上の"Create new data library"を押す  
  準備-2 必要な項目を埋めて "Create" を押す  
  準備-3 画面遷移後の右上にある Add datasetsを押す  
  ここから先は、この部分のしたに、画面例があるので、それと対応づいている    
  ① 一番上にある Upload option: から Upload directory of files を選択  
  ② 必要に応じてFile Foremat(DataType)を設定。**配下のファイルすべてに適用されるので注意**。  
  ③ Server Directory の選択を開き、シンボリックリンクをはったDirを指定  
  ④ 重要！Copy data into Galaxy?の項目は、必ず**Link to without copying...**を選択する(デフォルトはCopy files into Galaxyが選ばれている)  
  ⑤ Upload to library ボタンを押して、実行  

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest01.png)

ディレクトリの中に複数の形式のデータがある場合には、ファイルごとにメニューがだせるので、正しい形式、たとえばfasta形式はfasta形式にする。  
また、fastqcsangerとfastqsangerなど、似たような名前も多いので注意する。（特に長い名前のものに注意したほうがよい）

**７）テストデータをヒストリーにインポートする**  

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest02.png)

**８）published WFをインポートする**  
上部メニュー＞Shared Data＞Published Workflows 画面から、１つずつセレクトボックスで"import"を実行

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest03.png)

###[TEST01] WFその1を実行する
* Sailfish WF:FastqMcf_QC_Sailfish (imported from API)  
* eXpress WF:FastqMcf_QC_Bowtie2_eXpress (imported from API)  

① "Quartz.fa"を選択  
② "_div100_1.fasta"をマルチ選択  
③ "_div100_2.fasta"をマルチ選択  
！：必要に応じてindexを選択（テスト時はデフォルトのままで良い）  
④ 実行

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest04.png)

**[TEST01期待値]**
* ヒストリーのすべてのJobが成功（背景が緑色）であること

###[TEST02] 実体ファイルパス取得ツールを実行する
① 左ペインのカテゴリ「BiT Tools」から以下を選択する  
* GetDatasetDatPath    

② Copy and Paste your API_KEY... のテキストボックスに、事前準備で作成したAPI_KEYをペーストする  

③ ヒストリー名を入力する

④ sailfishかexpressを選択する

⑤ 実行

**[TEST02期待値]**
* ヒストリーの該当するJobが成功（背景が緑色）であること
* テスト実行後のJobの、目玉マーク「データを表示」をクリックすると、4サンプルのファイル絶対パスが記述されたテーブルが中央ペインに表示されること
* "History Name" カラムが、テストを実行しているヒストリーの名前と一致していること

###[TEST03] WFその2を実行する
* Sailfish WF:SailfishOutput_Merge_edgeR_AddSymbol (imported from API)  
* eXpress WF:eXpressOutput_Merge_edgeR_AddSymbol (imported from API)  

① TEST02で実行したJobの結果ファイルを選択する  
② 「AddHeaderForEdgeR」のツールタイトルをクリックし、以下を入力  
* 「input groupID」に、カンマ区切りで任意のグループ名を2つ指定する
* 「replication count」に「2」を入力する

③ 実行

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest05.png)

**[TEST03期待値]**
* ヒストリーのJobがすべて成功（背景が緑色）であること
* テスト実行後の「JoinRefseqMouseGeneSymbol」Jobの、目玉マーク「データを表示」をクリックすると、画像のようにDEGの結果が中央ペインに表示されること
* 図の①に示したSYMBOLに、gene symbolとのアノテーション結果が正常にマージされていること
* 図の②に示した「JoinRefseqMouseGeneSymbol」Job結果メニューから、中央ペインの結果がtablur形式でローカルにDLできること

![画像の説明](https://github.com/myoshimura080822/bit_galaxy_manual/wiki/images/galaxy_howtotest06.png)