SPM(Shogi Postmortem)
======================

GOAL
-----
* 対局後の検討を補助する
* エンジンのデバッグを補助する


TODO
-----
* エンジンのオプション取得と設定
* 評価値の取得と表示
* エンジンの非同期処理
  - イベント駆動型モデル(libev あたりを利用)
* インタラクティブなコマンド(ed風)
  - 10手進む、100手目に移動、盤面の表示、評価値の表示、などなど
* コマンドの羅列によるスクリプト化
  - 自動テストが簡単になるような仕組み
* ワンライナーで棋譜の検討・詰め解析
* 終局後のどこがまずかったのかの洗い出し
  - 評価値が下がったところ
* 他の候補手と分岐ツリー
* 異なるエンジンによる別解
* 時間制限のある通常対局
* 検討結果の保存と再生
* 記録にコメントの追加


COMMAND
--------

### move next
`n [<x>|$]` or `> [<x>|$]`
- x手進める
- x省略時は1
- $は最終局面

### move previous
`p [<x>|$]` or `< [<x>|$]`
- x手戻す
- x省略時は1

### jump to _x_th position
`j <x>|$`
- x手目まで移動する

### bestmove
`b [<b|w>]`
- 最善手を探す

### checkmate
`c [<b|w>]`
- 詰み手順を探す

### help
`h` or `?`
- コマンドのヘルプを表示する

### quit
`q`
- 終了する

### write movelog
`w <filename>`
- これまでの結果を保存する

### read movelog
`r <filename>`
- 棋譜を読み込む

### move
`m <move1> [...<moveN>]`
- 任意の手を指す

### branch
`B [<move1> ...<moveN>]`
- 別手順の検討を始める

### move previous branch
`P [<x>|$]`

### move next branch
`N [<x>|$]`

### jump to _x_th branch
`J [<x>|$]`

### show movelog
`l`
- 棋譜を表示する

### show board
`s`
- 局面を表示する

### show SFEN
`f`
- 現在の局面をSFENで表示する

### flip board
`F`
- 盤面を反転する

### analyze
`a [<x>]`
- x手目までの局面を解析する
- x省略時は最終局面まで解析
- 評価値の集計
- どの手がよくなかったのかの列挙

### edit comment
`e <string>`
- コメントをつける

### start engine
`S`
- エンジンの起動

### show engine
`E`
- エンジンの状態を表示する

### set engine option
`o <option>`
- エンジンのオプションを設定する


EXAMPLE
--------

```
$ ./spm -e ../gse/src/gse ../data/log
black(0/124)? S
black(0/124)? E
Engine status: started
Engine name  : gse 0.1.6
Engine author: John Cheetham
Engine option:
  Logfile:
    type: string
    cur : `logfile.log'
    def : `logfile.log'
  UseLog:
    type: check
    cur : false
    def : false
black(0/124)? j 10
black(10/124)? a 10
pv: 7g7f 1c1d 8h7g 3c3d 6g6f 8b5b
pv: 7g7f 1c1d 8h7g 3c3d 6g6f 8b5b
...snip...
pv: 1c1d 7g7f 3c8h+ 7i8h B*4b B*7g
black(10/124)? l
  1. B 2g2f  (    -7) 7g7f
  2. W 3c3d  (    -7) 3c3d  o
  3. B 2f2e  (    11) 7g7f
  4. W 2b3c  (    80) 5a5b
  5. B 3i3h  (     1) 5g5f
  6. W 4a3b  (   -61) 4a4b
  7. B 3h2g  (   -81) 1g1f
  8. W 3a2b  (    49) 3c2b
  9. B 4i4h  (    -5) 6i6h
 10. W 6a5b  (    -5) 1c1d
black(10/124)? s
#10/124 white: 6a5b (-5)
9 8 7 6 5 4 3 2 1
l n s . k . . n l  a
. r . . g . g s .  b
p p p p p p b p p  c
. . . . . . p . .  d
. . . . . . . P .  e
. . . . . . . . .  f
P P P P P P P S P  g
. B . . . G . R .  h
L N S G K . . N L  i
black:
white:

black(10/124)?
```
