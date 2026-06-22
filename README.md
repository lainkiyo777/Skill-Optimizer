# Skill Optimizer

> A world-model-inspired optimization framework for Agent skills.
> 用“世界模型式闭环”持续优化 Agent 的 Skill Library：观察执行轨迹，诊断失败模式，生成候选优化，模拟评估效果，并以版本化方式更新 skill。

---

## 1. 项目定位

**Skill Optimizer** 是一个面向 LLM Agent / Tool Agent / Workflow Agent 的技能优化框架。

它的核心目标不是简单地“优化 prompt”，而是把每一个 skill 视为一个可以被持续改进的行为模块：

```text
Skill = Goal + Preconditions + Policy + Tools + Memory + Evals + Failure Modes
```

传统 Agent Skill 往往是：

```text
写一个 prompt → 存进 skill library → 下次直接复用
```

Skill Optimizer 希望升级为：

```text
Skill Trace
→ Skill State Modeling
→ Failure Diagnosis
→ Candidate Optimization
→ Simulation / Evaluation
→ Versioned Skill Update
→ Experience Memory
```

也就是让 skill 具备持续演化能力。

---

## 2. 核心思想

本项目借鉴了世界模型、Agent planning、skill library、self-reflection、tool-use evaluation 等方向的思想，将 Agent 的技能优化抽象成一个闭环系统。

### 2.1 世界模型式 Skill 优化

世界模型的关键思想是：

> 在真实行动之前，先在内部模型中预测行动后果，并根据预测选择更优策略。

迁移到 Skill Optimizer 中，就是：

```text
Skill State + Optimization Action → Predicted Skill Performance
```

其中：

| 世界模型概念         | Skill Optimizer 中的对应物       |
| -------------- | --------------------------- |
| State          | 当前 skill 的结构、表现、失败模式        |
| Action         | 修改 prompt、策略、工具调用、验证器、记忆规则  |
| Transition     | 修改后 skill 的行为变化             |
| Reward / Value | 成功率、准确率、鲁棒性、成本、风险           |
| Rollout        | 在测试任务或历史 trace 上模拟 skill 执行 |
| Memory         | 历史成功 / 失败经验                 |
| Uncertainty    | 对优化效果的置信度                   |
| MPC            | 小步优化、评估后再继续改                |

Skill Optimizer 不追求建模完整世界，而是只建模**对 skill 决策有用的任务世界状态**。

---

## 3. 总体架构

```mermaid
flowchart TD
    A[Skill Trace<br/>历史输入、输出、工具调用、错误、反馈] --> B[Skill State Builder<br/>构建 skill 当前状态]
    B --> C[Skill Classifier<br/>识别 skill 类型]
    C --> D[Failure Diagnoser<br/>诊断失败模式]
    D --> E[Optimizer Router<br/>选择类型专属优化器]
    E --> F[Mutation Generator<br/>生成候选优化方案]
    F --> G[Skill World Model<br/>预测修改后的表现]
    G --> H[Evaluator / Critic<br/>测试、打分、风险评估]
    H --> I[Skill Registry<br/>版本化保存与回滚]
    I --> J[Experience Memory<br/>沉淀成功/失败经验]
    J --> B
```

核心闭环：

```text
Observe → Build State → Diagnose → Optimize → Simulate → Evaluate → Update
```

---

## 4. 什么是 Skill？

在本项目中，skill 不是一段 prompt，也不是一个孤立函数，而是一个带有目标、约束、执行策略、工具依赖、评估标准和经验记忆的行为模块。

### 4.1 Skill IR

所有 skill 都会被转成统一的中间表示，即 **Skill IR**。

```json
{
  "skill_id": "research.paper_search.v1",
  "name": "Paper Search Skill",
  "type": "retrieval_skill",

  "goal": "Search, filter, and summarize high-quality papers for a given research topic.",

  "inputs": {
    "topic": "string",
    "time_range": "optional string",
    "constraints": "optional list"
  },

  "outputs": {
    "papers": "list",
    "summary": "string",
    "citations": "list"
  },

  "preconditions": [
    "The user has provided a research topic.",
    "External search or paper database access is available."
  ],

  "policy": {
    "steps": [
      "Extract key entities from the topic.",
      "Generate multiple search queries.",
      "Search across multiple sources.",
      "Deduplicate results.",
      "Rank sources by relevance, authority, and freshness.",
      "Generate a grounded summary with citations."
    ]
  },

  "tools": [
    "web_search",
    "paper_database",
    "citation_extractor"
  ],

  "constraints": [
    "Do not fabricate papers.",
    "Citations must support the claims.",
    "Prefer authoritative and recent sources."
  ],

  "failure_modes": [
    "Search query is too broad.",
    "Citation does not support the conclusion.",
    "Source freshness is not checked."
  ],

  "evals": [
    "citation_accuracy",
    "source_quality",
    "coverage",
    "freshness"
  ],

  "memory": {
    "successful_patterns": [],
    "failed_patterns": []
  }
}
```

