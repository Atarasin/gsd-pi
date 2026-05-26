# FORK\_AGENT\_GIT\_SPEC

## 1\. 概述

本规范适用于 Fork 开源仓库的长期二次开发与上游同步工作，**所有 AI 助手与开发者必须严格遵守，无特殊例外**。

## 2\. 核心硬性规则（不可突破）

三条核心准则，保障代码干净、同步稳定、冲突可控：

1. **主分支纯净**：`main` 分支为只读基线，禁止任何自定义代码修改、禁止直接提交，仅用于同步官方上游代码。

2. **分支隔离**：所有自定义开发、功能修改、问题修复，必须在独立自定义分支完成。

3. **固定同步顺序**：必须先将官方更新同步至本地主分支，再合并主分支代码到自定义分支，禁止在自定义分支直接拉取上游代码。

## 3\. 固定分支架构

|分支名称|职责说明|操作权限|
|---|---|---|
|`main`|官方纯净基线，始终与原仓库保持一致|仅合并上游更新，禁止手动编辑|
|`custom`|承载所有自定义功能、代码修改、缺陷修复|所有开发与代码提交均在此分支执行|

**补充说明**：复杂功能开发可基于 `custom` 创建 `temp/` 前缀临时分支，开发完成合并回主开发分支后，立即删除临时分支。

## 4\. 远程仓库配置（一次性初始化）

固定双远程仓库配置，命名不可修改：

- `origin`：个人 Fork 仓库，用于代码推送与存储

- `upstream`：官方原始仓库，仅用于同步更新（只读）

```bash
# 初始化上游仓库并校验
git remote add upstream [官方仓库地址] && git remote -v
```

## 5\. 标准工作流

### 5\.1 日常自定义开发流程

1. 更新本地 `main` 分支至官方最新版本

2. 切换至 `custom` 开发分支

3. 合并最新主分支基线代码，保证版本同步

4. 开发代码、修复问题，提交信息清晰规范

5. 推送代码至远程 `origin custom`

### 5\.2 上游官方同步流程

**步骤1：更新纯净主分支**

```bash
# 一键更新主分支（同步官方）
git checkout main && git fetch upstream && git merge upstream/main && git push origin main
```

**步骤2：同步更新至自定义开发分支**

```bash
# 一键同步主分支更新到开发分支
git checkout custom && git merge main && git push origin custom
```

## 6\. 冲突解决规范

1. 完整保留官方上游新增代码与逻辑

2. 优先保留项目核心自定义修改逻辑

3. 重叠代码采用兼容合并，禁止暴力覆盖单方代码

## 7\. 红线禁止操作

- 禁止在 `main` 分支编辑代码、提交代码

- 禁止在自定义分支直接拉取上游官方代码

- 禁止向主分支执行强制推送 `git push \-f origin main`

- 禁止保留无效、废弃的临时分支

- 禁止无脑覆盖冲突代码、暴力合并

- 禁止提交无意义、无说明的空提交记录

## 8\. 常用命令速查（单行可直接执行）

```bash
# 主分支同步官方最新代码
git checkout main && git fetch upstream && git merge upstream/main && git push origin main

# 开发分支同步本地主分支最新代码
git checkout custom && git merge main && git push origin custom

# 创建临时功能分支
git checkout custom && git checkout -b temp/feature-name

# 查看分支与工作区状态
git status && git branch
```
