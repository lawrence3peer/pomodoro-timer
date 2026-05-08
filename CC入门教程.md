# Claude Code 入门教程

## 什么是 Claude Code？

Claude Code 是 Anthropic 推出的命令行 AI 编程助手，直接在终端中运行，可以帮你写代码、调试、重构、搜索代码库、管理 Git 等。

## 安装

```bash
# npm 全局安装
npm install -g @anthropic-ai/claude-code

# 启动
claude
```

首次使用需要登录 Anthropic 账号。

## 基础使用

### 启动对话

```bash
# 进入项目目录后直接启动
cd my-project
claude
```

### 常用斜杠命令

| 命令 | 功能 |
|------|------|
| `/help` | 查看帮助 |
| `/clear` | 清空对话历史 |
| `/compact` | 压缩上下文（释放 token） |
| `/context` | 查看当前上下文使用情况 |
| `/cost` | 查看本次会话费用 |
| `/init` | 为项目生成 CLAUDE.md |
| `/review` | 审查 PR 代码 |
| `/simplify` | 代码简化和优化 |
| `/doctor` | 诊断环境配置问题 |
| `/memory` | 管理持久记忆 |
| `/statusline` | 配置状态栏 |

### 权限模式

Claude Code 有几种权限模式控制工具的执行：

- **默认模式** — 大多数操作需要你确认
- **信任模式** — 信任当前目录，减少确认提示
- **自动模式** — 全部自动执行（慎用）

```bash
claude --trust       # 信任模式启动
claude --auto        # 自动模式启动
claude --permission-mode plan  # 计划模式启动
```

---

## CLAUDE.md —— 项目说明书

`CLAUDE.md` 是 Claude Code 的项目级配置文件，放在项目根目录。Claude 每次启动时会自动读取它。

```markdown
# CLAUDE.md

## 项目概述
这是一个 React + TypeScript 的电商项目

## 开发规范
- 使用 ESLint + Prettier 格式化
- 组件放在 src/components/
- 测试用 Jest + React Testing Library

## 常用命令
- `npm run dev` — 启动开发服务器
- `npm run test` — 运行测试
- `npm run build` — 生产构建
```

你可以在 `~/.claude/CLAUDE.md` 设置全局个人偏好（比如语言、代码风格）。

---

## Skills —— 技能系统

Skills 是 Claude Code 的扩展机制，可以安装第三方技能来增强能力。

### 查找技能

```bash
# 搜索技能
npx skills find "react testing"

# 安装技能（全局）
npx skills add <owner/repo@skill> -g -y

# 查看已安装
ls ~/.claude/skills/
```

### 热门技能

| 技能 | 安装量 | 用途 |
|------|--------|------|
| anthropics/skills@skill-creator | 189K | 创建自定义技能 |
| vercel-labs/skills@find-skills | — | 发现和搜索技能 |
| inference-sh/skills@ai-image-generation | 768 | AI 图片生成 |

### 使用技能

安装后通过 `/skill-name` 调用，或者直接描述需求，Claude 会自动判断是否触发。

---

## Hooks —— 钩子系统

在 `~/.claude/settings.json` 中配置自动化钩子：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $CLAUDE_TOOL_PARAMETER_FILE_PATH"
          }
        ]
      }
    ]
  }
}
```

常用事件：`PreToolUse`、`PostToolUse`、`Notification`、`Stop`、`PreCompact`。

---

## MCP —— 模型上下文协议

MCP 让 Claude Code 连接外部工具和服务：

```json
// ~/.claude/mcp.json 或项目 .mcp.json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-filesystem", "/path/to/dir"]
    }
  }
}
```

---

## 键盘快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+C` | 中断当前操作 |
| `Ctrl+D` | 退出 |
| `↑/↓` | 浏览历史命令 |
| `Ctrl+R` | 搜索历史 |
| `Ctrl+L` | 清屏 |
| `Esc` | 取消输入 |

---

## 实用技巧

### 1. 用 `/compact` 控制上下文

对话长了之后 token 会爆满，用 `/compact` 压缩历史，释放空间。建议定期查看 `/context`。

### 2. 善用 CLAUDE.md

把项目约定、常用命令、架构说明写进 CLAUDE.md，Claude 就能自动理解项目，不用每次重复解释。

### 3. 批量并行操作

Claude Code 支持同时执行多个独立操作（比如同时搜索多个文件、同时运行多个命令），效率远高于对话式 AI。

### 4. Plan Mode —— 先规划再执行

复杂任务建议先进入计划模式：

```bash
claude --permission-mode plan
```

Claude 会先设计方案让你审批，然后才写代码，避免返工。

### 5. Worktree 隔离

```bash
# 创建独立的工作树
claude --worktree
```

修改在隔离环境中进行，不影响主分支。

### 6. 自定义状态栏

```
/statusline
```

配置终端底部的状态栏显示内容。

### 7. 记忆系统

```
/memory
```

Claude 可以跨会话记住你的偏好、项目背景等，存放在 `~/.claude/projects/` 下。

---

## 常见问题

**Q: Claude Code 支持哪些模型？**
A: 支持 Claude Opus 4.7、Sonnet 4.6、Haiku 4.5，可通过 `/model` 切换。

**Q: 需要付费吗？**
A: 需要 Anthropic API Key 或 Claude 订阅。费用按 token 计算。

**Q: 能离线使用吗？**
A: 不能，需要联网调用 API。

**Q: 和 GitHub Copilot 有什么区别？**
A: Claude Code 是终端中的全功能 AI 助手，能读写文件、执行命令、管理 git；Copilot 主要是 IDE 内的代码补全。

---

## 更多资源

- [Claude Code 官方文档](https://docs.anthropic.com/en/docs/claude-code)
- [Anthropic Skills 生态](https://skills.sh)
- [GitHub Issues（反馈和问题）](https://github.com/anthropics/claude-code/issues)
