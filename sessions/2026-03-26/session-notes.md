# Session Notes - 2026-03-26

## Session Overview

- **Date**: 2026-03-26
- **Duration**: ~40 minutes
- **Main Topics**: 黑盒测试设计基础、下午题测试点写法、测试点与测试用例区别、白盒测试入门
- **Format**: Concept explanation + comprehension check

---

## Session Context

- **Student Goal Today**: 开始第一节学习，并在中途主动切换到白盒测试入门
- **Starting Confidence**: 黑盒测试有入门认知，但不够系统；白盒测试偏弱
- **Main Difficulty Type**: 概念会一点，但不会标准化做题和写题；对白盒代码题有畏难情绪

---

## Topics Covered

### Topic 1: 黑盒测试设计的三种核心思路

**Student's Question**: 同意开始第一节学习

**Initial Understanding**:

- 知道等价类、边界值、判定表这些词
- 暂时还没有形成三者的分工意识
- 容易出现“知道方法名，但遇题不会选方法”的情况

**Explanation Given**:

- 黑盒测试看的是输入、输出、业务规则，不关心代码内部怎么写
- 等价类：把大量数据按规则划成若干类，每类选代表值
- 边界值：专门围绕边界附近取值，重点抓最容易出错的位置
- 判定表：当题目里有多个条件组合、多个业务结果时使用
- 同时补充下午题里测试点的写法，避免只写关键词

**Comprehension Check**:

- **Check Type**: Short answer
- **Question**:
  - 对“分数必须为 0 到 100 的整数”写边界值
  - 对“手机号必须为 11 位数字”写无效等价类
  - 判断“密码错误 5 次锁定账号”更适合哪种方法
- **Student Response**:
  - 分数边界值答出：0、1、99、100、-1、101
  - 手机号无效等价类答出：非 11 位数字、非数字、空值、字符数字组合
  - “密码错误 5 次锁定账号”回答为判定表
- **Understanding Level**: Partial

**Common Trap**:

- 把等价类和边界值混成一回事
- 题目明明是边界阈值问题，却误判成判定表
- 下午题只写“正向、反向、安全”几个词，没有展开

**What to Remember**:

- 等价类抓“类别”，边界值抓“边缘”，判定表抓“组合”

---

### Topic 2: 登录功能测试点写法

**Student's Question**: 练习把登录功能的测试方向写成能得分的答案

**Initial Understanding**:

- 能想到正向、反向、UI、接口、安全、高并发等方向
- 之前更像“关键词罗列”，不像正式答案

**Explanation Given**:

- 下午题测试点应写成：`输入/条件 + 操作 + 预期结果`
- 不要只写“正向、反向”，而要把场景展开成完整句子

**Comprehension Check**:

- **Check Type**: Short answer
- **Question**: 为登录功能写 5 条以上测试点
- **Student Response**:
  - 已写出正常登录、用户名错误、密码错误、空值校验、5 次错误锁定、锁定后登录等 6 条
- **Understanding Level**: Medium

**Common Trap**:

- 把“空值校验”合并成一条，没有拆细
- 对锁定场景只写第 5 次，没有补第 4 次、第 6 次

**What to Remember**:

- 下午题提分关键不是想到方向多，而是写得完整、细致、可执行

---

### Topic 3: 测试点与测试用例的区别

**Student's Question**: 继续练习，把测试点扩展为测试用例

**Initial Understanding**:

- 已能写出基础测试点
- 理解测试用例要比测试点更完整
- 对前置条件、测试数据、测试步骤的边界仍不够稳定

**Explanation Given**:

- 测试点回答“测什么”
- 测试用例回答“怎么测”
- 测试用例至少要有名称、前置条件、步骤、预期结果
- 前置条件是执行前系统状态，测试数据是执行过程中输入的具体内容

**Comprehension Check**:

- **Check Type**: Short answer
- **Question**:
  - 把“用户名为空时登录”扩展成测试用例
  - 把“连续输入错误密码 5 次后账号锁定”扩展成测试用例
