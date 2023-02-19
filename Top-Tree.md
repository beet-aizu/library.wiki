# インターフェース

以下の 3 つの操作を定義する。
* `void toggle()`
* `Cluster rake(Cluster &x,Cluster &y)`
* `Cluster compress(Cluster &x,Vertex*v,Cluster &y)`

`Cluster` のメンバは 3 種類に分解できる。
* data: 順方向に見た場合のデータ
* reversed: 逆方向に見た場合のデータ
* rake: v から生えている rake 用のデータ

変数を流用することで定数倍改善できる場合がある（例：パスの長さを持つ場合、data と reversed のどちらか片方だけでよい）。

## toggle
やるだけ。
```cpp
void toggle(){
  assert(rake==identity()); // toggle するときは Compress Node のはず
  swap(data,reversed);
}
```

## rake
compress に渡す Cluster を 2 つに減らすため、「v から生えている rake 用のデータ」を x に持たせる。 
```cpp
static Cluster rake(Cluster &x,Cluster &y){
  Cluster z;
  z.data=x.data;
  z.reversed=x.reversed;
  z.rake=rake_impl(x.rake,rake_impl(y.data,y.rake));
  return z;
}
```

## compress
toggle 用に reversed も計算しておく。
```cpp
static Cluster compress(Cluster &x,Vertex*v,Cluster &y){
  Cluster z;
  z.data=compress_impl(x.data,x.rake,v,y.data);
  z.reversed=compress_impl(y.reversed,x.rake,v,x.reversed);
  z.rake=identity();
  return z;
}
```

## 実装
https://beet-aizu.github.io/library/toptree/toptree.cpp
