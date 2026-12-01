# 刘衡慧_C4B_交付清单

> 挑战：C4B 公众号文章生成技能　｜　交付日期：2026-12-01
> 一句话：把 starter kit 改造成一个能换主题、会自动生成目录、能自检的公众号排版流水线，并用它生成了可粘贴发布的成稿。

## 一、必交文件（对应 CHALLENGE.md「必须提交的文件」）

| 挑战要求 | 本目录文件 | 说明 |
| --- | --- | --- |
| 定制后的技能包 | `刘衡慧_C4B_wechat-publisher.skill`<br>`source/wechat-publisher-pro/` | 同一份技能的两种形态（压缩包 + 源码目录） |
| 公众号文章链接 | `刘衡慧_C4B_文章链接.md` | 发布包与三步发布流程 + 预览截图说明（链接栏待填） |
| 文章源文件 | `刘衡慧_C4B_文章源文件.md` | 转换前的 Markdown 原稿（含 front matter） |
| 转换后的 HTML | `刘衡慧_C4B_output.html` | 技能生成的公众号 HTML，自检 0 错误 |
| 教学说明 | `刘衡慧_C4B_教学说明.md` | 别人怎么装、怎么用、怎么改主题 |
| ⚡ AI 日志 | `刘衡慧_C4B_AI日志.md` | 六轮迭代全过程，含 skill-creator 流程与真实报错 |
| 拿来说明 | `刘衡慧_C4B_拿来说明.md` | 从 starter kit 拿了什么、改了什么、为什么 |

## 二、加分文件（对应 rubric 五个维度）

| 维度 | 支撑文件 |
| --- | --- |
| 内容质量（25） | `刘衡慧_C4B_output.html`、`刘衡慧_C4B_预览截图.png`、`刘衡慧_C4B_文章源文件.md` |
| 传播设计（20） | `刘衡慧_C4B_传播与数据追踪.md`（渠道/追踪表/互动设计/三篇选题排期） |
| 产物完整性（15） | 技能目录含 SKILL.md、2 个脚本、3 份参考、3 个测试用例、评测报告；本清单 |
| AI 使用质量（20） | `刘衡慧_C4B_AI日志.md`、`source/runs/`（各轮真实产物） |
| 复盘质量（20） | `刘衡慧_C4B_复盘AAR.md`（预期-实际-差距-原因-改进 + 失败经验） |

## 三、目录结构

```
刘衡慧_C4B_交付/
├── 刘衡慧_C4B_交付清单.md          ← 你正在看的文件
├── 刘衡慧_C4B_wechat-publisher.skill  ← 技能包（zip 格式，改后缀 .zip 可解压）
├── 刘衡慧_C4B_output.html          ← 公众号成品 HTML
├── 刘衡慧_C4B_output_知乎版.md       ← 同一篇内容的知乎格式（技能多格式输出）
├── 刘衡慧_C4B_output_纯文本.txt      ← 纯文本版
├── 刘衡慧_C4B_预览截图.png          ← 本地浏览器整页预览截图
├── 刘衡慧_C4B_封面图.png            ← 940×400 封面，可直接上传公众号
├── 刘衡慧_C4B_文章源文件.md
├── 刘衡慧_C4B_文章链接.md
├── 刘衡慧_C4B_教学说明.md
├── 刘衡慧_C4B_拿来说明.md
├── 刘衡慧_C4B_AI日志.md
├── 刘衡慧_C4B_复盘AAR.md
├── 刘衡慧_C4B_传播与数据追踪.md
├── 刘衡慧_C4B_传播数据.csv          ← 阅读/在看/转发/涨粉 追踪表
└── source/
    ├── c4b-wechat-publisher-starter/   ← 原版 starter kit（未改动，留作对照）
    ├── wechat-publisher-pro/           ← 定制技能源码
    │   ├── SKILL.md
    │   ├── scripts/wechat_publish.py
    │   ├── scripts/validate_output.py
    │   ├── scripts/run_eval.py
    │   ├── references/{themes,wechat_restrictions,publish_sop}.md
    │   └── tests/{cases/,eval_report.md}
    └── runs/
        ├── v1_smoke/    ← 第一次跑通 starter 样例（含 bug 修复前后对照）
        └── final/       ← 正式成稿的 html / 知乎 md / 纯文本
```

## 四、验收自查

| 检查项 | 结果 |
| --- | --- |
| 技能能一条命令跑通 | ✅ `python scripts/wechat_publish.py 文章.md --theme sunrise` |
| 成品 HTML 通过公众号限制自检 | ✅ 0 错误（禁用标签、class、缺失 style、图片宽度四类全过） |
| 已新增能力数量 | ✅ 7 项（主题、callout、目录、元数据、页脚、中文排版、多格式）+ 自检与批量 |
| skill-creator 流程 | ✅ 六轮迭代记录见 AI 日志 |
| 评测是否跑过 | ✅ `tests/eval_report.md`，3 用例 26 项检查全部通过 |
| 是否可被别人复用 | ✅ 改一个 `--theme` 就能变风格，不需要懂代码 |
