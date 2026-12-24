# Boss 技能框架教学文档

> 写给第一次接触本仓库的人：它到底是什么、怎么运作、安装时动了哪些文件、装完之后命令在哪里敲。
> 本文是 [README.md](./README.md) 的「教学版」——README 是说明书，这里负责把你教会。

---

## 0. 先给结论：三句话版本

1. **它是一个「技能图书馆 + 查号台」**：几十个 Agent 技能都收在仓库里，但 Claude 每次启动只认识一个叫 `boss` 的前台技能，其余技能用到才查、查到才读，避免几十条技能描述白白占掉上下文。
2. **`boss` 同时是一个普通的命令行程序**：安装后它就在你的 PATH 里，你自己在 PowerShell / cmd / zsh / Git Bash 里可以直接敲；Claude 在会话里执行的是**同一个命令**。它不是 Claude 专属的东西。
3. **安装 = 建链接 + 挂钩子 + 准备运行时 + 同步技能**：一次性把 `~/.claude/skills` 指向本仓库、往 `~/.claude/settings.json` 写一个开机提示钩子、下载一套独立工具链、把第三方技能拉到本地。装完之后日常基本**零维护**。

下面逐层展开。

---

## 1. 它解决什么问题

### 1.1 背景：技能（Skill）是什么

Claude Code、Antigravity 这类 Agent 工具都支持「技能」：一个文件夹，里面放一个 `SKILL.md`（说明书正文），可选再带 `references/`（更深的参考）、`scripts/`（可执行脚本）等。Agent 启动时会扫描技能目录，把每个技能的名字和描述塞进系统提示，需要时把 `SKILL.md` 正文读进上下文照着做。

### 1.2 痛点：技能一多，全量常驻就是灾难

常见的玩法是把所有技能平铺在一个目录里（比如直接堆几十个文件夹到 `~/.claude/skills/`）。后果：

- **Token 白烧**：几十条技能描述常驻系统提示，而你一次通常只用一两个；
- **注意力稀释**：候选越多，模型越容易挑错技能；
- **规则打架**：多个技能对同一件事说法不一致时，没有优先级机制；
- **不敢多装**：最后被迫做减法，技能库永远大不起来。

### 1.3 Boss 的答案：只暴露一个入口

本仓库把所有技能收进 `registry/`（图书馆书库），只让 Claude 默认认识一个前台技能 `boss`（查号台），它的全部常驻成本只有一行描述——「技能路由器，当需要调用技能时先用此技能查找」，几十 token，恒定不变。

真正要干活时，才按需一层层展开——这就是 README 里说的**渐进式披露**。

---

## 2. 核心原理：三层渐进式披露

每一层只在上一层明确指向时才展开，每一层只付一次代价：

```
┌─────────────────────────┐    ┌───────────────────────────┐    ┌──────────────────────────────┐
│ ① 常驻（几十 token）        │    │ ② 查阅（一次性）             │    │ ③ 装载（按需逐层）               │
│                           │    │                            │    │                               │
│ boss 技能的描述：           │ →  │ 运行 boss search-skills     │ →  │ 只读选中技能的 SKILL.md；        │
│ "要用技能，先查我"          │    │ "<关键词>"                  │    │ 文件指向 references/、scripts/  │
│ （任务不明确就先             │    │ 得到前 5 个候选+绝对路径；     │    │ 时才继续往下读；用完即丢，         │
│   boss list-skills 看分类）│    │                            │    │ 下个会话从头开始。                │
└─────────────────────────┘    └───────────────────────────┘    └──────────────────────────────┘
```

### 2.1 一次真实调度的全过程

假设你对 Claude 说：「帮我写 Vue 单测」。背后发生的事：

1. Claude 看到（且只看到）`boss` 这一个技能，按它的指引提炼关键词；
2. 执行 `boss search-skills "单测 unit test vitest"`；
3. CLI 扫描 `registry/` 下全部技能（含第三方下载的），按「命中关键词个数 × 字段权重 × 词稀有度」打分排序，输出前 5 个候选和**可直接读取的绝对路径**：

   ```
   🔎 3 个匹配技能
   1. 🎯 C:\Users\yinxi\.agents\skills\registry\.synced\dev\frontend\vitest\SKILL.md
      为 Vue 项目编写测试……
   2. 🎯 C:\Users\yinxi\.agents\skills\registry\.synced\dev\frontend\vue-testing-best-practices\SKILL.md
      Vue 官方测试最佳实践……
   ...
   ```

