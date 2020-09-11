## Windowsでdocker使用時にIJavaのインストール時に`/usr/bin/env: ‘sh\r’: No such file or directory`のエラーが出る
### Cause
IJava/gradlewの改行コードがCRLFになっているためコンテナ側のOSで認識できない．
### Solution
IJava/gradlewの改行コードをLFにする．