---

## 5. Skill 类型体系

Skill Optimizer 会先识别 skill 类型，再路由到对应的优化器。

| Skill 类型            | 典型任务                      | 优化重点                |
| ------------------- | ------------------------- | ------------------- |
| `tool_skill`        | 调 API、查网页、发邮件、建日历         | 参数校验、错误恢复、安全确认      |
| `retrieval_skill`   | 搜索资料、RAG、论文检索、文档问答        | 查询分解、召回率、来源质量、引用准确性 |
| `reasoning_skill`   | 数学、逻辑、算法分析、复杂判断           | 假设检查、分步验证、反例搜索      |
| `planning_skill`    | 项目计划、多步骤任务、Agent workflow | 子目标拆解、依赖管理、动态重规划    |
| `coding_skill`      | 写代码、修 bug、重构、生成测试         | 可运行性、测试覆盖、最小修改、异常处理 |
| `writing_skill`     | 邮件、报告、摘要、文案、学术写作          | 受众、结构、语气、事实一致性      |
| `interaction_skill` | 澄清问题、用户偏好适配、对话控制          | 何时追问、何时假设、降低用户负担    |
| `memory_skill`      | 记忆更新、经验复用、偏好管理            | 长期价值、过期控制、冲突检测、隐私风险 |

---

## 6. 优化闭环

每个 skill 的优化都经过同一套主流程：

```text
1. Collect Trace
   收集 skill 的历史执行轨迹，包括输入、输出、工具调用、错误、用户反馈。

2. Build State
   抽象当前 skill 的状态，例如成功率、失败模式、风险点、依赖工具。

3. Diagnose
   识别 skill 为什么失败，是信息不足、工具参数错误、推理错误，还是评估缺失。

4. Propose Mutations
   生成多个候选优化方案，例如改 prompt、加 verifier、换工具、加 fallback。

5. Simulate
   在历史 trace、测试集或合成任务上预测候选方案的表现。

6. Evaluate
   使用规则、测试、LLM-as-critic 或真实反馈进行评分。

7. Select
   选择收益最高、风险最低、成本可接受的 skill 新版本。

8. Register
   保存新版本，记录变更说明，并支持回滚。

9. Update Memory
   将本次优化中的成功/失败经验沉淀到 skill memory。
```

---

## 7. 类型专属优化策略

### 7.1 Tool Skill Optimizer

适用于：API 调用、工具调用、网页搜索、邮件发送、日历创建、文件读写。

优化方向：

```text
- 增强参数 schema
- 增加 precondition 检查
- 增加错误重试策略
- 区分可逆 / 不可逆操作
- 高风险操作加入用户确认
- 增加 fallback tool
```

评价指标：

| 指标                  | 含义         |
| ------------------- | ---------- |
| `success_rate`      | 工具调用成功率    |
| `invalid_args_rate` | 参数错误率      |
| `retry_count`       | 平均重试次数     |
| `side_effect_risk`  | 是否存在不可逆副作用 |
| `recovery_rate`     | 失败后的恢复率    |

---

### 7.2 Retrieval Skill Optimizer

适用于：搜索、RAG、文档问答、论文检索。

优化方向：

```text
- 查询分解
- 多查询召回
- source ranking
- freshness check
- conflict resolution
- citation verification
```

评价指标：

| 指标                  | 含义       |
| ------------------- | -------- |
| `recall`            | 是否找到关键资料 |
| `precision`         | 返回结果是否相关 |
| `source_quality`    | 来源是否权威   |
| `freshness`         | 信息是否过期   |
| `citation_accuracy` | 引用是否支撑结论 |

---

### 7.3 Reasoning Skill Optimizer

适用于：数学、逻辑、算法分析、复杂判断。

优化方向：

```text
- 显式列出假设
- 拆解子问题
- 加入 invariant check
- 加入 counterexample search
- 使用 verifier 二次检查
- 对不确定结论降置信度
```

评价指标：

| 指标                     | 含义       |
| ---------------------- | -------- |
| `correctness`          | 结论正确性    |
| `assumption_error`     | 是否引入错误假设 |
| `verification_depth`   | 验证是否充分   |
| `counterexample_check` | 是否检查反例   |
| `consistency`          | 前后是否一致   |

