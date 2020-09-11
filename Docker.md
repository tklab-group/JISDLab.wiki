Base Image: [python3.8](https://hub.docker.com/_/python?tab=description)  
OS: Debian(Buster)
## インストールされるもの
- JupyterLab(pip install)
  - ポートやパスワードを設定するファイル`~/.jupyter/jupyter_notebook_config.py`を作成
- Java(apt)
  - openjdk-11-jdk
- IJavaのカーネル
  - カーネルインストール時にクラスパスの設定を行う
## jshell用クラスパスの設定
- JISD
- jdiscript 
- 任意のデバッグ対象となるクラス
  - 各自が手動で設定
## Docker環境とlocal環境とのファイルの同期
- docker-compose.ymlのvolumesに記載したディレクトリ内のものは同期される
- debugspaceディレクトリがすでに設定
- 各自が任意の場所を指定することもできる

デフォルトのlocal(project root基準)とcontainerのパスの対応は以下の通り  
[docker-compose.yml](https://github.com/tklab-group/JISD/blob/master/docker-compose.yml)のvolumes参照)

|local|container|
|-|-|
|./JISD|/workspaces/JISD/JISD|
|./debugspace|/workspaces/debugspace|
|./sample|/workspaces/sample|