- **Student Response**:
  - 第一题已能写出名称、步骤、预期结果，但把场景条件和测试数据写混
  - 第二题已能体现 4 次、5 次、第 6 次的边界意识
- **Understanding Level**: Partial

**Common Trap**:

- 前置条件写成“无”，导致场景不完整
- 测试数据和场景条件冲突
- 预期结果只写一句话，没有覆盖提示、状态、页面行为

**What to Remember**:

- 测试点像标题，测试用例像执行方案

---

### Topic 4: 白盒测试四种覆盖概念

**Student's Question**: 直接进入白盒测试入门

**Initial Understanding**:

- 昨日诊断时对白盒覆盖概念基本不会
- 对 C 代码和逻辑分析有一定畏难情绪
- 需要先建立“语句、判定、条件、路径”四者区别

**Explanation Given**:

- 语句覆盖：每条可执行语句至少执行一次
- 判定覆盖：每个判定结果都要出现真和假
- 条件覆盖：每个子条件都要出现真和假
- 路径覆盖：所有可能执行路径至少走一次
- 记忆口诀：`语句看行，判定看分支，条件看子条件，路径看走法`

**Comprehension Check**:

- **Check Type**: Short answer
- **Question**:
  - 对 `if (score >= 60)` 说出判定覆盖所需数据类型
  - 对 `if (age >= 18 && age <= 60)` 给出条件覆盖典型值
  - 对两个独立 `if` 判断路径数
- **Student Response**:
  - 回答了 `score >= 60` 和 `score < 60`
  - 回答了 `18、61、17`
  - 能列出 4 种路径组合，但未明确写出“4 条路径”
- **Understanding Level**: Medium

**Common Trap**:

- 会说路径组合，但没有最终落成“共几条路径”
- 容易把语句覆盖和判定覆盖混淆
- 对“子条件真假都覆盖到”还需要题目强化

**What to Remember**:

- 白盒题第一步先找 `if/else/循环/复合条件`

---

### Topic 5: 给测试数据判断覆盖类型

**Student's Question**: 针对复合条件代码，判断测试数据集满足哪种覆盖

**Initial Understanding**:

- 已能说出判定覆盖、条件覆盖、路径覆盖的定义
- 一旦换成“给定数据集”形式，容易把判定覆盖和条件覆盖混淆

**Explanation Given**:

- 判定覆盖看整个判定结果是否出现过真和假
- 条件覆盖看每个子条件是否都分别出现过真和假
- 复合条件题里，很多数据集能满足判定覆盖，但未必满足条件覆盖

**Comprehension Check**:

- **Check Type**: Coverage identification
- **Question**:
  - 对 `if (x > 0 && y > 0)` 分析数据集 A、B、C 满足哪种覆盖
- **Student Response**:
  - 认为 A、B 满足条件覆盖
  - 认为 C 满足条件覆盖且满足判定覆盖
- **Understanding Level**: Partial -> Medium

**Common Trap**:

- 只看整体判定真假，忽略子条件是否都出现真假
- 看到 A、B 有真有假，就误判成条件覆盖

**What to Remember**:

- `整体真假` 是判定覆盖，`每个小条件真假都出现` 才是条件覆盖

**Follow-up Check**:

- **Question**: 为什么 A 不是条件覆盖？
- **Student Response**: 没有覆盖到条件里的每一个条件的真假。
- **Result**: 已能正确说出条件覆盖的核心判定标准

---

### Topic 6: 语句覆盖、判定覆盖、路径覆盖综合判断

**Student's Question**: 继续白盒，判断一组测试数据满足哪些覆盖

**Initial Understanding**:

- 已能区分判定覆盖和条件覆盖
- 开始具备对多条 `if` 语句综合分析的能力

**Explanation Given**:

- 语句覆盖：每条可执行语句至少执行一次
- 判定覆盖：每个判定结果都要出现真和假
- 路径覆盖：所有可能路径都要被执行
- 对多个独立 `if`，路径数通常按组合来数

