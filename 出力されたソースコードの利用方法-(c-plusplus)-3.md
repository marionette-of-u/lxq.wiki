### セマンティックアクション

セマンティックアクションはクラス内にメンバ関数としてまとめられていなければなりません。  
どれも引数で`lxq::semantic_data*`を受け取り、最初に総称型から継承した型にdowncastし内部の値を操作します。  
そして最後に総称型のポインタにキャストできるようにヒープ上に新しくインスタンスを`new`します。  
  
`make_id`だけは特別で、こちらはlexer部でidのアクションに指定されています。  
解析結果の文字列のiteratorから数値へ変換できるようにしておきます。  

```cpp
struct semantic_action{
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

    // プリント.
    lxq::semantic_data *print(lxq::semantic_data *x_){
        semantic_data *x = static_cast<semantic_data*>(x_);
        std::cout << x->value << std::endl;
        return nullptr;
    }

    // エラー復帰.
    lxq::semantic_data *recover(){
        std::cout << "reenter expr." << std::endl;
        return nullptr;
    }
};
```

  
[[»出力されたソースコードの利用方法 (c plusplus) 4|出力されたソースコードの利用方法-(c-plusplus)-4]]