4. Claude 按描述挑**最匹配的 1 个**（确有互补需要时最多再加 1 个，比如「测试规范」配「API 参考」）；
5. **只读**选中技能的 `SKILL.md`；正文里若指向 `references/` 再按需下钻；
6. 照着技能内容干活。会话结束，这些内容全部丢弃，下个会话又从几十 token 的起点开始。

整套流程中你**不需要敲任何命令**——用自然语言说任务就行，路由是 Claude 自己完成的。

### 2.2 关键机制：Claude 为什么「看不到」其他 59 个技能

Claude Code 只把 `~/.claude/skills` 下**第一层**的、每个自带 `SKILL.md` 的子目录当作技能。安装时，`~/.claude/skills` 被换成一个**指向本仓库根目录的链接**（Windows 上叫「目录联接 junction」，无需管理员权限）：

```
C:\Users\yinxi\.claude\skills      ← 只是个"传送门"
        │ (目录联接)
        ▼
仓库根目录（推荐位置 C:\Users\yinxi\.agents\skills）
├── boss\SKILL.md        ← 第一层唯一带 SKILL.md 的目录 → Claude 只发现这一个技能 ✅
├── bin\                 ← 没有 SKILL.md → 不是技能 ❌
├── registry\            ← 第一层没有 SKILL.md → 不是技能 ❌
│   └── dev\...          ←   （里面的几十个技能在第二层以下，根本不会被扫描）
├── sources.json
└── ...
```

这就是整个结构的精妙之处：**图书馆就建在技能目录里，但门口只摆了一张查号台的牌子。**

### 2.3 容易混淆的点：两个「boss」

| 名字 | 是什么 | 什么时候起作用 |
| :--- | :--- | :--- |
| `boss/`（技能） | 一份极短的说明书，教 Claude「先查再读」 | Claude Code 启动时被扫描发现，进入系统提示 |
| `boss`（命令） | 一个装进 PATH 的命令行程序（本体是 `bin/boss`，Python 写的） | 任何人、任何终端、任何时候都能敲 |

技能负责**告诉 Claude 该怎么做**，命令负责**真正干活**。技能正文里写的 `boss search-skills ...` 就是让 Claude 去执行那个命令。

---

## 3. 文件夹层级详解

### 3.1 全景图

```text
.
├── boss/                  ★ 唯一被 Agent 默认看到的入口技能（查号台）
│   ├── SKILL.md              路由规则，故意写得极短
│   └── scripts/              查号台背后的话务员
│       ├── list_skills.py      列出分类树 / 展开某个分类
│       ├── search_skills.py    按关键词搜索打分
│       └── show_skill.py       按技能名精确定位入口
│
├── bin/                   CLI 的实现代码（boss 命令的分发中心）
│   ├── boss                   命令入口：把 `boss xxx` 分派给对应脚本
│   ├── boss_runtime.py        独立运行时的定位与透传
│   ├── claude_skills.py       把 ~/.claude/skills 变成链接
│   ├── client_hooks.py        往 Claude Code / Antigravity 注入会话钩子
│   ├── session_start_hook.py  每次会话开始时执行的提示脚本
│   ├── sync_skills.py         按 sources.json 同步第三方技能
│   ├── doctor.py              自检
│   └── ...                    其他配套脚本
│
├── registry/              ★ 技能图书馆书库（Git 跟踪的是手写部分）
│   ├── dev/  workflow/  writing/    手写原创技能，按逻辑分类，想分多深都行
│   └── .synced/                     从 GitHub 下载的第三方技能（Git 忽略，等同 node_modules）
│
├── sources.json           ★ 第三方技能的"购物清单"（想当于 package.json）
├── sources.lock.json      ★ 锁定上游版本与内容指纹（当于 package-lock.json，脚本自动生成，别手改）
│
├── profiles/              本机私有技能库（Git 忽略）
├── config.example.json    本机配置模板（Git 跟踪）
├── config.json            本机配置：启用了哪些私有 Profile（安装时生成，Git 忽略）
│
├── BOOTSTRAP.md           给所有 Agent 看的通用引导（系统上下文第一段）
├── SYSTEM.md              默认 Profile 的公开系统上下文片段（可选）
├── .local/                安装后生成：合成的系统上下文、服务运行记录（Git 忽略）
├── .runtime/              安装后生成：独立工具链 Node/Bun/uv/Python/rg（Git 忽略）
├── .githooks/             git pull 后自动刷新本机的钩子
├── install.sh / install.ps1 / install.cmd   各平台一键安装脚本
├── completions/           Shell Tab 补全脚本（bash / zsh / PowerShell）
└── tests/                 自动化测试
```

