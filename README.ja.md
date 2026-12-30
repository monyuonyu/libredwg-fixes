[English](README.md) | **日本語** | [简体中文](README.zh-CN.md)

# libredwg-fixes

DWG の図面を読み書きする [GNU LibreDWG](https://github.com/LibreDWG/libredwg) 0.14.8601 の、不具合を直した版です。

- R13 から R2018 までの 149 図面を、独立した別の実装と同じ内容で読める
- R2004・R2010・R2013・R2018 でも書ける（本家の 0.14 は R2000 まで）
- AutoCAD 自身が保存した図面とも突き合わせた

直したものは本家に返しています。これまでに 10 件が取り込まれました。全部入れば、このフォークの役目は終わりです。

[ダウンロード](https://github.com/monyuonyu/libredwg-fixes/releases/latest)（Linux・Windows・パッチ）・[直したこと、確かめ方、ビルド](docs/guide.ja.md)

[freecad-plus](https://github.com/monyuonyu/freecad-plus) で使っています。LibreDWG と同じく GPL v3 以降です。
