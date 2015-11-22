### セマンティックデータ

```cpp
    struct semantic_data : public lxq::semantic_data{
        semantic_data(double value) : value(value){}
        double value;
    };
```

セマンティックデータは構文解析中に解析されたデータが内部で蓄積と破棄を繰り返されます。  
ただし内部で`std::unique_ptr`が使用されているのでユーザーがそれを気にする必要は基本的にありません。  
基本的に、`lxq::semantic_data`をpublic継承するのみです。  
今回はただの電卓なので値を保持するのみの機能にとどまります。  
パーサー内部ではこれらの基底クラスのポインタを介してデータのやり取りが行われます。  
これでユーザーがセマンティックアクションから値を操作する準備が整いました。  
  
[[»出力されたソースコードの利用方法 (c plusplus) 3|出力されたソースコードの利用方法-(c-plusplus)-3]]