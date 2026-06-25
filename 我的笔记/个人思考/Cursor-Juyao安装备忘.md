# Cursor Juyao 安装备忘（私人）

> 前进言：仅本人查阅。配置 Cursor 必定触发 Juyao，**不修改** `juyao/元管理/skill/` 下的 Skill 源码。

---

## Rule 和 Skill 是什么关系？（先看这个）

看起来很像，但**职责不同**：

| | **Rule**（`.mdc`） | **Skill**（`SKILL.md`） |
|--|---------------------|-------------------------|
| 放哪 | `.cursor/rules/` 或 Cursor **User Rules** | `.cursor/skills/` 或 `~/.cursor/skills/` |
| 格式 | frontmatter + `alwaysApply: true` + 短文 | frontmatter + `name`/`description` + 长文 |
| 触发 | **每条对话强制注入** | Agent **可能**加载，或 `@` 手动加载 |
| Juyao 角色 | **开关 + 铁律摘要**（Init、Session Start、权限） | **完整手册**（3A、待办、口令、模板） |
| 能否替代 Skill | 短 Rule 可单独跑核心流程 | 不能替代 Rule 的「必定注入」 |

```
Rule（必定触发，薄）          Skill（按需加载，厚）
juyao-session-start.mdc  →  读 SKILL.md / init-scaffold.md
User Rules（全局同正文）      @juyao-knowledge-base
```

**你的理解是对的：** 要「一定触发」，应参考 **`.cursor/rules/juyao-session-start.mdc` 这种 Rule 形式**，不是单靠 Skill。

- **本项目**：`.cursor/rules/juyao-session-start.mdc`（已配置）
- **全项目/无 .cursor 的仓库**：把**同一正文**贴进 Cursor **User Rules**
- **Skill**：改行为细节时维护 `juyao/元管理/skill/`；Rule 里只保留「必须每条对话遵守」的短指令 + 指向 Skill 路径

Rule 模板副本（便于复制到其他项目）：`juyao/元管理/rule/juyao-session-start.mdc`

---

## 铁律：Skill 源码只读

| 路径 | 安装时 |
|------|--------|
| `juyao/元管理/skill/*` | **只读**，Init/安装都不写 |
| `juyao/元管理/rule/*.mdc` | 可复制到 `.cursor/rules/`，与 skill 无关 |
| `.cursor/skills/` | 可选镜像，单向复制 |

---

## 安装步骤（按优先级）

### 1. Project Rule（本项目 — 已完成）

文件：`.cursor/rules/juyao-session-start.mdc`

与 `juyao/元管理/rule/juyao-session-start.mdc` 保持同步。`alwaysApply: true` = 本项目每个 Chat **必定**注入。

### 2. User Rule（全局 — 需手动一次）

Cursor → **Settings** → **Rules** → **User Rules**

**不要另写一版长提示词。** 打开 `.cursor/rules/juyao-session-start.mdc`，**只复制 `# Juyao` 以下的正文**（不要复制 frontmatter 的 `---` 块）贴进去。

若希望全局与项目双保险，正文与 Project Rule 完全一致即可。

> User Rules 没有 `alwaysApply` 字段——在 User Rules 里就是**默认始终生效**。

### 3. Skill 镜像（可选）

仅当常用 `@juyao-knowledge-base` 或希望 Agent 自动读完整协议时：

```powershell
Copy-Item "D:\Desktop\VISTA-Platform1.0\juyao\元管理\skill\*" `
  "$env:USERPROFILE\.cursor\skills\juyao-knowledge-base\" -Recurse -Force
```

### 4. 新项目

- **不必**手动复制 `juyao/`（Init 自动建空脚手架）
- **建议**复制 Rule：`juyao/元管理/rule/juyao-session-start.mdc` → 新项目 `.cursor/rules/`
- 或依赖全局 **User Rule**（无 `.cursor` 的文件夹也能触发 Init）

---

## 改行为时改哪里？

| 改什么 | 改哪里 | 还要同步 |
|--------|--------|----------|
| Init / 新会话 / 权限铁律 | `juyao/元管理/rule/juyao-session-start.mdc` → 同步到 `.cursor/rules/` + User Rules 正文 | 否动 skill |
| 3A、待办、口令、模板 | `juyao/元管理/skill/SKILL.md` 等 | 可选复制到 `.cursor/skills/` |
| 空脚手架文件列表 | `juyao/元管理/skill/init-scaffold.md` | Rule 里已有「见 init-scaffold」指向即可 |

**Rule 变短、Skill 变厚** — Rule 引用 Skill 路径，不重复粘贴整本 SKILL。

---

## 故障排查

| 现象 | 处理 |
|------|------|
| 新项目无反应 | 查 User Rule 是否贴了 Rule 正文（不是旧版「仅当 juyao 存在」） |
| 只有本项目生效 | 其他项目加 Project Rule 或配 User Rule |
| 行为不完整 | `@juyao-knowledge-base` 或同步 Skill 镜像 |
| Rule 和 Skill 不一致 | 以 Rule 为「必定执行的底线」，Skill 为扩展 |

---

## 验证清单

- [ ] `.cursor/rules/juyao-session-start.mdc` 存在且 `alwaysApply: true`
- [ ] User Rules 正文与 Rule 文件 `# Juyao` 以下一致
- [ ] 新项目无 juyao → 自动 Init
- [ ] 已有 juyao → Session Start，不覆盖

---

## 相关

- `.cursor/rules/juyao-session-start.mdc` — 本项目必定触发（**参照这个**）
- `juyao/元管理/rule/juyao-session-start.mdc` — 同上，模板副本
- `juyao/元管理/skill/SKILL.md` — 完整协议（Skill，非必定）
