# Pi 自定义速查

Pi 是在终端里使用的 AI 助手。经常重复说的话可以存成提示词模板，
反复执行的流程可以写成技能，需要改变 Pi 本身的行为时再用扩展。

[TOC]

## 配置位置

**个人配置默认放在 `~/.pi/agent/`；只给某个项目用的配置通常放在项目的 `.pi/` 下。**

| 想定制什么 | 个人配置 | 项目配置 |
| --- | --- | --- |
| 回答习惯、代码规范 | `~/.pi/agent/AGENTS.md` | `AGENTS.md` |
| 常用设置 | `~/.pi/agent/settings.json` | `.pi/settings.json` |
| 提示词模板 | `~/.pi/agent/prompts/` | `.pi/prompts/` |
| 技能 | `~/.pi/agent/skills/` | `.pi/skills/` |
| 扩展 | `~/.pi/agent/extensions/` | `.pi/extensions/` |
| MCP 工具服务 | `~/.pi/agent/mcp.json` | `.pi/mcp.json` |
| 界面主题 | `~/.pi/agent/themes/` | `.pi/themes/` |
| 快捷键 | `~/.pi/agent/keybindings.json` | — |
| 自定义模型 | `~/.pi/agent/models.json` | — |

> 项目里的 `AGENTS.md` 放在项目根目录，不放在 `.pi/` 里。
> Pi 也会读取工作目录及其上级目录中的行为规范；项目里的扩展、技能等资源则需要先信任项目。
> 手动修改配置后，在 Pi 对话框里输入 `/reload` 重新加载。

## 行为规范（AGENTS.md）

**每次对话都要遵守的习惯写在个人配置里，只有当前项目需要的约定写在项目里。**

| 适用范围 | 示例 |
| --- | --- |
| 个人 | 用中文回答，先说结论，再解释原因 |
| 个人 | 没有明确要求执行操作时，只给出命令 |
| 个人 | Git 提交信息用英文，遵循 Conventional Commits 规范 |
| 笔记仓库 | 新笔记先写用途，再放 `[TOC]`，每节先用一句话概括 |
| 毕业设计 | 说明数据集的位置、实验启动命令和结果保存目录 |

> `AGENTS.md` 给模型提供指令，不会改变文件权限。需要阻止某项操作时，
> 可以用扩展拦截相应的工具调用；限制文件访问还要靠系统权限或沙箱。

## 提示词模板（Prompt Templates）

**把常用提问保存成 Markdown 文件，文件名就是在 Pi 里输入的命令名。**

例如，把以下内容保存为 `~/.pi/agent/prompts/explain.md`：

```markdown
---
description: 用大白话解释一个知识点
---

请解释 $@。

1. 用一句话说明它解决了什么问题。
2. 用生活中的例子解释它的工作原理。
3. 给出一个实际应用场景，再指出一个常见误解。
```

在 Pi 里依次输入：

```text
/reload
/explain Transformer 注意力机制
```

`$@` 会替换成 `Transformer 注意力机制`。只取第一个参数用 `$1`，第二个用 `$2`。

| 模板文件 | 调用示例 | 可以写进模板的要求 |
| --- | --- | --- |
| `review.md` | `/review` | 审查暂存区的改动，按严重程度列出问题 |
| `commit.md` | `/commit` | 根据暂存区生成提交信息，不执行提交 |
| `paper.md` | `/paper 论文.pdf` | 概括研究问题、方法和结论 |
| `weekly.md` | `/weekly` | 根据本周提交整理进展、问题和下周计划 |
| `optimize.md` | `/optimize 提示词` | 补全目标、约束和输出格式 |
| `translate.md` | `/translate 原文` | 翻译并润色，保留术语和公式 |

> 这些都是自定义命令示例，不是 Pi 内置命令。模板只展开成一段提示词，不直接执行脚本。

## 技能（Skills）

**模板适合重复提问；任务有固定步骤、参考资料或配套脚本时，用技能更方便。**

例如，读论文时不只要摘要，还要核对实验数据和出处。
把以下内容保存为 `~/.pi/agent/skills/paper-reader/SKILL.md`：

