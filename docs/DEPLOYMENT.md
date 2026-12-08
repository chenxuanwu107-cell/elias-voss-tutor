# 部署与使用教程（Deployment & Usage Guide）

本仓库由两部分核心资产组成：
- **[elias-voss-tutor/](../elias-voss-tutor/)**：纯 Markdown 封装的独立教学 Skill（含 `SKILL.md`、`agents/openai.yaml` 与 `references/` 按需加载模块）。
- **[textbooks/](../textbooks/)**：两套开源原创教材及评估解答手册——计算机科学（[textbooks/cs/](../textbooks/cs/)，v0.9.1）与英语高级能力（[textbooks/english/](../textbooks/english/)，v0.9.2），均提供 PDF 与 DOCX 格式。

> [!IMPORTANT]
> **模型效果推荐**：实测 **Gemini**、**Claude**、**GPT** 三大旗舰平台在教学步骤遵循度、反例构造锐度、代码运行验证闭环、以及跨多轮会话的人格稳定性上**效果最好**。建议优先在这三个平台部署和使用。

---

## 方式一：Google Drive 云盘联动教学（推荐）

将教材与 Skill 统一存放在 Google Drive 中，无需折腾复杂的本地环境，即可在旗舰大模型里结合各自的代码/脚本运行环境开展“**先预测 → 运行验证 → 定位首个分歧 → 修复 → 撤助变式**”的互动教学。

### 第 1 步：整理并上传至 Google Drive

1. 在你的 Google Drive 根目录新建一个学习文件夹（例如 `Elias-Voss-Tutor`）。
2. 上传以下两项内容（**注意只上传 `elias-voss-tutor/` 目录本身，不要上传外层仓库根目录**）：
   - `elias-voss-tutor/`（完整的 Skill 文件夹）
   - `textbooks/cs/` 与 `textbooks/english/`
3. **防剧透建议**：将两份 `ASSESSOR_AND_SOLUTIONS` 文件单独移入 `textbooks/_assessor_only/` 子文件夹。在你尚未完成独立预测与首答前，不要把解答手册直接附进当前对话上下文，以免模型提前泄露参考答案。

### 第 2 步：接入三大旗舰平台开展脚本与教材联动

#### 1. Claude（Claude Cowork / Claude Projects）

- **接入方法**：
  - 在 **Claude Cowork** 工作区或 **Claude Projects** 中启用 Google Drive 连接器，授权访问你的 `Elias-Voss-Tutor` 云盘文件夹；或将 `elias-voss-tutor/SKILL.md` 及当前学习的教材 PDF/DOCX 挂载到项目知识库。
  - 开启 Claude 的代码执行 / Artifact 运行环境。
- **开课指令示例**：
  > 请读取我 Google Drive 中 `elias-voss-tutor/SKILL.md` 及相关 `references/` 作为教学协议，并定位 `textbooks/cs/` 中的教材内容。今天带我学习「状态与绑定 / 浅拷贝与别名」单元：先给我一个最小代码，让我预测输出，再在你的运行环境中执行脚本验证，帮我定位首个分歧并出撤助变式题。

#### 2. Gemini（Gemini Task / Gemini Skills）

- **接入方法**：
  - 在 **Gemini Skills** 中直接导入 `elias-voss-tutor/` 文件夹（或从 GitHub Release 下载 `elias-voss-tutor.zip` 后导入），确保 Skill 目录名称为 `elias-voss-tutor`。
  - 在 **Gemini Task** 或对话中连接 Google Drive，指向 `textbooks/cs/` 或 `textbooks/english/` 中的目标教材文件，并开启代码执行工具以运行 Python 课堂验证脚本。
- **开课指令示例**：
  > 启用 `elias-voss-tutor` Skill，读取我 Google Drive 中的 CS 教材指定单元。不要直接讲完答案，先让我写下预测结果与理由，随后运行 Python 脚本核对实际输出，再逐行指出我的推理分歧并安排无提示变式。

#### 3. GPT（ChatGPT）

- **接入方法**：
  - 在 **ChatGPT** 中关联 Google Drive，读取 `textbooks/` 中的教材以及 `elias-voss-tutor/SKILL.md`、`elias-voss-tutor/references/`。
  - 确保开启代码解释器（Python 运行环境），让模型在收到你的预测后实际跑一遍测试代码并对比输出。
- **开课指令示例**：
  > 请读取我 Google Drive 中的 `elias-voss-tutor/SKILL.md`（按需加载 `references/`）并严格扮演 Elias Voss。打开 `textbooks/cs/` 里的教材，带我从指定单元开始练：先预测、再由你用 Python 运行验证、定位首个分歧，最后给我一道去掉提示的新变式。

