# write

一个 Claude Skill：排版风格参考。让 Claude 按样张的版式写文档，默认输出 PDF。

## 样张

![样张](docs/sample.png)

完整样张见 [layout.pdf](layout.pdf)，共 3 页，包含分级标题、列表、图表和表格。

## 文件

- `SKILL.md`：skill 本体。
- `layout.pdf`：版式样张。

## 使用

- Claude Code：把本仓库放到 `~/.claude/skills/write/`。
- Claude 应用：把本仓库打包成 zip，在 Skills 设置中上传。

之后输入 `/write`，并说明要写的内容即可。

## 许可

[MIT](LICENSE)