### 3.2 最重要的一组类比：这就是「技能界的 npm」

| 前端项目 | 本仓库 | 说明 |
| :--- | :--- | :--- |
| `package.json` | `sources.json` | 声明要用哪些上游、各装到哪个分类 |
| `package-lock.json` | `sources.lock.json` | 锁定上游 commit 与每个技能目录的内容指纹 |
| `node_modules/` | `registry/.synced/` | 下载产物，**不进 Git**，随时可以删掉重装 |
| `npm install` | `boss sync-skills` | 按清单同步，跑一百遍结果相同（幂等） |
| 自己写的源码 | `registry/dev/` 等手写技能 | Git 跟踪，自己维护 |

所以第三方技能**永远不手工下载、不手工修改**：改 `sources.json` → 跑 `boss sync-skills`，脚本会自动增删对齐，`.synced/` 永远等于清单。

### 3.3 关键概念：默认 Profile 与私有 Profile

**Profile = 一套独立的技能库**。

- **默认 Profile**：就是仓库顶层这一套，所有机器共享，进 GitHub；
- **私有 Profile**：放在 `profiles/<名字>/` 下（例如 `profiles/private/`），结构与顶层完全一样（自己的 `sources.json`、自己的 `registry/`、可选的 `SYSTEM.md`），**整目录被 Git 忽略**，只存在于你这台机器；
- 哪些私有 Profile 生效由 `config.json` 决定：

  ```json
  { "activeProfiles": ["private"] }
  ```

  安装时从 `config.example.json` 复制生成，重复安装不覆盖。

私有 Profile 的技能会以 Profile 名作为顶层命名空间显示在技能树里（如 `private/dev/demo`），不会和共享技能混在一起。

### 3.4 为什么 GitHub 上看不到你的私有内容

根目录 `.gitignore` 固定写死了三条：

```gitignore
/config.json          ← 本机配置
/profiles/            ← 私有技能库
/registry/.synced/    ← 下载产物
```

所以在 GitHub 上只能看到：清单、锁文件、手写技能和框架代码。换一台电脑克隆下来，跑一次安装就能还原出完整的本地环境——这正是「声明进 Git、产物本地生成」的意义。

---

## 4. 安装时到底做了什么

### 4.1 前置条件

- 仓库克隆到哪都行（所有路径都相对仓库真实位置计算），但**推荐 `~/.agents/skills`**（Windows 上即 `C:\Users\<你>\.agents\skills`），因为 `BOOTSTRAP.md` 里的引导文字写死了这个路径；
- 不需要预装 Python、不需要管理员权限：Windows 安装器没检测到 Python 3 时会自动下载独立的 uv，再用 uv 装一个独立的 Python 3.12；
- 全程免 `chmod`、免手动配环境变量。

### 4.2 Windows 上 `install.ps1` 的动作分解（逐步）

双击 `install.cmd` 或在 PowerShell 里跑 `install.ps1`，实际执行顺序是：

