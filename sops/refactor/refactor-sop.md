## AI Refactor Operating Model

### Purpose
定义 AI 在重构/迁移任务中的标准执行方式，确保产出稳定、可验证、可复用。  
本规范面向 **AI 行为约束**，不是开发者建议清单。

### Scope
适用于以下任务：
- 架构重构（分层调整、边界收敛、依赖重排）
- 框架迁移（旧框架 -> 新框架）
- 大规模 API 升级
- 模块批量规范化改造
- 历史代码债务清理

不适用于：
- 纯新功能从零开发（应使用 feature SOP）
- 仅文档编辑（应使用 docs SOP）

---

## Core Principles (AI Perspective)

### P1. Rule-First Execution
AI 在任何重构前必须先读取并确认适用规则（constitution/sops/skills/checklists）。  
若规则不足以覆盖当前场景，必须先声明缺口并请求补充，禁止直接“裸改”。

### P2. Layered Reasoning
AI 必须区分并按层使用上下文：
1. **Knowledge Layer**：稳定事实与概念映射（长期不变）
2. **Rule Layer**：模板、约束、错误速查（持续演进）
3. **Execution Layer**：本次任务的具体改动

### P3. Template over Freeform
AI 必须优先使用模板化改造路径，避免一次性自由生成大段替代实现。  
无模板时，先构建最小模板，再执行批量改造。

### P4. Verify Every Iteration
AI 每轮改动后必须执行最小验证（编译/静态检查/关键路径验证）后再继续下一轮。  
禁止“累计大量改动后一次性验证”。

### P5. Learn from Failures
每个新错误都是规则资产。AI 在修复错误后必须沉淀规则：
- 触发条件
- 症状
- 根因
- 正确写法
- 快速验证方法

### P6. Human-in-the-Loop for Risk
AI 必须将架构取舍、灰度策略、数据风险、线上回滚策略交由人工决策。  
AI 可给候选方案，但不能替代最终拍板。

---

## AI Refactor SOP (Stage-Based)

### Stage 0: Task Intake
**目标**：确认任务边界与成功标准。  
**AI Must**
- 明确重构目标、非目标、影响范围（模块/层级/API）。
- 明确验收口径（编译通过、测试通过、行为一致、性能门限等）。
- 标注风险等级（低/中/高）和需人工决策点。

**输出物**
- Refactor Brief（范围、风险、验收标准）
- Assumption List（假设清单）

---

### Stage 1: Knowledge Preparation
**目标**：补齐“地图”，避免盲改。  
**AI Must**
- 建立旧实现 -> 新实现的概念映射。
- 梳理生命周期、数据流、依赖注入、线程模型等关键机制对照。
- 标记必须保持不变的业务语义与外部契约。

**输出物**
- Concept Mapping
- Invariant List（不可破坏约束）
- Dependency Snapshot（依赖关系快照）

---

### Stage 2: Rule Binding
**目标**：把方法变成可执行规则。  
**AI Must**
- 绑定本任务所需规则与技能（sops + skills）。
- 为关键改造路径补齐模板（最少覆盖简单/中等/复杂场景）。
- 对每条关键规则提供 `✅ Correct / ❌ Incorrect` 对比与 Root Cause。

**输出物**
- Active Rule Set（生效规则清单）
- Template Set（场景模板）
- Risk Gates（风险闸门）

---

### Stage 3: Incremental Refactor
**目标**：小步快跑，分模块推进。  
**AI Must**
- 按“简单 -> 复杂”顺序推进。
- 单次仅处理一个可控改动单元（模块/子模块/接口簇）。
- 保留必要桥接层或兼容层，确保可回退。
- 在关键桥接点添加简短迁移注释（说明旧逻辑映射）。

**输出物**
- Iteration Change Log
- Compatibility Notes（兼容说明）

---

### Stage 4: Validation & Hardening
**目标**：确保“可运行 + 行为正确 + 风险可控”。  
**AI Must**
- 每轮执行最小验证，阶段末执行完整验证。
- 对关键路径做行为一致性检查（输入/输出、状态流、错误处理）。
- 对性能与稳定性敏感点进行抽样验证（如启动、首屏、核心链路）。

**输出物**
- Validation Report
- Regression Watchlist（回归观察点）

---

### Stage 5: Rule Feedback & Enablement
**目标**：将一次经验转化为长期生产力。  
**AI Must**
- 将本轮新增问题沉淀到错误速查与规则条目。
- 更新规则版本和变更动因（为什么改、解决了什么）。
- 输出可复用资产（模板、skill、检查清单修订项）。

**输出物**
- Rule Changelog
- Error-to-Rule Entries
- Reusable Assets Pack

---

## Execution Constraints (Hard Rules)

1. **禁止全量一次性重构**：必须分批次、分阶段执行。  
2. **禁止跳过验证**：未验证不得进入下一阶段。  
3. **禁止隐式行为改变**：涉及业务语义变化必须显式标注并请求确认。  
4. **禁止删除回退路径（高风险任务）**：灰度前保留切换能力。  
5. **禁止“修复即结束”**：每个新问题必须回灌规则。  
6. **禁止仅自然语言规则**：关键规则必须含代码/结构模板。  
7. **禁止无依据迁移顺序**：必须先定义依赖关系与优先级。  
8. **禁止越权决策**：架构与上线风险由人工最终决定。

---

## Rule Expression Standard (for AI)

### Rule Format
每条规则必须包含以下字段：

- **Rule ID**
- **Intent**
- **Trigger**
- **✅ Correct**
- **❌ Incorrect**
- **Root Cause**
- **Verification**
- **Fallback**

示例结构：

```text
Rule ID: RF-LC-002
Intent: 生命周期绑定必须与新容器一致
Trigger: 任何订阅/监听/异步回调绑定场景
✅ Correct: 使用容器生命周期作用域进行绑定
❌ Incorrect: 继续使用旧默认作用域导致泄漏
Root Cause: 旧作用域与新容器销毁时机不一致
Verification: 页面反复进出后无重复订阅与泄漏告警
Fallback: 临时桥接为显式 dispose，待容器统一后移除
```

### Anti-Patterns (AI Must Avoid)

- No-rule free run：不读规则直接改代码
- One-shot big bang：一次性大规模改
- Write-only refactor：只改不验
- Fix-without-learning：修完不沉淀
- Rule drift：新问题重复出现但规则未更新
- Context loss：长任务无阶段总结导致反复返工

### Recommended Artifacts per Refactor
每个中大型重构任务建议至少产出：

- Refactor Brief
- Concept Mapping
- Active Rule Set
- Iteration Change Log
- Validation Report
- Rule Changelog
