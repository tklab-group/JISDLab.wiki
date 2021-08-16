# 開発初期のMemo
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
3. DebuggerのbreakpointをはるstopAt/watchメソッドを実行する．
4. Debuggerのrunメソッドを実行してデバッグを行う．
5. DebuggerのgetResultメソッドを実行して結果を受け取る．

#### JISDの由来
Java Interactive/Imperative Scriptable Debugger

## ImperSDとJISDの差異(2020.9時点)
|||
|-|-|
|JISD| ImperSD|
|breakpointを張ることができる|厳密にbreakpointを張ることができない(通信遅延分breakpointを張る位置がずれる)|
|低侵襲でない(breakpoint毎に通信が発生する)|ProbeJにより低侵襲性は保たれる|
|頻繁に通過する行もデバッグ可能|頻繁に通過する行は完全にはデバッグできない(取りこぼしが発生する)|
|マルチプラットホーム|Windowsのみ対応(Dokanファイルシステム依存)|

## ロードマップ
- JupyterLab + JISD + JDI (jdb) (2020.9時点の方針)
  - 低侵襲でない
  - break可
  - デバッグ情報をメモリ上で管理
- JupyterLab + JISD + （ProbeJ or JDI) (2020.9以降の方針)
  - ProbeJを使用するときは低侵襲
  - break可能モード（use JDI）と不可能モード(use ProbeJ)で分ける
  - デバッグ情報をメモリ上で管理
- JupyterLab + ImperSD(MewdFS+ProbeJ)
  - 低侵襲
  - break不可
  - デバッグ情報をファイルシステムで管理
