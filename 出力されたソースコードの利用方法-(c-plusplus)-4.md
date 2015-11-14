### 実際に動作させてみる
今までのパーサーから電卓を動作させてみましょう。  
まずは解析対象となる文字列を用意します。

```
// 解析対象の文字列.
std::string str = "-1 + (2 - 3) * 4 / 5";
```

次にセマンティックアクションを内部に持つインスタンスを生成します.

```
semantic_action sa;
```

次は字句解析です。  
生成された`mylexer`に解析対象の文字列のiteratorをtemplate引数に渡し、別名にusingします。  
字句解析結果を得るには、そのままtokenize関数で解析対象の文字列のiteratorを渡すだけです。

```
using lexer = mylexer<std::string::iterator>;
std::vector<lexer::token_type> result = lexer::tokenize(str.begin(), str.end(), sa);
```

次は構文解析です。  
まず受理された値を取得するための`std::unique_ptr`を宣言します。  

```
std::unique_ptr<lxq::semantic_data> ptr;
```

パーサーのインスタンスを生成します。

```
myparser::parser<lexer, semantic_action> p(sa);
```

パース関数を呼び出します。  
パースは成功するとptrに受理後のセマンティックデータを代入し、入力されたiteratorの末尾を返します。

```
if(p.parse(ptr, result.begin(), result.end()) != result.end()){
    std::cout << "parsing error" << std::endl;
    return 0;
}
```

あとは計算結果を表示するだけです。

```
// -1.8
std::cout << static_cast<semantic_data*>(ptr.get())->value << std::endl;
```