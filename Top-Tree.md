# インターフェース
`void toggle()`, `Cluster rake(Cluster &x,Cluster &y)`, `Cluster compress(Cluster &x,Vertex*v,Cluster &y)` の三つの操作を定義する必要がある。

`Cluster` は 3 種類のメンバを持つ


## rake
```cpp


```

## toggle
cluster の反転操作。
compress のときに逆向きも計算しておけばよい。

```cpp
static Cluster compress(Cluster &x,Vertex*v,Cluster &y){
  Cluster z;
  z.data=compress_impl(x.data,x.rake,v,y.data);
  z.reversed=compress_impl(y.reversed,x.rake,v,x.reversed);
  return z;
}
void toggle(){swap(data,reversed);}
```

## 実装
https://beet-aizu.github.io/library/toptree/toptree.cpp
