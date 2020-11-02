Please see [github Projects](https://github.com/tklab-group/JISDLab/projects/1) for details.

## デバッガとしての機能
- デバッグを実行する(run)
- ブレークポイントを貼る
  - 行番号による指定
  - メソッド名による指定
- スタックトレースを返す
- 変数の名前・値を返す

## (Option) デバッグ環境の整備のための管理ツール
- 現在設定されているクラスパスの一覧を取得
- クラスパスの自動追加
  - IJavaのreinstallが必要
    - docker-compose.yml, Dockerfileの編集が必要
- debugspaceの自動追加
  - docker-compose.ymlの編集が必要