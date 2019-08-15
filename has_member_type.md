
## header file

has_member_type.h

```cpp
#include "has_member_type.h"
```

## detail

provide member type check function and function generator

## function

### `has_member_type :: value_type<T> :: value`

`value` returned `true` when exists `T :: value_type` type, otherwise `false`

### `has_member_type :: iterator<T> :: value`

`value` returned `true` when exists `T :: iterator` type, otherwise `false`

### `LEICO_CPP_UTILITY_HAS_MEMBER_TYPE( Type )`

This macro generate `T :: Type` check function. For example, 

```cpp
namespace myspace{
  LEICO_CPP_UTILITY_HAS_MEMBER_TYPE( value_type )
}
```

generates `myspace :: value_type<T> :: value` , returned `true` when exists `T :: value_type`.


## 簡単な解説

各々の関数は上記

```cpp
LEICO_CPP_UTILITY_HAS_MEMBER_TYPE( Type )
```

を利用して作成している。これをどこかのコードに記述するとその場所に


```cpp
template< typename T >
class Type { 


  template< typename Arg >
  static std :: true_type impl( Arg :: Type* );

  template < typename Arg > 
  static std :: false_type impl( ... );

  private: 
  static constexpr bool value = decltype( impl<T>(nullptr) ) :: value;

};
```

というクラスが自動生成される。これを `has_member_type` 名前空間内に展開しているので
上記テンプレート関数が存在している。

今回の例を`has_member_type` 名前空間で展開すると
`has_member_type :: Type<T>` が生まれ、`T :: Type` 型が存在すれば
`has_member_type :: Type<T> :: value` の結果として `true` が帰ってくる。