---

### 7.4 Planning Skill Optimizer

适用于：项目计划、多工具任务、复杂 Agent workflow。

优化方向：

```text
- 拆解目标
- 标注依赖关系
- 标注阻塞项
- 添加 checkpoint
- 执行一步后重新规划
- 避免一次性长计划
```

评价指标：

| 指标                 | 含义       |
| ------------------ | -------- |
| `completion_rate`  | 计划完成率    |
| `replan_quality`   | 重规划质量    |
| `dependency_error` | 是否漏掉依赖   |
| `step_granularity` | 步骤粒度是否合适 |
| `execution_cost`   | 执行成本     |

---

### 7.5 Coding Skill Optimizer

适用于：代码生成、调试、重构、测试生成。

优化方向：

```text
- 明确输入输出
- 生成测试用例
- 运行测试
- 分析错误日志
- 遵守最小修改原则
- 增加类型检查和异常处理
```

评价指标：

| 指标                   | 含义       |
| -------------------- | -------- |
| `test_pass_rate`     | 测试通过率    |
| `runtime_error_rate` | 运行错误率    |
| `type_error_rate`    | 类型错误率    |
| `diff_size`          | 修改范围是否过大 |
| `maintainability`    | 可维护性     |

---

### 7.6 Writing Skill Optimizer

适用于：邮件、报告、摘要、文案、学术写作。

优化方向：

```text
- 明确读者
- 明确写作目的
- 控制语气
- 固定结构模板
- 检查事实一致性
- 根据用户偏好改写
```

评价指标：

| 指标                    | 含义       |
| --------------------- | -------- |
| `tone_match`          | 语气匹配度    |
| `clarity`             | 清晰度      |
| `completeness`        | 信息完整性    |
| `factual_consistency` | 事实一致性    |
| `audience_fit`        | 是否适合目标读者 |

---

### 7.7 Interaction Skill Optimizer

适用于：澄清问题、用户意图识别、对话控制。

优化方向：

```text
- 判断问题是否足够明确
- 区分关键缺失信息和非关键缺失信息
- 低风险场景直接假设
- 高风险场景必须确认
- 一次最多问一个关键问题
```

评价指标：

| 指标                          | 含义       |
| --------------------------- | -------- |
| `unnecessary_question_rate` | 无效追问率    |
| `assumption_error_rate`     | 错误假设率    |
| `user_effort`               | 用户额外负担   |
| `task_progress`             | 是否推动任务继续 |
| `clarification_value`       | 追问是否有价值  |

---

### 7.8 Memory Skill Optimizer

适用于：记忆更新、经验复用、偏好管理。

优化方向：

```text
- 判断信息是否长期有用
- 避免存储短期信息
- 给 memory 加来源和时间
- 检查新旧记忆冲突
- 对经验添加适用条件
```

评价指标：

| 指标                     | 含义        |
| ---------------------- | --------- |
| `memory_precision`     | 存储的信息是否有用 |
| `stale_memory_rate`    | 过期记忆比例    |
| `conflict_rate`        | 记忆冲突率     |
| `personalization_gain` | 个性化收益     |
| `privacy_risk`         | 隐私风险      |

---

## 8. 优化动作库

Skill Optimizer 内置一组通用 mutation operators。

### 8.1 Prompt Mutation

```text
- 改写系统指令
- 增加 few-shot example
- 增加 negative example
- 增加输出格式约束
- 增加自检步骤
```

### 8.2 Policy Mutation

```text
- 调整步骤顺序
- 增加验证步骤
- 增加 fallback
- 拆分复杂步骤
- 引入短程规划
```

### 8.3 Tool Mutation

```text
- 更换工具
- 增加工具参数校验
- 增加失败重试
- 增加安全确认
- 添加工具调用前置条件
```

### 8.4 Memory Mutation

```text
- 增加经验规则
- 删除过期经验
- 合并重复经验
- 标注适用条件
- 添加置信度与来源
```

### 8.5 Evaluation Mutation

```text
- 增加测试集
- 增加 critic rubric
- 增加 regression test
- 增加 adversarial case
- 增加 A/B evaluation
```

---

## 9. 评分函数

Skill 优化可以抽象成：

```text
best_skill = argmax V(skill')
```

其中：

```text
V(skill') =
  task_success
+ factuality
+ robustness
+ efficiency
+ user_satisfaction
- cost
- risk
- uncertainty
```

