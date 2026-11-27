# Petroleum Writing Skills · 石油科技写作润色

版本 1.2.0。根据**输出语言**选择技能。用中文写报告时选择中文版。将中文论文段落改写为英文时选择英文版。

|用途|入口|
|---|---|
|中文论文、学位论文、技术报告及图表文字|[petroleum-polish-zh](petroleum-polish-zh/SKILL.md)|
|英文论文、技术报告及中译英|[petroleum-polish-en](petroleum-polish-en/SKILL.md)|

每套技能含油藏与钻完井、地质、地球物理的参考页。论文和报告改写示例使用独立虚构的工况和数值。期刊出处通过公开链接给出，基础润色所需的用词规则和例句均随包提供。投稿格式查目标刊现行官方指南。

## 安装与使用

1. 在 [Releases](https://github.com/mochaccinowww-glitch/petroleum-writing-skills/releases/latest) 下载 ZIP 并解压，用 Codex 打开含 `AGENTS.md` 的目录。发送“开始”可查看试写，也可以直接贴上原文并注明输出语言。
2. 要在另一个项目里用，把 `petroleum-polish-zh` 或 `petroleum-polish-en` 整个目录复制到该项目根目录的 `.agents/skills/`。两套可以单独安装。希望在多个项目里使用时，将所需目录复制到用户主目录下的 `.agents/skills/`。请连同 `SKILL.md` 一起保留 `references/`。
3. 在目标项目打开 Codex，输入 `$petroleum-polish-zh`（中文）或 `$petroleum-polish-en`（英文），再发送原文和编辑要求。如果技能没有出现，重启 Codex。也可以直接让 agent 读取所选目录的 `SKILL.md`。[Codex 官方技能指南](https://developers.openai.com/codex/skills)

> 用 `$petroleum-polish-zh` 润色这段地震解释结果，准备放入中文技术报告。保留时间窗、层位和异常解释的不确定性。

## English quick start

Two standalone editing skills for petroleum engineering, geology, and applied geophysics. Use [`petroleum-polish-zh`](petroleum-polish-zh/SKILL.md) for Chinese output and [`petroleum-polish-en`](petroleum-polish-en/SKILL.md) for English editing or Chinese-to-English rewriting.

1. Download and extract the ZIP from [Releases](https://github.com/mochaccinowww-glitch/petroleum-writing-skills/releases/latest). Open the folder containing `AGENTS.md` in Codex and type **start** for an example, or paste your text and specify the output language.
2. To install either skill, copy its entire folder to `.agents/skills/` in your project root or under your home directory. Keep `SKILL.md` and `references/` together.
3. In the target project, type `$petroleum-polish-zh` or `$petroleum-polish-en` and provide the passage or file to edit. If the skill does not appear, restart Codex. A file-aware agent can also read the chosen `SKILL.md` directly.

> Use `$petroleum-polish-en` to revise this abstract for a reservoir engineering paper. Keep the comparison period, units, and stated limits on interpretation.

The terminology notes and fictional examples ship with each skill. Editing uses the material supplied or designated for the current task. Public citations provide examples of technical usage. For submission formatting, consult the target journal's current author instructions.
