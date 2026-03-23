---
name: 代码审查
description: "当用户提出需要进行代码审查时，根据以下规则对 `src/*` 目录进行整体检查，确保代码符合以下规范。当发现错误，请及时反馈给开发人员，并给出相应的修复方案，确保代码质量，切记不要进行任何改动操作。"
---

# 技能名称：代码审查

## 目标

- 在不修改代码的前提下审查 `src/*`，确保符合团队规范
- 发现问题时给出明确原因、影响与可执行的修复建议

## 触发条件

- 用户明确提出代码审查、规范检查或质量审核需求

## 输入

- 待审查的代码范围（默认 `src/*`）
- 用户关注点或特定规范（可选）

## 输出

- 问题清单：包含位置、问题描述、影响与修复建议
- 通过项摘要：明确已满足的关键规范

## 执行流程

1. 确认审查范围与关注点
2. 按规则逐项核查代码
3. 输出结构化问题清单与建议
4. 明确不进行任何代码改动

## 限制与边界

- 不修改任何文件
- 不提交代码
- 不绕过既有规范

## 质量标准

- 结论可复现，问题有明确依据
- 定位具体文件与行号
- 建议可直接执行且不引入新问题

# 知识库

## 通用编码规范

## 目录

1. [前端编码规范](#1-前端编码规范)
2. [前端开发命名规范](#2-前端开发命名规范)
3. [页面层级设计规范](#3-页面层级设计规范)
4. [切图编码规范](#4-切图编码规范)

---

## 1. 前端编码规范

**来源**: [前端编码规范 | mmdoc](https://mmdoc.oss.wmeimob.cn/front-guides/specifications/codeSpecification.html)

### 核心原则

- **必须 (MUST)**: 绝对要求，必须严格遵守。
- **不得 (MUST NOT)**: 绝对禁止。
- **应该 (SHOULD)**: 强烈推荐，除非有充分理由否则不应忽略。
- **不应 (SHOULD NOT)**: 不推荐，除非有充分理由否则不应实施。
- **可选 (OPTIONAL)**: 可根据实际情况选择。

### 细则

#### 必须 (MUST)

- **组件库使用**: 必须使用公司内部组件库（如 `@wmeimob/taro-design`），可基于基础组件进行扩展。
- **小程序授权**: 授权逻辑不得多次调用，全局只能调用一次。
- **代码复用**: 组件、逻辑等复用 **3 次以上（含 3 次）**，必须解耦抽离为公共组件或 Hook。
- **还原度**: 页面还原度不得有重度 BUG（如文字颜色、尺寸明显错误，区域高度设置不正确）。
- **CSS 命名**: 必须使用 **BEM** 命名规则，并采用 **驼峰写法 (camelCase)**。

#### 不得 (MUST NOT)

- **模板修改**: 不得擅自修改项目模版固定规则（包括目录结构、路由结构、请求类封装等）。
- **层级过深**: JS/CSS 所有代码层级 **不应大于 3 层**。

#### 应该 (SHOULD)

- **Git 规范**: 遵守 Git 提交规范。
- **代码检查**: JS 代码应通过 TS 和 ESLint 规则检查。
- **图片优化**: 接口返回的云服务器图片应经过裁剪处理。
- **性能指标**: 在 4m/s 网络环境下，每页首屏加载速度应在 **1s 以内**。

#### 可选 (OPTIONAL)

- **交互体验**:
  - 输入框设定最大长度。
  - 标题和文章添加超出隐藏或三点省略。
  - 所有页面包含加载动画。
  - 页面切换有柔和动画。

---

## 2. 前端开发命名规范

**来源**: [前端开发命名规范 | mmdoc](https://mmdoc.oss.wmeimob.cn/front-guides/specifications/named-sepc.html)

### 核心原则：一致性

在团队和项目范围内遵循一致的规范高于一切。

### 命名法速查

| 命名法               | 风格                 | 示例               | 主要应用场景                                                           |
| :------------------- | :------------------- | :----------------- | :--------------------------------------------------------------------- |
| **kebab-case**       | 全部小写，连字符连接 | `my-component.css` | **目录/文件夹**、**非组件 JS/TS 文件**、**样式文件**                   |
| **PascalCase**       | 大驼峰               | `MyComponent`      | **单文件组件 (.vue/.tsx)**、**类**、**React 组件**、**类型/接口/枚举** |
| **camelCase**        | 小驼峰               | `myVariable`       | **变量**、**函数**                                                     |
| **UPPER_SNAKE_CASE** | 全大写，下划线连接   | `MAX_COUNT`        | **全局常量**、**环境变量**                                             |

### 详细规范

#### 1. 文件与目录

- **目录/文件夹**: 统一使用 `kebab-case`。
  - ✅ `src/components`, `src/utils`, `src/user-profile`
  - ❌ `src/Components`, `src/apiServices`
- **组件文件**: 单文件组件统一使用 `PascalCase`。
  - ✅ `UserInfoCard.tsx`, `MyButton.vue`
- **目录组件**: 结构复杂的组件使用目录形式，目录名 `kebab-case`，核心文件名为 `index`。
  - ✅ `user-profile/index.tsx`, `user-profile/index.module.less`
- **非组件脚本文件**: 统一使用 `kebab-case`。
  - ✅ `format-date.ts`, `user-api.service.ts`, `use-request-loading.ts`
- **样式文件**: 统一使用 `kebab-case`。
  - ✅ `reset.css`, `user-profile.module.less`

#### 2. 代码内部

- **变量 (Variables)**: `camelCase`
  - `let userName = 'Alex';`
- **函数 (Functions)**: `camelCase`
  - `function getUserInfo() {}`
- **常量 (Constants)**: `UPPER_SNAKE_CASE`
  - `const MAX_LOGIN_ATTEMPTS = 5;`
- **类/组件 (Classes/Components)**: `PascalCase`
  - `class ApiClient {}`, `const UserProfile = () => {}`
- **类型/接口 (Types/Interfaces)**: `PascalCase`
  - `interface UserProfile {}`, `type ResponseStatus = 'success';`

---

## 3. 页面层级设计规范

**来源**: [页面层级设计规范 | mmdoc](https://mmdoc.oss.wmeimob.cn/front-guides/specifications/layersSpecification.html)

规范页面元素的 `z-index` 层级归属，禁止出现 `z-index: 999` 这种随意的大数值。

### 五层层级模型

| 层级名称       | 描述                                                      | z-index 建议值                                       |
| :------------- | :-------------------------------------------------------- | :--------------------------------------------------- |
| **PopOut**     | **弹出层**。最高层级，用于 Modal, Toast, ActionSheet 等。 | **≥ 500** (Toast: 600, Modal: 550, ActionSheet: 500) |
| **Mask**       | **蒙层**。配合 PopOut 使用，锁定内容操作。                | **499** (固定)                                       |
| **Tooltip**    | **提示层**。悬浮解释说明。                                | **300** (固定)                                       |
| **Navigation** | **导航层**。固定在页面的导航栏等。                        | **200** (固定)                                       |
| **Content**    | **内容层**。承载主要内容。                                | **0** (默认 auto)                                    |

### 叠加规则

- 层级在各自范围区域内如果有叠加需求，在各自基准值上进行累加。
- 例如：`Modal A (z-index: 550)` 中弹出 `Modal B`，则 `Modal B` 可设为 `z-index: 551`。

---

## 4. 切图编码规范

**来源**: [切图编码规范 | mmdoc](https://mmdoc.oss.wmeimob.cn/front-guides/specifications/cutout-page.html)

### 必须遵守 (MUST)

1. **Flex 布局优先**:
   - 始终遵循 Flex 布局优先，Block/Position 为辅，**抛弃浮动 (Float) 布局**。
   - 显式声明 `flex-direction`, `justify-content`, `align-items`。
   - 善用 `flex: 1` 占满剩余空间，`flex-shrink: 0` 防止固定宽高组件被压缩。
2. **不要写死宽度**:
   - 除非特殊情况，不要给组件写死宽度（如 `width: 345px`）。
   - 应使用 `padding` 或 `margin` 来控制间距，以适配不同屏幕尺寸。
3. **透明导航头滚动处理**:
   - 若设计稿有“初始透明，滚动变色”的导航头，需在切图阶段提前处理滚动监听逻辑（使用 `usePageScroll`）。

### 推荐遵守 (RECOMMENDED)

1. **不要拷贝蓝湖无用样式**:
   - 剔除无效样式，如默认的 `font-style: normal`、无效字体 `font-family`、默认颜色 `#333`（如果已全局设置）、无效的高度值等。
   - 保持代码整洁，避免样式污染。

# TypeScript 编码规范

## 前言

TypeScript 是微软开发的一款开源编程语言，它是 JavaScript 的超集，因此其编码规约和配套 Lint 工具也与《JavaScript 编码规约》一脉相承。

**本文未包含的编码风格说明均默认遵循《JavaScript 编码规约》。**

## 编码风格

![示例代码标注图](https://img.alicdn.com/imgextra/i3/O1CN01xiw6bP1oMEFb7VtuO_!!6000000005210-55-tps-663-378.svg)

- `强制` 重载的函数必须写在一起 [@typescript-eslint/adjacent-overload-signatures](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/adjacent-overload-signatures.md)

自然相关的项组合在一起将提高代码可读性和组织性。

```ts
// bad
declare namespace Foo {
  export function foo(s: string): void;
  export function foo(n: number): void;
  export function bar(): void;
  export function foo(sn: string | number): void;
}

// good
declare namespace Foo {
  export function foo(s: string): void;
  export function foo(n: number): void;
  export function foo(sn: string | number): void;
  export function bar(): void;
}
```

```ts
// bad
type Foo = {
  foo(s: string): void;
  foo(n: number): void;
  bar(): void;
  foo(sn: string | number): void;
};

interface Foo {
  foo(s: string): void;
  foo(n: number): void;
  bar(): void;
  foo(sn: string | number): void;
}

class Foo {
  foo(s: string): void;
  foo(n: number): void;
  bar(): void {}
  foo(sn: string | number): void {}
}

// good
type Foo = {
  foo(s: string): void;
  foo(n: number): void;
  foo(sn: string | number): void;
  bar(): void;
};

interface Foo {
  foo(s: string): void;
  foo(n: number): void;
  foo(sn: string | number): void;
  bar(): void;
}

class Foo {
  foo(s: string): void;
  foo(n: number): void;
  foo(sn: string | number): void {}
  bar(): void {}
}
```

```ts
// bad
export function foo(s: string): void;
export function foo(n: number): void;
export function bar(): void;
export function foo(sn: string | number): void;

// good
export function bar(): void;
export function foo(s: string): void;
export function foo(n: number): void;
export function foo(sn: string | number): void;
```

- `推荐` 简单数组类型的定义使用 `T[]`，复杂类型使用 `Array<T>` [@typescript-eslint/array-type](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/array-type.md)

对数组类型的定义使用相同的规范将帮助开发者更快地理解和阅读类型。

简单类型（数字、字符串、布尔等）请使用 `T[]` 或 `readonly T[]` ，其他复杂类型（联合、交叉、对象、函数等）请使用 `Array<T>` 或 `ReadonlyArray<T>`

```ts
// bad
const a: (string | number)[] = ["a", 1];
const b: { prop: string }[] = [{ prop: "a" }];
const c: (() => void)[] = [() => {}];
const d: Array<MyType> = ["a", "b"];
const e: Array<string> = ["a", "b"];
const f: ReadonlyArray<string> = ["a", "b"];

// good
const a: Array<string | number> = ["a", 1];
const b: Array<{ prop: string }> = [{ prop: "a" }];
const c: Array<() => void> = [() => {}];
const d: MyType[] = ["a", "b"];
const e: string[] = ["a", "b"];
const f: readonly string[] = ["a", "b"];
```

- `推荐` 使用 TypeScript 注释指令时需跟随描述说明 [@typescript-eslint/ban-ts-comment](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/ban-ts-comment.md)

TS 提供了一些指令注释，可用于忽略 TypeScript 编译器在编译阶段的错误，如下：

```ts
// @ts-expect-error
// @ts-ignore
// @ts-nocheck
// @ts-check
```

我们允许在代码中使用指令注释，但需要跟随一定长度的描述说明。

```ts
// bad
// @ts-expect-error
console.log("my code");

// @ts-ignore
console.log("my code");

// good
// @ts-expect-error: Unreachable code here
console.log("my code");

// @ts-ignore: It's ok to ignore this compile error
console.log("my code");
```

- `强制` 禁止使用 `// tslint:<rule-flag>` 等 tslint 注释 [@typescript-eslint/ban-tslint-comment](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/ban-tslint-comment.md)

tslint 已经被废弃，对应的指令注释也不应再出现。

```ts
// bad
/* tslint:disable */
/* tslint:enable */
/* tslint:disable:rule1 rule2 rule3... */
/* tslint:enable:rule1 rule2 rule3... */
// tslint:disable-next-line
someCode(); // tslint:disable-line
// tslint:disable-next-line:rule1 rule2 rule3...
```

- `推荐` 如果类的属性是一个字面量，则推荐使用只读属性 `readonly` 而不是 `getter` [@typescript-eslint/class-literal-property-style](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/class-literal-property-style.md)

类上所有返回「字面量」的 getter 方法，都推荐使用 readonly 修饰符来代替，字面量包含字符串、模板字符串、数字、bigint、正则和 null。

> 说明：在一些特殊场景，编写代码的最终用户是 JavaScript 开发者时，可以使用 getter 来保证字段无法被重新定义和覆盖，因为 readonly 修饰符只作用于 TypeScript 编译阶段。

```ts
// bad
class Mx {
  public static get myField1() {
    return 1;
  }
  private get ["myField2"]() {
    return "hello world";
  }
}

// good
class Mx {
  public readonly myField1 = 1;
  public readonly myField2 = [1, 2, 3]; // 非字面量
  private readonly ["myField3"] = "hello world";
  public get myField4() {
    return `hello from ${window.location.href}`;
  }
}
```

- `强制` 类型断言必须使用 `as Type` [@typescript-eslint/consistent-type-assertions](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/consistent-type-assertions.md)

类型断言（type assertiions）也可称作类型转换（type casting），本质上是对 TypeScript 类型系统的人为干预：

1. 强制对类型的断言统一使用 `as Type` 风格而非 `<Type>` ，后者容易与 `JSX` 产生混淆。
2. 对象字面量禁止类型断言，断言成 any 除外，对象字面量应该直接声明。

> TypeScript 3.4 中引入的 const 断言在本规则中不受约束，`let x = 'hello' as const;` 和 `let x = <const>'hello';` 都是允许的。

```ts
// bad
const foo = <string>"bar";

// good
const foo = "bar" as string;
```

```ts
// bad
const x = { ... } as T;
const y = { ... } as object;

// good
const x: T = { ... };
const y = { ... } as any;
const z = { ... } as unknown;
```

- `推荐` 优先使用 `interface` 定义类型 [@typescript-eslint/consistent-type-definitions](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/consistent-type-definitions.md)

interface 支持 extend/implement/union 等等类型能力，同时也可以用于描述普通对象。

```ts
// bad
type T = { x: number };

// good
type T = string;
type Foo = string | {};
interface T {
  x: number;
}
```

- `推荐` 设置类成员的可访问性 [@typescript-eslint/explicit-member-accessibility](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/explicit-member-accessibility.md)

将非公开成员的可访问性设置为「私有」，可以增强代码可理解性，同时也能避免一些非法调用，公开的成员可省略 `public` 修饰符。

```ts
// bad
class Foo {
  static foo = "foo";
  static getFoo() {
    return Foo.foo;
  }
  constructor() {}
  bar = "bar";
  getBar() {}
  get baz() {
    return "baz";
  }
  set baz(value) {
    console.log(value);
  }
}

// good
class Foo {
  private static foo = "foo";
  public static getFoo() {
    return Foo.foo;
  }
  public constructor() {}
  protected bar = "bar";
  public getBar() {}
  public get baz() {
    return "baz";
  }
  public set baz(value) {
    console.log(value);
  }
}
```

- `强制` interface/type 类型中使用一致的成员分隔符 `;` [@typescript-eslint/member-delimiter-style](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/member-delimiter-style.md)

```ts
// bad: comma style(JSON style)
interface Foo {
  name: string;
  greet(): void;
}

type Bar = {
  name: string;
  greet(): void;
};

// bad: line break style
interface Foo {
  name: string;
  greet(): void;
}

type Bar = {
  name: string;
  greet(): void;
};

// good
interface Foo {
  name: string;
  greet(): void;
}

type Bar = {
  name: string;
  greet(): void;
};
```

- `推荐` 类的成员应按照固定的先后顺序排列 [@typescript-eslint/member-ordering](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/member-ordering.md)

1. 类的静态方法 / 属性（static）优先于实例的方法 / 属性（instance）
2. 属性（field）优先于构造函数（constructor），优先于方法（method）
3. 公开的成员（public）优先于受保护的成员（protected），优先于私有的成员（private）

```ts
// good
class Foo {
  public static foo1 = "foo1";
  protected static foo2 = "foo2";
  private static foo3 = "foo3";
  public static getFoo1() {}
  protected static getFoo2() {}
  private static getFoo3() {
    return Foo.foo3;
  }
  public bar1 = "bar1";
  protected bar2 = "bar2";
  private bar3 = "bar3";
  public constructor() {
    console.log(Foo.getFoo3());
    console.log(this.getBar3());
  }
  public getBar1() {}
  protected getBar2() {}
  private getBar3() {
    return this.bar3;
  }
}
```

- `推荐` 接口中的方法使用属性的方式定义 [@typescript-eslint/method-signature-style](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/method-signature-style.md)

使用属性去定义接口中的方法，可以获得更严格的检查。

```ts
// bad
interface T1 {
  func(arg: string): number;
}
type T2 = {
  func(arg: boolean): void;
};
interface T3 {
  func(arg: number): void;
  func(arg: string): void;
  func(arg: boolean): void;
}

// good
interface T1 {
  func: (arg: string) => number;
}
type T2 = {
  func: (arg: boolean) => void;
};
// 属性方法实现重载
interface T3 {
  func: ((arg: number) => void) &
    ((arg: string) => void) &
    ((arg: boolean) => void);
}
```

- `推荐` 禁止使用容易混淆的非空断言 [@typescript-eslint/no-confusing-non-null-assertion](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-confusing-non-null-assertion.md)

在相等比较运算符（`==` 或 `===`）前使用非空断言（`!`）很容易和不等运算符（`!=` 或 `!==`）混淆，不建议使用。

```ts
interface Foo {
  bar?: string;
  num?: number;
}

// bad
const foo: Foo = getFoo();
const isEqualsBar = foo.bar! == "hello";
const isEqualsNum = 1 + foo.num! == 2;

// good
const foo: Foo = getFoo();
const isEqualsBar = foo.bar == "hello";
const isEqualsNum = 1 + foo.num! == 2;
```

- `推荐` 避免定义空的接口类型 [@typescript-eslint/no-empty-interface](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-empty-interface.md)

空的接口类型等效于空对象，若它只继承另一个接口类型，那么该类型与被继承的类型等效。在代码中应减少定义无意义的接口类型。

```ts
// bad
// an empty interface
interface Foo {}

// an interface with only one supertype (Bar === Foo)
interface Bar extends Foo {}

// an interface with an empty list of supertypes
interface Baz {}

// good
// an interface with any number of members
interface Foo {
  name: string;
}

// same as above
interface Bar {
  age: number;
}

// an interface with more than one supertype
// in this case the interface can be used as a replacement of a union type.
interface Baz extends Foo, Bar {}
```

- `推荐` 初始化为 `number/string/boolean` 的变量或参数应避免显式的类型声明 [@typescript-eslint/no-inferrable-types](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-inferrable-types.md)

对于容易类型推倒出的变量、参数，再次的显式声明类型会带来代码冗余。

```ts
// bad
const foo: number = 1;
const bar: string = "";
class Foo {
  prop: number = 5;
}
function fn(a: number = 5, b: boolean = true) {}

// good
const foo = 1;
const bar = "";
class Foo {
  prop = 5;
}
function fn(a = 5, b = true) {}
```

- `强制` 禁止无意义的 `void` 类型 [@typescript-eslint/no-invalid-void-type](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-invalid-void-type.md)

禁止在返回类型或泛型类型参数之外使用 void 类型，而且在返回类型中不应再与其他类型做联合或交叉。

void 类型代表「无」或函数「不返回任何值」，隐式未定义类型代表函数返回「未定义的值 undefined」，所以 void 类型无法与除了 never 外的其他类型做联合、交叉。

```ts
// bad
type PossibleValues = string | number | void;
type MorePossibleValues = string | ((number & any) | (string | void));
function logSomething(thing: void) {}
function printArg<T = void>(arg: T) {}
logAndReturn<void>(undefined);
interface Interface {
  lambda: () => void;
  prop: void;
}
class MyClass {
  private readonly propName: void;
}

// good
type NoOp = () => void;
function noop(): void {}
let trulyUndefined = void 0;
async function promiseMeSomething(): Promise<void> {}
type stillVoid = void | never;
```

- `强制` 禁止使用 namespace 来定义命名空间 [@typescript-eslint/no-namespace](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-namespace.md)

自定义 TypeScript 模块（module）和命名空间（namespace）已经不再推荐使用，首选 ES2015 的模块语法来导入导出。此规则仍然允许定义外部的模块或命名空间。

```ts
// bad
module foo {}
namespace foo {}

// good
declare module "foo" {}
declare module foo {}
declare namespace foo {}
declare global {
  namespace foo {}
}
declare module foo {
  namespace foo {}
}
```

- `强制` 禁止在 `optional chaining` 之后使用 `non-null` 断言 [@typescript-eslint/no-non-null-asserted-optional-chain](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-non-null-asserted-optional-chain.md)

`optional chaining` 被设计为返回 `undefined`，在之后使用非空断言是错误的，会引入严重的类型安全问题。

```ts
// bad
foo?.bar!;
foo?.bar!.baz;
foo?.bar()!;
foo?.bar!();
foo?.bar!().baz;

// good
foo?.bar;
(foo?.bar).baz;
foo?.bar();
foo?.bar();
foo?.bar().baz;

// 如果您使用的是 TS3.9 或更高版本，则以下代码也是正确的
foo?.bar!.baz;
foo?.bar!();
foo?.bar!().baz;
```

- `推荐` 使用 ES2015 import 语法引入模块 [@typescript-eslint/no-require-imports](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-require-imports.md)

```ts
// bad
const fs = require("fs");

// good
import * as fs from "fs";
```

- `推荐` 不建议将 this 赋值给其他变量 [@typescript-eslint/no-this-alias](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/no-this-alias.md)

通过变量赋值为 this 的方式来管理函数作用域不是我们推荐的最佳实践，应使用箭头函数保留函数作用域。此规则中允许对 this 的解构赋值。

```ts
// bad
function foo() {
  const self = this;
  setTimeout(function () {
    self.doWork();
  });
}

// good
function foo() {
  setTimeout(() => {
    this.doWork();
  });
}
```

- `推荐` 当变量的值与类型声明相等时，优先使用 `as const` [@typescript-eslint/prefer-as-const](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/prefer-as-const.md)

```ts
// bad
let bar: 2 = 2;
let foo = <"bar">"bar";
let foo = { bar: "baz" as "baz" };

// good
let foo = "bar";
let foo = "bar" as const;
let foo: "bar" = "bar" as const;
let bar = "bar" as string;
let foo = <string>"bar";
let foo = { bar: "baz" };
```

- `强制` 禁止使用 module 来定义命名空间 [@typescript-eslint/prefer-namespace-keyword](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/prefer-namespace-keyword.md)

module 已经成为 JS 语言的关键字，应避免 TypeScript 模块与 ES2015 模块混淆。`declare module` 不做限制。

```ts
// bad
module Foo {}

// good
declare module Foo {}
declare namespace Foo {}
```

- `强制` 字符串字面量使用单引号包裹 [@typescript-eslint/quotes](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/quotes.md)

```ts
// bad
const foo = "bar";

// good
const foo = "bar";
```

- `推荐` 加号 `+` 连接的两侧同为数字或同为字符串 [@typescript-eslint/restrict-plus-operands](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/restrict-plus-operands.md)

数字与字符串的连接往往会导致一些预期外的问题。

```ts
// bad
var foo = "5.5" + 5;
var foo = 1n + 1;

// good
var foo = parseInt("5.5", 10) + 10;
var foo = 1n + 1n;
```

- `强制` 禁止使用三斜杠语法 `///` 导入文件 [@typescript-eslint/triple-slash-reference](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/triple-slash-reference.md)

三斜杠语法已经被废弃，声明文件（d.ts）以外禁止使用。

```ts
// bad
/// <reference path="./my-module" />

// good
import myModule from "./my-module";
```

- `强制` 类型声明时应正确添加空格间距 [@typescript-eslint/type-annotation-spacing](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/type-annotation-spacing.md)

TypeScript 类型声明周围添加合适的间距可以有效的提升代码可读性，我们约定：

1. 冒号前无空格，冒号后保留一个空格
2. 箭头前后都保留一个空格

```ts
// bad
let foo: string = "bar";
let foo: string = "bar";
let foo: string = "bar";

function foo(): string {}
function foo(): string {}
function foo(): string {}

class Foo {
  name: string;
}

class Foo {
  name: string;
}

class Foo {
  name: string;
}

type Foo = () => {};

// good
let foo: string = "bar";

function foo(): string {}

class Foo {
  name: string;
}

type Foo = () => {};
```

- `强制` interface 和 type 定义时必须声明成员的类型 [@typescript-eslint/typedef](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/typedef.md)

```ts
// bad
type Members = {
  member;
  otherMember;
};

// good
type Members = {
  member: boolean;
  otherMember: string;
};
```

- `推荐` 定义函数时，优先使用参数的联合类型而不是函数的类型重载 [@typescript-eslint/unified-signatures](https://github.com/typescript-eslint/typescript-eslint/blob/master/packages/eslint-plugin/docs/rules/unified-signatures.md)

```ts
// bad
function f(x: number): void;
function f(x: string): void;
f(): void;
f(...x: number[]): void;

// good
function f(x: number | string): void;
function f(x?: ...number[]): void;
```

## 配套工具

- [eslint-config-ali](https://www.npmjs.com/package/eslint-config-ali)：本规约配套的 [ESLint](http://eslint.org/) 规则包，可使用 `eslint-config-ali/typescript` 或 `eslint-config-ali/typescript/xx` 引入本文介绍的规则

# React 编码规范

## 1 编码风格

### 1.1 缩进

- 1.1.1 `强制` JSX 语法使用 2 个空格缩进。eslint: [react/jsx-indent](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-indent.md) [react/jsx-indent-props](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-indent-props.md) [react/jsx-closing-tag-location](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-tag-location.md)

  对于 JSX 语法，遵循与 JS 规约和 HTML 规约一致的 2 个空格缩进，不要使用 4 空格或 tab 缩进：

  ```jsx static
  // bad
  <Foo
      superLongParam="bar"
      anotherSuperLongParam="baz"
  >
      <Quux />
  </Foo>

  // good
  <Foo
    superLongParam="bar"
    anotherSuperLongParam="baz"
  >
    <Quux />
  </Foo>
  ```

### 1.2 空格

- 1.2.1 `强制` 自闭合标签的斜线前有且仅有一个空格。eslint: [no-multi-spaces](https://eslint.org/docs/rules/no-multi-spaces) [react/jsx-tag-spacing](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-tag-spacing.md)

  ```jsx static
  // bad
  <Foo/>

  // very bad
  <Foo                 />

  // bad
  <Foo
   />

  // good
  <Foo />
  ```

- 1.2.2 `强制` JSX 行内属性之间仅有一个空格。eslint: [react/jsx-props-no-multi-spaces](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-props-no-multi-spaces.md)

  同一行中标签和属性之间、属性之间只有一个空格。

  ```jsx static
  // bad
  <App  spacy />
  <App too  spacy />

  // good
  <App cozy />
  <App very cozy />
  ```

- 1.2.3 `强制` JSX 属性的大括号内部两侧无空格。eslint: [react/jsx-curly-spacing](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-curly-spacing.md)

  ```jsx static
  // bad
  <Foo bar={ baz } />

  // good
  <Foo bar={baz} />
  ```

- 1.2.4 `强制` 不要在 JSX 属性的等号两边加空格。eslint: [jsx-equals-spacing](https://eslint.org/docs/rules/jsx-equals-spacing)

  ```jsx static
  // bad
  <Hello name={firstname} />;

  // good
  <Hello name={firstname} />;
  ```

### 1.3 引号

- 1.3.1 `强制` JSX 属性使用双引号，不要使用单引号。eslint: [jsx-quotes](https://eslint.org/docs/rules/jsx-quotes)

  为什么？HTML 属性通常使用双引号而不是单引号，因此 JSX 属性沿用了这种约定。
  其他 JS 使用单引号。

  ```jsx static
  // bad
  <Foo bar='bar' />

  // good
  <Foo bar="bar" />

  // bad
  <Foo style={{ left: "20px" }} />

  // good
  <Foo style={{ left: '20px' }} />
  ```

### 1.4 小括号

- 1.4.1 `强制` 多行的 JSX 标签需用小括号包裹。eslint: [react/jsx-wrap-multilines](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-wrap-multilines.md)

  ```jsx static
  // bad
  render() {
    return <MyComponent variant="long body" foo="bar">
             <MyChild />
           </MyComponent>;
  }

  // good
  render() {
    return (
      <MyComponent variant="long body" foo="bar">
        <MyChild />
      </MyComponent>
    );
  }

  // good - 单行的 jsx 无需加圆括号
  render() {
    const body = <div>hello</div>;
    return <MyComponent>{body}</MyComponent>;
  }
  ```

### 1.5 标签

- 1.5.1 `强制` 无子元素的标签需写成自闭合标签。eslint: [react/self-closing-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/self-closing-comp.md)

  ```jsx static
  // bad
  <Foo variant="stuff"></Foo>

  // good
  <Foo variant="stuff" />
  ```

- 1.5.2 `强制` 标签属性的换行。eslint: [react/jsx-max-props-per-line](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-max-props-per-line.md) [react/jsx-first-prop-new-line](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-first-prop-new-line.md)

  对 JSX 标签属性的换行，遵循以下规则：

  - 标签名和它的属性可以写在一行，前提是不超过单行最大 100 字符数的限制
  - 如果标签有多个属性，且存在换行，则每个属性都需要换行独占一行

  ```jsx static
  // bad - 属性应全部换行，或全部跟组件名写在一行
  <Foo superLongParam="bar"
       anotherSuperLongParam="baz" />

  // good
  <Foo
    superLongParam="bar"
    anotherSuperLongParam="baz"
  />

  // good - 组件名和属性可以写在一行，前提是不超过单行最大字符限制
  <Foo bar="bar" />

  // bad
  <Hello foo={{
      }}
      bar />

  // good
  <Hello foo={{
  }} />

  <Hello
      foo={{
      }}
      bar
  />
  ```

- 1.5.3 `强制` 标签的属性有多行时，结束标签需另起一行。eslint: [react/jsx-closing-bracket-location](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-closing-bracket-location.md)

  ```jsx static
  // bad
  <Foo
    bar="bar"
    baz="baz" />

  // good
  <Foo
    bar="bar"
    baz="baz"
  />
  ```

- 1.5.4 `强制` 禁止在有子节点的组件或 DOM 元素中使用 dangerouslySetInnerHTML 属性。eslint: [react/no-danger-with-children](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-danger-with-children.md)

  ```jsx static
  // bad
  <div dangerouslySetInnerHTML={{ __html: "HTML" }}>
    Children
  </div>

  <Hello dangerouslySetInnerHTML={{ __html: "HTML" }}>
    Children
  </Hello>

  // good
  <div dangerouslySetInnerHTML={{ __html: "HTML" }} />

  <Hello dangerouslySetInnerHTML={{ __html: "HTML" }} />

  <div>
    Children
  </div>

  <Hello>
    Children
  </Hello>
  ```

- 1.5.5 `强制` HTML 自闭标签不能有子节点。eslint: [react/void-dom-elements-no-children](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/void-dom-elements-no-children.md)

  HTML 自闭标签，比如 img，br，hr，被统称为空 DOM 元素，不能给他们定义子节点。

  ```jsx static
  // bad
  <br>Children</br>
  <br dangerouslySetInnerHTML={{ __html: 'HTML' }} />

  // good
  <div>Children</div>
  <div dangerouslySetInnerHTML={{ __html: 'HTML' }} />
  ```

- 1.5.6 `推荐` 不要使用危险属性。eslint: [react/no-danger](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-danger.md)

  React 中的危险属性是指那些已知会引起应用程序漏洞的属性。这些属性命名为 `dangerouslyXyz` 已经清楚地表明它们是危险的，应该尽量避免使用。[详细文档](https://facebook.github.io/react/tips/dangerously-set-inner-html.html)

  ```jsx static
  // bad
  <div dangerouslySetInnerHTML={{ __html: "Hello World" }}></div>;

  // good
  <div>Hello World</div>;
  ```

- 1.5.7 `强制` JSX 语句的文本节点中不要使用注释字符串（例如，以//或/ \*开头）。eslint: [react/jsx-no-comment-textnodes](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-comment-textnodes.md)

  ```jsx static
  // bad
  class Hello extends React.Component {
    render() {
      return (
        <div>// empty div</div>
      );
    }
  };

  class Hello extends React.Component {
    render() {
      return (
        <div>
          /* empty div */
        </div>
      );
    }
  };

  // good
  class Hello extends React.Component {
    render() {
      return <div>{/* empty div */}</div>;
    }
  };

  class Hello extends React.Component {
    render() {
      return <div /* empty div */></div>;
    }
  };

  class Hello extends React.Component {
    render() {
      return <div className={'foo' /* temp class */}</div>;
    }
  };
  ```

- 1.5.8 `强制` 标签中禁止出现无意义字符，比如 > " } '。eslint: [react/no-unescaped-entities](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-unescaped-entities.md)

  `>` 可用 `&gt;` 替代

  `"` 可用 `&quot;`，`&ldquo;` ， `&#34; ` 或者 `&rdquo;` 替代

  `'` 可用 `&apos;`，`&lsquo;`，`&#39;` 或者 `&rsquo;` 替代

  `}` 可用 `&#125;` 替代

  或者写在表达式里，比如 ` <div>{'>'}</div>`

  ```jsx static
  // bad
  <MyComponent
    a="b">  {/* oops! */}
    c="d"
    Intended body text
  </MyComponent>

  // good
  <div> &gt; </div>
  <div> {'>'} </div>
  ```

## 2 语言特性

### 2.1 基本

- 2.1.1 `参考` 使用 `JSX` 语法时，防止 `React` 变量被标记为未使用，可以使用 `@jsx` 标注来指定 `React` 之外的变量。eslint: [react/jsx-uses-react](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-uses-react.md)

  ```jsx static
  // bad
  var React = require("react");
  // nothing to do with React

  /** @jsx Foo */
  var React = require("react");
  var Hello = <div>Hello {this.props.name}</div>;

  // good
  var React = require("react");
  var Hello = <div>Hello {this.props.name}</div>;

  /** @jsx Foo */
  var Foo = require("foo");
  var Hello = <div>Hello {this.props.name}</div>;
  ```

- 2.1.2 `强制` 不要使用未声明的组件。eslint: [react/jsx-no-undef](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-undef.md) [react/jsx-uses-vars](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-uses-vars.md)

  不允许没有引用组件就直接使用，也可能是组件名拼写错误。

  ```jsx static
  // bad
  <Hello name="John" />;

  // good
  import Hello from "./Hello";
  <Hello name="John" />;
  ```

- 2.1.3 `强制` 每个文件只包含一个 React 组件。eslint: [react/no-multi-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-multi-comp.md)

  但是可以包含多个[函数组件](https://reactjs.org/docs/components-and-props.html#function-and-class-components)。

- 2.1.4 `强制` 不要在函数组件中使用 this。eslint: [react/no-this-in-sfc](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-this-in-sfc.md)

  ```jsx static
  // bad
  function Foo(props, context) {
    return <div>{this.context.foo ? this.props.bar : ""}</div>;
  }

  // good
  function Foo(props, context) {
    return <div>{context.foo ? props.bar : ""}</div>;
  }
  ```

- 2.1.5 `强制` 使用 ES6 class 创建组件 ，而不是 [createReactClass](https://reactjs.org/docs/react-without-es6.html) 。eslint: [react/prefer-es6-class](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prefer-es6-class.md)

  ```jsx static
  // bad
  const Listing = createReactClass({
    // ...
    render() {
      return <div>{this.state.hello}</div>;
    },
  });

  // good
  class Listing extends React.Component {
    // ...
    render() {
      return <div>{this.state.hello}</div>;
    }
  }
  ```

- 2.1.6 `参考` 如果组件没有内部状态或 refs ，应使用函数组件，而不是类组件。eslint: [react/prefer-stateless-function](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prefer-stateless-function.md)

  ```jsx static
  // bad
  class Listing extends React.Component {
    render() {
      return <div>{this.props.hello}</div>;
    }
  }

  // bad
  const Listing = ({ hello }) => <div>{hello}</div>;

  // good
  function Listing({ hello }) {
    return <div>{hello}</div>;
  }
  ```

- 2.1.7 `强制` 不要使用 React.createElement，除非你不是用 JSX 文件初始化应用程序。

### 2.2 方法

- 2.2.1 `推荐` 不要在 JSX 属性中使用 .bind()。eslint: [react/jsx-no-bind](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-bind.md)

  这不利于组件性能，每次 render 都会创建一个新的函数。

  有 2 种替代方案：

  - 在 `constructor` 中绑定事件处理函数
  - 使用 react 的 [property initializers](https://facebook.github.io/react/blog/2015/01/27/react-v0.13.0-beta-1.html#autobinding) 特性或 [ES7 autobind decorator ](https://www.npmjs.com/package/core-decorators#autobind)

  ```jsx static
  // bad
  class extends React.Component {
    onClickDiv() {
      // ...
    }

    render() {
      return <div onClick={this.onClickDiv.bind(this)} />;
    }
  }

  // good - 在 constructor 中绑定事件处理函数
  class extends React.Component {
    constructor(props) {
      super(props);

      this.onClickDiv = this.onClickDiv.bind(this);
    }

    onClickDiv() {
      // ...
    }

    render() {
      return <div onClick={this.onClickDiv} />;
    }
  }

  // good - 使用 react 的 property initializers 特性
  class extends React.Component {
    constructor(props) {
      super(props);
    }

    onClickDiv = () => {
      // ...
    }

    render() {
      return <div onClick={this.onClickDiv} />;
    }
  }
  ```

- 2.2.2 `强制` render 方法必须要有返回值。eslint: [react/require-render-return](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/require-render-return.md)

  ```jsx static
  // bad
  render() {
    (<div />);
  }

  // good
  render() {
    return (<div />);
  }
  ```

- 2.2.3 `强制` 禁止使用 ReactDOM.render 的返回值。eslint: [react/no-render-return-value](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-render-return-value.md)

  render()返回 ReactComponent 实例的引用。然而，应该避免使用这个返回值，因为在某些情况下，React 的未来版本中 render 方法可能会异步执行。如果需要引用 ReactComponent 实例，根元素需要增加 ref 回调。

  ```jsx static
  // bad
  const inst = ReactDOM.render(<App />, document.body);
  doSomethingWithInst(inst);

  // good
  ReactDOM.render(<App ref={doSomethingWithInst} />, document.body);

  ReactDOM.render(<App />, document.body, doSomethingWithInst);
  ```

- 2.2.4 `强制` 在扩展 React.PureComponent 时禁止使用 shouldComponentUpdate。eslint: [react/no-redundant-should-component-update](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-redundant-should-component-update.md)

  定义 React.PureComponent 扩展组件时使用 shouldComponentUpdate 虽然有效，但是扩展 PureComponent 变得毫无意义。

  ```jsx static
  // bad
  class Foo extends React.PureComponent {
    shouldComponentUpdate() {
      // do check
    }

    render() {
      return <div>Radical!</div>;
    }
  }

  function Bar() {
    return class Baz extends React.PureComponent {
      shouldComponentUpdate() {
        // do check
      }

      render() {
        return <div>Groovy!</div>;
      }
    };
  }

  // good
  class Foo extends React.Component {
    shouldComponentUpdate() {
      // do check
    }

    render() {
      return <div>Radical!</div>;
    }
  }

  function Bar() {
    return class Baz extends React.Component {
      shouldComponentUpdate() {
        // do check
      }

      render() {
        return <div>Groovy!</div>;
      }
    };
  }

  class Qux extends React.PureComponent {
    render() {
      return <div>Tubular!</div>;
    }
  }
  ```

- 2.2.5 `强制` 禁止使用已经废弃的方法。eslint: [react/no-deprecated](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-deprecated.md)

  随着 React 版本升级，有些方法逐渐被弃用。

  ```jsx static
  // bad
  React.render(<MyComponent />, root);

  React.unmountComponentAtNode(root);

  React.findDOMNode(this.refs.foo);

  React.renderToString(<MyComponent />);

  React.renderToStaticMarkup(<MyComponent />);

  React.createClass({
    /* Class object */
  });

  const propTypes = {
    foo: PropTypes.bar,
  };

  //Any factories under React.DOM
  React.DOM.div();

  import React, { PropTypes } from "react";

  class Foo extends React.Component {
    componentWillMount() {}
    componentWillReceiveProps() {}
    componentWillUpdate() {}
    // ...
  }

  class Foo extends React.PureComponent {
    componentWillMount() {}
    componentWillReceiveProps() {}
    componentWillUpdate() {}
    // ...
  }

  var Foo = createReactClass({
    componentWillMount: function () {},
    componentWillReceiveProps: function () {},
    componentWillUpdate: function () {},
    // ...
  });

  // good
  ReactDOM.render(<MyComponent />, root);

  // When [1, {"react": "0.13.0"}]
  ReactDOM.findDOMNode(this.refs.foo);

  import { PropTypes } from "prop-types";

  class Foo {
    componentWillMount() {}
    componentWillReceiveProps() {}
    componentWillUpdate() {}
  }
  ```

- 2.2.6 `强制` 不要使用 findDOMNode。eslint: [react/no-find-dom-node](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-find-dom-node.md)

  [严格模式下已经弃用 findDOMNode](https://reactjs.org/docs/strict-mode.html#warning-about-deprecated-finddomnode-usage)。

  ```jsx static
  // bad
  class MyComponent extends Component {
    componentDidMount() {
      findDOMNode(this).scrollIntoView();
    }

    render() {
      return <div />;
    }
  }

  // good
  class MyComponent extends Component {
    componentDidMount() {
      this.node.scrollIntoView();
    }

    render() {
      return <div ref={(node) => (this.node = node)} />;
    }
  }
  ```

- 2.2.7 `强制` 不要使用 componentWillMount、componentWillReceiveProps、componentWillUpdate。

  不要再使用 [componentWillMount](https://reactjs.org/docs/react-component.html#unsafe_componentwillmount) 、[componentWillReceiveProps](https://reactjs.org/docs/react-component.html#unsafe_componentwillreceiveprops)、[componentWillUpdate](https://reactjs.org/docs/react-component.html#unsafe_componentwillupdate)。使用这些生命周期方法通常会导致错误和不一致，因此 React 计划在 17 版本删掉这些方法。

  - componentWillMount() 可以用 constructor() 或 componentDidMount() 替代；
  - componentWillReceiveProps() 可以用 componentDidUpdate() 或其他方式替换；
  - componentWillUpdate() 可以用 componentDidUpdate() 替换或者把逻辑写在 getSnapshotBeforeUpdate() 中。

  使用[rename-unsafe-lifecycles codemod](https://github.com/reactjs/react-codemod#rename-unsafe-lifecycles)自动为不推荐使用的生命周期钩子添加“UNSAFE\_”前缀。转化为

  - UNSAFE_componentWillMount()
  - UNSAFE_componentWillReceiveProps()
  - UNSAFE_componentWillUpdate()

- 2.2.8 `强制` 不要在 componentWillUpdate 内改变 state 值。eslint: [react/no-will-update-set-state](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-will-update-set-state.md)

  首先，不要再使用 componentWillUpdate，[React 未来在 17 版本计划删掉 componentWillUpdate](https://reactjs.org/docs/react-component.html#unsafe_componentwillupdate)。通常可以用 componentDidUpdate() 替代。使用[rename-unsafe-lifecycles codemod](https://github.com/reactjs/react-codemod#rename-unsafe-lifecycles)自动更新组件。

  不要在 componentWillUpdate 调用 this.setState()。若你需要更新状态响应属性的变更，使用 [getDerivedStateFromProps()](https://react.docschina.org/docs/react-component.html#static-getderivedstatefromprops) 代替。在 componentWillUpdate 中改变 state 的值可能会引起组件的不确定状态。

  ```jsx static
  // bad
  class Hello extends React.Component {
    componentWillUpdate() {
      this.setState({
        name: this.props.name.toUpperCase(),
      });
    }

    render() {
      return <div>Hello {this.state.name}</div>;
    }
  }

  // good
  class Hello extends React.Component {
    componentWillUpdate() {
      this.props.prepareHandler();
    }

    render() {
      return <div>Hello {this.props.name}</div>;
    }
  }

  class Hello extends React.Component {
    componentWillUpdate() {
      this.prepareHandler(function callback(newName) {
        this.setState({
          name: newName,
        });
      });
    }

    render() {
      return <div>Hello {this.props.name}</div>;
    }
  }
  ```

### 2.3 Props

- 2.3.1 `强制` 采用小驼峰风格命名 prop 。eslint: [react/no-unknown-property](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-unknown-property.md)

  ```jsx static
  // bad
  <Foo
    UserName="hello"
    phone_number={12345678}
  />

  // good
  <Foo
    userName="hello"
    phoneNumber={12345678}
  />
  ```

- 2.3.2 `强制` 声明的 prop 必须被使用。eslint: [react/no-unused-prop-types](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-unused-prop-types.md)

  声明而未使用的 prop 可能带来潜在的问题，也会给维护者造成困扰，应将它们删除。

  ```jsx static
  // bad
  var Hello = createReactClass({
    propTypes: {
      name: PropTypes.string,
    },
    render: function () {
      return <div>Hello Bob</div>;
    },
  });

  var Hello = createReactClass({
    propTypes: {
      firstname: PropTypes.string.isRequired,
      middlename: PropTypes.string.isRequired, // middlename is never used below
      lastname: PropTypes.string.isRequired,
    },
    render: function () {
      return (
        <div>
          Hello {this.props.firstname} {this.props.lastname}
        </div>
      );
    },
  });

  // good
  var Hello = createReactClass({
    propTypes: {
      name: PropTypes.string,
    },
    render: function () {
      return <div>Hello {this.props.name}</div>;
    },
  });
  ```

- 2.3.3 `参考` props，state 优先使用解构赋值。eslint: [react/destructuring-assignment](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/destructuring-assignment.md)

  ```jsx static
  // bad
  const MyComponent = (props) => {
    return <div id={props.id} />;
  };

  // good
  const MyComponent = ({ id }) => {
    return <div id={id} />;
  };

  const MyComponent = (props, context) => {
    const { id } = props;
    return <div id={id} />;
  };
  ```

- 2.3.4 `强制` prop 值为 true 时，可以省略它的值。eslint: [react/jsx-boolean-value](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-boolean-value.md)

  ```jsx static
  // bad
  <Foo
    hidden={true}
  />

  // good
  <Foo
    hidden
  />
  ```

- 2.3.5 `推荐` prop 需要 propTypes 验证。eslint: [react/prop-types](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/prop-types.md)

  PropTypes 验证接收到的数据从而提高组件的可重用性。如果其他开发传入了不正确数据类型，可以及时警告。

  ```jsx static
  // bad
  class Greeting extends React.Component {
    render() {
      return <h1>Hello, {this.props.name}</h1>;
    }
  }

  // good
  class Greeting extends React.Component {
    render() {
      return <h1>Hello, {this.props.name}</h1>;
    }
  }

  Greeting.propTypes = {
    name: PropTypes.string,
  };
  ```

- 2.3.6 `推荐` 不要使用模糊的类型检查器。eslint: [react/forbid-prop-types](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/forbid-prop-types.md)

  不要使用模糊的类型验证，比如 any, array, object。它们可以用其他明确的类型代替。any 可以替换为任意类型，array 和 object 可以分别替换为 arrayOf 和 shape。

  ```jsx static
  // bad
  class MyComponent extends React.Component {
    ...
  }

  MyComponent.propTypes = {
    // 任意类型的数据
    optionalAny: PropTypes.any,
    // 一个未指定元素类型的数组
    optionalArray: PropTypes.array,
    // 一个未指定属性类型的对象
    optionalObject: PropTypes.object
  };

  // good
  class MyComponent extends React.Component {
    ...
  }

  MyComponent.propTypes = {
    // 指明待验证数据的特性类型，确保接收的数据是有效的
    optionalAny: PropTypes.string,
    requiredAny: PropTypes.any.isRequired,
    // 一个指定了元素类型的数组
    optionalArray: PropTypes.arrayOf(PropTypes.number),
    // 一个指定了属性类型的对象
    optionalObject: PropTypes.shape({
      color: PropTypes.string,
      fontSize: PropTypes.number
    }),
  };
  ```

- 2.3.7 `参考` 属性需要指定 defaultProps，除了 isRequired 的属性。eslint: [react/require-default-props](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/require-default-props.md)

  ```jsx static
  // bad
  function MyStatelessComponent({ foo, bar }) {
    return (
      <div>
        {foo}
        {bar}
      </div>
    );
  }
  MyStatelessComponent.propTypes = {
    foo: PropTypes.number.isRequired,
    bar: PropTypes.string,
  };

  // good
  function MyStatelessComponent({ foo, bar }) {
    return (
      <div>
        {foo}
        {bar}
      </div>
    );
  }
  MyStatelessComponent.propTypes = {
    foo: PropTypes.number.isRequired,
    bar: PropTypes.string,
  };
  MyStatelessComponent.defaultProps = {
    bar: "",
  };
  ```

- 2.3.8 `强制` 如果属性有 isRequired 类型检查，不要在 defaultProps 内对其赋值。eslint: [react/default-props-match-prop-types](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/default-props-match-prop-types.md)

  propTypes 类型检查发生在 defaultProps 解析之后，如果在 defaultProps 赋值，isRequired 类型检查没有实际意义。

  ```jsx static
  // bad
  MyStatelessComponent.propTypes = {
    foo: React.PropTypes.string.isRequired,
    bar: React.PropTypes.string,
  };

  MyStatelessComponent.defaultProps = {
    foo: "foo",
  };

  // good
  MyStatelessComponent.propTypes = {
    foo: React.PropTypes.string.isRequired,
    bar: React.PropTypes.string,
  };

  MyStatelessComponent.defaultProps = {
    bar: "some default",
  };
  ```

- 2.3.9 `推荐` 不要用数组的索引值作为 map 生成元素的 key。eslint: [react/no-array-index-key](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-array-index-key.md)

  为什么？React 使用 key 来标识哪些项已更改，已添加或已删除， [key 应该始终稳定](https://reactjs.org/docs/lists-and-keys.html#keys)。使用不稳定的 ID 是一种[反模式](https://medium.com/@robinpokorny/index-as-a-key-is-an-anti-pattern-e0349aece318)，因为它不能唯一标识元素。如果数组重新排序或将元素添加到数组的开头，可能会更改索引导致不必要的渲染，对性能产生负面影响。

  如果数组的顺序可能发生变化，我们不建议使用索引值作为 key。

  ```jsx static
  // bad
  {
    todos.map((todo, index) => <Todo {...todo} key={index} />);
  }

  // good
  {
    todos.map((todo) => <Todo {...todo} key={todo.id} />);
  }
  ```

- 2.3.10 `强制` 禁止将 children 作为属性名。eslint: [react/no-children-prop](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-children-prop.md)

  使用 JSX 时，`children` 应嵌套在开始和结束标签之间。不使用 JSX 时，应将 `children` 作为附加参数传递给 `React.createElement`。

  ```jsx static
  // bad
  <div children='Children' />

  <MyComponent children={<AnotherComponent />} />
  <MyComponent children={['Child 1', 'Child 2']} />

  React.createElement("div", { children: 'Children' })

  // good
  <div>Children</div>

  <MyComponent>Children</MyComponent>

  <MyComponent>
    <span>Child 1</span>
    <span>Child 2</span>
  </MyComponent>

  React.createElement("div", {}, 'Children')
  React.createElement("div", 'Child 1', 'Child 2')
  ```

- 2.3.11 `强制` 不要声明重复的属性名。eslint: [react/jsx-no-duplicate-props](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-duplicate-props.md)

  ```jsx static
  // bad
  <Hello name="John" name="John" />;

  // good
  <Hello firstname="John" lastname="Doe" />;
  ```

- 2.3.12 `强制` style 的属性值必须是一个对象。eslint: [react/style-prop-object](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/style-prop-object.md)

  ```jsx static
  // bad
  <div style="color: 'red'" />
  <div style={true} />
  <Hello style={true} />

  const styles = true;
  <div style={styles} />

  React.createElement("div", { style: "color: 'red'" });
  React.createElement("div", { style: true });
  React.createElement("Hello", { style: true });

  const styles = true;
  React.createElement("div", { style: styles });

  // good
  <div style={{ color: "red" }} />
  <Hello style={{ color: "red" }} />

  const styles = { color: "red" };
  <div style={styles} />

  React.createElement("div", { style: { color: 'red' }});
  React.createElement("Hello", { style: { color: 'red' }});

  const styles = { height: '100px' };
  React.createElement("div", { style: styles });
  ```

- 2.3.13 `推荐` 不要单独使用 target='\_blank'。eslint: [react/jsx-no-target-blank](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-target-blank.md)

  `target='_blank'` 常用于在新标签页打开。使用这个属性可能造成严重的安全问题。建议和 `rel='noreferrer noopener'` 一起使用。[详见](https://mathiasbynens.github.io/rel-noopener/)

  ```jsx static
  // bad
  const Hello = <a target="_blank" href="http://example.com/"></a>;
  const Hello = <a target="_blank" href={dynamicLink}></a>;

  // good
  const Hello = <p target="_blank"></p>;
  const Hello = (
    <a target="_blank" rel="noopener noreferrer" href="http://example.com"></a>
  );
  const Hello = <a target="_blank" href="relative/path/in/the/host"></a>;
  const Hello = <a target="_blank" href="/absolute/path/in/the/host"></a>;
  const Hello = <a></a>;
  ```

### 2.4 State

- 2.4.1 `强制` 不要在 setState 中使用 this.state。eslint: [react/no-access-state-in-setstate](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-access-state-in-setstate.md)

  在 setState 中使用 this.state 可能导致错误，当两个 state 在同一个批处理中时，引用的是旧状态而不是新状态。
  为避免这种情况，请在回调中使用 preState 作为第一个参数。

  ```jsx static
  // bad
  function increment() {
    this.setState({ value: this.state.value + 1 });
  }

  // good
  function increment() {
    this.setState((prevState) => ({ value: prevState.value + 1 }));
  }
  ```

  bad case 中假设 value 为 1，有两个 setState 操作在同一个批处理中执行，实际执行的是：

  ```
  setState({ value: 1 + 1 })
  setState({ value: 1 + 1 })
  ```

  good case 中 react 会以正确的更新后的状态调用参数。实际执行的是：

  ```
  setState({ value: 1 + 1 })
  setState({ value: 2 + 1 })
  ```

- 2.4.2 `强制` 声明的 state 必须被使用。eslint: [react/no-unused-state](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-unused-state.md)

  声明而未使用的 state 可能带来潜在的问题，也会给维护者造成困扰，应将它们删除。

  ```jsx static
  // bad
  class MyComponent extends React.Component {
    state = { foo: 0 };

    render() {
      return <SomeComponent />;
    }
  }

  var UnusedGetInitialStateTest = createReactClass({
    getInitialState: function () {
      return { foo: 0 };
    },
    render: function () {
      return <SomeComponent />;
    },
  });

  // good
  class MyComponent extends React.Component {
    state = { foo: 0 };

    render() {
      return <SomeComponent foo={this.state.foo} />;
    }
  }

  var UnusedGetInitialStateTest = createReactClass({
    getInitialState: function () {
      return { foo: 0 };
    },
    render: function () {
      return <SomeComponent foo={this.state.foo} />;
    },
  });
  ```

### 2.5 Refs

- 2.5.1 `强制` 使用 ref 回调函数或 React.createRef()，不要使用字符串。eslint: [react/no-string-refs](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/no-string-refs.md)

  ```jsx static
  // bad - 使用字符串
  class MyComponent extends React.Component {
    componentDidMount() {
      this.refs.inputRef.focus();
    }

    render() {
      return <input type="text" ref="inputRef" />;
    }
  }

  // good - 使用回调函数
  class MyComponent extends React.Component {
    componentDidMount() {
      this.inputRef.focus();
    }

    render() {
      return (
        <input
          type="text"
          ref={(ele) => {
            this.inputRef = ele;
          }}
        />
      );
    }
  }

  // good - 使用 React.createRef()，React V16 后版本支持
  class MyComponent extends React.Component {
    constructor(props) {
      super(props);

      this.inputRef = React.createRef();
    }

    componentDidMount() {
      this.inputRef.current.focus();
    }

    render() {
      return <input type="text" ref={this.inputRef} />;
    }
  }
  ```

### 2.6 顺序

- 2.6.1 `参考` 组件方法的排序规则。eslint: [react/sort-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md)

  React 组件内有声明周期方法、事件处理方法、render 方法等几类方法，指定这些方法按固定的顺序排序可以增强代码的一致性，方便查找和阅读。

  我们推荐的方法排序如下：

  - 可选的 `static` 方法
  - `constructor`
  - `getChildContext`
  - `componentWillMount`
  - `componentDidMount`
  - `componentWillReceiveProps`
  - `shouldComponentUpdate`
  - `componentWillUpdate`
  - `componentDidUpdate`
  - `componentWillUnmount`
  - _clickHandlers 或 eventHandlers_ 比如 `onClickSubmit()` 或 `onChangeDescription()`
  - _`render` 的 getter 方法_ 比如 `getSelectReason()` 或 `getFooterContent()`
  - _可选的 render 方法_ 比如 `renderNavigation()` 或 `renderProfilePicture()`
  - `render`

### 2.7 Mixins

- 2.7.1 `强制` 不要使用 mixins。

  Mixins 引入了隐式依赖，可能导致命名冲突，并导致滚雪球式的复杂度。大多数使用 mixin 的场景都可以通过组件、高阶组件或工具模块以更好的方式完成。

## 3 命名

- 3.1 `强制` 文件扩展名： 使用 .jsx、.tsx、.js 或 .ts 作为 React 组件的文件扩展名。eslint: [react/jsx-filename-extension](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-filename-extension.md)

- 3.2 `强制` 引用名：使用大驼峰风格命名引用的组件，使用小驼峰风格命名引用组件的实例。eslint: [react/jsx-pascal-case](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-pascal-case.md)

  ```jsx static
  // bad
  import reservationCard from "./reservation-card";

  // good
  import ReservationCard from "./reservation-card";

  // bad
  const ReservationItem = <ReservationCard />;

  // good
  const reservationItem = <ReservationCard />;
  ```

- 3.3 `推荐` 高阶组件命名：将高阶组件名和传入组件名组合作为 displayName。

  例如，高阶组件 `withFoo()` ，当传入组件 `Bar` 时，应该产生一个组件，应使用 withFoo(Bar) 作为生成组件的 displayName。

  组件的 `displayName` 可被开发者工具和报错信息使用，这种组合的命名方式能清晰地表达高阶组件和被包裹组件的关系。

  ```jsx static
  // bad
  export default function withFoo(WrappedComponent) {
    return function WithFoo(props) {
      return <WrappedComponent {...props} foo />;
    }
  }

  // good
  export default function withFoo(WrappedComponent) {
    function WithFoo(props) {
      return <WrappedComponent {...props} foo />;
    }

    const wrappedComponentName = WrappedComponent.displayName
      || WrappedComponent.name
      || 'Component';

    WithFoo.displayName = `withFoo(${wrappedComponentName})`;
    return WithFoo;
  }
  ```

## 4 Hooks

- 4.1 `强制` 只在最顶层调用 Hooks，不要在循环、条件和嵌套函数中调用 Hooks。eslint: [rules of Hooks - only call Hooks at the top level](https://reactjs.org/docs/hooks-rules.html#only-call-hooks-at-the-top-level)

  ```jsx static
  // bad - call Hooks inside conditions
  function ComponentWithConditionalHook() {
    if (cond) {
      useConditionalHook();
    }
  }

  // bad - call Hooks inside loops
  function ComponentWithHookInsideLoop() {
    while (cond) {
      useHookInsideLoop();
    }
  }

  // bad - call Hooks inside callback
  function ComponentWithHookInsideCallback() {
    useEffect(() => {
      useHookInsideCallback();
    });
  }

  // good
  function ComponentWithHook() {
    useHook();
  }
  ```

- 4.2 `强制` Hooks 命名必须以 `use` 开头，小驼峰形式

  ```jsx static
  // bad
  const customHook = () => {};

  // good
  const useCustomHook = () => {};
  ```

- 4.3 `强制` 只在 React 函数组件和自定义 Hooks 中调用 Hooks，不能在普通的 JavaScript 函数中调用 Hooks。eslint: [rules of Hooks - only call Hooks from React functions](https://reactjs.org/docs/hooks-rules.html#only-call-hooks-from-react-functions)

  ```jsx
  // bad - call Hooks inside class componennt
  class ClassComponentWithHook extends React.Component {
    render() {
      React.useState();
    }
  }

  // bad - call Hooks inside normal function
  function normalFunctionWithHook() {
    useHookInsideNormalFunction();
  }

  // good - call Hooks inside function component
  function ComponentWithHook() {
    useHook();
  }

  // good - call Hooks inside custom Hooks
  function useHookWithHook() {
    useHook();
  }
  ```

- 4.4 `推荐` `useEffect` 及[类似 Hooks ](https://github.com/facebook/react/blob/3c1a7ac87c5b4903aa0de02d11bd9ec2590ad598/packages/eslint-plugin-react-hooks/src/ExhaustiveDeps.js#L1518)需要声明所有依赖。eslint: [exhaustive-deps](https://github.com/facebook/react/issues/14920)

  此规则在某些场景下可能过于严格，并且 ESLint autofix 可能会造成一些[问题](https://github.com/facebook/react/issues/16313)，因此需注意：

  - 升级 `eslint-plugin-react-hooks` 到 2.4.0 版本及以上，因为 [2.4.0 版本后该规则的 autofix 被默认禁用](https://github.com/facebook/react/blob/master/packages/eslint-plugin-react-hooks/CHANGELOG.md#240)
  - 如果某些场景下此规则确实不适用，可以通过 ESLint 行注释手动禁用此规则，在行尾添加： `// eslint-disable-line react-hooks/exhaustive-deps`

  ```jsx static
  // bad
  function MyComponent() {
    const local = {};
    useEffect(() => {
      console.log(local);
    }, []);
  }

  // good
  function MyComponent() {
    const local = {};
    useEffect(() => {
      console.log(local);
    }, [local]);
  }
  ```

## 配套工具

- [eslint-config-ali](https://www.npmjs.com/package/eslint-config-ali)：本规约配套的 [ESLint](http://eslint.org/) 规则包，可使用 `eslint-config-ali/react` 或 `eslint-config-ali/typescript/react` 引入本文介绍的规则（「无障碍」章节的规则未默认引入，如需引入请参考[文档](https://www.npmjs.com/package/eslint-config-ali)中的「a11y 支持」章节）

## 参考资料

- [React 官网 - v16.6.0](https://reactjs.org/docs/)
- [Airbnb JavaScript Style Guide - React](https://github.com/airbnb/javascript/master/react)
- [eslint-plugin-react](https://github.com/yannickcr/eslint-plugin-react/)
- [Rules of Hooks](https://reactjs.org/docs/hooks-rules.html)
- [MDN - 可访问性](https://developer.mozilla.org/zh-CN/docs/learn/Accessibility)