```markdown
---
name: paper-reader
description: 阅读学术论文并核对实验结果。用户要求精读论文或比较实验数据时使用。
---

1. 说明论文要解决的问题，以及已有方法的不足。
2. 对照方法和实验部分，解释作者做了哪些改动。
3. 按数据集、评价指标、对比方法和本文结果整理表格，注明表号或页码。
4. 区分作者的结论和自己的判断。原文没有给出的数据标为「未报告」。
```

执行 `/reload` 后，既可以直接说「帮我精读这篇论文」，也可以指定技能：

```text
/skill:paper-reader 论文.pdf
```

| 技能示例 | 处理流程 |
| --- | --- |
| `literature-search` | 检索文献、去重、核对出处、整理引用 |
| `graduation-thesis` | 对照学校模板检查章节、图表编号和参考文献 |
| `code-review` | 读取项目规范、检查改动、核对测试覆盖情况 |
| `project-init` | 按项目类型建立目录、配置依赖、运行示例 |
| `knowledge-base` | 查找已有笔记、合并重复内容、补充相关链接 |
| `file-organizer` | 按文件类型列出移动计划，确认后再移动 |
| `english-learning` | 提取生词、解释语境、生成复习题 |

> Pi 会根据技能描述判断是否需要读取 `SKILL.md`。想明确使用某个技能时，
> 输入 `/skill:技能名`。技能可以带上脚本和参考资料，但不会自动获得读取 PDF 等能力。

## 扩展（Extensions）

**扩展是 Pi 加载的程序，能在工具调用前、文件修改后或一轮任务结束时执行操作。**

个人扩展通常用 TypeScript 编写，例如 `~/.pi/agent/extensions/notify.ts`。

| 想实现的功能 | 扩展可以怎么做 |
| --- | --- |
| 操作确认 | 调用删除工具前显示目标路径，拒绝后阻止这次调用 |
| 自动备份 | 修改文件前保存原始内容，方便恢复 |
| 操作日志 | 记录调用时间、工具名称和执行结果，过滤敏感参数 |
| 自动检查 | 修改代码后运行相关测试，把失败信息交给模型 |
| 完成通知 | 长任务结束后发送 macOS 通知 |
| 用量统计 | 在状态栏显示上下文占用、Token 用量和估算费用 |
| 计划模式 | 先限制为只读工具，确认方案后再开放写入工具 |
| 多智能体协作 | 让不同会话分别负责实现、测试和审查，最后汇总结果 |

> 扩展会在本机执行代码，只安装来源可信的扩展。
> 计划模式和多智能体协作需要自行实现或安装相应扩展。

## 工具（Tools）

**技能告诉 Pi 怎么做，工具让 Pi 能实际操作文件、浏览器或其他应用。**

| 接入方式 | 适用场景 | 示例 |
| --- | --- | --- |
| 内置工具 | 直接处理本地文件 | 读取笔记、修改代码、执行终端命令 |
| 命令行工具 | 已有可用的命令行程序 | 用 `gh` 查看 GitHub 上的 Issue 和 PR |
| MCP 服务 | 外部程序已经提供了可调用的工具 | 查询数据库、检索文献、读取日历 |
| 自定义扩展 | 需要自己定义参数和处理逻辑 | 按论文标题查询个人文献库，返回条目和附件路径 |

例如，整理文献时可以用 Zotero 查找论文，用 PDF 工具提取正文，
再按 `paper-reader` 的步骤整理成 Markdown 笔记，保存到 `~/Documents/MDS/`。

> 浏览器、桌面、邮件、日历等需要相应的工具和授权。只需要查资料时，优先授予只读权限。

## 主题与快捷键

**主题决定颜色，快捷键决定按键行为；要增加状态栏内容或交互菜单，用扩展。**

| 想改什么 | 在哪里改 |
| --- | --- |
| 切换主题、调整终端显示模式 | 在 Pi 里输入 `/settings` |
| 自定义文字、边框和代码高亮颜色 | `~/.pi/agent/themes/主题名.json` |
| 修改发送消息、切换模型等操作的按键 | `~/.pi/agent/keybindings.json` |
| 显示 Git 分支、任务进度或自定义菜单 | `~/.pi/agent/extensions/` |

