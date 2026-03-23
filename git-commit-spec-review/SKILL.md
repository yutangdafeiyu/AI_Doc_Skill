---
name: git-commit-spec-review
description: Reviews commit messages against Conventional Commits and security checks. Invoke when user asks to 进行git审查 or requests git commit规范审查.
---

# Git 规范审查

用于审查 Git Commit Message 是否符合团队规范，并输出固定模板结果。

## 何时使用

- 用户提到“进行git审查”
- 用户要求“检查 commit 是否符合规范”
- 用户希望批量审查最近一段提交记录

## 执行边界

- 仅允许执行 `git log` 相关命令
- 禁止执行任何非 `git log` 的 git 命令
- 禁止执行会修改仓库状态的命令
- 若用户提供了作者/时间/分支/条数范围，仅在该范围内审查
- 若用户未提供范围，默认读取最近 20 条 commit

## 数据采集规则

优先使用以下命令格式之一：

```bash
git log -n 20 --pretty=format:'%H%x09%an%x09%ad%x09%s' --date=iso
```

当用户指定范围时，按需组合参数：

```bash
git log <branch> -n <count> --author="<author>" --since="<since>" --until="<until>" --pretty=format:'%H%x09%an%x09%ad%x09%s' --date=iso
```

## 审查维度

1. 类型是否在白名单：`feat/fix/docs/refactor/test/chore/perf/build/ci/revert`
2. 格式是否满足 Conventional Commits：`type(scope): subject`（scope 可选）
3. `subject` 是否为空、是否过长、是否以句号结尾
4. 是否包含无意义信息：如 `update`、`修改`、`修复问题`
5. 是否包含敏感信息（密钥、口令、令牌、手机号、邮箱等明显敏感字段）

## 判定建议

- `subject` 长度建议 8~72 字符
- 建议使用动词短语，避免“临时修改”“问题修复”这类模糊表达
- 中文和英文均可，但同一仓库内建议保持风格一致

## 固定输出模板

严格按以下结构输出：

```markdown
结论：通过/不通过

违规列表：
1) <commit-hash-short> <原始commit message>
   - 违规项：<具体规则>
   - 说明：<原因>

修正建议：
1) <针对违规项的建议>

可直接替换的 commit message：
1) <commit-hash-short> -> <建议的新message>
```

## 输出要求

- 无违规时也要完整输出四个区块
- 逐条对应原始 commit，避免笼统描述
- 给出的替换 message 必须可直接用于 `git commit -m`