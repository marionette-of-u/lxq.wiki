[[フォーマット|フォーマット]]の例に従って`lxq`コマンドに入力ファイルを渡すと、クラス名に従って次の3つのファイルが生成されます。
- `lxq.hpp`<br>パーサ中でセマンティックデータを保持する基底クラス。<br>`lxq::semantic_data`クラスを包含。<br>パーサに渡されるセマンティックアクションは基本的に`lxq::semantic_data`を総称型として扱いデータを処理します
- `mylexer.hpp`<br>生成された字句解析器本体。<br>ここにtokenのclass enumが定義してあります。
- `myparser.hpp`<br>生成された構文解析器本体。<br>基本的にはこのヘッダファイルをincludeして構文解析を行います。

```
    #include <iostream>
    #include <cstdlib>
    #include "lxq.hpp"
    #include "mylexer.hpp"
    #include "myparser.hpp"
    
    // セマンティックデータとセマンティックアクション
    // ここあたりは人力で書く
    
    struct semantic_data : public lxq::semantic_data{
        semantic_data(double value) : value(value){}
        double value;
    };
    
    struct semantic_action{
        double default_value(){
            return 0.0;
        }

        // lexer用.
        // 文字列(range)から値を生成する.
        // atoiしてるだけ
        template<class Iter>
        lxq::semantic_data *make_id(Iter first, Iter last){
            return new semantic_data(static_cast<double>(std::atoi(std::string(first, last).c_str())));
        }

        // 足す.
        lxq::semantic_data *make_add(lxq::semantic_data *x_, lxq::semantic_data *y_){
            semantic_data *x = static_cast<semantic_data*>(x_);
            semantic_data *y = static_cast<semantic_data*>(y_);
            return new semantic_data(x->value + y->value);
        }

        // 引く.
        lxq::semantic_data *make_sub(lxq::semantic_data *x_, lxq::semantic_data *y_){
            semantic_data *x = static_cast<semantic_data*>(x_);
            semantic_data *y = static_cast<semantic_data*>(y_);
            return new semantic_data(x->value - y->value);
        }

        // 掛ける.
        lxq::semantic_data *make_mlt(lxq::semantic_data *x_, lxq::semantic_data *y_){
            semantic_data *x = static_cast<semantic_data*>(x_);
            semantic_data *y = static_cast<semantic_data*>(y_);
            return new semantic_data(x->value * y->value);
        }

        // 割る.
        lxq::semantic_data *make_div(lxq::semantic_data *x_, lxq::semantic_data *y_){
            semantic_data *x = static_cast<semantic_data*>(x_);
            semantic_data *y = static_cast<semantic_data*>(y_);
            return new semantic_data(x->value / y->value);
        }

        // アイデンティティ.
        lxq::semantic_data *identity(lxq::semantic_data *x){
            return new semantic_data(static_cast<semantic_data*>(x)->value);
        }

        // 符号を反転する.
        lxq::semantic_data *make_inv(lxq::semantic_data *x_){
            semantic_data *x = static_cast<semantic_data*>(x_);
            return new semantic_data(-x->value);
        }
    };


    int main(){
        // 解析対象の文字列.
        std::string str = "-1+(2-3)*4/5";

        // セマンティックアクションを内部に持つインスタンスを生成する.
        semantic_action sa;

        // 字句解析
        using lexer = mylexer<std::string::iterator>;
        std::vector<lexer::token_type> result = lexer::tokenize(str.begin(), str.end(), sa);

        // 構文解析
        std::unique_ptr<lxq::semantic_data> ptr;
        myparser::parser<lexer, semantic_action> p(sa);
        if(p.parse(ptr, result.begin(), result.end()) == result.end()){
            std::cout << "parsing error" << std::endl;
        }

        // -1.8
        std::cout << static_cast<semantic_data*>(ptr.get())->value << std::endl;

        return 0;
    }
```