| # | 动作 | 落在哪里 |
| :--- | :--- | :--- |
| 1 | 创建 `registry/.synced/`、`profiles/`；从 `config.example.json` 复制出 `config.json`（已有则跳过，绝不覆盖） | 仓库内 |
| 2 | 启用 Git 钩子：`git config core.hooksPath .githooks`；若你原有钩子目录，记入 `boss.chainedHooksPath`，之后新钩子会先调用旧钩子再执行 boss 逻辑 | 仓库 `.git/config` |
| 3 | 准备 Python：有系统 Python ≥ 3.10 就直接用；没有就下载独立 uv → `uv python install 3.12` | `.runtime/` |
| 4 | 生成三行的批处理包装器：`boss.cmd` 里就一句「用某 Python 跑仓库里的 `bin/boss`」 | `C:\Users\<你>\.local\bin\boss.cmd` |
| 5 | 安装 PowerShell Tab 补全，并在 `$PROFILE` 里追加一行加载配置 | `C:\Users\<你>\.local\share\boss\completions\` |
| 6 | **把 `~/.claude/skills` 换成指向仓库根目录的链接**（不存在/为空直接换；已有内容先询问，确认后把原目录移到 `skills.backup-<时间>` 再换） | `C:\Users\<你>\.claude\skills` |
| 7 | 合成全局系统上下文 `BOOTSTRAP.md`（+ 各 Profile 的 `SYSTEM.md`）→ `.local/SYSTEM.md`，并按 `config.json` 的 `systemTargets` 建链接（默认 targets 为空，只合成不链接） | 仓库 `.local/` |
| 8 | **往 `~/.claude/settings.json` 的 `hooks.SessionStart` 写一条命令**（指向 `bin/session_start_hook.py`），只追加不改你原有配置；检测到 Antigravity 同理 | `~/.claude/settings.json` |
| 9 | 把 `C:\Users\<你>\.local\bin` 写入**用户级** PATH 环境变量（不动系统 PATH，不弹 UAC） | 注册表（用户环境变量） |
| 10 | `boss setup-runtime`：下载独立工具链 Node.js / Bun / uv / Python / ripgrep 到 `.runtime/`，技能运行不依赖你系统里的版本 | `.runtime/` |
| 11 | `boss sync-skills`：按 `sources.json` 克隆上游仓库，把技能拷进 `registry/.synced/`，写 `sources.lock.json` | `registry/.synced/` |

macOS / Linux 的 `install.sh` 做的事一模一样，只是包装器换成软链接 `~/.local/bin/boss`、补全按 zsh/Bash 配置。

### 4.3 安装后的文件系统变化（一眼看全）

```
仓库目录（任意位置，推荐 ~/.agents/skills）
├── .runtime/             新增：独立工具链
├── .local/                新增：SYSTEM.md、services.json
├── config.json            新增：本机配置
├── profiles/              新增：空目录（以后放私有技能）
└── registry/.synced/      新增：第三方技能成品

用户主目录 C:\Users\<你>\
├── .local\bin\boss.cmd                    新增：PATH 里的命令入口
├── .local\share\boss\completions\boss.ps1  新增：Tab 补全
├── .claude\skills                          变化：变成指向仓库根的链接
├── .claude\settings.json                   变化：追加一条 SessionStart 钩子
└── Documents\PowerShell\...profile.ps1     变化：追加一行补全加载
```

所有脚本都可以**重复执行**：已存在的配置不会重复写入、不会覆盖。升级框架 = 重跑一遍安装脚本。

---

## 5. 装完之后，系统怎么运行

### 5.1 一次 Claude Code 会话的完整时间线

```
1. 你启动 Claude Code
2. SessionStart 钩子被触发：Claude Code 执行 bin/session_start_hook.py
   → 脚本往会话里注入一段话：「boss 已就绪，需要技能时先 boss search-skills」
   → 顺带自检：若发现你把技能平铺进了别的客户端目录（"泄露"），追加告警
3. Claude Code 扫描 ~/.claude/skills（链接）→ 发现唯一的技能 boss
   → 常驻上下文的成本 ≈ 一行描述
