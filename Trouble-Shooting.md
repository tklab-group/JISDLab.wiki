## Windowsでdocker使用時，IJavaのインストール時に`/usr/bin/env: ‘sh\r’: No such file or directory`のエラーが出る
### Cause
IJava/gradlewの改行コードがCRLF等になっている場合があるためコンテナ側のOSで認識できない．
### Solution
IJava/gradlewの改行コードをLFにする．
