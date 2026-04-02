# AIPM Skills — AI 产品经理技能包

> 让 AI 助手拥有顶级产品经理的思维方式。
> Give your AI assistant the mindset of a world-class product manager.

---

## 🇨🇳 中文说明

### 这是什么？

这是一个给 [Claude Code](https://claude.ai/code)（Anthropic 出品的 AI 编程助手）使用的**技能包（Skills）**合集。

安装后，你可以直接用自然语言向 AI 提问产品决策问题，AI 会像一位资深产品专家一样，用具体的框架、数据和案例来回答你，而不是给出模糊笼统的建议。

### 目前包含的技能

| 技能 | 说明 |
|------|------|
| **lenny-advisor** | 基于 Lenny Rachitsky（前 Airbnb 增长 PM、全球最受欢迎的产品管理博主）6 年以上的文章和 200+ 期播客，提炼出的产品决策顾问。覆盖：产品市场匹配（PMF）、增长策略、用户留存、市场平台策略、产品优先级、团队管理、PLG 与 B2B 策略、行为设计等 8 大领域。 |

### 安装步骤

> 前置条件：你的电脑上需要先安装好 Claude Code。如果还没有安装，请访问 https://claude.ai/code 按提示操作。

**第一步：打开终端**

- Mac：按 `Command + 空格`，输入"终端"或"Terminal"，回车打开
- Windows：按 `Win + R`，输入 `cmd`，回车打开

**第二步：复制并运行以下命令**

把下面这行命令整体复制，粘贴到终端里，按回车执行：

```bash
git clone https://github.com/ziyizhang514/aipm-skills.git ~/.claude/skills/aipm-skills
```

这行命令的作用是：把技能包下载到 Claude Code 能识别的目录下。

**第三步：验证安装**

打开 Claude Code，输入以下内容试试：

```
我们的产品日活在下降，该怎么分析和应对？
```

如果 AI 用"留存基准数据""Racecar 增长框架"等具体方法来回答你，说明安装成功了。

### 卸载方法

如果不想用了，在终端运行：

```bash
rm -rf ~/.claude/skills/aipm-skills
```

---

## 🇬🇧 English

### What is this?

This is a collection of **Skills** for [Claude Code](https://claude.ai/code) — an AI coding assistant made by Anthropic.

Once installed, you can ask product decision questions in plain language. Instead of vague, generic advice, the AI will respond like a seasoned product expert — with specific frameworks, benchmarks, and real-world examples.

### Skills Included

| Skill | Description |
|-------|-------------|
| **lenny-advisor** | A product decision advisor distilled from 6+ years of Lenny Rachitsky's newsletters and 200+ podcast episodes. Lenny is a former Airbnb growth PM and runs the world's most popular product management newsletter. Covers 8 domains: Product-Market Fit, Growth Strategy, Retention, Marketplace Dynamics, Product Prioritization, Team & Leadership, PLG & B2B GTM, and Behavioral Design. |

### Installation

> Prerequisite: You need Claude Code installed on your computer. If you don't have it yet, visit https://claude.ai/code and follow the instructions.

**Step 1: Open your terminal**

- Mac: Press `Command + Space`, type "Terminal", and hit Enter
- Windows: Press `Win + R`, type `cmd`, and hit Enter

**Step 2: Run the following command**

Copy and paste this entire line into your terminal, then press Enter:

```bash
git clone https://github.com/ziyizhang514/aipm-skills.git ~/.claude/skills/aipm-skills
```

This downloads the skill pack into the folder where Claude Code looks for skills.

**Step 3: Verify it works**

Open Claude Code and try asking:

```
Our product's DAU is declining. How should we analyze and respond?
```

If the AI responds with specific methods like "retention benchmarks" or "the Racecar Growth Framework", the installation was successful.

### Uninstall

To remove the skill pack, run in your terminal:

```bash
rm -rf ~/.claude/skills/aipm-skills
```

---

## Contributing

欢迎贡献新的产品经理技能包！请提交 Pull Request。

Contributions of new PM skills are welcome! Please submit a Pull Request.

## License

MIT
