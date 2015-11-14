# C++のテクニック

## SFINAE

```cpp
template<typename T, typename std::enable_if<std::is_arithmetic<T>::value, std::nullptr_t>::type>
```

このように``std::nullptr_t``型を使用する。これは``std::nullptr_t``型は``nullptr``以外の値を取らないので、template実引数に直接値を指定されても動作に影響がでないためです。

[C++ - std::enable_ifを使ってオーバーロードする時、enablerを使う？ - Qiita](http://qiita.com/kazatsuyu/items/203584ef4cb8b9e52462)  
http://ask.fm/EzoeRyou/answer/132397333591