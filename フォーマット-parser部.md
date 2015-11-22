### 例 四則演算の構文解析器を記述する

    <parser> myparser{
        Lines
            : [print]   Lines E(0) semicolon
            | []        Lines semicolon
            | [recover] error recover semicolon
            | []
            ;

        E
            : [make_add] E(0) add E(1)
            | [make_sub] E(0) sub E(1)
            | [make_mlt] E(0) mul E(1)
            | [make_div] E(0) div E(1)
            | [identity] l_paren E(0) r_paren
            | [make_inv] <unary_minus> sub E(0)
            | [identity] id(0)
            ;
    }

`<parser>`はこれから記述するブロックが構文規則の定義であるということを示すためのヘッダーです。省略はできません。  
`myparser`は出力されるパーサーのクラス名です。  
以降、ブロック内には構文規則を記述します。  
ひとつの構文規則は次の様に記述します。概ね、BNF記法に近い形で記述できます。  

    Expression
        : [SemanticAction] token1(0) token2(1) ... tokenN(N)
        | [SemanticAction] token1(0) token2(1) ... tokenN(N)
            :
            :
        ;

`Expression`は構文規則の非終端記号です。  
`[SemanticAction]`はその構文規則が受理された時に発動する関数です。省略された場合は何も実行されません。  
`token1(0) token2(1) ... tokenN(N)`は終端記号及び非終端記号からなる列です。セマンティックアクションの引数として扱う場合はトークンの後ろに`(0)`の様に番号を付けてください。  
例では`[make_add] E(0) add E(1)`から`[make_div] E(0) div E(1)`までで四則演算を表現し、`[identity] left_paren E(0) right_paren`で丸カッコに囲まれて優先順位が変更された式を表現しています。  
`<unary_minus>`は演算子優先順位を変更するタグです。符号の反転を担う構文規則に適用しています。例のtoken部で最上位に位置していたため、最も優先順位の高い構文規則として処理されます。このとき、トークン`sub`による構文規則の優先順位は上書きされます。  
  
`Lines`の右辺の最後の構文規則`[recover] error recover semicolon`は特殊な構文規則です。`error`トークンは予約語です。  
構文解析中にエラーが発生した場合に自動的に'error'トークンがシフトされ`recover`トークンと`semicolon`トークンが認識された後復帰するためにアクションが`[recover]`アクションが発動します。  
復帰時のセマンティックアクション内では、プログラマはエラーを回復不能な致命的なものとして扱い例外を`throw`するなどして構文解析を中断することもできますし、通常の様に発動された関数内でreturnして構文解析を復帰することも可能です。  
コンパイラを制作する場合はエラーを外部に蓄積させて記憶し、構文解析を復帰させ、処理が終了した後に蓄積したエラーを一度に出力する動作が望ましいです。  
インタプリタを制作する場合、復帰可能な致命的でないエラーはそのまま復帰し、不正なトークン列は捨てて構文解析を再開します。あるいは、致命的なエラーだった場合はセマンティックアクション内で構文解析そのものを中断する処理を行うべきでしょう。  
  
[[»出力されたソースコードの利用方法 (c plusplus)|出力されたソースコードの利用方法-(c-plusplus)]]