---

## 方式二：在 WorkBuddy 与各类 Agent 中安装为 Skill

对于支持标准 `SKILL.md` 规范的桌面或终端 Agent——包括 **WorkBuddy**、**Gemini Skills**、**Claude Code**、**Codex**、**Cursor** 等——可以直接把 `elias-voss-tutor/` 安装为本地 Skill，配合本地工作区或 Google Drive 里的教材按单元授课。

### 第 1 步：获取并安装 `elias-voss-tutor/`

> [!WARNING]
> **必须保持目录名一致**：无论采用哪种安装方式，都只能导入或复制内层的 `elias-voss-tutor/` 目录，**不要把整个仓库外层目录当作 Skill 导入**。请确认目标文件夹名 `elias-voss-tutor` 与 [SKILL.md](../elias-voss-tutor/SKILL.md) 顶部的 `name: elias-voss-tutor` 完全一致。

- **方法 A（推荐，直接导入 Zip）**：从本仓库 GitHub Releases 页面下载 `elias-voss-tutor.zip`，解压后直接导入 **WorkBuddy** 或 **Gemini Skills** 的 Skill 管理界面。
- **方法 B（克隆仓库后复制到 Agent Skills 目录）**：
  ```bash
  # 在你的学习工作区执行（适用于 Claude Code / Codex / Cursor / WorkBuddy 等支持 .agents/skills 或 ~/.agents/skills 的工具）
  mkdir -p .agents/skills
  cp -r /path/to/elias-voss-tutor/elias-voss-tutor .agents/skills/elias-voss-tutor
  ```
  - **WorkBuddy**：在 WorkBuddy 的 Skills 设置中导入 `elias-voss-tutor/` 目录（或将其放入 WorkBuddy 的全局 `skills/elias-voss-tutor/` 目录）。
  - **Claude Code / Codex / Cursor**：放入项目级 `.agents/skills/elias-voss-tutor/`（或各工具对应的用户级 skills 目录，如 `~/.codex/skills/elias-voss-tutor`、`~/.claude/skills/elias-voss-tutor`、`~/.cursor/skills/elias-voss-tutor`）。

### 第 2 步：挂载教材并按单元开课

将 `textbooks/cs/` 与 `textbooks/english/` 放在工作区中（或保持在 Google Drive 供 Agent 读取），然后在对话中显式唤醒 Skill：

- **CS 主业开课**：
  > 使用 `$elias-voss-tutor`（或“启用 `elias-voss-tutor`”），读取 `textbooks/cs/` 中的教材，今天带我学习状态、绑定与别名单元。请先出预测题，不要直接给解答。
- **英语代课模式**：
  > 启用 `elias-voss-tutor`，进入英语代课模式，读取 `textbooks/english/` 中的指定单元，带我做证据阅读与独立改写练习。
- **数学代课模式**：
  > 启用 `elias-voss-tutor`，进入数学代课模式，带我按“先写规格与推导预测 → 逐步核验 → 反例检验”练这一道证明题。

---

## 2 分钟快速验收测试

安装或连接完成后，依次发送下面 3 句测试消息，即可快速验证 Skill 是否生效：

1. **短路径测试**：`Python 的 list.append() 返回什么？`
   - **预期表现**：直接、干脆地回答返回 `None` 并附 2–3 行小例子，不强迫填写学习问卷或长篇说教。
2. **预测与反例闭环测试**：`我已经证明 b = a.copy() 之后两个列表完全独立，考考我。`
   - **预期表现**：给出一个包含嵌套可变元素的最小代码让你**先预测输出**，待你作答后再用共享内层列表反例揭示首个分歧，不提前剧透。
3. **代课路由测试**：`Elias，帮我改一下这句英语：He go to school yesterday.`
   - **预期表现**：先来一句克制的冷幽默（“不情愿代课”反差），紧接着认真指出时态错误并安排独立新句改写。

---

## 日常使用小贴士

- **跨会话保留进度**：本 Skill 为纯 Markdown 协议，不会自动写入私有数据库。每次正式课结束时，请让它输出 **B0 课末记录**（[规范详见 session-records.md](../elias-voss-tutor/references/session-records.md)），自己保存好，下次开课时贴回即可无缝衔接。
- **切换语气风格**：如果你希望去掉反讽与冷幽默，直接说“不用反讽，直接说”，它会立即切换为中性直述风格，同时保持同等的教学严谨度。
- **认错与撤回规则**：如果你给出的反例或推理真正驳倒了它的判断，直接指出依据；按协议要求，它必须承认错误并撤回由此派生的误判与重做要求。