一个通用评分函数示例：

```text
Score =
  0.35 * success_rate
+ 0.20 * correctness
+ 0.15 * robustness
+ 0.10 * efficiency
+ 0.10 * user_fit
- 0.05 * risk
- 0.05 * cost
```

不同 skill 类型应使用不同权重。

例如：

```text
Retrieval Skill:
更重视 source_quality、citation_accuracy、freshness

Coding Skill:
更重视 test_pass_rate、runtime_error_rate、maintainability

Writing Skill:
更重视 tone_match、clarity、audience_fit

Tool Skill:
更重视 safety、valid_args_rate、side_effect_control
```

---

## 10. 推荐项目结构

```text
Skill-Optimizer/
├── README.md
├── pyproject.toml
├── docs/
│   ├── architecture.md
│   ├── skill_ir.md
│   ├── optimizer_loop.md
│   └── evals.md
├── skill_optimizer/
│   ├── __init__.py
│   ├── core/
│   │   ├── skill.py
│   │   ├── trace.py
│   │   ├── state.py
│   │   ├── registry.py
│   │   └── memory.py
│   ├── optimizers/
│   │   ├── base.py
│   │   ├── tool.py
│   │   ├── retrieval.py
│   │   ├── reasoning.py
│   │   ├── planning.py
│   │   ├── coding.py
│   │   ├── writing.py
│   │   ├── interaction.py
│   │   └── memory.py
│   ├── world_model/
│   │   ├── predictor.py
│   │   ├── simulator.py
│   │   └── uncertainty.py
│   ├── evals/
│   │   ├── metrics.py
│   │   ├── critic.py
│   │   ├── regression.py
│   │   └── ab_test.py
│   ├── mutations/
│   │   ├── prompt.py
│   │   ├── policy.py
│   │   ├── tool.py
│   │   ├── memory.py
│   │   └── evaluation.py
│   └── cli/
│       └── main.py
├── examples/
│   ├── retrieval_skill.json
│   ├── coding_skill.json
│   └── optimize_retrieval.py
└── tests/
    ├── test_skill_ir.py
    ├── test_registry.py
    └── test_optimizer_loop.py
```

---

## 11. MVP 设计

第一版不需要训练复杂的 learned world model，可以先实现一个轻量版本：

```text
LLM-as-diagnoser
LLM-as-mutator
LLM-as-critic
Rule-based evaluator
Regression test set
Execution trace memory
Versioned skill registry
```

### MVP 模块

| 模块                   | 作用                     |
| -------------------- | ---------------------- |
| `Skill Registry`     | 存储 skill 定义和版本         |
| `Trace Collector`    | 记录 skill 执行输入、输出、错误、反馈 |
| `State Builder`      | 从 trace 中抽象 skill 状态   |
| `Diagnoser`          | 识别失败模式                 |
| `Optimizer Router`   | 根据 skill 类型选择优化策略      |
| `Mutation Generator` | 生成候选优化版本               |
| `Evaluator`          | 对新旧 skill 做评估          |
| `Registry Updater`   | 保存新版本并支持回滚             |

---

## 12. 使用示例：优化一个 Retrieval Skill

### 12.1 原始 Skill

```text
用户给出研究主题后，直接搜索并总结。
```

### 12.2 诊断结果

```text
- 搜索 query 太单一
- 来源质量不稳定
- 对新旧资料没有区分
- citation 有时不能支撑结论
```

### 12.3 候选优化

```text
Candidate A:
增加 query decomposition

Candidate B:
增加 source ranking

Candidate C:
增加 citation verifier

Candidate D:
A + B + C 全部加入
```

### 12.4 评估示例

| Candidate | Recall | Citation Accuracy |   Cost | Score |
| --------- | -----: | ----------------: | -----: | ----: |
| A         |   High |            Medium |    Low |  0.78 |
| B         | Medium |              High |    Low |  0.74 |
| C         | Medium |              High | Medium |  0.76 |
| D         |   High |              High | Medium |  0.88 |

### 12.5 优化后 Skill

```text
1. 提取核心实体
2. 生成 2-4 个 query
3. 优先官方来源、论文、文档
4. 对来源按权威性和时间排序
5. 对关键结论绑定 citation
6. 检查 citation 是否真的支撑结论
7. 输出总结
```

---

## 13. Python API 草案

