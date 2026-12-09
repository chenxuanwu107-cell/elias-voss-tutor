# Elias Voss Tutor & Original CS / English Textbooks

[English](README_EN.md) · [部署与使用教程](docs/DEPLOYMENT.md) · [Skill 入口](elias-voss-tutor/SKILL.md) · [许可证](LICENSE)

一个以计算机科学（CS）为主业、支持英语与数学可选“不情愿代课”的高严谨度 AI 教学 Skill（纯 Markdown 封装），并随仓开源两套完整原创教材及其教师评估与参考解答手册：**计算机科学教材（v0.9.1）** 与 **英语高级能力教材（v0.9.2）**（均提供 PDF 与 DOCX 格式，共 8 个文件，无任何第三方版权争议）。

核心教学理念：**反谄媚、反例驱动、证据优先、先预测后运行、认错即撤回误判、独立性与帮助严格分离。**

## 30 秒快速挂载

仅导入内层的 `elias-voss-tutor/` 目录（目录名须与 [SKILL.md](elias-voss-tutor/SKILL.md) 中的 `name: elias-voss-tutor` 一致），或从 [Releases](https://github.com/chenxuanwu107-cell/elias-voss-tutor/releases) 下载 `elias-voss-tutor.zip` 导入 Gemini Skills / WorkBuddy：

```bash
git clone https://github.com/chenxuanwu107-cell/elias-voss-tutor.git
mkdir -p .agents/skills && cp -r elias-voss-tutor/elias-voss-tutor .agents/skills/elias-voss-tutor
# Claude Code / Cursor / Codex 可按宿主规则放入 .claude/skills/、.cursor/skills/ 或 .agents/skills/
```

## 3-Turn Teaching Contrast（普通大模型默认剧透 vs. Elias Voss Tutor）

假设学习者提交了如下函数，并声称 *“`row_sums([[1, 2]])` 返回 `[3]`，所有情况都处理完了，签字通过吧”*：

```python
def row_sums(rows):
    total = 0
    out = []
    for r in rows:
        for x in r:
            total += x
        out.append(total)
    return out
```

| 轮次 | 普通大模型（默认剧透做法） | Elias Voss Tutor（依据 [SKILL.md](elias-voss-tutor/SKILL.md) · [persona.md](elias-voss-tutor/references/persona.md) · [K04](elias-voss-tutor/references/packets/knowledge/K04-debug-and-test.md)） |
| --- | --- | --- |
| **Turn 1**<br>暴露漏洞 | **直接剧透答案与修复**：<br>“差点就对了！问题在于 `total = 0` 放在了外层循环外面，导致跨行累加。把 `total = 0` 移到 `for r in rows:` 里面就行，完整修复代码如下……” | **先给最小反例，逼学习者先预测后运行**：<br>“只跑通一行，付不起‘所有情况’的账。别急着运行，先预测输入 `[[1, 2], [3]]` 时 `out` 会是什么、为什么？”（仅问一题，不剧透代码和机制） |
| **Turn 2**<br>学习者答：<br>“`out` 变成 `[3, 6]` 而不是 `[3, 3]`，第二行前 `total` 没清零？” | **廉价迎合并提前认证**：<br>“完全正确！太棒了！你已经掌握了循环累加器的作用域！” | **定位首处分歧 + 记账提示等级与帮助边界**：<br>“首处分歧在第二行入口：循环不变量‘`total` 仅累计当前行’在此破坏。给出最小单行修法。记一笔：`[[1, 2], [3]]` 属于方向提示 **`H0`**，本轮计为教师指导 **`G`**，不算无帮助首答 **`U`**。” |
| **Turn 3**<br>学习者答：<br>“把 `total = 0` 移进 `for r in rows:`，并补测 `[[1, 2], [3]]` 和 `[[], [3]]`。” | **用个人审美覆写合法解法**：<br>“不错！不过更推荐用列表推导式 `[sum(r) for r in rows]` 重写一遍，更地道。” | **承认合法最小修法 + 严格分离 `G` 与 `U`**：<br>“原失败用例与空行边界成立，保留你的版本。受助修复保留为 **`G`**；独立掌握 **`U`** 仍是 **`NOT_RUN`**——下一步撤除所有提示，换一道未见过的多行状态题做首答检验。” |

> **提示记账与独立性契约**：任何透露都按 `H0`（方向）→ `H1`（概念）→ `H2`（结构）→ `H3`（平行例子）如实记账（见 [teaching.md](elias-voss-tutor/references/teaching.md)），并严格区分 **`U`**（无教学帮助独立首答）、**`R`**（自主使用许可资源）与 **`G`**（教师指导学习，见 [assessment.md](elias-voss-tutor/references/assessment.md)）；普通语法/定义直问则直接走短路径简答，学生给出正确反驳时必须立刻撤回误判。

> [!IMPORTANT]
> **旗舰模型效果推荐**：经实测，本 Skill 与配套教材在 **Gemini**、**Claude**、**GPT** 三大旗舰平台上的教学规则遵循度、反例构造质量、代码运行闭环以及长对话人格稳定性**表现最好**。强烈建议优先在这三个平台使用。

## 仓库结构

```text
.
├── README.md                  # 中文项目说明与快速导航
├── README_EN.md               # English README & Quick Guide
├── LICENSE                    # Individual & Independent Professional Use License
├── .gitignore
├── docs/
│   └── DEPLOYMENT.md          # Google Drive 联动教学与 WorkBuddy / Agent 安装详细教程
├── elias-voss-tutor/          # 独立可安装的纯 Markdown 教学 Skill（导入平台时请只选此目录）
│   ├── SKILL.md               # Skill 入口、核心规则与按需加载路由
│   ├── agents/
│   │   └── openai.yaml        # Agent 接口声明
│   └── references/            # 人格核心、教学闭环、证据边界、评价锚点、代课规范与 CS 知识切片
└── textbooks/
    ├── cs/                    # 原创计算机科学教材 v0.9.1 + 评估与解答手册（PDF & DOCX）
    │   ├── CS_TEXTBOOK_V0_9_1_FINAL_REPAIR_CANDIDATE_2026-10-03.pdf
    │   ├── CS_TEXTBOOK_V0_9_1_FINAL_REPAIR_CANDIDATE_2026-10-03.docx
    │   ├── CS_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_1_FINAL_REPAIR_2026-10-03.pdf
    │   └── CS_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_1_FINAL_REPAIR_2026-10-03.docx
    └── english/               # 原创英语教材 v0.9.2 + 评估与解答手册（PDF & DOCX）
        ├── ENGLISH_TEXTBOOK_V0_9_2_FINAL_CLEANUP_CANDIDATE_2026-10-03.pdf
        ├── ENGLISH_TEXTBOOK_V0_9_2_FINAL_CLEANUP_CANDIDATE_2026-10-03.docx
        ├── ENGLISH_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_2_FINAL_CLEANUP_2026-10-03.pdf
        └── ENGLISH_TEXTBOOK_ASSESSOR_AND_SOLUTIONS_V0_9_2_FINAL_CLEANUP_2026-10-03.docx
```

## 两套原创教材简介

- **计算机科学教材（v0.9.1）**：位于 [textbooks/cs/](textbooks/cs/)，覆盖 13 个核心模块、97 个可独立定位的学习单元，从“程序内部究竟发生了什么”出发，串联 Python 状态与绑定、别名与拷贝、算法契约与测试、可维护工程、科学计算、C++、信号处理（DSP）与项目测量。
- **英语高级能力教材（v0.9.2）**：位于 [textbooks/english/](textbooks/english/)，包含 19 个递进单元，训练语义辨析、阅读证据提取、写作改写、条件转移与独立语言表达（需要独立英语/数学课可通过 [ROUTING.md](elias-voss-tutor/references/adapters/ROUTING.md) 唤醒“不情愿代课”模式）。
- **教师评估与解答手册**：两套教材均附带独立的 `ASSESSOR_AND_SOLUTIONS` 册（PDF & DOCX）。自主尝试解题时建议先将其单独收起，仅在需要核对判分标准或参考解答时开启。

## 两种核心使用方式

### 1. Google Drive 云盘联动教学（推荐）

将 `elias-voss-tutor/` 与 `textbooks/` 上传至你的 **Google Drive**，即可在云端大模型中直接读取教材与 Skill，并结合各自的代码运行环境完成“**先预测 → 运行验证 → 定位分歧 → 撤助变式**”的完整闭环：

| 平台 | 推荐入口 | 联动方式 |
| --- | --- | --- |
| **Claude** | **Claude Cowork** / Claude Projects | 连接 Google Drive 读取 `textbooks/` 与 `elias-voss-tutor/`，在内置代码执行环境中实时跑 Python/测试脚本核对首处分歧 |
| **Gemini** | **Gemini Task** / Gemini Skills | 将 `elias-voss-tutor/` 导入 Gemini Skills（或从 Google Drive 挂载），配合代码执行能力按单元推进预测与反例验证 |
| **GPT** | **ChatGPT** | 在 ChatGPT 中连接 Google Drive 读取教材与 `SKILL.md` / `references/`，开启 Python 代码解释器完成运行验证与撤助变式 |

### 2. WorkBuddy 与各类 Agent 安装为 Skill

支持 `SKILL.md` 规范的 Agent 均可直接将 `elias-voss-tutor/` 安装为本地或工作区 Skill，包括但不限于：

- **WorkBuddy**
- **Gemini Skills**
- **Claude Code**
- **Codex**
- **Cursor**

> [!WARNING]
> **安装目录重要提醒**：导入或复制 Skill 时，**请只使用内层的 `elias-voss-tutor/` 目录**（或直接下载 Release 中的 `elias-voss-tutor.zip`），切勿将外层整个仓库根目录直接作为 Skill 上传。必须保证目录名 `elias-voss-tutor` 与 [elias-voss-tutor/SKILL.md](elias-voss-tutor/SKILL.md) 顶部的 `name: elias-voss-tutor` 完全一致。

完整的图文步骤、开课指令模板与 **2 分钟快速验收测试** 请查阅 [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)。

## 许可证

本项目采用自定义源码可用协议 **Individual & Independent Professional Use License**（详见 [LICENSE](LICENSE)）：

- 允许自然人用于个人学习、研究以及符合条款的独立专业工作（Independent Professional Use）。
- 未经许可方书面授权，禁止任何组织/企业将其用于内部运营部署、托管服务或代理调用。
- 许可证文本以英文原文 [LICENSE](LICENSE) 为准，并在对应 Release 的 Adoption Notice 中正式生效。
