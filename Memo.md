# Memo
## JypyterLabでJavaを扱う方法
- [IJava](https://github.com/SpencerPark/IJava) (Java >= 9) ← これを使用 
  - 内部でjshellを使っている
- [scijava-jupyter-kernel](https://github.com/scijava/scijava-jupyter-kernel) (Java 8)
  - 内部で[BeakerX](https://github.com/twosigma/beakerx)というJVMのkernelを使っている

## デバッガ本体
- ImperSD (khiranouchiさんが作ったツール)
  - ~~isd.exeがうまく動作しない...ProbeJとの接続設定が原因？~~->[Dokanの問題](https://github.com/tklab-group/mininvasive-khiranouchi/issues/1)でした
  - Windowsのみで動作(MewdFS内部で使うDokanに依存)
- jdb (Javaの標準デバッガ)
  - jdbとの通信が必要
- JDI (Javaのデバッグインターフェース)  ← これを使用 
  - [jdiscript](https://github.com/jfager/jdiscript) (JDIのwrapper)
  - Windows, MacOS, Linux(Docker)で動作可能 (JVMで動作するため)
  - JPDAについて (https://docs.oracle.com/javase/jp/1.5.0/guide/jpda/architecture.html)

## Javaのversion
Java 11(2020 LTS)を想定

## JISDでのデバッグシナリオ
1. Debuggerクラスをimportする．
2. Debuggerのインスタンスを作る．
3. DebuggerのbreakpointをはるsetBreakPointメソッドを実行する．
4. Debuggerのrunメソッドを実行してデバッグを行う．
5. DebuggerのgetResultメソッドを実行して結果を受け取る．

## ImperSDの問題点
- MewdFSとProbeJの通信がボトルネック

## ImperSDとJISDの差異
- JISD デバッグ情報格納部とデバッガの間に通信が発生しない
- ImperSD MewdFSとProbeJの通信が発生する
