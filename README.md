**English** | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

# libredwg-fixes

Bug fixes for [GNU LibreDWG](https://github.com/LibreDWG/libredwg) 0.14.8601, which reads and writes DWG drawings.

- Reads 149 drawings from R13 to R2018 the same as an independent reader does
- Writes R2004, R2010, R2013 and R2018 as well; upstream 0.14 stops at R2000
- Compared with files saved by AutoCAD itself

The fixes go back to LibreDWG. Ten pull requests have been merged so far, and once all are in, this fork has done its job.

[Download](https://github.com/monyuonyu/libredwg-fixes/releases/latest) (Linux, Windows, patches) · [What was fixed, how it was checked, how to build](docs/guide.md)

Used by [freecad-plus](https://github.com/monyuonyu/freecad-plus). GPL v3 or later, like LibreDWG.
