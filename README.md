# 飞书文档转 Markdown Skill

这个仓库是一个可分享的 Codex Skill。

作用很简单：

- 给它一个飞书云文档链接
- 它会把内容导出成你本地的 `.md` 文件
- 文档里的图片也会一起下载到本地

它不是靠“复制页面上看得到的文字”来做，而是优先读取飞书页面内部的文档结构，所以比普通 DOM 抓取更容易拿到完整内容。

## 适合什么场景

- 你有一个飞书 `docx` 或 `wiki` 链接
- 你想把内容保存成 Markdown
- 你之前试过复制网页内容，但总是缺段落、缺图片、缺待办列表

## 使用前准备

先安装依赖：

```bash
python3.11 -m pip install playwright markdownify
python3.11 -m playwright install chromium
```

## 最简单的用法

导出一个链接：

```bash
python3.11 scripts/export_feishu_doc_to_md.py 'https://my.feishu.cn/wiki/XXXX'
```

批量导出：

1. 在仓库根目录新建 `links.txt`
2. 每行放一个飞书链接
3. 运行：

```bash
python3.11 scripts/export_feishu_doc_to_md.py
```

## 结果会放在哪里

- Markdown：`downloads/文档标题/文档标题.md`
- 图片：`downloads/文档标题/images/`

## 第一次运行时会发生什么

脚本会启动一个单独的 Chrome 调试窗口。

- 第一次需要你在这个窗口里登录飞书
- 登录状态会保存在本地
- 以后再次导出时，一般不用重复登录

## 给 Codex 当 Skill 用

仓库里已经带了 `SKILL.md` 和 `agents/openai.yaml`，可以直接作为 Skill 使用。

## 说明

更底层的实现思路见：

- [SKILL.md](./SKILL.md)
- [references/runtime-model-notes.md](./references/runtime-model-notes.md)
