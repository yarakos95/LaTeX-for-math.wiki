# LaTeX の数式環境って種類が多い

$\rm\LaTeX$ で数式環境を使う理系大学生等は，amsmath パッケージを使っていながらもequation 環境かalign 環境しか使っていないのではないだろうか．最悪，align 環境だけで作成している学生もいるかもしれない．

しかし，amsmath パッケージやその他の数式環境をサポートするパッケージが提供する数式環境は様々ある．これらを一覧に比較しながらまとめておきたい．

本記事では，数式環境ごとの違いを比較しながら紹介したい．また，比較に重きを置いているので，具体的な使用方法は紹介しない．[具体的な使用方法は参考記事に譲る](#参考)．

関連記事として，拙文の以下記事も紹介しておきたい．

- [amsmath とmathtools のパッケージオプション - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/c1c33eb67953e291b466)
- [amsmath+mathtools と仲良くなろう - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/6362bf26828bfcfdb289)
- [行列環境のエトセトラをまとめる - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/d488d3b2f98f37354b8a)


# ○ こんなにもある数式環境

数式環境を提供するパッケージを紹介する．

- [amsmath.sty | CTAN](https://www.ctan.org/pkg/amsmath)
- [mathtools.sty | CTAN](https://www.ctan.org/pkg/mathtools)

mathtools パッケージはamsmath パッケージの拡張パッケージとなっており，mathtools を読み込めばamsmath を自動的に読み込むようになっている．しかし，パッケージは明示的に読み込んでおこう，

```tex
\usepackage{amsmath}
\usepackage{mathtools}
```

これらがサポートする数式環境は以下のとおりであり，20種類以上存在する．

## ■ amsmath が提供する数式環境

- equation
- align
- alignat
- gather
- flalign
- multline（スペル注意）
- split
- cases

これらに付随して，split, cases 環境を除くすべてに`*` 付きの環境が提供されている．また，align, alignat, gather 環境には`-ed` 環境が提供されている．

## ■ mathtools が提供する数式環境

- cases\*
- multlined（スペル注意）
- dcases, dcases\*
- rcases, rcases\*
- drcases, drcases\*

amsmath, mathtools 以外のパッケージで提供される数式環境もある．これらのみには留まらないことにも注意しておこう．[^additionalmathtoolsenviron]


[^additionalmathtoolsenviron]: mathtools にはもう少しあるようだ．主要な数式環境としてはこの記事で網羅されていると思っているということと，あまり実用的に使われるような環境に感じ得なかったため，今回は紹介しない．気になる場合であればユーザガイドを参照してください．もちろんなのだが，行列環境に関してはまったく触れていない．新たに記事を作成したのでそちらを参照してほしい．

## ※ eqnarray 環境ﾄｶﾄｶ

amsmath パッケージを取り入れて数式を使うことはスタンダードであり，amsmath パッケージがサポートしていない数式環境を使うことはほとんどタブー扱いになっている．

代表的な例として，eqnarray 環境がある．[^eqnarray]
この環境の代替環境としてequation+split またはalign+split 環境を用いることが推奨されている．

[^eqnarray]: eqnarray 環境を使用すべきでないという文書を紹介しておきたい．[Avoid eqnarray! | Lars Madsen](http://tug.org/pracjourn/2006-4/madsen/madsen.pdf)

このeqnarray 環境の他にも，math 環境やdisplaymath 環境，`$$` で挟むような環境があるらしい．これらも使ってはいけない．[^texlatex]

[^texlatex]: $\rm\LaTeX$ が標準でサポートしている環境やPlain$\rm\TeX$ で使われる環境である．

<details><summary>**Use Math mode without AMS-LaTeX**（折りたたみ）</summary>
<div>

実はamsmath パッケージ無しにでも数式は十分に出力することが出来る．ただし，レイアウトの観点から避けた方が良いとされている．

![math-mode-withoutAMSmath-1.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/03ea041f-1fe3-7756-cd1e-8999568d90a9.png)

上の例で示した環境の中には，amsmath を利用しているときにでも利用できる環境がある．

- インラインモード : `$`~`$`
- ディスプレイモード : `\[`~`\]` (equation* 環境に置き直されている)
- 式番号付きのディスプレイモード : equation 環境


</div>
</details>


# ○ 数式環境の比較

多くの環境があるので，ここでは以下のような観点で比較しておきたい．

- [式番号の有無](#-式番号の有無)
- [独立 / 非独立](#-独立--非独立)
- [数式の配置](#-数式の配置)
- [アンパサンド「`&`」の役割](#-アンパサンドの役割)

<details><summary>**Use Math mode with AMS-LaTeX**（折りたたみ）</summary>
<div>

amsmath パッケージを使用すると利用することのできる数式環境のサンプルです．

![math-mode-amsmath-1.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/49a766e5-3e2e-a903-6c5a-720cce957a3e.png)

![math-mode-amsmath-2.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/f930d1c6-7029-551c-6729-a95eba4a614a.png)

![math-mode-amsmath-3.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/7e5be3cd-14d7-c631-4103-d0deae430ca3.png)

![math-mode-amsmath-4.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/c296db1e-728f-1000-8875-0e155b875c2f.png)

数式環境の組み合わせによってはさまざまな数式を表現することが出来る．例としていくつかを挙げておいた．しかし，cases 環境をaligned(at) 環境で表現するのはあまりお薦めしない．

</div>
</details>

## ■ 式番号の有無

amsmath パッケージでサポートされている`*` 付きの環境では式番号を付与しない環境となっている．

しかし，mathtools パッケージでは`showonlyrefs` オプションを用いることで参照している数式のみに式番号を付与し，それ以外には式番号を与えないようにすることが出来る．
したがって，`showonlyrefs` オプションを使用することを前提とすれば，`*` 付きの環境は使わずに済むということになる．

```tex
\mathtoolsset{showonlyrefs = true}    & or fault
```

もしも，`showonlyrefs` オプションを使わずに式番号を振り分けたい場合には，`*` 付き環境と`\notag` を使用すると良いだろう．`\notag` はamsmath パッケージから提供されている．[^notag]

[^notag]: 式番号を消すコマンドとして`\notag` のほかに`\nonumber` もある．これは$\rm\LaTeX$ が標準で提供しているコマンドのようである．



## ■ 独立 / 非独立

独立した数式環境か，数式環境内で使用する環境かの2種類がある．
分かりやすい例では，equation 環境では独立した数式環境として使われるが，split 環境は独立した数式環境内でしか使うことが出来ない．

以下のような環境は非独立な数式環境である．

- `-ed` 付きの環境（aligned, alignedat, gathered, multlined）
- split 環境
- 場合分けを行う環境（cases, cases\*, dcases, dcases\*, rcases, rcases\*, drcases, drcases\*）

ただし，場合分けを行う環境であるcases\*, dcases\*, rcases\*, drcases\* では式番号を付与しない環境ではないため注意が必要である．

表にすると以下のようになる．

| 独立した数式環境 |                  非独立な数式環境                  |
| :--------------: | :------------------------------------------------: |
|     equation     |                         -                          |
|      align       |                      aligned                       |
|     alignat      |                     alignedat                      |
|      gather      |                      gathered                      |
|     flalign      |                         -                          |
|     multline     |                     multlined                      |
|        -         |                       split                        |
|        -         | cases, cases\*, dcases, dcases\*, rcases, rcases\*, drcases, drcases\* |

split 環境はmultline 環境内では使用できない．

独立した数式環境と非独立な数式環境の両方にある環境は似た仕様になっている．

## ■ 数式の配置



|       環境名        | 簡易説明 | 詳細                                                                               |
| :-----------------: | :-------: | :--------------------------------------------------------------------------------- |
|      equation       | -        | 数式全体を一つのブロックとして中央揃え                                             |
|   align, aligned    | -        | 数式全体を一つのブロックとして中央揃え                                             |
| alignat, alignedat  | -        | 数式全体を一つのブロックとして中央揃え                                             |
|  gather, gathered   | 中央     | 改行ごとに中央揃え（複数の数式を羅列する際に推奨）                                 |
|       flalign       | 均等割付 | 数式の間の空白を最大の幅まで引き延ばし，数式番号の間に可能ならば十分な空白を入れる |
| multline, multlined | -        | 一行目は左揃え，最終行は右揃え，それ以外は中央揃え                                 |
|        split        | -        | 入れこまれる数式環境に依存する                                                     |
|      場合分け       | -        | 入れこまれる数式環境に依存する                                                     |

multline 環境は最終行のみに式番号が付与される．それ以外は各行に式番号が付与される．



## ■ アンパサンドの役割

複数の数式を表示させるための数式環境はいくつかある．これらのアンパサンド`&` の取り扱いがどのようになっているのか確認しておきたい．


|        環境         |                                            | 奇数番目のアンパサンド | 偶数番目のアンパサンド           |
| :-----------------: | :----------------------------------------- | :--------------------- | :------------------------------- |
|      equation       | アンパサンドの使用不可                     | -                      | -                                |
|   align, aligned    | -                                          | 整列                   | タブ（自動的にスペースが入る）   |
| alignat, alignedat  | 整列のためのアンパサンドの個数明示の必要有 | 整列                   | タブ（スペース指定の必要がある） |
|  gather, gathered   | アンパサンドの使用不可                     | -                      | -                                |
|       flalign       | -                                   | 整列                      | タブ（均等に割り付けるように自動的にスペースが入る）                                |
| multline, multlined | アンパサンドの使用不可                     | -                      | -                                |
|        split        | 1回のみ                                    | -                      | -                                |
|      場合分け       | 1回のみ                                    | -                      | -                                |


# ○ 長い数式の改行

split 環境では長い数式を改行させることが出来るが，括弧の対応関係が取れなかったり，改行位置を手動で調整する必要があったりする．

これが面倒に感じる場合は，自動改行することのできる環境を提供するパッケージがいくつかあるので，それを活用することを考えよう．

参照：[[自動改行]長い数式を折り返して表示させる3つの方法 - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/5d1bb5e50ffe53f8ba99)

# ○ 場合分け環境

場合分けの環境は数式環境内で使用する環境であり，`{` で複数の数式をまとめることが出来る．
これらの場合分けの環境には8種類ある．（cases, dcases, rcases, drcases, それぞれの`*` 付き環境）

`*` の有無は以下のような違いがある．

|場合分け環境|アンパサンド`&` 以降|立体文字の挿入方法|
|:--:|:--|:--|
|`*` **無し**|数式環境のまま|`\text`|
|`*` **付き**|本文中の通常立体文字|そのまま挿入可能|

いずれの場合で立体文字を挿入していても，`$` を用いて数式をインラインモードで挿入することが出来る．
条件として加える部分に数式と文章のどちらが多いかによって使い分けると良いだろう．

- **cases 環境の例**

これは，dcases, rcases, drcases 環境であっても同様の構文となる．

```cases.tex
\begin{equation}
f(x)=
    \begin{cases}
        2x+3    &   \text{$x>1$のとき}\\
        x^2+4   &   \text{$0<x<1$のとき}
    \end{cases}
\end{equation}
```

- **cases\* 環境の例**

これは，dcases\*, rcases\*, drcases\* 環境であっても同様の構文となる．

```cases*.tex
\begin{equation}
f(x)=
    \begin{cases*}
        2x+3    &   $x>1$のとき\\   % "&"以降は数式環境ではない
        x^2+4   &   $0<x<1$のとき
    \end{cases*}
\end{equation}
```

## ■ 拡張された場合分け環境

mathtools パッケージでは，dcases, rcases, drcases 環境が提供されている．cases 環境との違いを示しておこう．

|       環境       | 数式のスタイル  | 括弧の位置 |
| :--------------: | :-------------: | :--------: |
|  cases, cases\*  |  `\textstyle`   |    { ひだり    |
| dcases, dcases\* | `\displaystyle` |    { ひだり    |
| rcases, rcases\* | `\textstyle` |    みぎ }    |
| drcases, drcases\* | `\displaystyle` |    みぎ }   |

したがって，cases 環境では`\frac` などの背の高い数式を用いたときに，文中で数式を表示させるのと同様に背の低い数式が出力される．明示的に`\displaystyle` を挿入することで変更することが出来るが，dcases, drcases 環境を利用してしまった方が容易だろう．


# 参考

- 数式サンプル
  - [amsmathの数式環境まとめ - Qiita](https://qiita.com/t_kemmochi/items/a4c390b4967b13f3afb7)
  - [複数行の数式 - 情報系学習サイト](https://shabonlearning.com/LaTeX/align.html)
  - [LaTeX/amsmathによる数式環境を見本付きで | tm23forest.com](https://tm23forest.com/contents/latex-amsmath-guide-with-svg-outputexample)
- 関連記事
  - [amsmath とmathtools のパッケージオプション - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/c1c33eb67953e291b466)
  - [amsmath+mathtools と仲良くなろう - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/6362bf26828bfcfdb289)
  - [行列環境のエトセトラをまとめる - Qiita](https://qiita.com/Yarakashi_Kikohshi/items/d488d3b2f98f37354b8a)
  - [数式モードのスタイルやフォント - Qiita](https://qiita.com/Yarakashi_Kikohshi/private/60702a8eab1445f76e9e)
- パッケージガイド
  - [User’s Guide for the amsmath Package (Version 2.1)](http://texdoc.net/texmf-dist/doc/latex-dev/amsmath/amsldoc.pdf) [pdf]
  - [amsmathパッケージユーザガイド ( Version 2.1 )](https://www.latex-project.org/help/documentation/amsldoc_jpn.pdf) [pdf]
  - [The mathtools package](https://ftp.kddilabs.jp/CTAN/macros/latex/contrib/mathtools/mathtools.pdf) [pdf]



# 余談

$\rm\LaTeX$ で使用できる数式環境が意外とある．
簡単にできる環境があるのにムリヤリ実現したい見た目にしようと思えば出来たりする．簡単に実現可能な環境があるのなら活用していく方がよい．

やっぱりパッケージガイドは読んでおいた方が良い．amsmath パッケージのユーザガイドは日本語版があるので，ぜひチラチラと見ておいても損はないだろう．tips でほしいところだけつまみ食いしているだけでも十分に扱うことが出来るけれど．

具体的な数式を羅列しながら紹介する記事は多数あるけれど，実際に数式を打っているときにそれを思い出すかというと怪しい．また，比較している記事も見つけることが出来なかった．
多くあるものはなるべくまとめてカテゴライズしておいた方が覚えやすい上に理解しやすい．
そのような意味では意義のある記事が書けていると思っている．

# 追記

- 2020/08/13 : 場合分けの環境に関して不備があったので訂正しました．その他，軽微修正．
- 2020/08/15 : 「[eqnarray 環境ﾄｶﾄｶ](#-eqnarray-環境ﾄｶﾄｶ)」にAMS-$\rm\LaTeX$ を用いずに数式モードを使用するとどのようになるかのサンプル画像を折りたたみにて追加しました．
- 2020/08/21 : **[ 訂正 ]** cases\* 環境についてamsmath にサポートされていると掲載していましたが，正しくはmathtools にサポートされている環境でした．また，amsmath のみを用いて数式環境を用いたサンプル画像を折りたたみにて追加しました．
