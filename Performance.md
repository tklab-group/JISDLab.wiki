# 実行性能
サンプルプログラム
```java
int var1 = 0;
int N = 1000;
// start
for (int i = 0; i < N; i++) {
  var1++;
  try {
    Thread.sleep(1);
  } catch (InterruptedException e) {
    e.printStackTrace();
  }
}
// end
```

5回計測し，平均をとる(ms/回)
|通常実行|JISD(変数5個)|JISD(変数30個)|printf
|-|-|-|-|
|1.636|2.064|4.091|1.600

JISD(JDI)はその地点で見えているlocal変数が多いほどオーバーヘッドが大きい． →解決済み(注目する変数をユーザが指定することで余計な変数を観測しない)
なお，対象プログラムのstackframeがsuspendしていないと変数取得が行えないので並列化は難しい．