## 模型选择

**已有模型直接用 `/model` 切换；要接入新的兼容服务，再配置 `models.json`。**

| 命令或按键 | 作用 |
| --- | --- |
| `/login` | 登录模型服务或配置 API 密钥 |
| `/model` 或 `Ctrl+L` | 打开模型列表，选择当前会话使用的模型 |
| `Ctrl+S` | 在模型列表里把选中的模型设为新会话的默认模型 |
| `/scoped-models` | 指定循环切换时包含哪些模型 |
| `Ctrl+P` | 在选定的模型之间循环切换 |

日常问答优先考虑速度和费用；复杂代码审查更看重推理能力；
读长论文时要看上下文窗口能否容纳正文、对话和工具返回的内容。

> 接入本地模型时，先确认服务能正常响应，操作见 [ollama.md](ollama.md)。
> 修改 `~/.pi/agent/models.json` 后，重新打开 `/model` 即可加载。
> `~/.pi/agent/auth.json` 保存登录凭据，不要分享或提交到 Git。

## 命令行进阶（CLI）

**在终端里输入 `pi` 可以和它对话；用 `pi -p` 则可以把它当作一条命令，
接收其他程序的数据，输出最终回答，然后退出。**

下面的 Shell 命令在终端里运行，不是在 Pi 对话框里输入。先试一条：

```bash
pi -p "用一句话解释什么是过拟合"
```

| 想做什么 | 用法 |
| --- | --- |
| 把上一条命令的输出交给 Pi | `命令 | pi -p "要求"` |
| 从文件读取内容，把回答写入文件 | `pi -p "要求" < 输入文件 > 输出文件` |
| 在 Python 里获取回答 | `subprocess.run()` |
| 在没有图形桌面的服务器上运行 | `ssh` 登录后运行 Pi |
| 对一批文件分别提问 | `for` 循环 |
| 任务结束后或定时运行 | `&&`、`cron` 或 macOS 的 `launchd` |
| 让程序跟踪执行过程 | `pi --mode json` |

> `-p` 是 `--print` 的简写，只改变交互方式，不代表只读。
> 只分析传入的文本时，可以加 `--no-tools`。发送日志或代码前先去掉密钥等敏感信息。

### 管道：把命令的输出交给 Pi

**`|` 把左边命令的输出送给右边的命令，省去复制粘贴。**

在 Git 仓库里，审查已经用 `git add` 暂存、准备提交的改动：

```bash
git diff --staged | pi --no-tools -p "检查这些改动，按严重程度列出问题"
```

把 `git diff --staged` 换成 `git diff`，就能检查已跟踪文件中尚未暂存的改动。
如果要分析很长的训练日志，可以只取最后 80 行：

```bash
tail -n 80 train.log | pi --no-tools -p "找出报错原因，给出排查步骤"
```

### 重定向：从文件读取，把回答保存到文件

**`<` 指定输入文件，`>` 把输出写到文件，`>>` 则追加到文件末尾。**

假设当前目录有一篇 `article.md`，把它的摘要另存为 `summary.md`：

```bash
pi --no-tools -p "用三点概括文章" < article.md > summary.md
```

也可以把管道和重定向连起来，先生成摘要，再把摘要翻译成英文：

```bash
pi --no-tools -p "概括研究方法和结论" < article.md |
  pi --no-tools -p "翻译成学术英语" > summary-en.md
```

> `>` 会在命令执行前清空已有的输出文件，即使运行失败也一样。
> 输入和输出不要写成同一个文件。上面的两步会分别调用模型。

### Python 调用：把回答当作变量使用

**用 `subprocess.run()` 启动 Pi，等它回答完，再用 Python 处理结果。**

例如，把训练指标传给 Pi，让它判断模型是否可能过拟合：

```python
import subprocess


result = subprocess.run(
  ["pi", "--no-tools", "-p", "判断是否可能过拟合，说明依据"],
  input="训练集准确率 99%，验证集准确率 72%",
  capture_output=True,
  text=True,
  check=True,
)

print(result.stdout.strip())
```

