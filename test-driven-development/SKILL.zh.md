---
name: test-driven-development
description: 在实现任何功能或修复错误时使用，在编写实现代码之前
---

# 测试驱动开发（TDD）

## 概述

先写测试。看着它失败。编写最小代码以通过。

**核心原则：** 如果你没有看到测试失败，你就不知道它是否测试了正确的东西。

**违反规则的字面意思就是违反规则的精神。**

## 何时使用

**总是：**
- 新功能
- 错误修复
- 重构
- 行为更改

**例外（询问你的人类伙伴）：**
- 一次性原型
- 生成的代码
- 配置文件

想着"就这一次跳过TDD"？停止。那是合理化。

## 铁律

```
没有失败的测试，就不能有生产代码
```

在测试之前写代码？删除它。重新开始。

**没有例外：**
- 不要把它作为"参考"保留
- 不要在写测试时"调整"它
- 不要看它
- 删除就是删除

从测试中重新实现。就这样。

## 红-绿-重构

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\n编写失败的测试", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="验证失败\n正确", shape=diamond];
    green [label="GREEN\n最小代码", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="验证通过\n全部绿色", shape=diamond];
    refactor [label="REFACTOR\n清理", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="下一个", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="是"];
    verify_red -> red [label="错误\n失败"];
    green -> verify_green;
    verify_green -> refactor [label="是"];
    verify_green -> green [label="否"];
    refactor -> verify_green [label="保持\n绿色"];
    verify_green -> next;
    next -> red;
}
```

### RED - 编写失败的测试

编写一个最小的测试来展示应该发生什么。

<Good>
```typescript
test('重试失败的操作3次', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
清晰的名称，测试真实行为，一件事
</Good>

<Bad>
```typescript
test('重试有效', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
模糊的名称，测试模拟而不是代码
</Bad>

**要求：**
- 一个行为
- 清晰的名称
- 真实代码（除非不可避免，否则不使用模拟）

### 验证RED - 看着它失败

**强制性的。永远不要跳过。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试失败（不是错误）
- 失败信息是预期的
- 因为功能缺失而失败（不是拼写错误）

**测试通过？** 你在测试现有行为。修复测试。

**测试出错？** 修复错误，重新运行直到正确失败。

### GREEN - 最小代码

编写最简单的代码以通过测试。

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
刚好足够通过
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
过度工程化
</Bad>

不要添加功能、重构其他代码或超出测试范围"改进"。

### 验证GREEN - 看着它通过

**强制性的。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试通过
- 其他测试仍然通过
- 输出原始（无错误、警告）

**测试失败？** 修复代码，而不是测试。

**其他测试失败？** 立即修复。

### REFACTOR - 清理

仅在绿色后：
- 移除重复
- 改进名称
- 提取辅助函数

保持测试绿色。不要添加行为。

### 重复

下一个功能的下一个失败测试。

## 好的测试

| 质量 | 好 | 坏 |
|------|----|----|
| **最小** | 一件事。名称中有"和"？拆分它。 | `test('验证电子邮件和域名和空格')` |
| **清晰** | 名称描述行为 | `test('test1')` |
| **展示意图** | 展示期望的API | 模糊代码应该做什么 |

## 为什么顺序重要

**"我会在之后写测试来验证它有效"**

代码之后编写的测试立即通过。立即通过什么也证明不了：
- 可能测试了错误的东西
- 可能测试了实现，而不是行为
- 可能遗漏了你忘记的边缘情况
- 你从未看到它捕获错误

测试优先迫使你看到测试失败，证明它实际测试了某些东西。

**"我已经手动测试了所有边缘情况"**

手动测试是临时的。你认为你测试了一切，但是：
- 没有记录你测试了什么
- 代码更改时无法重新运行
- 在压力下容易忘记情况
- "我试的时候有效" ≠ 全面

自动化测试是系统性的。它们每次以相同的方式运行。

**"删除X小时的工作是浪费"**

沉没成本谬误。时间已经过去了。你现在选择：
- 删除并用TDD重写（X小时更多，高置信度）
- 保留并在之后添加测试（30分钟，低置信度，可能有错误）

"浪费"是保留你无法信任的代码。没有真实测试的工作代码是技术债务。

**"TDD是教条主义，务实意味着调整"**

TDD是务实的：
- 在提交前发现错误（比之后调试更快）
- 防止回归（测试立即捕获破坏）
- 记录行为（测试展示如何使用代码）
- 启用重构（自由更改，测试捕获破坏）

"务实"的捷径 = 在生产中调试 = 更慢。

**"之后的测试达到相同目标——是精神而不是仪式"**

不。之后的测试回答"这个做什么？"测试优先回答"这个应该做什么？"

之后的测试受到你实现的影响。你测试你构建的东西，而不是需要的东西。你验证记住的边缘情况，而不是发现的边缘情况。

测试优先在实现前强制发现边缘情况。之后的测试验证你记住了一切（你没有）。

30分钟的之后测试 ≠ TDD。你得到覆盖率，失去了测试有效的证明。

## 常见的合理化

| 借口 | 现实 |
|------|------|
| "太简单了，不需要测试" | 简单代码会出错。测试只需30秒。 |
| "我会在之后测试" | 立即通过的测试什么也证明不了。 |
| "之后的测试达到相同目标" | 之后的测试 = "这个做什么？"测试优先 = "这个应该做什么？" |
| "已经手动测试了" | 临时 ≠ 系统性。没有记录，无法重新运行。 |
| "删除X小时是浪费" | 沉没成本谬误。保留未验证的代码是技术债务。 |
| "作为参考保留，先写测试" | 你会调整它。那就是之后测试。删除就是删除。 |
| "需要先探索" | 好。丢弃探索，从TDD开始。 |
| "测试困难 = 设计不清晰" | 听测试的。难以测试 = 难以使用。 |
| "TDD会让我变慢" | TDD比调试更快。务实 = 测试优先。 |
| "手动测试更快" | 手动不能证明边缘情况。你会重新测试每个更改。 |
| "现有代码没有测试" | 你在改进它。为现有代码添加测试。 |

## 危险信号 - 停止并重新开始

- 测试之前写代码
- 实现之后写测试
- 测试立即通过
- 无法解释为什么测试失败
- 测试"稍后"添加
- 合理化"就这一次"
- "我已经手动测试过了"
- "之后的测试达到相同目的"
- "是精神而不是仪式"
- "作为参考保留"或"调整现有代码"
- "已经花了X小时，删除是浪费"
- "TDD是教条主义，我很务实"
- "这次不同，因为..."

**所有这些都意味着：删除代码。用TDD重新开始。**

## 示例：错误修复

**错误：** 接受空电子邮件

**RED**
```typescript
test('拒绝空电子邮件', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**验证RED**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**验证GREEN**
```bash
$ npm test
PASS
```

**REFACTOR**
如果需要，为多个字段提取验证。

## 验证检查清单

在标记工作完成之前：

- [ ] 每个新函数/方法都有测试
- [ ] 在实现前看到每个测试失败
- [ ] 每个测试因预期原因失败（功能缺失，不是拼写错误）
- [ ] 编写最小代码以通过每个测试
- [ ] 所有测试通过
- [ ] 输出原始（无错误、警告）
- [ ] 测试使用真实代码（仅在不可避免时使用模拟）
- [ ] 覆盖边缘情况和错误

无法检查所有框？你跳过了TDD。重新开始。

## 卡住时

| 问题 | 解决方案 |
|------|----------|
| 不知道如何测试 | 编写期望的API。先写断言。询问你的人类伙伴。 |
| 测试太复杂 | 设计太复杂。简化接口。 |
| 必须模拟一切 | 代码耦合太紧。使用依赖注入。 |
| 测试设置庞大 | 提取辅助函数。仍然复杂？简化设计。 |

## 调试集成

发现错误？编写失败的测试重现它。遵循TDD周期。测试证明修复并防止回归。

永远不要在没有测试的情况下修复错误。

## 测试反模式

在添加模拟或测试实用程序时，阅读 @testing-anti-patterns.md 以避免常见陷阱：
- 测试模拟行为而不是真实行为
- 向生产类添加仅测试的方法
- 在不理解依赖关系的情况下进行模拟

## 最终规则

```
生产代码 → 测试存在且首先失败
否则 → 不是TDD
```

没有你的人类伙伴的许可，没有例外。