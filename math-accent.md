# アクセントのように文字を重ねたい

## 基本的なアクセント

|           | コマンド  |
| :-------: | :-------: |
| 1点ドット |  `\dot`   |
| 2点ドット |  `\ddot`  |
| 3点ドット | `\dddot`  |
| 4点ドット | `\ddddot` |
|  ハット   |  `\hat`   |
|  チルダ   | `\tilde`  |
|   バー    |  `\bar`   |
|           |  `\vec`   |
|           | `\check`  |
|           | `\breve`  |
|           | `\acute`  |
|           | `\grave`  |

```tex
\begin{align*}
    \dot A, \quad
    \ddot A, \quad
    \dddot A, \quad
    \ddddot A, \quad
    \hat A, \quad
    \tilde A, \quad
    \bar A, \quad \\
    \vec A, \quad
    \check A, \quad
    \breve A, \quad
    \acute A, \quad
    \grave A, \quad
    A \sp{\prime}    % \sp は ^ と等価，また，\sb は _ と等価である
\end{align*}
```

|                            |    コマンド     |
| :------------------------- | :-------------: |
| 上に重ねる                 |   `\overset`    |
| 下に重ねる                 |   `\underset`   |
| 上下に重ねる               | `\overunderset` |
| 関係演算子として上に重ねる |   `\stackrel`   |

```tex
\begin{equation*}
    \overset{*}{X}, \qquad
    \underset{+}{X}, \qquad
    \overunderset{*}{+}{X}, \qquad
    \stackrel{*}{=}.
\end{equation*}
```
