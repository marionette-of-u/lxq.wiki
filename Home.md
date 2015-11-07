lxqは字句解析器及び構文解析器を宣言的に記述、自動生成するためのプログラムです。今のところC++のコードを生成します。  
処理できる構文クラスはLALR(1)です。  

## Binary
Windows用のバイナリです。  
動作中の文字コードを変えたかったり、Windowsでない人は別途lxqをbuildしてください。  
[Download (Win8.1 or later, x86)](https://github.com/marionette-of-u/lxq/raw/master/bin/win8.1_x86/lxq.exe)

## 基本的な使用方法
[[コマンドライン|コマンドライン]]

## 入力ファイルのフォーマット
[[フォーマット|フォーマット]]  
[[フォーマット lexer部|フォーマット-lexer部]]  
[[フォーマット token部|フォーマット-token部]]  
[[フォーマット parser部|フォーマット-parser部]]

## C++
[[出力されたソースコードの利用方法 (c plusplus)|出力されたソースコードの利用方法-(c-plusplus)]]  
[[出力されたソースコードの利用方法 (c plusplus) 1|出力されたソースコードの利用方法-(c-plusplus)-1]]  
[[出力されたソースコードの利用方法 (c plusplus) 2|出力されたソースコードの利用方法-(c-plusplus)-2]]  
[[出力されたソースコードの利用方法 (c plusplus) 3|出力されたソースコードの利用方法-(c-plusplus)-3]]  
[[出力されたソースコードの利用方法 (c plusplus) 4|出力されたソースコードの利用方法-(c-plusplus)-4]]

## TODO
正規表現をFlexに追従する