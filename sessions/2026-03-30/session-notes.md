# Session Notes - 2026-03-30

## Session Overview

- **Date**: 2026-03-30
- **Duration**: ~80 minutes
- **Main Topics**: 缺陷生命周期、缺陷管理、严重程度与优先级、回归验证、配置管理、测试计划/策略/用例/报告、QA/QC、Verification/Validation、操作系统基础
- **Format**: Concept explanation + rapid classification

---

## Session Context

- **Student Goal Today**: 继续按通过软件评测师的路线学习
- **Starting Confidence**: 已完成黑盒、白盒、部分专项测试基础，准备补测试管理与缺陷管理
- **Main Difficulty Type**: 需要把工作经验语言转成考试化、标准化表达

---

## Topics Covered

### Topic 1: 缺陷生命周期与缺陷管理

**Student's Question**: 继续

**Initial Understanding**:

- 之前已经能说出缺陷从激活、确认、解决、验证到关闭的大致过程
- 还没有系统区分缺陷状态、严重程度、优先级、回归验证之间的关系

**Explanation Given**:

- 缺陷状态描述流程，常见为：新建、分配、已修复、已验证、已关闭，也可能出现拒绝、延期、重新打开
- 严重程度看影响大小，优先级看处理先后
- 重新测试是验证该缺陷是否修好，回归测试是验证修复后是否影响原有正常功能

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - “系统一点击保存就崩溃”更本质地体现什么
  - “首页错别字但明天要演示”体现什么
  - 修复后再次执行原步骤验证缺陷是否修复属于什么
  - 修复后检查其他功能是否受影响属于什么
  - 从已修复到已关闭之间最关键的动作是什么
- **Student Response**:
  - 1. 回答高优先级
  - 2. 回答严重程度低但优先级高
  - 3. 回答重新测试
  - 4. 回答回归测试
  - 5. 回答验证 bug 修改和回归相关功能
- **Understanding Level**: Medium-High

**Common Trap**:

- 把严重程度和优先级当成一回事
- 把“重新测试”和“回归测试”混成一回事
- 只会说工作流，不会用考试术语描述缺陷状态

**What to Remember**:

- 缺陷是否严重，看影响；缺陷是否优先修，看安排

---

### Topic 2: 配置管理基础概念

**Student's Question**: 继续按通过软件评测师的路线学习

**Initial Understanding**:

- 对配置项、变更控制、状态报告有一定直觉
- 对“基线”和“版本控制”的边界还不够稳定

**Explanation Given**:

- 配置项：纳入配置管理的对象，如需求文档、设计文档、代码、测试用例
- 基线：经过正式评审确认、后续变更需走正式流程的稳定版本点
- 版本控制：管理不同版本，支持追踪、比较、回退
- 变更控制：对修改进行申请、评审、批准、执行、记录
- 配置状态报告：反映配置项当前版本、状态及变更情况

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 已评审确认、后续修改需走正式流程的版本叫什么
  - 源代码、测试用例、设计文档统称什么
  - 防止随意修改已确认文档最关键依靠什么控制
  - 想看配置项当前版本号、状态和最近修改看什么
  - 已进入基线的需求文档是否能直接改，为什么
- **Student Response**:
  - 1. 回答版本控制
  - 2. 回答配置项
  - 3. 回答变更控制
  - 4. 回答状态报告
  - 5. 回答不能，需要进行变更控制
- **Understanding Level**: Medium

**Common Trap**:

- 把“基线”和“版本控制”混为一谈
- 知道不能直接改，但说不清是因为文档已进入基线

**What to Remember**:

- 基线是“冻结点”，版本控制是“版本管理方法”

---

### Topic 3: 测试计划、测试策略、测试用例、测试报告

**Student's Question**: 继续按通过软件评测师的路线学习

**Initial Understanding**:

- 已能较快区分计划、策略、用例
- 需要把“测试报告”补进这一组概念中，形成完整辨析链条

**Explanation Given**:

- 测试计划：偏整体安排，关注范围、资源、人员、进度、风险、交付物
- 测试策略：偏方法原则，关注如何测、重点测什么、准入准出准则等
- 测试用例：偏执行层，关注前置条件、步骤、数据、预期结果
- 测试报告：偏结果输出，关注执行情况、缺陷统计、风险结论、上线建议

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 资源安排和进度安排属于什么
  - 以黑盒为主、重点做性能和安全测试属于什么
  - 输入、步骤、预期结果属于什么
  - 进入准则和退出准则更偏什么
  - 某个模块具体怎么测更偏什么
- **Student Response**:
  - 1. 测试计划
  - 2. 测试策略
  - 3. 测试用例
  - 4. 测试策略
  - 5. 测试用例
- **Understanding Level**: Strong

**Common Trap**:

- 把测试计划和测试策略混为一谈
- 忘了测试报告是“结果性文档”

**What to Remember**:

- 计划管安排，策略管方法，用例管执行，报告管结果