`input` 是传给 Pi 的内容，`result.stdout` 是最终回答。
`check=True` 表示命令返回非零退出码时抛出异常，避免把失败当成成功。

### 远程运行：在没有图形桌面的服务器上用 Pi

**通过 SSH 登录服务器后再启动 Pi，它就能在服务器上处理文件。**

把 `user@server` 换成自己的用户名和服务器地址：

```bash
ssh user@server
```

登录后，在服务器的实验目录中执行：

```bash
cd ~/experiments
tail -n 100 train.log | pi --no-tools -p "分析训练中断的原因"
```

如果只在 Mac 上装了 Pi，也可以在 Mac 终端执行下面的命令。
这时服务器只负责读取日志，Pi 在 Mac 上运行：

```bash
ssh user@server 'tail -n 100 ~/experiments/train.log' |
  pi --no-tools -p "分析训练中断的原因"
```

> Pi 在哪台机器上运行，就需要在哪台机器上安装并配置模型服务。
> 本机运行 Pi 不等于本地推理；使用云端模型时，传入的日志仍会发给模型服务商。

### 批量处理：每篇论文生成一份摘要

**用 `for` 循环逐个处理文件，每个文件单独调用一次 Pi。**

假设 `papers/` 下有多篇 Markdown 论文，运行后会在 `summaries/` 下得到同名摘要：

```bash
mkdir -p summaries
for file in papers/*.md; do
  summary=$(pi --no-tools -p "概括方法、结果和局限" < "$file") || break
  printf '%s\n' "$summary" > "summaries/${file##*/}"
done
```

`${file##*/}` 只保留文件名，例如把 `papers/a.md` 变成 `a.md`。
某次调用失败时，`break` 会停止循环，不写入这次的残缺回答。
先用两三篇试跑，确认摘要质量和用量后再处理全部文件。

### 自动化：任务成功后运行，或按时间运行

**用 `&&` 等前一个命令成功后再调用 Pi；需要按时执行时，把命令交给系统调度。**

例如，训练成功后自动分析日志。`2>&1` 把报错信息也写入同一份日志：

```bash
python3 train.py > train.log 2>&1 &&
  tail -n 100 train.log | pi --no-tools -p "总结最终指标和变化趋势"
```

如果训练失败，`&&` 后面的命令不会执行。只想在失败时分析报错，则把 `&&` 换成 `||`。

再比如，每周五 18:00 生成项目周报。先把下面的内容保存为 `~/weekly.sh`，
将项目路径和 Pi 路径换成实际值。Pi 路径可以在终端用 `command -v pi` 查看。

```bash
cd "$HOME/Projects/demo" || exit 1
git log --since="7 days ago" --oneline |
  /opt/homebrew/bin/pi --no-tools -p "按主题整理本周提交" \
    > "$HOME/Documents/MDS/weekly-$(date +%F).md"
```

先用 `/bin/zsh ~/weekly.sh` 手动试跑。确认结果后，运行 `crontab -e`，
在打开的定时任务表中加入以下两行：

```cron
PATH=/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin
0 18 * * 5 /bin/zsh "$HOME/weekly.sh"
```

> 定时任务不会自动加载交互式终端的 `~/.zshrc`，要确认它能找到 Pi、Node 和登录凭据。
> Mac 睡眠期间错过的 `cron` 任务不会补跑；需要唤醒后补跑时可用 `launchd` 的日历定时器。

### 结构化输出：让程序跟踪 Pi 的执行过程

**`-p` 只输出最终回答，`--mode json` 则按发生顺序输出一行一个 JSON 对象。**

例如，在有 `README.md` 的项目目录下记录一次任务，再用 `jq` 查看调用过的工具：

```bash
pi --mode json --tools read "读取 README.md 并概括项目用途" > events.jsonl
jq -r 'select(.type == "tool_execution_start") | .toolName' events.jsonl
```

第二条命令需要安装 `jq`。如果 Pi 调用了读取工具，就会看到 `read`。

> JSONL 是执行过程的记录，不是要求模型把最终回答写成 JSON。
> 事件中可能包含提示词、文件内容和工具参数，不要直接公开或提交到 Git。
