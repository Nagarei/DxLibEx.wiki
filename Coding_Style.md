# 命名規則

## ヘッダー名

原則小文字と``_``のみで、理由がない限り拡張子は``.hpp``にする

## #define

``DXLE_``からはじめ、大文字と数字と``_``のみを使用する

## インクルードガード

``DXLE_INC_(ルートから見たフォルダー名大文字)_(ファイル名大文字)_H(PP)_``
のように。``#pragma once``は使わない。

例：``./config/config.hpp``だったら

```cpp
#ifndef DXLE_INC_CONFIG_CONFIG_HPP_
#define DXLE_INC_CONFIG_CONFIG_HPP_
//中略
#endif //DXLE_INC_CONFIG_CONFIG_HPP_
```

## 定数

定数は``constexpr``, ``static const``, ``enum``, ``enum class``があるがいずれも``dxle``名前空間ないしその下位の名前空間に入れる。大文字と数字と``_``のみを使用する

## 型名

小文字を使い、`_`で区切る

## cv-qualifier

### Reference

``const T& v``のように書く。

### Pointer

``const T* v``のように書く。``T const * const * const``とかなる場合は考えない。(ポインタを使わない)

# 括弧

## if,for,whileの括弧の位置

```cpp
if (...) {
     ...
}
```

## 関数定義時の括弧の位置

これは守れていないことも多い。

```cpp
void f()
{
  //do something
}
void g(){}
```

## return文

### std::move

NRVOを阻害するので基本的には書かない。ただし戻り値がrvalue-referenceの場合を除く。

## 関数宣言の後ろのconstやnoexcept

```cpp
	DXLE_CONSTEXPR to static_cast_if(from&& n)
		DXLE_NOEXCEPT_IF_EXPR((
			dxle::detail::static_cast_if_helper<to, from, do_cast>()(
				std::move(std::declval<from>()))))
 	{
 		return dxle::detail::static_cast_if_helper<from, to, do_cast>()(std::move(n));
 	}
```
ではなく
```cpp
	DXLE_CONSTEXPR to static_cast_if(from&& n)
		DXLE_NOEXCEPT_IF_EXPR((
			dxle::detail::static_cast_if_helper<to, from, do_cast>()(
				std::move(std::declval<from>())
			)
		))
 	{
 		return dxle::detail::static_cast_if_helper<from, to, do_cast>()(std::move(n));
 	}
```
のようにする

# C++のテクニック

## SFINAE

```cpp
template<typename T, typename std::enable_if<std::is_arithmetic<T>::value, std::nullptr_t>::type = nullptr>
template<typename T, enable_if_t<std::is_arithmetic<T>::value, nullptr_t> = nullptr>
```

このように``std::nullptr_t``型を使用する。これは``std::nullptr_t``型は``nullptr``以外の値を取らないので、template実引数に直接値を指定されても動作に影響がでないためです。

[C++ - std::enable_ifを使ってオーバーロードする時、enablerを使う？ - Qiita](http://qiita.com/kazatsuyu/items/203584ef4cb8b9e52462)  
http://ask.fm/EzoeRyou/answer/132397333591

ただし、VS2013ではSFINAE回りにバグ~~が多い~~しかないので注意。特にSFINAEでオーバーロード呼び分けはほぼ確実にバグるので、ヘルパークラスを作りtemplate部分特殊化で対応する。またalias templateで定義されている``enable_if_t``だとエラーになり``typename std::enable_if<>::type``と書けば大丈夫なこともある、謎い。