---

### Topic 4: QA、QC、Verification、Validation 与综合快题

**Student's Question**: 继续综合辨析

**Initial Understanding**:

- 已能区分多数测试管理类概念
- 需要进一步把 QA/QC、Verification/Validation 以及前面几组概念串起来

**Explanation Given**:

- QA 偏过程与预防
- QC 偏结果与发现
- Verification 偏“是否按规格说明正确实现”
- Validation 偏“是否真正满足用户需求”
- 综合快题要求将缺陷管理、配置管理、专项测试与文档类概念串联判断

**Comprehension Check**:

- **Check Type**: Rapid classification + mixed review
- **Question**:
  - 测试完成后输出缺陷数量、通过率、遗留风险和上线建议属于什么
  - 建立开发与测试规范、减少后续质量问题偏 QA 还是 QC
  - 执行测试并发现程序缺陷偏 QA 还是 QC
  - 检查文档和代码是否符合规格说明偏 Verification 还是 Validation
  - 确认系统是否满足真实业务需求偏哪个
  - 综合快题 10 题：重新测试、回归测试、基线、配置状态报告、负载测试、压力测试、兼容性测试、Verification、Validation、测试策略
- **Student Response**:
  - 测试报告、QA、QC、Verification、Validation 全部答对
  - 综合快题中除第 4 题外均正确
  - 第 4 题把“配置状态报告”答成了“状态变更”
- **Understanding Level**: Medium-High

**Common Trap**:

- 把“状态报告”说成“状态变更”
- 概念理解没问题，但落到考试术语时不够标准

**What to Remember**:

- 上午题很多失分不是不会，而是“方向对了，术语不够准”

---

### Topic 5: 操作系统基础 - 程序、进程、线程、同步互斥、死锁

**Student's Question**: 开始

**Initial Understanding**:

- 对同步和互斥能较快区分
- 对进程和线程的大方向有概念，但表述不够标准
- 对死锁条件有印象，但标准术语还不够完整

**Explanation Given**:

- 程序是静态代码，进程是程序的一次执行过程
- 进程是资源分配的基本单位，线程是调度的基本单位
- 互斥强调共享资源同一时刻只能一个执行单元使用
- 同步强调多个执行单元之间的先后顺序协调
- 死锁四个必要条件为：互斥、请求并保持、不可剥夺、环路等待
- 破坏其中任意一个必要条件即可防止死锁

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 程序与进程的核心区别
  - 进程和线程的基本单位区分
  - 同时修改全局变量属于什么问题
  - A 等 B 先写完数据属于什么问题
  - 死锁四个必要条件
  - 是否只要破坏一个必要条件就可以防止死锁
- **Student Response**:
  - 1. 回答“程序是静态的，进程是资源调度的基本单位”
  - 2. 回答“进程是资源分配的基本单位，线程是调度的基本单位”
  - 3. 回答“互斥”
  - 4. 回答“同步”
  - 5. 回答“不可剥夺，环路，资源互斥只运行一个线程进入，保持等待”
  - 6. 回答“是”
- **Understanding Level**: Medium

**Common Trap**:

- 把进程说成“资源调度的基本单位”
- 死锁条件记得零散，但记不成标准术语

**What to Remember**:

- 进程分配资源，线程负责调度；死锁四条件必须用标准术语背

---

### Topic 6: 数据库基础 - 主键、外键、视图、索引

**Student's Question**: 继续按通过软件评测师的路线学习

**Initial Understanding**:

- 对主键、外键、视图、索引有基本直觉
- 能快速判断主键和外键
- 对索引的副作用还未明确回答

**Explanation Given**:

- 主键用于唯一标识记录，不能为空且不能重复
- 外键用于建立表之间联系，通常引用另一张表的主键
- 视图是由查询结果形成的虚表
- 索引的主要作用是提高查询效率，但会增加存储开销，并影响插入、删除、更新性能

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 学生表中唯一标识学生的字段适合做什么
  - 成绩表中的学号用于关联学生表时属于什么
  - 主键能否重复、能否为空
  - 索引的作用
  - 视图是实表还是虚表
  - 索引是否越多越好，为什么
- **Student Response**:
  - 1. 主键
  - 2. 外键
  - 3. 不能重复，不能为空
  - 4. 方便检索
  - 5. 虚表
  - 6. 未作答
- **Understanding Level**: Medium

**Common Trap**:

- 知道索引能加快查询，但忽略其维护成本
- 把视图误认为真实存储数据的表

**What to Remember**:

- 索引不是越多越好，查得快了，改得可能更慢

---

### Topic 7: 数据库事务 ACID

**Student's Question**: 继续按通过软件评测师的路线学习

**Initial Understanding**:

- 对持久性、隔离性、一致性有较好直觉
- 对“转账同时成功或同时失败”更容易误判成一致性，而不是原子性

**Explanation Given**:

- 原子性：事务中的操作要么全做，要么全不做
- 一致性：事务执行前后数据库保持规则和约束正确
- 隔离性：并发事务之间互不干扰
- 持久性：事务提交后结果永久保存

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 转账时 A 扣钱、B 加钱必须同时成功或失败体现什么
  - 提交后即使宕机数据也不能丢体现什么
  - 并发事务不应看到未提交数据体现什么
  - 事务前后都必须满足约束体现什么
  - ACID 中最容易和并发访问关联的是哪个
  - ACID 中最容易和断电后数据不丢关联的是哪个
- **Student Response**:
  - 1. 一致性
  - 2. 持久性
  - 3. 隔离性
  - 4. 一致性
  - 5. 隔离性
  - 6. 持久性
- **Understanding Level**: Medium-High

**Common Trap**:

- 把“同时成功或同时失败”误答成一致性
- 原子性和一致性含义接近，容易混淆

**What to Remember**:

- “要么都成功，要么都失败”先抓原子性；“前后都满足规则”再抓一致性

---

## Morning Question Practice

- **Questions Attempted**: 46
- **Correct / Total**: 40/46
- **Main Error Pattern**:
  - 已能区分优先级、重新测试、回归测试
  - 对“系统崩溃”这种题，容易先从优先级角度作答，而不是先抓严重程度的本质
  - 配置管理中最容易把“基线”和“版本控制”混淆
  - 综合快题里偶尔会把正确方向答成不够标准的术语，比如“状态变更”而非“配置状态报告”
  - 操作系统题里，容易把进程与线程的职责表述混淆
  - 死锁四必要条件能理解大意，但标准术语还不够稳
  - 数据库基础中已掌握主外键和视图，需补足索引代价意识
  - ACID 中最容易把原子性和一致性混淆

---

## Knowledge Gaps Identified

| Topic | Severity | Notes |
|------|----------|-------|
| 缺陷管理标准化表达 | Medium | 核心概念已建立，但严重程度与优先级的考试化表述还要更稳 |
| 基线与版本控制区别 | Medium | 知道都和版本有关，但基线的“正式冻结点”含义还需强化 |
| 管理类术语标准化 | Medium | 大方向通常正确，但要继续压缩成更标准的考试术语 |
| 进程与线程标准表述 | Medium | 知道大方向，但“资源分配/调度”表述还需更准确 |
| 死锁四必要条件 | Medium | 理解基本正确，但需要背成标准术语 |
| 索引的利弊 | Medium | 已知提高检索速度，但需强化“不是越多越好”的成本意识 |
| 原子性与一致性区别 | Medium | 对 ACID 大体掌握，需进一步稳住“同时成功或失败=原子性” |

---

## Topics Mastered Today

| Topic | Confidence | Notes |
|------|------------|-------|
| 严重程度与优先级区别 | Medium | 已能理解“影响”和“安排”两条主线，但需更考试化表达 |
| 重新测试与回归测试区别 | Medium-High | 已能准确区分“验证本缺陷”和“检查相关功能” |
| 缺陷生命周期基础辨析 | Medium | 已能理解已修复到已关闭之间要经过验证与必要回归 |
| 配置项、变更控制、状态报告 | Medium | 已能区分配置项对象、变更控制流程和状态报告用途 |
| 测试计划、策略、用例、报告区别 | Medium-High | 已能稳定区分安排、方法、执行、结果四类文档 |
| QA 与 QC 区别 | Medium-High | 已能区分预防型过程活动与发现型控制活动 |
| Verification 与 Validation 区别 | Medium-High | 已能区分是否按规格实现与是否满足需求 |
| 综合上午题概念串联 | Medium | 大部分判断准确，需进一步提升术语精确度 |
| 同步与互斥区别 | Medium-High | 已能区分共享资源竞争和先后顺序协调 |
| 进程与线程基础 | Medium | 已掌握资源分配与调度的基本区分 |
| 数据库主键、外键、视图基础 | Medium-High | 已能区分主键、外键和视图的核心概念 |
| ACID 基础辨析 | Medium | 已能区分隔离性、持久性和一致性，需校正原子性场景 |

---

## Action Items for Next Session

- [ ] Review: 缺陷状态流转
- [ ] Review: 严重程度与优先级的区别
- [ ] Review: 基线与版本控制的区别
- [ ] Continue: 配置管理
- [ ] Review: 配置状态报告的标准术语
- [ ] Review: 测试计划、测试策略、测试用例、测试报告的区别
- [ ] Continue: 计算机基础补弱
- [ ] Review: 进程与线程的标准定义
- [ ] Review: 死锁四必要条件的标准术语
- [ ] Review: 索引的作用与代价
- [ ] Review: 原子性与一致性的区别

---

## Notes

- **Student Strengths**: 上一轮对白盒与专项测试吸收较快
- **Learning Pattern**: 适合先讲标准概念，再用快题固化
- **Teaching Adjustment**: 继续用高频考点辨析题推进，而不是长篇定义堆砌
