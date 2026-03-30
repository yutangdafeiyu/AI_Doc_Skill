---
name: apifox-pull
description: Generates API files via npm run api per project name and commits request-only changes. Invoke when user includes project name with 拉取apifox接口/数据 or 获取接口.
---

# apifox拉取

用于在指定项目目录内执行 Apifox 接口拉取，并仅提交该项目下 `components/<项目名称>` 目录改动。

## 触发词

- <项目名> 拉取apifox接口
- <项目名> 拉取apifox数据
- <项目名> 拉取接口数据
- <项目名> 获取接口
- <项目名> 获取apifox接口

## 项目名称解析

- 用户输入中必须包含“当前项目名称”，作为后续执行目录与 git 操作的唯一依据
- 项目名称匹配规则：优先匹配 `components/<项目名>`，其次匹配仓库一级目录
- 若无法定位项目目录，必须停止执行并提示用户提供正确项目名称

## 目标

1. 在对应项目目录执行 `npm run api` 生成/更新接口文件
2. 仅提交该项目下 `components/<项目名称>` 范围内改动
3. 基于项目目录执行 git 操作并使用固定提交信息：`feat(by Agent): 自动生成并上传API接口`
4. commit 成功后必须执行 `git push`

## 强制约束

- 只允许操作该项目下 `components/<项目名称>`，禁止提交其他目录
- 若执行后 `request` 目录无变更，直接返回“无变更，无需提交”
- 必须在提交前展示将要提交的文件范围并再次确认路径符合约束

## 冲突策略

- 仅当冲突文件位于该项目下 `components/<项目名称>` 时，执行“本地覆盖远端”
- 非 `request` 路径冲突不得处理，必须立即停止并提示人工介入
- 禁止使用全局覆盖策略影响其他目录

## 标准执行流程

1. 从用户输入解析项目名称并定位项目目录
2. 在项目目录运行 `npm run api`
3. 检查项目目录下变更，仅筛选 `components/<项目名称>`
4. 如果存在非允许路径改动，不提交并提示
5. 仅暂存允许路径改动
6. 以固定信息执行 commit
7. commit 成功后执行 `git push`
8. 输出执行摘要：项目名、生成结果、提交哈希、推送结果、提交文件列表

## 输出模板

```markdown
执行结果：成功/失败

项目名称：
- name：<项目名>
- cwd：<项目目录绝对路径>

API 生成：
- 命令：npm run api
- 结果：<成功或失败原因>

提交信息：
- commit message：feat(by Agent): 自动生成并上传API接口
- commit hash：<hash或无>

推送结果：
- 命令：git push
- 结果：<成功或失败原因>

提交文件：
- <仅 components/<项目名称> 下文件>

异常处理：
- <如有冲突或越界改动，给出具体路径和处理说明>
```