
## header file

has_member_function

```cpp
#include "has_member_function.h" 
```

## detail

provides meta functions and generator that any member function is exists.

## function

### `has_member_function :: size<T> :: value`

`value` returned `true` when exists `T :: size()` function

### `has_member_function :: begin<T> :: value`

`value` returned `true` when exists `T :: begin()` function

### `has_member_function :: end<T> :: value`

`value` returned `true` when exists `T :: end()` function

### `has_member_function :: empty<T> :: value`

`value` returned `true` when exists `T :: empty()` function

### `LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION(FunctionName, UniqueID, ... )`

This macro generates function exists check meta function.
`[FunctionName][UniqueID] <T> :: value` checked `T.FunctionName(...)` 

example:

```cpp
namespace leico_cpp_utility{
namespace has_member_function{
  LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION(test_func, 01, Arg )
}
}
```

generates meta function `test_func01<T> :: value` , this meta function checked 
is `T.test_func( Arg )`  exists?

Recommended : if you make new meta function, reuse `namespace leico_cpp_utility :: has_member_function` .
Above example, you can use it like:

```cpp
namespace has_member_function = leico_cpp_utility :: has_member_function
has_member_function :: test_func01<AnyClass> :: value;
```

## 簡単な解説
例えば

```cpp
namespace has_member_function{
 LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION(size, , );
}
```

は

```cpp
namespace has_member_function {
template < typename T > 
class size {

  template< typename Arg >
  static auto impl( ... ) -> std :: false_type;

  template < typename Arg >
  static auto impl( Arg* ) ->
  decltype(
      std :: declval < Arg >() . size( )
    , std :: true_type()
  );
  public: 
    static constexpr bool value = decltype( impl< T >(nullptr) ) :: value ;
};
}
```

と展開され、 `size()` の有無を確認したいクラス `C` に対して

```cpp
has_member_function :: size<C> :: value
```
と利用することができます。



## マクロの詳細

作成したマクロは

`LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION(FunctionName, UniqueID, ...)`

と2つ以上の引数をとります。

#### `FunctionName`
確認したいメンバ関数名です。同時に生成するクラス名の一部になります。

#### `UniqueID`
オーバーロード等、同名のメンバ関数を区別するための識別子として利用します。

* 検証するクラス `C`
* 検証するメンバ関数 `test_func()` 
* 生成する際のマクロ`LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION(test_func, 01, )` 

とした場合、生成されるメタ関数、及びそれを利用する方法は

```cpp
test_func01<C> :: value // check C :: test_func() 
```

となります。

#### `...`

検証するメンバ関数の引数を `UniqueID` 以降に記述します。
サンプルコードでは

```cpp
  LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION( at, , 0 );           // example -> std :: vector<...>.at(...)
  LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION( fx, A_B, A(), B() ); // example -> check C.fx(...)
```

このように利用しています。



ここまでの変数を用いてメンバ関数を検証しているのは

```cpp
  decltype( \
      std :: declval < Arg >() . FunctionName( __VA_ARGS__ ) \ //<- Here
    , std :: true_type() \
  ); \
```

この部分になります。`fx(const A&, const B&)` メンバ関数を検証するメタ関数を `HAS_MEMBER_FUNCTION( fx, A_B, A(), B() );`
で生成すると、各引数が展開され

```cpp
  decltype(
      std :: declval < Arg >().fx( A(), B() ) //<- Here
    , std :: true_type()
  );
```

と変化します。


### example

```cpp
void print( const bool value ){ 
  std :: cout << std :: boolalpha << value << std :: endl;
}

struct A {  };
struct B {  };
struct C {  
  void fx ( const A&, const B& );
};

struct D{ 
  void fx( void );
};

struct E { 
  int fx;
};


namespace leico_cpp_utility{
namespace has_member_function{ 
  LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION( at,, 0 );
  LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION( fx, A_B, A(), B() );
  LEICO_CPP_UTILITY_HAS_MEMBER_FUNCTION( fx, void, );
}
}

int main( void ) {

  namespace has_member_function = leico_cpp_utility :: has_member_function; 

  print( has_member_function :: size < std :: vector< int > > :: value ); // true
  print( has_member_function :: begin< std :: vector< int > > :: value ); // true
  print( has_member_function :: end  < std :: vector< int > > :: value ); // true
  print( has_member_function :: empty< std :: vector< int > > :: value ); // true

  print( has_member_function :: at   < std :: vector< int > > :: value ); // true

  print( has_member_function :: fxA_B  < C > :: value ); // true
  print( has_member_function :: fxvoid < D > :: value ); // true
  print( has_member_function :: fxvoid < E > :: value ); // false, fx is variable
  
  return 0;
}
```


実行結果

```
true
true
true
true
true
true
true
false
Program ended with exit code: 0
```
