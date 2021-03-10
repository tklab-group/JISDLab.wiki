Base Image: [python3.8](https://hub.docker.com/_/python?tab=description)  
OS: Debian(Buster)
## インストールされるもの
- JupyterLab(pip install)
  - ポートやパスワードを設定するファイル`~/.jupyter/jupyter_notebook_config.py`を作成
- Java(apt)
  - openjdk-11-jdk
- IJavaのカーネル
  - カーネルインストール時にクラスパスの設定を行う
  - 静的解析用にカーネル起動時のクラスパスの設定を行う(https://jupyter-client.readthedocs.io/en/stable/kernels.html#kernel-specs)
  - JISDLabの場所を示す環境変数`JISDLAB_HOME`が設定される
## jshell用クラスパスの設定
- JISD
- jdiscript 
- 任意のデバッグ対象となるクラス
  - 各自が手動で設定
## Docker環境とlocal環境とのファイルの同期
- [docker-compose.yaml](https://github.com/tklab-group/JISDLab/blob/master/docker-compose.yaml)のvolumesに記載したディレクトリ内のものは同期される
- debugspaceディレクトリがすでに設定
- 各自が任意の場所を指定することもできる

デフォルトのlocal(project root基準)とcontainerのパスの対応は以下の通り  

|local|container|
|-|-|
|./JISD|/JISDLab/JISD|
|./debugspace|/workspaces/debugspace|
|./sample|/workspaces/sample|