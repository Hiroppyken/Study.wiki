## 見出し
「 # + 半角スペース 」 の後、見出し名をつけることで表現できます。  
また # を重ねることで、見出しの階層を表現することもできます。  

## 改行
改行は文末に半角スペース2つをつけることで実現できます。

## リスト（箇条書き）
先頭にハイフンをつけることで、箇条書きを表現することができます。  
また半角スペース2つでインデントをつけることで、階層構造を示すことできます。  
例).   
- Ken's favorite food
  - Hiro
  - Yumcha
  - Mochi

## 番号付きリスト
先頭に番号をつけたリストを表示したい場合には、先頭に番号を付けて表現します。  
また箇条書きと同様、インデント(4つスペース)によって階層構造を示すことも可能です。  
例).  
1. Ken's cutest point
    1. Smile
    1. Voice
    1. Behavior

## 表（テーブル）
パイプ と ハイフン で作成できます。  
またヘッダーと各行の間の1行にはハイフンを指定する必要がありますが、  
ハイフンの左右にコロンを指定することで右寄せ、左寄せ、中央揃えを指定することができます。  
例).  
|Date |Place |Event |
|---:| :---: | :--- |
|Moring| Home | Observing Ken|
|Noon | Home |Touching Ken |
|Afternoon|Home |Hugging Ken |
|Evening | Home |Kissing Ken|
|Night | Home |Eating Ken|
|右寄せ| 中央揃え | 左寄せ |
## 強調、太文字
文言の前後をアスタリスクで囲むことで表現できます。  
※ツールによってアスタリスクの個数が異なる場合があるため、各ツールのガイド等を確認ください。  
例).   
I love **Ken**!!

## 取り消し線
取り消し線は文言の前後をチルダ（~~）で囲みます。  
例).   
Ken is a ~~dog~~human.

## リンク
URLを貼り付けて示してもよいですが、分量が多くなってしまう場合、こちらのリンク記法が便利です。
リンクは 角カッコと丸カッコ を組み合わせて記述します。  
例).  
この情報はこの[リンク](https://tech-blog.rakus.co.jp/entry/20200624/markdown#%E3%82%AA%E3%83%BC%E3%83%97%E3%83%8B%E3%83%B3%E3%82%B0)を参照してます。

## 引用
Markdownでも引用をする際には、 > を使うことで表現をします。  
例).   
>What part of Ken do you like?  

Everything.


## 水平線
まとまった情報を示したり 文面にメリハリを加えることができます。  
水平線は ハイフン3つ を挟むことで、簡単に記述できます。  
例).

When you want to see ken, you need to meet these conditions.
  
---

・Don't take pictures without permission.  
・Don't touch Ken without permission.  
・Don't talk to Ken without permission.

---

## エスケープ
エスケープしたいものの前に\を付ける。  
例).\<html>~\</html>