**Comprehension Check**:

- **Check Type**: Coverage identification
- **Question**: 对两段独立 `if` 的代码，判断测试集 `T1 + T2 + T3` 满足哪些覆盖
- **Student Response**:
  - 判断语句覆盖满足
  - 判断判定覆盖满足
  - 判断路径覆盖不满足，并指出缺少 `a、b 都不满足` 的路径
- **Understanding Level**: Medium-High

**Common Trap**:

- 把“判定条件都走了一遍”说成判定覆盖，表述不够精确
- 路径覆盖时容易漏掉 `FF` 这种看似普通但必须单独存在的路径

**What to Remember**:

- `TT、TF、FT、FF` 要数全，少一条就不是完整路径覆盖

---

### Topic 7: 复合条件 + 多个判定的覆盖判断

**Student's Question**: 继续下一题，判断 T1-T4 分别满足哪些覆盖

**Initial Understanding**:

- 已能做简单独立 `if` 的覆盖判断
- 进入复合条件后，对条件覆盖和路径覆盖开始犹豫

**Explanation Given**:

- 第一段 `if (a > 0 && b > 0)` 里：
  - 判定覆盖看整个 `(a > 0 && b > 0)` 的真假
  - 条件覆盖看 `a > 0` 和 `b > 0` 是否都分别出现真和假
- 第二段 `if (c > 0)` 里：
  - 判定覆盖看 `c > 0` 是否出现真和假
- 路径覆盖要看两段 `if` 组合后的完整路径

**Comprehension Check**:

- **Check Type**: Coverage identification
- **Question**: 判断 T1-T4 满足语句覆盖、判定覆盖、条件覆盖、路径覆盖的情况
- **Student Response**:
  - 认为语句覆盖：T1、T2
  - 认为判定覆盖：T1、T2
  - 对条件覆盖、路径覆盖不确定
- **Understanding Level**: Partial

**Common Trap**:

- 只看第一段 `if`，忘了第二段关于 `c` 的真假也会影响判定覆盖和条件覆盖
- 把“第一段满足条件覆盖”误当成“整段程序满足条件覆盖”
- 路径覆盖时忘记把两段判断组合起来看

**What to Remember**:

- 多个判定一起出现时，覆盖要求是对整段程序看，不是只看第一段

---

### Topic 8: 白盒选择题中的判定覆盖

**Student's Question**: 对单个复合判定的选择题，判断哪组数据满足判定覆盖

**Initial Understanding**:

- 已能理解条件覆盖需要每个子条件出现真和假
- 开始意识到有些题目可能不止一个选项正确

**Explanation Given**:

- 判定覆盖只看整个判定结果是否出现真和假
- 对 `if (a > 1 && b > 1)`：
  - `(2,2)` 让整体判定为真
  - `(2,0)` 或 `(0,2)` 都能让整体判定为假
- 因此只要一组数据同时包含“整体为真”和“整体为假”即可满足判定覆盖

**Comprehension Check**:

- **Check Type**: Multiple choice
- **Question**: 判断哪组数据满足判定覆盖
- **Student Response**: 选择 `B，C`
- **Understanding Level**: Medium-High

**Common Trap**:

- 把条件覆盖和判定覆盖混在一起，误以为必须让每个子条件都出现真假
- 默认题目一定只有一个正确选项

**What to Remember**:

- 判定覆盖只认“整个 if 的真假”，不要求每个子条件都翻转

---

### Topic 9: 白盒选择题中的条件覆盖

**Student's Question**: 对单个复合判定的选择题，判断哪组数据满足条件覆盖，并追问是否需要“a、b 同时不满足”

**Initial Understanding**:

- 已能判断判定覆盖
- 对条件覆盖是否要求“两个子条件同时为假”仍有疑问

**Explanation Given**:

- 条件覆盖要求每个子条件都分别出现过真和假
- 对 `if (a > 1 && b > 1)`：
  - 看的是 `a > 1` 是否出现真和假
  - 看的是 `b > 1` 是否出现真和假
