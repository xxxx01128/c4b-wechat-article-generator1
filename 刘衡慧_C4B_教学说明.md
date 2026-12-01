# 刘衡慧_C4B_教学说明

> 给拿到这个技能的人看的：怎么装、怎么跑、怎么改成你自己的样子。

## 一、这个技能干什么

把 Markdown 或 Word 文档，转成**能直接粘进公众号编辑器**的 HTML：自动套主题、生成目录、识别 callout、修正中文排版、跑一遍合规自检。顺带输出知乎 Markdown 和纯文本。

一条命令，不需要你懂 HTML 或 Python。

## 二、安装（3 步，约 2 分钟）

**第 1 步：拿到技能目录**

`刘衡慧_C4B_wechat-publisher.skill` 把后缀改成 `.zip` 解压，得到 `wechat-publisher-pro/` 目录。

**第 2 步：放进技能目录**

```bash
# macOS / Linux
cp -r wechat-publisher-pro ~/.claude/skills/
# 或放进你所用 Agent 的 skills 目录（如 workspace/.user_skills/）
```

**第 3 步：装依赖**

```bash
pip install markdown beautifulsoup4 python-docx lxml
```

依赖没装也能跑——脚本会自己检测并补装；但公司网络受限时建议提前装。

## 三、跑第一篇（复制粘贴即可）

```bash
cd wechat-publisher-pro
python scripts/wechat_publish.py 你的文章.md --theme sunrise
```

终端会打印：

```
✅ 已生成：你的文章标题
   [html] 你的文章_wechat.html
🔎 自检：通过（0 处错误）
```

然后用浏览器打开那个 html，`Ctrl+A` `Ctrl+C`，到公众号编辑器 `Ctrl+V`，手机上预览，发布。

## 四、源文件怎么写

顶部写一段 front matter（不写也行，会退回用第一个标题当文章名）：

```markdown
---
title: 文章标题
author: 你的名字
date: 2026-12-01
abstract: 一句话摘要
theme: ink
---

## 第一节
正文……

### 小节
正文……

> [!NOTE] 知识点
> 这里会变成一个带图标的蓝色框。
```

三条硬规则：

1. **段落之间留空行**（不要靠单换行分段，脚本不用 `nl2br`）。
2. **不要手写"01"序号**，标题编号由脚本自动生成。
3. **图片用相对路径**，预览会自动内嵌；粘贴到公众号后需在素材库重新上传。

## 五、改主题：改一个词

```bash
python scripts/wechat_publish.py 文章.md --theme ink       # 墨绿长文
python scripts/wechat_publish.py 文章.md --theme blossom   # 樱粉生活向
python scripts/wechat_publish.py 文章.md --theme minimal   # 极简干货
```

想做**自己的专属风格**：打开 `scripts/wechat_publish.py`，找到 `THEMES` 字典，复制 `sunrise` 那一段改五个色值（`title / h2 / h3 / body / accent`），加个名字，就能用 `--theme 你的名字` 调出来。色板参考见 `references/themes.md`。

## 六、常用参数

| 参数 | 作用 |
| --- | --- |
| `-o 文件路径` | 指定输出 HTML 路径 |
| `--outdir 目录` | 输出到指定目录 |
| `--formats html,zhihu,text` | 同时出公众号 HTML、知乎 MD、纯文本 |
| `--no-toc` / `--no-footer` | 关掉目录 / 页脚 |
| `--batch` | 批量转换一个目录下的所有 md 和 docx |
| `--strict` | 自检不通过时返回非零退出码（接 CI 用） |

## 七、自检怎么读

每次运行会生成 `check_report.json`，终端也会打印结论。四项硬错误：

| 报错 | 意思 | 怎么办 |
| --- | --- | --- |
| 禁用标签 `<div>` | 源文件里写了 HTML 容器 | 改回 Markdown 语法 |
| 残留 class | 手动写了 class | 删掉，公众号不认 |
| `<p>` 缺少 inline style | 某个元素没被套上样式 | 看报错文本片段，多半是手写了 `<p>` |
| 图片缺少 max-width:100% | 手写 `<img>` 漏了 | 删掉手写标签，用 Markdown 图片语法 |

外链图片只会给警告不报错——因为它不致命，但会裂图。

## 八、跑评测（改完脚本必做）

```bash
python scripts/run_eval.py
```

跑 3 个用例（基础 / callout / Word 文档），共 26 项断言，结果写到 `tests/eval_report.md`。全过才算没改坏东西。

## 九、常见问题

| 问题 | 原因 |
| --- | --- |
| 标题多出一层 | 源文件写了 `# H1`，它被当作文章标题吃掉了；正文小节请用 `##` |
| 字之间多了空格 | 中英文间距规范，预期行为 |
| 段落挤在一起 | 源文件没空行分段 |
| 贴进去样式掉色 | 复制时用了"纯文本粘贴"，重新全选复制 HTML |
| 图片显示不出来 | 公众号不收 base64，去素材库重新上传 |
| 表格变宽挤成一坨 | 手机端建议不超过 4 列，拆成两段 |
