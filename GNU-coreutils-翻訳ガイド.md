# GNU coreutils 翻訳ガイド

> [!WARNING]
> この文書は書きかけです。

GNU coreutils の翻訳方法は他のソフトウェアの翻訳方法とは異なります。

## GNU coreutils の man ファイル生成方法

GNU coreutils の man ファイルは、他のソフトウェアに付属の man ファイルとは異なり、あらかじめ別途用意されているファイルではありません。GNU coreutils が提供する各プログラム (cat だとか、chown だとか) のヘルプメッセージ (--help で表示されるもの) を help2man というプログラムを使って man 形式のファイルにしています。さらに正確に言うと、coreutils.info というファイルが大元のファイルです。そのファイルを変換することで最終的に man ファイルが生成されます。従って、coreutils.info ファイルを訳し、そこから日本語マニュアルを生成するのが本来のやり方とは言えます。

しかし、Linux 関連のマニュアル翻訳は、Translation Project https://translationproject.org/html/welcome.html というグループがあり、こちらで種々の翻訳作業を行っています。 coreutils に関しても、coreutils のメッセージカタログをベースに翻訳を行っています。従って、翻訳作業は Translation Project 側で行うことが全体として一番作業が少なくて済みます。

linuxjm では、Web ページに日本語訳を掲載したり、日本語マニュアルをパッケージングして配布することが作業の大半となります。

なお、translation project における coreutils メッセージカタログの翻訳については、 linuxjm プロジェクト範囲外ですので、詳細は translation project 側での情報を参照してください。

## linuxjm での作業

linuxjm としての作業はおおよそ以下のようになります。

help2man の準備
poファイルの入手と必要であればマニュアルの補訳
coreutils ソースのダウンロードとコンパイル
パッケージング

### help2man の準備

coreutils の日本語マニュアルを生成するには、help2man というプログラムが必要です。このプログラムは各ディストリビューションに含まれていますし、coreutils パッケージにも含まれています。ディストリビューションに含まれているもの、coreutils バージョン 9.11 までに含まれているものは、大多数がバージョン 1.49.3 です。coreutils バージョン 9.12 には バージョン 1.50.1 の help2man が含まれています。しかし、これらのバージョンは日本語マニュアルを生成するためには<strong>使えません</strong>。英語以外の言語の処理に問題があり、正しい結果が生成されません。

そこで、linuxjm では修正した help2man をバージョン 1.49.3B として提供しています。まずは、linuxjm の github からこのバージョンをダウンロードしてください。そして、configure を実行してコンパイル、インストールしてください。インストール先は既定値の /usr/local/ 配下にしてください。これは、2026/11 現在の Makefile の一部で、help2man が /usr/local/bin/ にあることを前提にしているからです。

## poファイルの入手と修正

translation project で翻訳されている最新版のメッセージカタログファイルをダウンロードします。そのファイルは、https://translationproject.org/domain/coreutils.html からダウンロードできます。
次に、ダウンロードした po ファイルを点検します。fuzzy になっているものや未訳の部分があるかを確認します。もしもあった場合、修正して、Translation Project 側に結果を戻します。

### GNU_coreutils ディレクトリでの作業

#### ソースの入手と展開

coreutils 日本語マニュアルの生成は、GNU_coreutils ディレクトリ直下にある、Makefile でほとんどの作業が行えます。

まず、ダウンロードした、translation project からの(必要に応じて修正した) ja.po ファイルを coreutils にある ja.po ディレクトリにコピーします。この時、ファイル名の末尾に、翻訳対象 coreutils のバージョン番号 (たとえば 9.12) を付加します。さらに、help2man.ja/translate.txt ファイルの中に書いてある日付と coreutils のバージョンを修正します。

次に、Makefile の 2行目にある翻訳対象 coreutils のバージョン番号を指定します。そして、make を実行すると、coreutlis の指定バージョンのダウンロード、コンパイル、help2man を使った日本語マニュアルの作成を一気に行えます。

生成されたマニュアルは、help2man.jp 配下に格納されています。 と draft ディレクトリ配下に格納されます。

#### 翻訳結果の修正

基本的に、translation project から入手した ja.po が最新版であれば、修正する点はありません。念のため、help2man.ja 配下に生成されたマニュアルを man -l コマンドなどで確認します。問題があれば、ja.po 配下にある ja.po.バージョン ファイルを修正します。

以下は旧バージョンの一部です。

## 翻訳の手順

GNU coreutils のマニュアルは `help2man` を使って生成されています。
翻訳は以下の 2 つの組み合わせで生成されています。

- GNU coreutils のコマンドの `--help` の出力
- `help2man.ja/*.x` 以下のファイル

### 翻訳を始める前に

`make` を実行すると `GNU coreutils` のソースが `source` 以下に展開され、
man page の自動生成の環境が整います。

``` console
$ cd <JM repo top>
$ cd manual/GNU_coreutils
$ make
```

補足事項

- 最初は `coreutils-*.tar.xz`
  を取得して、プログラムの生成も行うので、時間がかかります。
- `make clean` で `help2man.ja/*.1` を削除できます。
- トップディレクトリで `make install` を実行すると、 `help2man.ja/*.1`
  が `draft/man1` にコピーされる。

### 翻訳作業

`source/po/ja.po` と `help2man.ja/*.x` を編集して翻訳を行います。
ファイルの詳細は `下記 <coreutils-files>` を参照のこと。

これらのファイルに変更を加えた場合、 `make` を実行すると、
対応するページが `help2man.ja/*.1` に生成されます。
生成されたファイルを確認しながら、翻訳作業を繰り返します。

### 翻訳校正

> [!WARNING]
> 暫定ルールです。方法が定まってきたらここに反映しましょう。

以下をメーリングリストに投稿します。

- 生成された manpage
- 対応する `*.x` ファイル
- coreutils の `ja.po` を変更した場合は `ja.po` の差分

## ファイルの説明

### coreutils の ja.po

コマンドの `--help` 出力は GNU coreutils の配布物の `po/ja.po` を元に
作成されており、この `ja.po` は [Translation
Project](http://translationproject.org/team/ja.html) で
管理されています。

変更が必要な場合は上記で展開された `source/po/ja.po` を編集します。
変更後に上記の `make` を実行すると、 `help2man.ja/` 以下に `*.1`
が生成されます。

変更を行った場合は、編集した `source/po/ja.po` を
`ja.po/ja.po.<VERSION>` にコピーしておきます。 すでに
`ja.po/ja.po.<VERSION>` が存在している場合は、 「翻訳を始める前に」の
`make` の中で、 `source/po/ja.po` は `ja.po/ja.po.<VERSION>`
へのシンボリックリンク になっているため、上記のコピーは不要です。

> [!NOTE]
> なお、 `ja.po` に変更を行った場合は、基本的に
> [Translation Project](http://translationproject.org/team/ja.html)
> に反映するのが筋だと思います。これにより、次回以降の GNU coreutils
> のリリースに変更が反映されます。
> ただし、今のリリースバージョンへの反映はできないため、 JM リポジトリで
> `ja.po/ja.po.<VERSION>` を管理するのは 一定程度意味があると思われる。

### help2man.ja/\*.x

`help2man.ja/\*.x` は help2man が生成する man page に組み込まれます。

`help2man.ja` の翻訳では、 原文は roff の場合と同じく `.\"O`
でコメントアウトするものとします。

すでにファイルがある場合は、 `help2man.orig`
内の対応するファイルの内容が `help2man.ja` の方にも
反映されているかを確認すること。
