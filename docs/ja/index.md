# x_logger ドキュメント

[![English](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/x_logger/en/)
[![日本語](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/x_logger/ja/)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fx_logger-181717?logo=github)](https://github.com/ohara-lab-su/x_logger/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/x_logger/ja/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/)


`XLogger` は Python プログラムの実行経過やエラーを画面とファイルに記録する。
測定開始時の設定、測定の終了、異常が起きた箇所を時刻とともに残しておくと、
後から一連の操作を追うことができる。

起動時に出力先とログレベルを決め、同じロガーを処理ごとのクラスに渡す。
長時間の測定でファイルを分けて保存する場合は、ローテーションを利用する。

```{toctree}
:maxdepth: 3
:caption: マニュアル

manual/overview
tutorials/logger_intro
manual/changelog
```

```{toctree}
:maxdepth: 3
:caption: API Reference

api/index
```