4. 你说：「帮我画个产品架构图」
5. Claude 自己跑 boss search-skills "架构图 diagram draw" → 挑 1 个技能
6. 读那个 SKILL.md → 按指引干活（该技能说用 boss node 跑脚本，它就去跑）
7. 会话结束，一切丢弃，下次从头开始
```

注意第 2 步和第 3 步是**双保险**：即使某个客户端没装上钩子，只要技能链接在，Claude 依然能看到 `boss` 技能并照做。

### 5.2 你需要做什么？

**日常：什么都不用做。** 正常和 Claude 对话即可。

技能需要运行时（Bun / Python / Node 等）时，Claude 会统一使用 `boss bun`、`boss python`、`boss node`、`boss npm` 这些透传命令——它们调用的是 `.runtime/` 里的独立工具链，和你系统里装了什么版本无关。这就是为什么技能写「用 `boss npm ci --prefix xxx`」而不是直接 `npm ci`。

---

## 6. 配套的命令在哪里敲？

**直接回答：`boss` 是一个普通的命令行程序，安装后就在 PATH 里。你在任何终端敲都可以——PowerShell、cmd、Git Bash、zsh、macOS 终端、VS Code 集成终端，全都行。它不是 Claude 专属的，也不是「在 Claude 聊天框里敲的」。**

三种角色都在用同一套命令：

| 谁在敲 | 敲什么 | 什么时候 |
| :--- | :--- | :--- |
| **你（人类）** | `boss list-skills`、`boss sync-skills`、`boss doctor`… | 维护技能库时；想看看有什么技能时 |
| **Claude（Agent）** | `boss search-skills "..."`、`boss show-skill xxx`、`boss node ...` | 会话中自动执行，你不用代劳 |
| **CI（GitHub Actions）** | `boss sync-skills` | 每 3 天自动同步上游，有变化就提交回仓库 |

几个容易混的点：

- **想让 Claude 用某个技能？** 不要敲命令，直接用自然语言说任务（「帮我写 Vue 单测」）。路由是 Claude 自己完成的。
- **`/技能名` 是什么？** 那是 Claude Code 的斜杠命令语法，不是 boss 的东西。技能文档里提到 `/xxx` 时，Agent 会用 `boss show-skill xxx` 把名字翻译成真实路径。
- **在 Claude 的聊天框里能敲 `boss ...` 吗？** 敲了 Claude 也只会把它当作一句话（可能会替你执行）。boss 命令的「主场」是终端。

---

## 7. 常用命令速查

### 7.1 你自己会用的（人类视角）

| 命令 | 干什么 |
| :--- | :--- |
| `boss list-skills` | 看顶层分类和技能数；`boss list-skills dev/frontend` 完整展开该分类 |
| `boss search-skills "vue 测试"` | 按关键词搜技能，试试你会搜到什么 |
| `boss show-skill <名字>` | 按技能名精确定位入口文件 |
| `boss overview` | 全部 Profile、激活状态与分类纵览；`-i` 交互式浏览；`--tree` 展开整棵树 |
| `boss list-profiles` | 列出所有 Profile 及启用状态 |
| `boss doctor` | 自检：技能泄露、钩子状态；`boss doctor -s` 检查技能规范与死链 |
| `boss kanban` | 启动当前项目 `.agents/kanban/` 的网页看板（`boss kanban stop` 停） |
| `boss code` | 启动网页版 VS Code 编辑器（`boss code stop` 停） |

### 7.2 Agent 会用的（知道即可）

| 命令 | 干什么 |
| :--- | :--- |
| `boss search-skills "<关键词>"` | 路由第一步：找候选 |
| `boss list-skills [分类]` | 任务不明确时先看分类 |
| `boss show-skill <技能名>` | 解析技能文档里的 `/技能名` |
| `boss bun / uv / python / node / npm <参数>` | 用仓库自带运行时跑技能脚本 |
| `boss setup-runtime` | 运行时缺失时先跑这个修复 |

### 7.3 维护用的

| 命令 | 干什么 |
| :--- | :--- |
| `boss upgrade` | 拉取仓库 Git 更新并自动刷新本机（也可以直接 `git pull`，钩子会自动处理） |
| `boss sync-skills` | 按 `sources.json` 同步第三方技能（`--check` 只检查不写） |
| `boss install-hooks` | 补装 / 更新客户端 SessionStart 钩子 |
| `boss link-claude-skills` | 重建 `~/.claude/skills` 链接 |
| `boss build-system-prompt` | 重新合成系统上下文（改过 `SYSTEM.md` 后跑） |

---

## 8. 日常维护：三件事

### 8.1 升级框架与技能

最省事：`boss upgrade`。或者直接 `git pull`——安装时已把 `core.hooksPath` 指向 `.githooks/`，拉取后钩子按变更自动决定：

- 框架代码（安装脚本、`bin/`、`boss/`、补全、钩子）变了 → 自动重跑安装脚本；
- `sources.json` / `sources.lock.json` 变了 → 自动 `boss sync-skills`；
- 只有 `BOOTSTRAP.md` / `SYSTEM.md` 变了 → 只重新合成系统上下文；
- 其他变更 → 什么都不做。

想临时跳过：`BOSS_SKIP_HOOKS=1 git pull`。

### 8.2 同步第三方技能

`boss sync-skills` 随时可跑（幂等）。另外 CI 每 3 天自动同步一次上游并提交回仓库，所以多数时候你只需要 `git pull`。

**加一个技能**：编辑 `sources.json`（登记上游仓库 + 在 `install` 里写「哪个技能装到哪个分类」）→ `boss sync-skills`。
**删一个技能**：删掉 `install` 里那一行 → `boss sync-skills`（目录会被一并清理）。

**新建原创技能**：直接在 `registry/` 对应分类下建目录，写 `SKILL.md`（带 `name`、`description` 的 frontmatter），Git 自动跟踪。写完跑 `boss doctor -s` 自查。

### 8.3 自检

`boss doctor`——检查有没有技能平铺泄露（别的 Agent 客户端目录里被塞了非 boss 技能）、钩子是否正常；`boss doctor -s` 检查手写技能的 frontmatter 规范和死链。

---

## 9. 上手实操（在本机走一遍）

前提：仓库已克隆（本机当前在 `d:\a_project\log\skills`，未安装；**建议先移到 `C:\Users\yinxi\.agents\skills`** 再装，理由见 4.1）。

```powershell
# 1. 安装（Windows）
#    首选：双击 install.cmd（自动绕过 PowerShell 执行策略限制）
#    或在 PowerShell 里手动执行安装脚本：
cd D:\a_project\log\skills        # 或移动后的新位置
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1
#    结束时已完成：链接、钩子、PATH、运行时、技能同步

