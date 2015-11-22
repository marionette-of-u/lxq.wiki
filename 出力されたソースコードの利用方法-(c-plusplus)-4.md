### 実際に動作させてみる
今までのパーサーから電卓を動作させてみましょう。まずは解析対象となる文字列を用意します。  
ここではエラー処理を行うため、意図的に不正な文字列の並びを記述しています。

```cpp
// 解析対象の文字列.
std::string str = "-1 + + ; ; recover; (2 - 3) * 4 / 5; 1 / 4;";
```

次にセマンティックアクションを内部に持つインスタンスを生成します.

```cpp
semantic_action sa;
```

次は字句解析です。  
生成された`mylexer`に解析対象の文字列のiteratorをtemplate引数に渡し、別名にusingします。  
字句解析結果を得るには、そのままtokenize関数で解析対象の文字列のiteratorを渡すだけです。

```cpp
using lexer = mylexer<std::string::iterator>;
std::vector<lexer::token_type> result = lexer::tokenize(str.begin(), str.end(), sa);
```

次は構文解析です。  
まず受理された値を取得するための`std::unique_ptr<lxq::semantic_data>`のインスタンス`ptr`を宣言します。  

```cpp
std::unique_ptr<lxq::semantic_data> ptr;
```

パーサーのインスタンスを生成します。

```cpp
myparser::parser<lexer, semantic_action> p(sa);
```

パース関数を呼び出します。  
パースは成功するとptrに受理後のセマンティックデータを代入し、入力されたiteratorの末尾を返します。

```cpp
if(p.parse(ptr, result.begin(), result.end()) != result.end()){
    std::cout << "parsing error" << std::endl;
    return 0;
}
```

ここでは受理後のセマンティックデータは特にありません。  
出力されたコンソールを見てみましょう。  

```
reenter expr.
-0.8
0.25
```

入力のトークン列`-1 + + ; ;`が不正だったため`recover;`でリカバリ用のセマンティックアクションが発動し`reenter expr.`と表示されています。  
次に`(2 - 3) * 4 / 5;`が処理され`-0.8`が表示されます。  
最後に`1 / 4;`の処理結果として`0.25`が表示され、全体の構文解析は終了します。  
  
例では構文解析エラーからの復帰用に複数の終端記号が使えることを示すため、`recover`トークンと`semicolon`トークンを並べて使用しましたが実際にエラーをハンドルする場合はひとつの終端記号に絞った方が利便性が高いでしょう。  