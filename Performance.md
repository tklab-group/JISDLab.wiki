# 実行性能
```java
int N = 1000;
for (int i = 0; i < N; i++) {
  var1++;
  try {
    Thread.sleep(1);
  } catch (InterruptedException e) {
    e.printStackTrace();
  }
}
```
1.636ms/回
