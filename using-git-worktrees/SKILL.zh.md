---
name: using-git-worktrees
description: 当开始需要与当前工作区隔离的功能工作或在执行实现计划之前使用——创建具有智能目录选择和安全验证的隔离git worktree
---

# 使用Git Worktree

## 概述

Git worktree创建共享相同仓库的隔离工作区，允许同时在多个分支上工作而无需切换。

**核心原则：** 系统化的目录选择 + 安全验证 = 可靠的隔离。

**开始时宣布：** "我正在使用using-git-worktrees技能来设置隔离的工作区。"

## 目录选择流程

遵循此优先顺序：

### 1. 检查现有目录

```bash
# 按优先顺序检查
ls -d .worktrees 2>/dev/null     # 首选（隐藏）
ls -d worktrees 2>/dev/null      # 替代方案
```

**如果找到：** 使用该目录。如果两者都存在，`.worktrees`优先。

### 2. 检查CLAUDE.md

```bash
grep -i "worktree.*director" CLAUDE.md 2>/dev/null
```

**如果指定了偏好：** 直接使用，无需询问。

### 3. 询问用户

如果目录不存在且CLAUDE.md中没有偏好：

```
未找到worktree目录。我应该在哪里创建worktree？

1. .worktrees/（项目本地，隐藏）
2. ~/.config/superpowers/worktrees/<项目名称>/（全局位置）

你更喜欢哪个？
```

## 安全验证

### 对于项目本地目录（.worktrees或worktrees）

**在创建worktree之前必须验证目录被忽略：**

```bash
# 检查目录是否被忽略（尊重本地、全局和系统gitignore）
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**如果未被忽略：**

根据Jesse的规则"立即修复损坏的东西"：
1. 向.gitignore添加适当的行
2. 提交更改
3. 继续创建worktree

**为什么关键：** 防止意外将worktree内容提交到仓库。

### 对于全局目录（~/.config/superpowers/worktrees）

不需要.gitignore验证——完全在项目外部。

## 创建步骤

### 1. 检测项目名称

```bash
project=$(basename "$(git rev-parse --show-toplevel)")
```

### 2. 创建Worktree

```bash
# 确定完整路径
case $LOCATION in
  .worktrees|worktrees)
    path="$LOCATION/$BRANCH_NAME"
    ;;
  ~/.config/superpowers/worktrees/*)
    path="~/.config/superpowers/worktrees/$project/$BRANCH_NAME"
    ;;
esac

# 创建带有新分支的worktree
git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

### 3. 运行项目设置

自动检测并运行适当的设置：

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

### 4. 验证干净的基线

运行测试以确保worktree以干净状态开始：

```bash
# 示例 - 使用项目适当的命令
npm test
cargo test
pytest
go test ./...
```

**如果测试失败：** 报告失败，询问是继续还是调查。

**如果测试通过：** 报告就绪。

### 5. 报告位置

```
Worktree就绪于<完整路径>
测试通过（<N>个测试，0个失败）
准备实现<功能名称>
```

## 快速参考

| 情况 | 操作 |
|------|------|
| `.worktrees/`存在 | 使用它（验证被忽略） |
| `worktrees/`存在 | 使用它（验证被忽略） |
| 两者都存在 | 使用`.worktrees/` |
| 两者都不存在 | 检查CLAUDE.md → 询问用户 |
| 目录未被忽略 | 添加到.gitignore + 提交 |
| 基线期间测试失败 | 报告失败 + 询问 |
| 没有package.json/Cargo.toml | 跳过依赖安装 |

## 常见错误

### 跳过忽略验证

- **问题：** Worktree内容被跟踪，污染git状态
- **修复：** 在创建项目本地worktree前始终使用`git check-ignore`

### 假设目录位置

- **问题：** 造成不一致，违反项目约定
- **修复：** 遵循优先级：现有 > CLAUDE.md > 询问

### 在测试失败时继续

- **问题：** 无法区分新错误和现有问题
- **修复：** 报告失败，获得明确的继续许可

### 硬编码设置命令

- **问题：** 在使用不同工具的项目上会失败
- **修复：** 从项目文件自动检测（package.json等）

## 示例工作流程

```
你：我正在使用using-git-worktrees技能来设置隔离的工作区。

[检查.worktrees/ - 存在]
[验证被忽略 - git check-ignore确认.worktrees/被忽略]
[创建worktree：git worktree add .worktrees/auth -b feature/auth]
[运行npm install]
[运行npm test - 47个通过]

Worktree就绪于/Users/jesse/myproject/.worktrees/auth
测试通过（47个测试，0个失败）
准备实现auth功能
```

## 危险信号

**永远不要：**
- 在没有验证被忽略的情况下创建worktree（项目本地）
- 跳过基线测试验证
- 在没有询问的情况下在测试失败时继续
- 在模糊时假设目录位置
- 跳过CLAUDE.md检查

**始终：**
- 遵循目录优先级：现有 > CLAUDE.md > 询问
- 对于项目本地验证目录被忽略
- 自动检测并运行项目设置
- 验证干净的测试基线

## 集成

**被调用者：**
- **brainstorming**（阶段4）- 当设计被批准且实现跟随是必需的
- **subagent-driven-development** - 在执行任何任务之前是必需的
- **executing-plans** - 在执行任何任务之前是必需的
- 任何需要隔离工作区的技能

**配对：**
- **finishing-a-development-branch** - 工作完成后清理是必需的