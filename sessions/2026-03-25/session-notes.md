# Session Notes - 2026-03-25

## Session Overview

- **Date**: 2026-03-25
- **Duration**: ~25 minutes
- **Main Topics**: 水平诊断、黑盒测试基础、测试层次、缺陷流程、专项测试、下午题设计能力
- **Format**: Diagnostic assessment

---

## Session Context

- **Student Goal Today**: 做一次软件评测师水平诊断
- **Starting Confidence**: 上午题 5/10，下午题 4/10
- **Main Difficulty Type**: 上午题知识覆盖不足 + 下午题设计与表达偏弱

---

## Topics Covered

### Topic 1: 软件测试目的与测试层次

**Student's Question**: 通过诊断题回答自己对软件测试和各测试层次的理解

**Initial Understanding**:

- 知道测试不只是找 bug
- 能大致区分单元测试、集成测试、系统测试、验收测试
- 术语表达偏工作化，离考试语言还有一点距离

**Explanation Given**:

- 本次以诊断为主，暂未展开系统讲解
- 初步判断学生对测试目的和层次有入门基础
- 后续要把“能说大概”提升到“能用考试术语表达”

**Comprehension Check**:

- **Check Type**: Short answer
- **Question**: 用自己的话解释测试目的与四个测试层次
- **Student Response**: 能说明测试是为了保证质量、达到预期设计；层次区分基本正确，但系统测试描述偏窄
- **Understanding Level**: Partial

**Common Trap**:

- 把系统测试简单理解成“前后端联调后测试”
- 单元、集成、系统、验收边界容易在题目里被混淆

**What to Remember**:

- 测试层次按“对象和范围”区分，不按“谁来测”区分

---

### Topic 2: 黑盒测试设计

**Student's Question**: 通过诊断题展示对等价类、边界值、判定表等方法的理解

**Initial Understanding**:

- 知道等价类是有效和无效数据划分
- 知道边界值关注边界附近取值
- 知道判定表、流程图这些词，但还没有形成标准答题套路

**Explanation Given**:

- 本次以诊断为主，确认已具备黑盒测试入门基础
- 年龄边界题回答说明有直觉，但还没完全标准化
- 后续适合优先从黑盒方法系统梳理开始

**Comprehension Check**:

- **Check Type**: Small case
- **Question**: 对“年龄必须为 18 到 60 的整数”做边界值设计
- **Student Response**: 给出了 18、19、59、60、17、61、-1、59.9、0 等值
- **Understanding Level**: Partial

**Common Trap**:

- 会凭感觉列数据，但不会区分标准边界值、健壮边界值和无效等价类
- 下午题里容易写成“数据堆砌”，而不是结构化测试点

**What to Remember**:

- 边界值不是“多写几个极端值”，而是围绕边界系统取点

---

### Topic 3: 白盒测试、专项测试与下午题能力

**Student's Question**: 通过诊断题展示对白盒覆盖、专项测试、测试点设计的掌握程度

**Initial Understanding**:

- 白盒覆盖概念目前不会
- 性能、压力、兼容性有粗略认识
- 登录功能测试点能想到正反向、UI、接口、安全、高并发等方向
- 明确承认下午题手写能力差、设计能力弱、C 代码不熟

**Explanation Given**:

- 本次以诊断为主，锁定了后续高优先级补强项
- 白盒覆盖和代码阅读是当前明显短板
- 下午题不是“完全不会”，而是缺少可复制的作答模板

**Comprehension Check**:

- **Check Type**: Short answer
- **Question**: 区分白盒覆盖概念，并为登录功能列测试点
- **Student Response**: 白盒覆盖不会；登录功能能列出若干方向但不够细化
- **Understanding Level**: Needs Work

**Common Trap**:

- 下午题想到方向，但不会展开到“输入、步骤、预期结果、异常分支”
- 性能、负载、压力常混为一类

**What to Remember**:

- 下午题提分关键不是想法多，而是写法稳定、覆盖完整、术语准确

---

## Morning Question Practice

- **Questions Attempted**: 10
- **Correct / Total**: 诊断型问答，不计客观分
- **Main Error Pattern**:
  - 上午题知识广度不足
  - 白盒概念空白
  - 术语表达不够考试化

---

## Afternoon Case Practice

- **Case Topic**: 登录功能测试点设计
- **Performance**:
  - 能想到功能正反向、UI、接口、安全、高并发等方向
  - 还不会把方向展开成结构化测试点和测试用例
  - 表达有测试语感，但不够细，不够稳

---

## Knowledge Gaps Identified

| Topic | Severity | Notes |
|------|----------|-------|
| 计算机基础 | High | 上午题知识面不足，需系统补基础 |
| 白盒测试覆盖 | High | 四种覆盖概念不会区分 |
| 下午题测试设计 | High | 知道方向但不会系统展开 |
| C 代码阅读 | Medium-High | 会影响白盒题和代码分析题 |
| 专项测试边界 | Medium | 性能、负载、压力区分不稳 |

---

## Topics Mastered Today

| Topic | Confidence | Notes |
|------|------------|-------|
| 软件测试目的 | Medium | 明白测试不是只找 bug |
| 黑盒方法入门 | Medium | 知道等价类、边界值、判定表的基本作用 |
| 缺陷生命周期基础 | Medium | 能描述主流程和常见分支 |

---

## Action Items for Next Session

- [ ] Review: 黑盒测试设计基础
- [ ] Practice: 年龄、金额、密码类边界值题
- [ ] Continue: 白盒测试覆盖入门
- [ ] Continue: 登录功能测试点展开法

---

## Notes

- **Student Strengths**: 有测试语感，能快速抓住功能测试方向；缺陷流程也有实际理解
- **Learning Pattern**: 更适合从具体题目和具体场景切入，再回归概念归纳
- **Teaching Adjustment**: 前期少讲大段定义，多用题目和模板带着写，先把下午题表达架起来
