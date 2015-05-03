# BlockとGCD

## そもそもこれはなにか
マルチスレッドを実現する為の手法．BlockはC, C++, Objective-Cに提供されている．  
現在の計算機のアーキテクチャではマルチスレッドを提供することが常識である．  
このあたりの話(マルチスレッドとはなにか，なぜ必要なのか，どのように実現されるのか)を詳しく知りたい場合は，  
[コンピュータの構成と設計, パターソン&ヘネシー](http://www.amazon.co.jp/%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF%E3%81%AE%E6%A7%8B%E6%88%90%E3%81%A8%E8%A8%AD%E8%A8%88-%E7%AC%AC5%E7%89%88-%E4%B8%8A-%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%BBL-%E3%83%98%E3%83%8D%E3%82%B7%E3%83%BC/dp/4822298426)  
に詳しい．  
さらに詳しく知りたい場合は，  
[コンピュータアーキテクチャ 定量的アプローチ](http://www.amazon.co.jp/dp/4798126233/ref=pd_lpo_sbs_dp_ss_3?pf_rd_p=187205609&pf_rd_s=lpo-top-stripe&pf_rd_t=201&pf_rd_i=4822298426&pf_rd_m=AN1VRQENFRJN5&pf_rd_r=1X1NHQM3W6V3VFVSMA2B)  
もしくは  
[オペレーティングシステムの概念](http://www.amazon.co.jp/%E3%82%AA%E3%83%9A%E3%83%AC%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AE%E6%A6%82%E5%BF%B5-Abraham-Silberschatz/dp/4320122534/ref=sr_1_13?s=books&ie=UTF8&qid=1430647503&sr=1-13&keywords=%E3%82%AA%E3%83%9A%E3%83%AC%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0)  
がおそらくこの世で一番詳しい．  


要は並列処理をするためにObjective-Cに提供されている仕組みが，BlocksとGCDの合わせ技ってこと．


## Blocksについて
C, C++, Objective-Cに対してクロージャを提供する仕組み．  

### クロージャってなに？
説明するのが非常に難しい概念(らしい).   
ひとまず，大事な要素だけ列挙してみる

- クロージャ = 関数
- クロージャはある関数の中で定義される，別の関数

たとえば，いま，関数 outer() という奴を考えてみましょう．上述によると，この中に別の関数 innner() をぶち込んでしまえばいいらしい．  
このとき，inner()を，outer()で宣言されている変数を参照させるようにしたらそれがクロージャだ！


``` Javascript:outer.js

function outer()
{
	var x = 1

	function (){
		alert(x);
	}

}

```

そして最大の特徴

#### 値を保持する！

これがクロージャの存在する理由っすね．たとえば，

``` Javascript:outer.js

function outer()
{
	var x = 1;

	function f(){
		x = x + 1;
		alert(x);
	}

	return f();
}

var f = outer();	// 関数型の変数
f(); // 1
f(); // 2
f(); // 3

```

となる．これはどういう事か？


#### クロージャで定義された関数，オブジェクトっぽく使えね？

ってことです！

