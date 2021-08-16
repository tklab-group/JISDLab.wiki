JISDを開発するときに使用していた環境について書きます

## IDE
IntelliJ IDEA
## JDK Version
11
## パッケージ管理
Gradle 7．1．1  
JISDフォルダで`./gradlew` または　`./gradlew.bat`とすれば開発環境が手に入ります  
gradleタスクの詳細は[JISD/build.gradle](https://github.com/tklab-group/JISDLab/blob/master/JISD/build.gradle)を参照
## 開発者用ライブラリ
- Lombok
  - GetterとSetterをアノテーションで記述できるため，自分でそれらのメソッドを書かなくて良くなる
  - このままではjavadocに反映されないので一度delombok（Javaファイルの再生成）してからjavadocを生成している
- Apache Commons IO
  - Apacheが開発したIO機能の拡張ライブラリ
- Google Guava
  - Googleが開発した便利ライブラリ
- JUnit5
  - テストライブラリ

## JISD依存ライブラリ
- Asm9.0
    - 静的解析
- org.json
    - 静的解析用(静的解析データをJSONファイルで扱うため)
    - Jupyterのkernel.jsonの修正用
- jdiscript
    - JDIの実装ライブラリ