# 2. 新开一个 PowerShell 窗口（让 PATH 生效），验证：
boss list-skills          # 应看到 5 个顶层分类、约 59 个技能
boss search-skills "图标 icon 设计"
boss doctor               # 自检应全绿

# 3. 打开 Claude Code 随便问一句「现在有哪些写单测的技能」，
#    观察它自己跑 boss search-skills —— 路由闭环跑通了

# 4. 日常唯一要记得的：
boss upgrade              # 偶尔升级一下
```

> 注意：刚克隆、还没安装时 `boss list-skills` 只会看到 13 个手写技能——因为 `registry/.synced/` 不进 Git，要安装（或手动 `boss sync-skills`）后才会有完整的 59 个。

---

## 10. FAQ：容易懵的地方

**Q1：技能和 CLAUDE.md、斜杠命令是一回事吗？**
不是。`CLAUDE.md` 是常驻的全局须知（每句话永远占着上下文）；技能是按需装载的说明书（用到才读）。斜杠命令（`/xxx`）是 Claude Code 的一种调用语法，可以指向某个技能。boss 管理的是「技能」这一层。

**Q2：我原来 `~/.claude/skills` 里已装的技能，安装时会被怎么处理？**
boss 从不删除旧技能。安装时检测到该目录有内容会先停下来询问 `[y/N]`：确认后把**整个原目录原样移动**到同级备份目录 `~/.claude/skills.backup-<年月日-时分秒>`，再建立链接；拒绝则原样保留（Claude Code 暂时看不到 boss）；没有交互终端时跳过替换只给提示（可用 `--replace-claude-skills` 跳过询问）。之后想让旧技能继续用，有两条路：

- **推荐：入库路由**——把备份里的技能目录拷进 `registry/<分类>/`（分类随意，例如 `registry/workflow/`；个人技能不想进公开 Git 就放 `profiles/private/registry/`），它们就成了技能树的一员，可被 `boss search-skills` 搜到、按需装载；
- **原样恢复**——`rmdir ~/.claude/skills` 删掉链接（只删链接、不动仓库），把备份目录改回原名即可。

注意：**插件技能完全不受影响**——经插件市场安装的技能存放在 `~/.claude/plugins/`，boss 只接管 `~/.claude/skills` 这一个目录。

**Q3：为什么 Claude 只看到 `boss`，看不到 `registry/` 里的技能？**
见 2.2——技能发现只认链接目标（仓库根）的第一层，只有 `boss/` 在第一层有 `SKILL.md`。`bin/`、`registry/` 都不是技能，整个书库对 Claude 静默。

**Q4：GitHub 上怎么没有第三方技能和我的私有配置？**
故意的（见 3.4）：`.synced/`、`profiles/`、`config.json` 都被 Git 忽略。声明进 Git，产物本地生成。

**Q5：仓库不放 `~/.agents/skills` 行不行？**
功能上可以（所有路径都相对仓库真实位置计算），但 `BOOTSTRAP.md` 中的引导文字写死了 `~/.agents/skills/...` 路径，放在别处时这段提示会指向不存在的位置。建议按标准位置放。

**Q6：我改了自己手写的技能，需要同步吗？**
不需要，`sync-skills` 只管 `.synced/`。但改了 `SYSTEM.md` / `BOOTSTRAP.md` 后要跑一次 `boss build-system-prompt` 让全局上下文重新合成。

**Q7：Windows 终端里报 `UnicodeEncodeError: 'gbk' codec can't encode`？**
在中文 Windows 上，当输出被管道接走（比如某些终端集成场景）时，系统 Python 默认用 GBK 编码输出，技能树的 emoji（📦🔍）会触发此错。解决办法：给 Python 开 UTF-8 模式，`set PYTHONUTF8=1` 后再跑，或写进 `boss.cmd` 包装器（本仓库未内置，值得提个 Issue）。