- 不要求必须出现“a、b 同时为假”
- “同时为假”更接近路径组合或完整逻辑组合的考虑，不是条件覆盖的硬要求

**Comprehension Check**:

- **Check Type**: Multiple choice
- **Question**: 判断哪组数据满足条件覆盖
- **Student Response**: 选择 `D`，并追问“是否不需要 a、b 同时不满足”
- **Understanding Level**: Medium

**Common Trap**:

- 把条件覆盖误认为要把所有真假组合都跑一遍
- 把“每个子条件出现真假”误解成“所有组合都必须出现”

**What to Remember**:

- 条件覆盖看的是“每个小条件”，不是“所有组合”

---

### Topic 10: 多个判定下的条件覆盖、判定覆盖、路径覆盖区别

**Student's Question**: 对包含复合条件和第二个独立判定的测试集，判断三种覆盖是否满足

**Initial Understanding**:

- 已能准确判断条件覆盖、判定覆盖、二者同时满足的情形
- 在路径覆盖上，开始能判断“不满足”，但仍会把缺失路径误写成子条件组合

**Explanation Given**:

- 第一段 `if (a > 0 && b > 0)` 的路径只看整体真假，不直接按 `a、b` 子条件组合算
- 第二段 `if (c > 0)` 也是按整体真假分路径
- 路径覆盖要看两段判定组合后的 `TT / TF / FT / FF`

**Comprehension Check**:

- **Check Type**: Coverage identification
- **Question**: 对测试集 `T={(1,1,1),(1,-1,-1),(-1,1,1)}` 判断条件覆盖、判定覆盖、路径覆盖
- **Student Response**:
  - 判断条件覆盖满足
  - 判断判定覆盖满足
  - 判断路径覆盖不满足
  - 但把缺失路径说成了 “a 满足，b 不满足”
- **Understanding Level**: Medium-High

**Common Trap**:

- 知道路径覆盖不满足，但仍按子条件内部组合来描述缺失项
- 忽略第二个判定 `c > 0` 对完整路径的影响

**What to Remember**:

- 路径缺失要写成“第一段判定真/假 + 第二段判定真/假”，不要写成子条件碎片

---

### Topic 11: 性能、负载、压力、容量测试辨析

**Student's Question**: 继续按通过软件评测师的路线学习，不再由学生选题

**Initial Understanding**:

- 昨日诊断时对专项测试只具备粗略认识
- 对性能、压力、兼容性有模糊理解，但边界不够稳

**Explanation Given**:

- 性能测试：关注响应时间、吞吐量、资源利用率等整体性能指标
- 负载测试：在预期业务负载下验证系统表现
- 压力测试：在超过预期负载甚至极限条件下观察系统表现和失效方式
- 容量测试：验证系统可承受的最大业务量、数据量或用户量

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 正常预计 2000 人同时在线时的并发测试属于什么测试
  - 把并发压到 10000 观察系统何时崩溃属于什么测试
  - 测数据库最大订单量和最大并发访问量属于什么测试
  - 笼统验证响应时间、吞吐量、资源利用率是否达标更偏什么测试
- **Student Response**:
  - 1. 负载测试
  - 2. 压力测试
  - 3. 容量测试
  - 4. 性能测试
- **Understanding Level**: Strong

**Common Trap**:

- 把性能测试和负载测试混为一谈
- 把压力测试和容量测试混为一谈

**What to Remember**:

- 性能是大类，负载看正常，压力看超载，容量看上限

---

### Topic 12: 兼容性测试与安全测试辨析

**Student's Question**: 继续专项测试高频辨析

**Initial Understanding**:

- 已能区分性能、负载、压力、容量测试
- 对兼容性测试和安全测试的大方向理解基本正确
- 对“不同网络环境”场景更容易说成“网络测试”

**Explanation Given**:

- 兼容性测试：验证系统在不同浏览器、操作系统、设备、分辨率、网络环境下能否正常运行
- 安全测试：验证系统是否存在越权、注入、未授权访问、会话管理缺陷、敏感信息泄露等风险
- 在当前这组题目语境下，“4G/5G/WiFi/弱网环境”更偏兼容性测试

**Comprehension Check**:

- **Check Type**: Rapid classification
- **Question**:
  - 多浏览器功能验证属于什么测试
  - 修改 URL 访问他人订单属于什么测试问题
  - 不同网络环境下验证 App 表现更偏什么测试
  - 输入恶意 SQL 语句验证系统是否被绕过属于什么测试
- **Student Response**:
  - 1. 兼容性测试
  - 2. 安全测试
  - 3. 网络测试
  - 4. 安全测试
- **Understanding Level**: Medium-High

**Common Trap**:

- 看到“网络环境”就写成“网络测试”
- 忘了题目是在专项测试大类下做归类，而不是自由命名一个新测试类别

**What to Remember**:

- 题目让你在专项测试里归类时，“不同网络环境”通常并入兼容性测试

---

### Topic 13: 白盒与专项测试混合快题

**Student's Question**: 继续进行综合巩固

**Initial Understanding**:

- 白盒覆盖基础已建立
- 专项测试大类已基本分清
- 在“性能测试”与“负载测试”的边界上还需要更考试化的表达

**Explanation Given**:

- 对 `if (a>0 || b>0)`，给定 `(1,-1)`、`(-1,1)` 时：
  - 条件覆盖满足
  - 判定覆盖不满足
  - 语句覆盖不满足
  - 路径覆盖不满足
- “正常业务量下测响应时间和吞吐量”在考试里更偏 `负载测试`
- 修改请求参数查看他人数据属于安全测试中的越权类问题
- 多浏览器 + 弱网环境验证属于兼容性测试

**Comprehension Check**:

- **Check Type**: Mixed rapid questions
- **Question**:
  - 覆盖类型判断
  - 正常业务量下性能指标测试归类
  - 越权场景归类
  - 多浏览器和弱网场景归类
- **Student Response**:
  - 1. 满足条件覆盖，不满足语句、判定、路径覆盖
  - 2. 性能测试
  - 3. 安全测试
  - 4. 兼容
- **Understanding Level**: Medium-High

**Common Trap**:

- 把“正常业务量下的性能指标验证”答成性能测试，而不是更具体的负载测试
- 回答对大类，但不够考试化和精确

**What to Remember**:

- 性能是大类，题干一旦强调“正常业务量/预期负载”，优先答负载测试

---

## Morning Question Practice

- **Questions Attempted**: 3
- **Correct / Total**: 2/3
- **Main Error Pattern**:
  - 边界值掌握较好，但表达还可再标准化
  - 无效等价类能列出主要类别
  - 对“边界值”和“判定表”的适用场景仍有混淆

---

## Afternoon Case Practice

- **Case Topic**: 登录功能测试点与测试用例写法
- **Performance**:
  - 已能按“输入/条件 + 操作 + 预期结果”写出 6 条登录测试点
  - 能覆盖正常登录、用户名错误、密码错误、空值、错误次数锁定、锁定后登录
  - 已开始把测试点扩展成测试用例
  - 当前主要问题是字段定义不稳，前置条件、测试数据、步骤偶尔混用
  - 对边界场景的补充意识还需要加强，例如 4 次、5 次、6 次的连续错误密码处理

---

## White-Box Practice

- **Questions Attempted**: 6
- **Correct / Total**: 3.5/6
- **Main Error Pattern**:
  - 已能理解判定覆盖和条件覆盖的基本思路
  - 能列出路径组合，但还要养成写出“路径总数”的习惯
  - 在“给数据集判断覆盖类型”时，容易把判定覆盖误当成条件覆盖
  - 需要继续强化“整体判定”和“子条件真假”的区别
  - 综合判断题已明显进步，开始能主动检查缺失路径
  - 进入复合条件 + 多个判定后，容易漏看第二段判定的覆盖情况
  - 选择题形式下表现更稳，能识别同一题存在多个正确选项