```python
from skill_optimizer import SkillOptimizer, SkillRegistry

registry = SkillRegistry("./skills")

optimizer = SkillOptimizer(
    registry=registry,
    evaluator="rule_based",
    world_model="llm_predictor"
)

result = optimizer.optimize(
    skill_id="research.paper_search",
    target="improve_accuracy",
    budget={
        "max_candidates": 5,
        "max_eval_cases": 20
    }
)

print(result.new_version)
print(result.diagnosis)
print(result.eval_result)
```

返回结果示例：

```json
{
  "old_version": "v1",
  "new_version": "v2",
  "skill_type": "retrieval_skill",
  "diagnosis": [
    "query decomposition insufficient",
    "citation grounding weak",
    "source freshness not checked"
  ],
  "changes": [
    "added multi-query generation",
    "added source ranking",
    "added citation verifier",
    "added freshness check"
  ],
  "eval_result": {
    "old_score": 0.71,
    "new_score": 0.86,
    "main_gain": "citation accuracy and source quality"
  },
  "rollback_available": true
}
```

---

## 14. CLI 草案

```bash
skill-optimizer init

skill-optimizer register examples/retrieval_skill.json

skill-optimizer optimize research.paper_search \
  --target improve_accuracy \
  --max-candidates 5 \
  --max-eval-cases 20

skill-optimizer diff research.paper_search --from v1 --to v2

skill-optimizer rollback research.paper_search --to v1
```

---

## 15. 设计原则

### 15.1 Skill 不是 prompt，而是行为策略

```text
Skill = Goal + Preconditions + Policy + Tools + Memory + Evals + Failure Modes
```

### 15.2 优化不是改一句话，而是改闭环

```text
Prompt
+ Tool Use
+ Memory
+ Verification
+ Error Recovery
+ Evaluation
```

### 15.3 不同 skill 共享框架，但不共享评分标准

```text
统一 IR
统一 trace
统一 versioning
统一 eval pipeline

但：
Retrieval 看 citation
Coding 看 tests
Writing 看 audience fit
Tool 看 safety
Planning 看 completion
```

### 15.4 小步优化优于一次性大改

采用类似 Model Predictive Control 的思想：

```text
每次只做一个明确优化
→ 评估
→ 观察是否提升
→ 再继续优化
```

这样可以避免 skill 被一次大改改坏。

---

## 16. Roadmap

### Phase 1: Framework MVP

* [ ] Define Skill IR schema
* [ ] Implement Skill Registry
* [ ] Implement Trace Collector
* [ ] Implement basic Diagnoser
* [ ] Implement Optimizer Router
* [ ] Implement rule-based Evaluator
* [ ] Support JSON-based skill definition

### Phase 2: Type-specific Optimizers

* [ ] Retrieval Skill Optimizer
* [ ] Tool Skill Optimizer
* [ ] Coding Skill Optimizer
* [ ] Writing Skill Optimizer
* [ ] Planning Skill Optimizer
* [ ] Reasoning Skill Optimizer
* [ ] Interaction Skill Optimizer
* [ ] Memory Skill Optimizer

### Phase 3: Evaluation System

* [ ] Regression test set
* [ ] LLM-as-critic evaluation
* [ ] A/B testing between skill versions
* [ ] Risk and uncertainty scoring
* [ ] Failure mode clustering

### Phase 4: World Model Layer

* [ ] Skill performance predictor
* [ ] Simulation over historical traces
* [ ] Candidate rollout scoring
* [ ] Uncertainty-aware optimizer
* [ ] MPC-style incremental optimization

### Phase 5: Agent Integration

* [ ] LangChain / LangGraph adapter
* [ ] AutoGen adapter
* [ ] OpenAI tool-calling adapter
* [ ] MCP tool integration
* [ ] Skill marketplace / shared registry

---

## 17. 适合的应用场景

```text
- 优化 Agent 的工具调用稳定性
- 提升 RAG / 搜索型 Agent 的检索质量
- 让 Coding Agent 根据失败测试自动改进策略
- 让 Research Agent 持续改进论文检索与引用能力
- 让 Writing Agent 适配不同用户、语气和受众
- 让长期运行的 Agent 从历史失败中学习
```

---

## 18. 项目愿景

Skill Optimizer 希望让 Agent 的能力不再只是依赖一次性的 prompt engineering，而是形成一个可以持续演化的 skill system。

最终目标是构建一个：

```text
可观察
可诊断
可模拟
可评估
可回滚
可持续进化
```

的 Agent Skill Library 优化工具。

一句话概括：

> Skill Optimizer is a world-model-inspired optimization framework that helps Agent skills evolve through traces, diagnosis, simulation, evaluation, and versioned updates.

---

## License

This project is currently under active design.
A license can be added once the implementation plan is finalized.
