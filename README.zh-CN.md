[English](README.md) | [日本語](README.ja.md) | **简体中文**

# libredwg-fixes

对读写 DWG 图纸的 [GNU LibreDWG](https://github.com/LibreDWG/libredwg) 0.14.8601 的错误修复版。

- 从 R13 到 R2018 的 149 张图纸，读取结果与另一独立实现一致
- 还可写出 R2004、R2010、R2013、R2018（上游 0.14 只到 R2000）
- 也与 AutoCAD 自己保存的文件做过比较

修复会提交回上游，至今已有 10 个合并请求被接受。全部合并后，这个分支的使命就完成了。

[下载](https://github.com/monyuonyu/libredwg-fixes/releases/latest)（Linux、Windows、补丁）·[修复内容、验证方法、构建](docs/guide.zh-CN.md)

用于 [freecad-plus](https://github.com/monyuonyu/freecad-plus)。与 LibreDWG 相同，采用 GPL v3 或更高版本。
