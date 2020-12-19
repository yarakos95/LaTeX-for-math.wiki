# テンソル書きたい

tensor パッケージを使おう．

[tensor.sty | CTAN](https://www.ctan.org/pkg/tensor)

- 上付き添え字と下付き添え字をずらす
- 左側にも添え字を付与できる

# ○ 使い方

- `\indices`, `\indices*` : 右側添え字
- `\tensor`, `\tensor*` : テンソル表記
- `\nuclide` : 化学元素

`*` 付きコマンドは添え字を詰めることが出来る．

## ■ 右側添え字

右側に添え字を付与する．

```tex
\indices{<右側添え字>}
```

**例 :**

```tex
M\indices{^a_b^{cd}_e}
```

![tensor-indices.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/a0cc0335-b52f-4e2f-13c7-7737664ee187.png)

また，このコマンドは前の記号のサイズから反映されて添え字の高さを自動的に変更することが出来るようだ．




## ■ テンソル表記

テンソルを表記するときに利用したい．

```tex
\tensor[<左側添え字>]{<テンソル>}{<右側添え字>}
```

**例 :**


```tex
\tensor[^a_b^c_d]{T}{^e_f^g_h}
```

![tensor-tensor.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/7de28b38-f7a4-f641-85ee-667d5a7a50f5.png)

### ☆ `*` を付ける

`*` を付けない場合には以下のようになる．

```tex
M\indices{^a_{bcd}^{ef}_g}
\tensor[^a_{bc}^d_{efg}]{T}{^{hi}_j^{klm}_n}
```

![tensor-indices-tensor.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/48994d4e-b027-114e-19f0-8a7a06e526f1.png)


`*` を付けると添え字が詰まる．

```tex
M\indices*{^a_{bcd}^{ef}_g}
\tensor*[^a_{bc}^d_{efg}]{T}{^{hi}_j^{klm}_n}
```

![tensor-star.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/c25f9a29-8c61-4090-8c17-87a6d93ac6c4.png)


また，添え字に`*` を付けると以下のようになる．

```tex
M\indices*{*^a_{bcd}^{ef}_g}
\tensor*[*^a_{bc}^d_{efg}]{T}{*^{hi}_j^{klm}_n}
```

![tensor-star-star.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/e1f94909-a9bd-2458-1c8d-1603de99136e.png)


### ☆ ! Double superscript / subscript.

テンソルに名前を付与する際に，以下のようにすることがあるだろう．しかし，この場合にはエラーが発生する．

```tex
M_0 \indices{^a_b^{cd}_e}
\tensor[^a_b^c_d]{T_1}{^e_f^g_h}
```

**Example of Error :**
下付き添え字が二重になっているために起こるエラーのようだ．

```
! Double subscript.
\tnsr@Fin ->^{\the \tnsr@Sps }_
                               {\the \tnsr@Sbs }
```

これを回避するためには，`()` を付ける．

```tex
(M_0) \indices{^a_b^{cd}_e}
\tensor[^a_b^c_d]{(T_1)}{^e_f^g_h}
```

![tensor-paren.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/aaa307a8-a07b-34fc-af8e-1dcebf396053.png)

## ■ ブランクに記号を挿入する

```tex
\renewcommand\indexmarker{<ブランクに入れる記号>}
```

**例 :**


```tex
\renewcommand\indexmarker{\cdot}
\tensor[^a_b^c_d]{T}{^e_f^g_h}
```

![tensor-indexmarker.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/cb918f20-9a7e-1800-01e6-b3585967e088.png)

## ■ 化学元素記号

化学元素記号も出せる．[^???]

[^???]: テンソルと化学元素を同時に使う人がいるのか分からない．

```tex
\nuclide[<mass No.>][<atomic No.>]{<symbol>}
```

**例 :**

```tex
\nuclide[14][12]{C}
```

![tensor-atom-symbol.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/590705/80a82f35-5b5d-f15b-d820-db8e6ac1dad1.png)

# 余談

テンソル表記に使うコマンドは`\indices` と`\tensor` のどちらが良いのだろう．
左側に添え字を付与しない場合であれば，どちらであっても同じ結果を得る．