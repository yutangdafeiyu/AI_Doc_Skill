---
name: taro-comp-use
description: "Generates mobile Taro pages by prioritizing @wmeimob/taro-design and validating usage from source. Invoke when user asks for mobile page generation."
---

# Taro Component Usage

## Purpose

在生成移动端页面时，优先使用 `@wmeimob/taro-design` 组件，并在使用前阅读目标组件源码确认可用能力；若不满足，再使用 Taro 内置组件。全程遵循项目现有风格，禁止臆造 props。

## When To Invoke

- 用户提出生成移动端页面、小程序页面、Taro 页面
- 用户要求基于设计稿还原移动端页面
- 用户要求优先复用组件库实现移动端交互与样式

## Execution Rules

1. 先识别任务是否属于移动端/Taro 页面生成。
2. 优先从 `@wmeimob/taro-design` 选择组件实现。
3. 使用任一组件前，必须阅读目标组件源码或类型定义，确认：
   - 支持的 props
   - 事件名与参数签名
   - children/插槽用法
   - 样式扩展方式
4. 若组件库无可用组件，再使用 Taro 内置组件实现。
5. 代码实现必须跟随项目整体风格（目录组织、命名习惯、状态管理、样式方案）。
6. 禁止使用未在源码或类型中声明的 props、事件或能力。

## Design Fit Decision Rule

当设计稿样式或交互与 `@wmeimob/taro-design` 某组件不能完全实现功能及样式，但是匹配度达到 70% 及以上时：

1. 必须先询问用户是否允许修改该组件源码以贴合设计稿。
2. 仅在用户明确同意后，才可修改组件库源码。
3. 修改时必须遵循：
   - 严格保持该组件内部源码风格一致
   - 优先抽象成通用能力，避免页面私有硬编码
   - 尽量保持向后兼容，避免破坏现有使用方
   - 新增能力需同步类型定义，仍不得臆造 props

## Output Checklist

- 组件优先级正确：`@wmeimob/taro-design` > Taro 内置组件
- 所有 props/事件均可在源码或类型中追溯
- 若触发 70% 条件，已先向用户发起修改组件源码确认
- 产出代码风格与项目一致