**Q8：怎么卸载？**
框架没有自动卸载命令，手动清干净即可：
1. 删除 `~/.claude/skills` 链接（`rmdir` 只删链接本身，不会动仓库；原技能在 `skills.backup-<时间>` 里）；
2. 编辑 `~/.claude/settings.json`，删掉 `hooks.SessionStart` 中命令包含 `session_start_hook.py` 的那组条目；
3. 删 `C:\Users\<你>\.local\bin\boss.cmd`，从用户 PATH 移除 `.local\bin`（如不再用）；
4. 删 `$PROFILE` 里的补全加载行、`~/.local/share/boss/`；
5. 删除仓库目录本身。

**Q9：`boss kanban` / `boss code` 是什么？**
和技能路由无关的附赠服务：在项目里启动一个网页看板 / 网页版 VS Code，运行记录存在仓库的 `.local/services.json`，闲置 2 小时自动关闭。

---

## 11. 一页总结

| 问题 | 答案 |
| :--- | :--- |
| 这是什么 | 技能图书馆 + 查号台：59 个技能只暴露 1 个入口技能 `boss`，按需查、按需读 |
| 核心机制 | `~/.claude/skills` 链接 → 仓库根 → 只有 `boss/` 在第一层 → 其余技能静默 |
| 安装做了什么 | 建 boss.cmd + PATH、链接技能目录、注入 SessionStart 钩子、下载独立运行时、同步技能 |
| 装完怎么跑 | 什么都不用做，正常用 Claude；路由自动发生 |
| 命令在哪敲 | 任何终端（PowerShell/cmd/zsh/Git Bash）；Claude 会话里 Agent 敲的是同一套命令 |
| 怎么升级 | `boss upgrade` 或直接 `git pull`（钩子自动刷新） |
| 第三方技能怎么管 | `sources.json` 声明 + `boss sync-skills` 同步，等同 npm |
