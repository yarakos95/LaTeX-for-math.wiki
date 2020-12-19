# Expert use

**3.6.1 Expert use**

Within the starred version of `\DeclarePairedDelimiter` and `\DeclarePairedDelimiterX` we make a few changes such that the auto scaled \left and \right fences behave as opening and closing fences, i.e. sin(x) vs. sin(x) (the later made via $\sin\left(x\right)$), notice the gap between "sin" and "(". In some special cases it may be useful to be able to tinker with the behavior.

スター付きバージョンの `\DeclarePairedDelimiter`および` \DeclarePairedDelimiterX`内で，自動スケーリングされた\leftおよび\rightフェンスが開閉フェンスとして動作するようにいくつかの変更を行います．つまり，sin（x）とsin(x)(後で$ \sin \left( x \right) $)を使用して作成した場合，"sin"と"("の間のギャップに注意してください．特殊なケースでは，動作をいじくり回せると便利な場合があります．

```tex
\reDeclarePairedDelimiterInnerWrapper{<macro name>}{<star or nostarnonscaled or nostarscaled>}{<code>}
```

Internally several macros are created, including three call backs that take care of the formatting. There is one internal macro for the starred version, labeled star, the other two are labeled nostarnonscaled and nostarscaled. Within hcodei, #1 will be replaced by the (scaled) left fence, #3 the corresponding (scaled) right fence, and #2 the stuff in between. For example, here is how one might turn the content into `\mathinner`:

内部的には，フォーマットを処理する3つのコールバックを含む，いくつかのマクロが作成されます． スター付きバージョンには1つの内部マクロがあり，ラベルはstarで，他の2つはnostarnonscaledおよびnostarscaledです． hcodei内では，#1は（スケーリングされた）左のフェンスに，#3は対応する（スケーリングされた）右のフェンスに，#2はその間のものに置き換えられます． たとえば，コンテンツを `\mathinner`に変換する方法は次のとおりです．

```tex
\DeclarePairedDelimiter\abs\lvert\rvert
\reDeclarePairedDelimiterInnerWrapper\abs{star}{#1#2#3}
\reDeclarePairedDelimiterInnerWrapper\abs{nostarnonscaled}{\mathinner{#1#2#3}}
\reDeclarePairedDelimiterInnerWrapper\abs{nostarscaled}{\mathinner{#1#2#3}}
```

The default values for the call backs corresponds to

コールバックのデフォルト値は，

```tex
star: \mathopen{}\mathclose\bgroup #1#2\aftergroup\egroup #3
nostarnonscaled: \mathopen#1#2\mathclose#3
nostarscaled: \mathopen{#1}#2\mathclose{#3}
```


The two nostar... versions look the same, but they are not. In most (math) fonts, the first item in this list will be different from the rest (the superscript sits higher).

2つのnostar ...バージョンは同じに見えますが，同じではありません． ほとんどの（数学）フォントでは，このリストの最初の項目は他のものとは異なります（上付き文字は上に位置します）．

```tex
\mathclose{\rvert}^2\mathclose\rvert^2\rvert^2
```

**Breaking change:**
Prior to May 2017, we used two wrappers, the other named nostar. As ofMay 2017 nostar has been split into nostarnonscaled and nostarscaled and nostar alone is no longer supported (will give an error).

**重大な変更：**
2017年5月以前は，nostarという名前の2つのラッパーを使用していました． 2017年5月の時点で，nostarはnostarnonscaledとnostarscaledに分割され，nostarのみはサポートされなくなりました（エラーが発生します）．

**Note:** Since we are using macros to add the `\left` ...`\right` constructions around some body, it is (in principle) possible to make such a construction breakable across lines, even breakable within an align construction. Currently, this can only be applied to macrosmade using `\DeclarePairedDelimiter` and not macros made using `\DeclarePairedDelimiterX` or `\DeclarePairedDelimiterXPP` as the contents is typeset inside a group (to limit `\delimsize` ) and thus hide any `&` or `\\` from align and align breaks down.

**注:** マクロを使用して本体の周りに `\left` ...` \right`構造を追加しているため，（基本的に）そのような構造を行間で分割可能にしたり，整列構造内で分割したりすることも可能です． 現在，これは， `\DeclarePairedDelimiter`を使用して作成されたマクロにのみ適用でき，` \DeclarePairedDelimiterX`または `\DeclarePairedDelimiterXPP`を使用して作成されたマクロには適用できません． alignからの `または` \\`とalignは機能しません．

When `\DeclarePairedDelimiter` is used, Sebastien Gouezel has provided the following example

`\DeclarePairedDelimiter`が使用されると，Sebastien Gouezelは次の例を提供しました

```tex
\newcommand\MTkillspecial[1]{% helper macro
\bgroup
\catcode‘\&=9
\let\\\relax%
\scantokens{#1}%
\egroup
}
\DeclarePairedDelimiter\abs\lvert\rvert
\reDeclarePairedDelimiterInnerWrapper\abs{star}{
\mathopen{#1\vphantom{\MTkillspecial{#2}}\kern-\nulldelimiterspace\right.}
#2
\mathclose{\left.\kern-\nulldelimiterspace\vphantom{\MTkillspecial{#2}}#3}}
```

Then this example works just fine:

次に，この例はうまく機能します：

```tex
\begin{align*}
f(a) &=
\!\begin{aligned}[t]
\abs*{ & \frac{1}{2}+\cdots \\
& \dots+\frac{1}{2} }
\end{aligned}
\end{align*}
```


