---

## Knowledge Gaps Identified

| Topic | Severity | Notes |
|------|----------|-------|
| 黑盒方法的分工 | Medium-High | 已能区分一部分，但判定表与边界值场景仍混淆 |
| 下午题测试点展开 | Medium-High | 已能写出完整句式，但覆盖粒度和边界意识还需要加强 |
| 测试用例结构化书写 | Medium | 已有雏形，但前置条件、测试数据、预期结果仍需标准化 |
| 白盒覆盖类型判定 | High | 四种覆盖概念已入门，但给定数据集时仍容易混淆判定覆盖和条件覆盖 |
| 复合条件程序整体覆盖判断 | Medium-High | 容易只看第一段判断，忽略后续判定对整体覆盖的影响 |

---

## Topics Mastered Today

| Topic | Confidence | Notes |
|------|------------|-------|
| 边界值基础应用 | Medium | 能围绕整数区间给出主要边界值 |
| 无效等价类识别 | Medium | 能识别长度错误、类型错误、空值等主要类别 |
| 登录功能测试点基础表达 | Medium | 已能按“条件 + 操作 + 预期结果”写出基础测试点 |
| 测试点与测试用例区别 | Medium | 已理解“测什么”和“怎么测”的区别，并能开始展开 |
| 白盒四种覆盖概念入门 | Medium | 已能初步识别判定覆盖、条件覆盖和路径组合 |
| 条件覆盖判定基础 | Medium | 已能说出“每个子条件都要覆盖真假”这一核心标准 |
| 白盒覆盖综合判断 | Medium | 已能判断语句覆盖、判定覆盖是否满足，并识别缺失路径 |
| 判定覆盖选择题基础 | Medium | 已能判断复合判定下哪些数据组满足整体真假覆盖 |
| 条件覆盖选择题基础 | Medium | 已开始理解条件覆盖不要求穷举所有真假组合 |
| 多判定路径覆盖判断 | Medium | 已能判断路径覆盖是否缺失，但还需更准确描述缺失路径 |
| 性能类专项测试辨析 | Medium-High | 已能准确区分性能、负载、压力、容量测试 |
| 安全与兼容性专项辨析 | Medium | 已能正确识别多数场景，需校正“网络环境”归类习惯 |
| 混合快题综合判断 | Medium | 大部分判断准确，需把“性能”进一步收紧到“负载” |

---

## Action Items for Next Session

- [ ] Review: 边界值和判定表的适用场景
- [ ] Practice: 输入校验类边界题
- [ ] Continue: 测试用例结构化书写
- [ ] Practice: 错误次数锁定的边界场景
- [ ] Practice: 前置条件、测试数据、步骤、预期结果的区分
- [ ] Practice: 给测试数据判断满足哪种覆盖
- [ ] Review: 判定覆盖与条件覆盖的区别
- [ ] Continue: 含复合条件的白盒覆盖判断题
- [ ] Continue: 多个判定组合下的路径覆盖判断
- [ ] Review: 条件覆盖是否要求所有真假组合
- [ ] Review: 路径缺失项要按整体判定结果来写
- [ ] Continue: 安全测试与兼容性测试辨析
- [ ] Review: 不同网络环境场景在专项测试中的标准归类
- [ ] Review: 性能测试与负载测试的考试化表述区别

---

## Notes

- **Student Strengths**: 有测试语感，能快速抓住功能测试方向；对白盒概念吸收速度也比预期快
- **Learning Pattern**: 适合先看规则，再看例题，再自己作答
- **Teaching Adjustment**: 白盒部分减少抽象定义，多用短代码题训练“概念判断”；后续由教练直接主导路线，不再频繁把选题权抛回给学习者

---

## Session Continuation

- **Adjustment**: 学习者主动要求跳到“第四天：白盒测试入门”
- **Reason**: 认为黑盒部分已具备基础，希望优先补白盒短板
