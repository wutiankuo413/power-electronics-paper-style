# 电力电子论文语言与排版

**Power Electronics Paper Style** 是一套用于中英文电力电子论文的编辑 Skill。它帮助作者删去不必要的解释，统一专业搭配、图表标注和公式样式，检查双栏排版。适用于改一段英文、审一张图或对照模板做交稿检查。

A Chinese-language editing skill for power electronics manuscripts in Chinese or English. It includes 48 contextual phrasing examples and a checklist for figures, equations, tables, and two-column layouts.

## 改写示例

原句

> It should be noted that this agreement is only approximate and applies only to the current range shown.

改写

> The two curves nearly coincide over the current range shown.

这里保留了“近似”和“图示电流范围”两个限定。像“为使版面更紧凑，两幅子图采用并排布局”这样的制作说明，可以整句删去。

## 使用

将仓库中的 [skills/power-electronics-paper-style](skills/power-electronics-paper-style) 整个文件夹复制到你的技能目录，保留其中的 `SKILL.md`、`agents` 和 `references`。例如，个人 Codex 技能目录可以使用 `~/.codex/skills/`，若已自定义技能目录则按本机设置放置。也可让支持 GitHub 安装的技能安装器读取下列路径。

```text
https://github.com/wutiankuo413/power-electronics-paper-style/tree/main/skills/power-electronics-paper-style
```

在已加载技能的会话中试用

```text
请用 $power-electronics-paper-style 润色这段英文，保留技术含义、条件和数值。
删除读者无需知道的操作过程，直接给出改稿。
```

```text
请用 $power-electronics-paper-style 检查这组双栏图的标注位置和字号。
先给出修改建议，暂不改原图。
```

也可以直接阅读下面的 Markdown 文件。核心规则和例句可离线使用，无需安装脚本依赖。

## 内容

| 资料 | 用途 |
| --- | --- |
| [Skill 入口](skills/power-electronics-paper-style/SKILL.md) | 按任务选择规则，控制改写范围与详略 |
| [语言习惯](skills/power-electronics-paper-style/references/language.md) | 处理机械表达、过度声明和不必要的技术细节 |
| [中英搭配](skills/power-electronics-paper-style/references/expressions.md) | 按完整短语和句法位置查阅 48 组例子 |
| [图表标注](skills/power-electronics-paper-style/references/figures.md) | 区分子图说明、图例、局部标记、表题与表注 |
| [公式与双栏](skills/power-electronics-paper-style/references/layout.md) | 核对符号、字号、分页和导出效果 |
| [交稿检查单](skills/power-electronics-paper-style/references/check.md) | 按本次修改范围选用检查项 |

## 编辑原则

- 优先写清问题与关键做法。可替换的程序步骤通常可以省去，必要条件和关键判据要保留。
- 按句法选择专业搭配。比如开关动作的图中标题用 *Turn-on*，正文里的动作写 *The device turns on.*
- 没有指定模板时，子图编号与短标题一起放在各自下方居中。测点标注跟随测点，图例避开数据。
- 版式偏好以目标期刊和作者要求为准。示例仅供编辑参考，实际导出检查需要能访问成稿及相应渲染工具。

## 贡献与许可

欢迎通过 Issue 或 Pull Request 提供原创或已获授权的改写示例。建议同时给出使用场景、原写法、改写和应保留的限定。请先移除未公开稿件中的身份信息与保密内容。

[MIT License](LICENSE)
