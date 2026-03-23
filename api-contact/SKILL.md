---
name: api-contact
description: "Integrates page APIs with '@wmeimob/<项目名称>' api/types and strict field alignment. Invoke when user asks for page API integration or interface wiring with project name."
---

# API Contact

## Purpose

为当前页面完成接口对接，使用 `@wmeimob/<项目名称>` 中的 `api` 方法与类型定义，以接口字段和类型为唯一准绳，确保代码实现与接口契约严格一致。

## When To Invoke

- 用户提出“对接接口”
- 用户提出“生成接口调用”
- 用户提出“页面联调接口”
- 用户要求把页面静态数据改为真实接口数据
- 用户提示词包含“<项目名称>”

## Project Name Parsing

1. 执行前必须从用户提示词中识别“项目名称”
2. 根据项目名称使用 `@wmeimob/<项目名称>` 的 api 与类型定义
3. 若未给出项目名称，必须终止并要求用户补充

## Core Rules

1. 接口接入前先定位页面已有数据流（state、effect、service、submit）。
2. 仅使用 `@wmeimob/<项目名称>` 暴露的方法与类型，不自行声明重复 DTO。
3. 字段映射必须逐字段对齐接口类型，不做“猜字段”。
4. 所有请求参数、响应、转换函数都要显式类型化，禁止隐式 `any`。
5. 在接口使用和数据处理链路中，禁止使用 `any`。
6. 用户提供原型截图时，若页面实现逻辑与原型不一致或接口字段类型与原型不一致，必须向用户发出警告并中断本次任务。
7. 严格遵循团队开发规范与项目现有代码风格。

## Delivery Checklist

- 接口调用来自 `import { api } from '@wmeimob/<项目名称>'`
- 参数与返回值类型来自 `@wmeimob/<项目名称>`，无重复自定义 DTO
- 映射字段全部可在接口类型中追溯
- 接口与数据处理链路无 `any`
- 代码无类型爆红
- 交付前通过类型检查，确保无 TS 报错