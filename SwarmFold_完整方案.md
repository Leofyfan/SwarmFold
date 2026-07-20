# SwarmFold：面向 Token 高效自演化 Agent Swarm 的协同 Skill 内化

> **核心思想：** SwarmFold 不将完整多智能体系统压缩为单一 Agent，而是在保留角色分工、异质能力与动态验证机制的前提下，选择性内化高频、稳定且可迁移的角色能力与协同协议；任务特定证据、用户约束和动态环境状态继续保留在外部交互过程中。只有在移除相应 Skill、压缩通信或跳过部分 Sub-agent 后仍能维持性能，相关 Token 才被判定为可安全退役。

<p align="center">
  <img src="figures/figure1_overall_framework.png" alt="SwarmFold Overall Framework" width="100%">
</p>

<p align="center"><b>图 1：SwarmFold 总体框架。</b> 系统从完整 Swarm 执行轨迹中提取可复用协同知识，通过 Fold Score 选择性执行 Role–Edge OPSD，并在 Folded 与 Unfolded 两种推理模式之间动态切换。</p>

---

## 摘要

多智能体系统通过角色分工、并行探索与交叉验证提升复杂任务的求解能力，但也引入了显著的推理开销。多个 Sub-agent 往往重复加载相同 Skill、重复解释固定的交接协议，并在每次任务中重新执行已经高度稳定的协作流程。这些重复内容持续占用上下文窗口，并随着 Agent 数量、通信轮次和任务调用次数增长。

现有 Token 高效化方法主要沿两条路径展开。第一类方法压缩 Skill、裁剪通信消息或减少冗余交互，但仍需在每次推理时显式加载相应协同知识；第二类方法将多智能体轨迹或完整协作过程蒸馏至单一模型，从而减少 Agent 调用，却可能削弱多智能体架构的角色专业化、异质工具使用和故障恢复能力。SwarmFold 探索二者之间的中间路径：保留 Swarm 的结构，仅将稳定的角色执行规则与 Agent 间交接协议内化至角色特定和关系特定参数模块，并保留动态证据的外部传输。

SwarmFold 包含四个关键机制：

1. 将多智能体轨迹分解为 **Role Skill、Handoff Skill、Orchestration Skill 与 Dynamic Payload**；
2. 使用 Fold Score 选择具有较高复用价值和 Token 节省潜力的 Skill；
3. 通过 **Role–Edge On-Policy Self-Distillation（OPSD）** 分别内化节点内部能力与边上的协同协议；
4. 通过渐进式 Retirement Test 验证外部 Skill、自然语言通信和低价值 Agent 是否可以真正退役。

---

# 一、研究问题与动机

## 1.1 Agent Swarm 的 Token 成本

Agent Swarm 的总推理 Token 成本可以分解为：

$$
T_{\mathrm{total}}
=
T_{\mathrm{skill}}
+
T_{\mathrm{reasoning}}
+
T_{\mathrm{communication}}
+
T_{\mathrm{aggregation}},
$$

其中：

- $T_{\mathrm{skill}}$：加载角色说明、操作规范、示例和外部 Skill 的 Token；
- $T_{\mathrm{reasoning}}$：各 Agent 独立规划、推理和工具决策的 Token；
- $T_{\mathrm{communication}}$：Agent 间消息、交接协议和重复上下文的 Token；
- $T_{\mathrm{aggregation}}$：投票、综合、审查和最终验证消耗的 Token。

现实系统中存在大量重复开销：

- 每个 Sub-agent 重复加载完整 Skill；
- Planner 在每次任务中向 Executor 解释相同的工作协议；
- Reviewer 反复读取并学习相同的检查标准；
- 多个 Agent 重复读取共同背景材料；
- Planner–Executor–Tester–Reviewer 的稳定协同流程在每次调用中重新以自然语言展开；
- 上游 Agent 的完整推理被传给下游 Agent，而下游实际只需要少量结构化事实和约束。

## 1.2 多 Agent 是否 Token 高效并无统一结论

在严格匹配推理 Token 预算时，单 Agent 在多跳推理任务中可能匹配或优于多 Agent，说明部分多智能体增益来自额外计算而非结构本身 [1]。另一方面，大规模 Pareto 分析发现，在较高预算和复杂任务中，Multi-Agent Debate 与 Mixture-of-Agents 相较 Self-Consistency 仍可处于更优的性能—计算前沿 [2]。

因此，关键问题并非简单选择 Single Agent 或 Multi-Agent，而是：

> **哪些协作值得持续支付显式 Token，哪些已经稳定的协作知识可以被转移至参数，而哪些动态信息必须继续保留在外部？**

类似地，在线 Skill 与 Memory 模块在不控制总 Token 时可能表现出明显收益，但在总推理预算匹配后，其平均优势可能消失 [3]。这进一步要求对 Skill Token、Agent 推理 Token 和协同 Token 进行统一核算，而不能只报告任务成功率。

## 1.3 相关工作的两条主要路径及其局限

第一条路径通过减少外部 Token 改善效率：

- **SkillReducer** 通过路由描述压缩与渐进式加载，将 Skill 描述和正文分别压缩，并报告约 39% 的正文压缩 [4]；
- **MOC** 对多 Agent 通信进行结构化融合，在 Token 约束下保留多跳证据 [5]；
- **Swarm Skills** 将角色、工作流和执行边界编码为可复用、可演化的多智能体 Skill [6]。

这类方法保留多 Agent 结构，但稳定 Skill 与协同协议仍需在每次推理中重复注入，成本随调用次数持续累积。

第二条路径将外部知识迁移至模型参数：

- **Skill-SD** 与 **OPID** 使用轨迹提炼出的 Skill 作为训练时特权信息，通过 On-Policy Self-Distillation 提供 Token 级监督 [7,8]；
- **AgentArk** 尝试将多智能体推理整体蒸馏至单 Agent 参数 [9]；
- 相关 MAS-to-Single-Agent 研究表明，Skill 蒸馏是否有效取决于任务和评价指标，收益并非稳定成立 [10]。

整体蒸馏能够减少推理阶段的协作成本，但通常会将不同角色、交接关系、动态事实和冗余讨论混合为单一教师信号，并可能削弱完整 Swarm 在复杂任务、分布外场景和执行失败时的动态恢复能力。

## 1.4 研究缺口

现有研究缺少一种统一框架，能够：

1. 保留多智能体的角色分工与动态协作结构；
2. 区分稳定协同知识与任务特定动态证据；
3. 选择性内化角色规则与 Agent 间交接协议；
4. 明确量化内化后实际减少的 Skill、通信和 Agent Token；
5. 通过外部组件的渐进移除验证 Token 是否真正可退役；
6. 在不熟悉任务或验证失败时恢复完整 Swarm。

换言之，参数更新后的任务分数提升并不足以证明 Skill 已被内化。只有当移除外部 Skill、压缩通信或跳过部分 Sub-agent 后，系统仍然保持 ID、OOD 与回放性能，相关 Token 才能被视为真正退役。

---

# 二、总体框架

SwarmFold 将长期运行过程划分为以下阶段：

1. **Unfolded Execution**：完整 Swarm 在多样任务上运行并产生成功与失败轨迹；
2. **Trajectory Decomposition**：从轨迹中提取 Role、Handoff 和 Orchestration Skill，并分离 Dynamic Payload；
3. **Skill Selection**：估计各 Skill 的 Fold Score；
4. **Role–Edge OPSD**：将被选中的稳定 Skill 内化至角色或关系特定参数模块；
5. **Adaptive Inference**：根据任务熟悉度和不确定性，在 Folded 与 Unfolded 模式之间切换；
6. **Retirement Verification**：逐步移除外部 Skill、自然语言通信和低价值 Agent。

该设计的核心约束是：

$$
\text{Stable Coordination}
\rightarrow
\text{Skill}
\rightarrow
\text{Parameters},
$$

而：

$$
\text{Dynamic Evidence}
\rightarrow
\text{External Payload}.
$$

任务特定事实、当前工具输出、用户私有约束和动态环境状态不能被静态参数替代。

---

# 三、运行状态设计：Fold / Unfold

<p align="center">
  <img src="figures/figure3_folded_unfolded_inference.png" alt="Folded and Unfolded Swarm Inference" width="92%">
</p>

<p align="center"><b>图 2：Folded 与 Unfolded Swarm 推理。</b> 熟悉且低不确定性的任务进入低 Token 的 Folded 模式；新颖、高风险或验证失败的任务进入或回退到完整协作模式。</p>

## 3.1 Unfolded Swarm：完整协作模式

对于新任务、复杂任务或高不确定性状态，系统运行完整 Swarm：

```text
Planner
   ├── Searcher
   ├── Executor
   ├── Tester
   ├── Verifier
   └── Reviewer
```

该模式保留：

- 完整角色集合；
- 完整外部 Role/Handoff/Orchestration Skill；
- 自然语言形式的详细消息；
- 多轮交叉验证；
- 较高 Token 与时间成本。

Unfolded 模式承担三个功能：

1. 解决系统尚未掌握的新型任务；
2. 暴露新的失败模式与协同缺陷；
3. 产生可用于后续 Skill 提取和 OPSD 的高信息轨迹。

## 3.2 Folded Swarm：协同折叠模式

对于高熟悉度、低不确定性且经过验证的任务模式，系统进入 Folded 模式：

```text
Internalized Role Skill
        +
Internalized Handoff Protocol
        ↓
Compact Sub-agent Execution
```

该模式采用：

- 内化后的 Role Adapter；
- 内化后的 Edge/Protocol Adapter；
- 短触发词而非完整 Skill；
- 结构化 Dynamic Payload，而非完整自然语言交接；
- 更少通信轮次；
- 对低边际价值 Agent 的条件性跳过。

SwarmFold 并不永久压缩为单 Agent。若 Verifier 失败、Agent 间冲突增加或不确定性超过阈值，系统重新进入 Unfolded 模式。

形式化地：

$$
G(x)=
\begin{cases}
\text{Folded Swarm},
&
\mathrm{Familiarity}(x)>\tau_f
\land
\mathrm{Uncertainty}(x)<\tau_u
\land
\mathrm{Risk}(x)<\tau_r,
\\[4pt]
\text{Unfolded Swarm},
&
\text{otherwise}.
\end{cases}
$$

---

# 四、轨迹到 Swarm Skill

<p align="center">
  <img src="figures/figure2_trajectory_skill_opsd.png" alt="Trajectory to Skill to OPSD" width="100%">
</p>

<p align="center"><b>图 3：轨迹—Skill—OPSD 内化流程。</b> 完整 Swarm 轨迹被分解为角色、交接、编排和动态信息；稳定 Skill 经 Fold Score 选择后作为训练时特权信息进入 Role–Edge OPSD。</p>

设一次 Swarm 执行轨迹为：

$$
\tau=
\left\{
h_{i,t},a_{i,t},m_{i\rightarrow j,t},o_{i,t},r
\right\},
$$

其中：

- $h_{i,t}$：Agent $i$ 的局部历史；
- $a_{i,t}$：Agent 行为与工具调用；
- $m_{i\rightarrow j,t}$：Agent 间消息；
- $o_{i,t}$：环境观察与反馈；
- $r$：最终任务结果。

SwarmFold 从轨迹中提取四类知识。

## 4.1 Role Skill

Role Skill 描述某个角色反复执行的局部决策规则：

```yaml
role_skill:
  role: tester
  trigger: public_api_modified
  actions:
    - identify_transitive_callers
    - generate_backward_compatibility_cases
    - run_affected_test_subset
```

形式化为：

$$
K_i^{\mathrm{role}}:
(h_{i,t}^{\mathrm{local}},o_{i,t})
\rightarrow
a_{i,t}.
$$

它回答：**Agent 在承担该角色时应如何行动。**

## 4.2 Handoff Skill

Handoff Skill 描述两个 Agent 间稳定的通信合同：

```yaml
handoff_skill:
  sender: planner
  receiver: executor
  required_fields:
    - affected_files
    - dependency_constraints
    - forbidden_changes
    - verification_requirements
```

形式化为：

$$
K_{i\rightarrow j}^{\mathrm{edge}}:
(h_{i,t},h_{j,t},z_t)
\rightarrow
m_{i\rightarrow j,t}.
$$

它回答：**何时交接、向谁交接、传递哪些字段，以及接收方如何接受、拒绝或请求补充。**

## 4.3 Orchestration Skill

Orchestration Skill 描述 Agent 的创建、跳过、停止与恢复条件：

```yaml
orchestration_skill:
  when:
    task_familiarity: high
    dependency_uncertainty: low
  action:
    skip: dependency_analyzer
  fallback:
    trigger: unresolved_import_graph
    action: spawn_dependency_analyzer
```

该部分可以继续保持为外部调度策略，也可在后续工作中进一步参数化。

## 4.4 Dynamic Payload

Dynamic Payload 是每次任务变化的事实与证据：

```yaml
dynamic_payload:
  affected_files:
    - api/client.py
    - tests/test_client.py
  current_failure:
    - backward compatibility broken
  evidence:
    - test_log_17.txt
```

Dynamic Payload 始终保留外部，不进入共享模型参数。

由此，一条 Agent 消息可被分解为：

$$
m_{i\rightarrow j}
=
\underbrace{K_{i\rightarrow j}^{\mathrm{edge}}}_{\text{稳定协议，可内化}}
+
\underbrace{p_{i\rightarrow j}}_{\text{动态载荷，必须传输}}.
$$

---

# 五、Role–Edge OPSD

<p align="center">
  <img src="figures/figure4_role_edge_opsd.png" alt="Role Edge OPSD" width="88%">
</p>

<p align="center"><b>图 4：Role–Edge OPSD。</b> Student 仅使用推理时可获得的紧凑上下文；Teacher 额外使用 Role Skill、Handoff Skill、完整 Swarm 轨迹与下游反馈，并将 Token 级概率差转化为协同内化信号。</p>

## 5.1 Role 与 Edge 的含义

将 Swarm 表示为有向图：

$$
\mathcal{G}=(V,E).
$$

其中：

- 节点 $i\in V$ 表示一个 Agent 角色；
- 边 $(i,j)\in E$ 表示 Agent $i$ 到 Agent $j$ 的信息或控制权交接。

| 维度 | Role Skill | Edge / Handoff Skill |
|---|---|---|
| 对应对象 | 单个 Agent 节点 | Agent 之间的有向边 |
| 学习内容 | 局部决策与执行策略 | 通信、交接和协调协议 |
| 输入 | Agent 局部状态与观察 | 发送方状态、接收方需求、任务状态 |
| 输出 | 动作、工具调用与判断 | 结构化消息、请求与控制权转移 |
| 参数化位置 | Role Adapter | Edge / Protocol Adapter |
| 减少的 Token | 重复角色说明与 Role Skill | 重复协同协议与冗长消息 |
| 不应内化 | 当前任务事实 | 当前任务的动态证据 |

SwarmFold 不是将完整轨迹统一蒸馏到单一学生：

$$
\tau_{\mathrm{swarm}}
\not\rightarrow
\pi_{\mathrm{single}}.
$$

而是保持结构分解：

$$
\mathcal{K}_{\mathrm{swarm}}
=
\{K_i^{\mathrm{role}}\}_{i\in V}
\cup
\{K_{i\rightarrow j}^{\mathrm{edge}}\}_{(i,j)\in E}.
$$

分别学习：

$$
K_i^{\mathrm{role}}
\rightarrow
\phi_i^{\mathrm{role}},
$$

$$
K_{i\rightarrow j}^{\mathrm{edge}}
\rightarrow
\psi_{i\rightarrow j}^{\mathrm{edge}},
$$

其中 $\phi_i^{\mathrm{role}}$ 为角色特定 Adapter，$\psi_{i\rightarrow j}^{\mathrm{edge}}$ 为关系或 Handoff 类型特定 Adapter。

## 5.2 Student 与 Teacher 上下文

Student 仅观察正常推理时可获得的信息：

$$
h_{i,t}^{S}
=
[
\text{local state},
\text{compact payload},
\text{short trigger}
].
$$

Teacher 在训练时额外获得：

$$
h_{i,t}^{T}
=
[
h_{i,t}^{S},
K_i^{\mathrm{role}},
K_{j\rightarrow i}^{\mathrm{edge}},
\tau_{\mathrm{swarm}},
f_{\mathrm{downstream}}
].
$$

其中 $f_{\mathrm{downstream}}$ 可以包含：

- Planner 的完整规划依据；
- Tester 最终发现的问题；
- Verifier 的接受或拒绝结果；
- Reviewer 的失败归因；
- 已提炼的 Role/Handoff Skill；
- 下游任务结果与工具执行反馈。

Teacher 使用完整协同信息对 Student 的同一条 On-policy Response 重新打分。对于 Token $\ell$：

$$
A_{i,t,\ell}^{\mathrm{skill}}
=
\log
\pi_{\theta^-}
(y_{i,t,\ell}\mid h_{i,t}^{T})
-
\log
\pi_{\theta^-}
(y_{i,t,\ell}\mid h_{i,t}^{S}).
$$

与任务结果优势结合：

$$
A_{i,t,\ell}
=
A_i^{\mathrm{task}}
+
\lambda g_{i,t,\ell}
A_{i,t,\ell}^{\mathrm{skill}},
$$

其中 $g_{i,t,\ell}$ 只在关键协同决策上激活，例如：

- 是否委派；
- 选择哪个 Agent；
- 工具选择；
- 是否接受上游结果；
- 是否请求补充证据；
- 是否验证；
- 是否终止；
- Handoff 字段的生成与解析。

## 5.3 结果预测辅助信号

为定位哪些 Handoff 信息真正影响下游结果，可让 Teacher 在交接时预测下游结果：

$$
\hat z_{i\rightarrow j}
=
P(\text{acceptance, failure type, expected score}
\mid h_{i,t}^{T}).
$$

任务完成后得到实际结果 $z_{i\rightarrow j}$，定义：

$$
e_{i\rightarrow j}
=
d(\hat z_{i\rightarrow j},z_{i\rightarrow j}).
$$

预测误差可用于：

- 识别被遗漏的重要交接字段；
- 提高关键 Edge Token 的门控权重；
- 区分稳定协议错误和动态任务事实缺失；
- 为 Handoff Skill 提取提供失败归因。

这是一项可选增强，不应取代真实任务结果与下游验证。

## 5.4 参数目标

总体目标分为角色和边两部分：

$$
\mathcal{L}_{\mathrm{SwarmFold}}
=
\sum_{i\in V}
\mathcal{L}_i^{\mathrm{role}}
+
\mu
\sum_{(i,j)\in E}
\mathcal{L}_{i\rightarrow j}^{\mathrm{edge}}.
$$

为避免动态图中为每一对 Agent 建立独立 Adapter，Edge 参数可按关系类型共享：

$$
\psi_{i\rightarrow j}^{\mathrm{edge}}
=
\psi_{\operatorname{type}(r_i,r_j)}.
$$

例如：

- `plan_handoff`：Planner $\rightarrow$ Executor；
- `evidence_handoff`：Searcher $\rightarrow$ Executor；
- `result_handoff`：Executor $\rightarrow$ Verifier；
- `review_handoff`：Verifier $\rightarrow$ Reviewer；
- `repair_handoff`：Reviewer $\rightarrow$ Executor。

## 5.5 最小可行版本：Handoff-only OPSD

一个更聚焦、实现成本更低的研究切入是只内化 Edge/Handoff Skill：

> Agent Swarm 中独有且持续产生 Token 开销的能力，并非单个 Agent 的通用推理，而是角色之间反复执行的交接协议。

Handoff-only OPSD 保持各 Agent 的 Role Skill 外部不变，仅训练关系特定 Protocol Adapter，使系统学会：

- 何时触发 Handoff；
- 应向哪个角色交接；
- 必须包含哪些字段；
- 哪些内容可以省略；
- 接收方何时应拒绝并请求补充；
- 如何将完整自然语言消息替换为结构化 Dynamic Payload。

该版本的创新边界更清晰，也更容易通过通信 Token 退役进行验证。

---

# 六、哪些 Skill 值得内化：Fold Score

并非所有 Skill 都应进入参数。对 Skill $k$ 定义 Fold Score：

$$
F(k)
=
\frac{
f_{\mathrm{reuse}}(k)
\cdot
f_{\mathrm{stability}}(k)
\cdot
f_{\mathrm{transfer}}(k)
\cdot
\Delta Q(k)
\cdot
T_{\mathrm{save}}(k)
}{
1
+
f_{\mathrm{volatility}}(k)
+
f_{\mathrm{user}}(k)
}.
$$

其中：

- $f_{\mathrm{reuse}}(k)$：历史复用频率；
- $f_{\mathrm{stability}}(k)$：跨任务行为一致性；
- $f_{\mathrm{transfer}}(k)$：跨任务、跨领域或跨模型迁移能力；
- $\Delta Q(k)$：该 Skill 对任务结果的边际贡献；
- $T_{\mathrm{save}}(k)$：内化后预计节省的推理 Token；
- $f_{\mathrm{volatility}}(k)$：规则随时间或环境变化的速度；
- $f_{\mathrm{user}}(k)$：用户特异程度。

适合内化的 Skill 应满足：

- 高频；
- 稳定；
- 可迁移；
- 外部 Token 开销高；
- 非用户特定；
- 对结果具有可验证贡献；
- 移除后可以通过 Retirement Test 明确判断是否成功内化。

以下内容应保持外部：

- 当前 API 文档和环境状态；
- 用户私有偏好；
- 项目临时约束；
- 低频任务；
- 高变化知识；
- 尚未充分验证的失败经验；
- 当前任务具体证据。

---

# 七、验证：Retirement Test

<p align="center">
  <img src="figures/figure5_retirement_test.png" alt="Retirement Test" width="90%">
</p>

<p align="center"><b>图 5：渐进式 Retirement Test。</b> 外部 Skill、完整通信和部分 Agent 仅在移除后性能下降不超过阈值时才可退役；否则恢复对应组件。</p>

训练完成后的性能提升不能直接证明内化成功。SwarmFold 采用五个状态逐步移除显式协同：

| 状态 | 模型参数 | 外部 Skill | Agent 消息 | Agent 数量 |
|---|---|---|---|---|
| A | 原始 | 完整 | 完整 | 全部 |
| B | 内化后 | 完整 | 完整 | 全部 |
| C | 内化后 | 移除候选 Skill | 完整 | 全部 |
| D | 内化后 | 移除候选 Skill | Compact Payload | 全部 |
| E | 内化后 | 移除候选 Skill | Compact Payload | 条件性跳过 |

## 7.1 Skill Retirement

若：

$$
Q_C\ge Q_B-\epsilon,
$$

则外部 Skill 可以退役。

## 7.2 Communication Retirement

若：

$$
Q_D\ge Q_C-\epsilon,
$$

且通信 Token 显著下降，则完整 Handoff 消息可以替换为 Compact Payload。

## 7.3 Agent Folding

若：

$$
Q_E\ge Q_D-\epsilon,
$$

则相应 Sub-agent 可以在熟悉任务中条件性跳过。

## 7.4 Unfold Recovery

在 OOD、冲突或验证失败场景中，系统恢复完整 Swarm，并要求：

$$
Q_{\mathrm{unfold}}
\ge
Q_{\mathrm{original\ swarm}}-\epsilon.
$$

该指标用于检验参数内化是否破坏了系统的恢复能力。

## 7.5 负对照

为证明知识确实进入参数，应设置：

1. **Adapter Off**：关闭 Role/Edge Adapter，关键行为应下降；
2. **External Skill Removal**：移除外部 Skill 后仍保持性能；
3. **Shuffled Skill**：随机错配 Skill 不应产生相同收益；
4. **Dynamic Evidence Removal**：删除当前任务证据后性能应下降，证明系统没有错误地将动态事实视为静态知识；
5. **Full-trace Teacher Ablation**：移除下游反馈或完整 Swarm 轨迹，检验协同特权信息的必要性。

---

# 八、实验设计

## 8.1 Benchmark

### ClawArena-Team

ClawArena-Team 直接评估主 Agent 对 Sub-agent 的创建、委派、异步结果管理、工具权限和最小权限控制，包含 41 个多轮场景、258 个评估轮次和 72 个 staged updates [12]。该 Benchmark 适合验证：

- Role 与 Handoff 内化；
- Agent 创建和跳过；
- Workspace 权限；
- 动态工作流；
- Token 成本与管理质量之间的关系。

### MASBENCH

MASBENCH 沿以下五个维度控制任务结构 [13]：

- Depth；
- Horizon；
- Breadth；
- Parallel；
- Robustness。

它适合研究：

- 哪类任务真正需要多 Agent；
- Folded 模式在何种任务结构上有效；
- 何时必须 Unfold；
- Role 与 Edge 内化对不同任务结构的贡献。

### EdgeBench

EdgeBench 包含 134 个超长程真实环境任务，每个任务支持至少 12 小时连续 Agent 运行，并覆盖科学研究、软件工程、组合优化、知识工作、形式化数学和交互游戏 [14]。

它适合研究长期 Token Scaling：

$$
S(B)
=
\frac{S_{\max}}
{1+(B_{\mathrm{mid}}/B)^\beta},
$$

其中 $B$ 是累计推理 Token，而非仅使用环境交互时间。

理想结果是：

$$
S_{\max}^{\mathrm{Fold}}
\approx
S_{\max}^{\mathrm{Full}},
$$

同时：

$$
B_{\mathrm{mid}}^{\mathrm{Fold}}
<
B_{\mathrm{mid}}^{\mathrm{Full}}.
$$

即 SwarmFold 保持完整 Swarm 的能力上限，但使用更少 Token 达到相同水平。

## 8.2 Baseline

建议比较：

1. Single Agent；
2. Full Swarm；
3. Full Swarm + 外部 Swarm Skills；
4. SkillReducer + Swarm Skills；
5. MOC 消息压缩；
6. 各 Agent 独立使用 Skill-SD 或 OPID；
7. MAS-to-Single-Agent Skill Distillation；
8. AgentArk；
9. SwarmFold Role-only；
10. SwarmFold Edge-only；
11. SwarmFold Role–Edge；
12. SwarmFold 去除 Retirement Test。

## 8.3 与 SEAGym 对齐的自演化评测

参考 SEAGym [11]，评估过程应分别记录：

- 更新任务上的 Training 表现；
- Frozen update-validation；
- Held-out ID Transfer；
- OOD Transfer；
- Replay / Backward Retention；
- 每个 Snapshot 的 Token 与时间成本；
- 中间 Snapshot 崩溃；
- Folded 到 Unfolded 的恢复轨迹。

---

# 九、评价指标

## 9.1 任务能力

- **Task Success**；
- **ID Performance**；
- **OOD Performance**；
- **Backward Retention**；
- **Unfold Recovery Rate**；
- **Verifier Acceptance Precision**；
- **Failure Detection Recall**。

## 9.2 Token 效率

分别报告：

- Skill Token；
- Role Instruction Token；
- Edge/Handoff Token；
- Reasoning Token；
- Aggregation Token；
- Environment Observation Token；
- Total Logical Token；
- Cached 与 Non-cached Token；
- Agent 调用数；
- Wall-clock Time。

定义 Token Utility Efficiency：

$$
\mathrm{TUE}
=
\frac{\text{Task Utility}}
{\text{Total Tokens}/10{,}000}.
$$

定义协同冗余率：

$$
\mathrm{DCR}
=
\frac{
T_{\mathrm{duplicated\ skill}}
+
T_{\mathrm{duplicated\ message}}
}{
T_{\mathrm{total}}
}.
$$

## 9.3 内化质量

- **Skill Retirement Rate**；
- **Handoff Retirement Rate**；
- **Agent Folding Rate**；
- **Adapter Dependency**；
- **Dynamic Evidence Dependency**；
- **False Retirement Rate**；
- **Recovery Latency**。

## 9.4 长期经济性

设 OPSD 训练成本为 $C_{\mathrm{train}}(k)$，每次推理减少的 Token 为：

$$
\Delta T(k)
=
T_{\mathrm{unfolded}}(k)
-
T_{\mathrm{folded}}(k).
$$

Skill $k$ 的盈亏平衡调用次数为：

$$
N_{\mathrm{break-even}}(k)
=
\frac{C_{\mathrm{train}}(k)}
{\Delta T(k)}.
$$

只有预计复用次数超过 $N_{\mathrm{break-even}}$ 的 Skill，才具有经济上的参数内化价值。

---

# 十、关键消融实验

1. **Role-only vs Edge-only vs Role–Edge**  
   判断主要 Token 节省来自角色规则还是交接协议。

2. **无 Fold Score**  
   将所有 Skill 统一内化，检验选择机制的重要性。

3. **无 Dynamic Payload 分离**  
   检查是否出现错误记忆当前任务事实和 OOD 退化。

4. **无 Downstream Feedback**  
   检验 Tester/Reviewer 反馈对协同内化的贡献。

5. **无 Outcome Prediction Gate**  
   检验结果预测误差对 Edge Token 定位的作用。

6. **自然语言 Handoff vs Structured Payload**  
   测量消息压缩与协议内化各自的贡献。

7. **不可 Unfold**  
   检验单向折叠在 OOD 或失败任务中的风险。

8. **无 Retirement Test**  
   检验只凭训练后分数判断“内化成功”会产生多少错误退役。

---

# 十一、预期贡献

1. **问题定义**  
   提出在保留多 Agent 结构的前提下，选择性内化稳定协同知识并验证显式 Token 退役的问题。

2. **知识分解**  
   将 Swarm 轨迹区分为 Role Skill、Handoff Skill、Orchestration Skill 与 Dynamic Payload。

3. **Role–Edge OPSD**  
   分别将 Agent 节点内部能力和 Agent 边上的交接协议内化至角色特定与关系特定参数模块。

4. **可逆 Fold/Unfold 推理**  
   使系统在熟悉任务上低成本运行，并在新颖、高风险或失败场景中恢复完整 Swarm。

5. **Retirement-Verified Internalization**  
   通过逐步移除外部 Skill、自然语言消息和低价值 Agent，严格验证实际 Token 节省。

6. **Token Scaling 评测**  
   在相同总 Token 预算下比较 Single Agent、Full Swarm、消息压缩、外部 Skill 与参数内化路线。

---

# 十二、主要风险与边界

## 12.1 系统组合而非核心算法

最强质疑可能是 SwarmFold 只是 Skill 提取、OPSD、消息压缩和动态路由的组合。因此方法主张需要集中在：

- Role/Edge/Dynamic Payload 的结构化分解；
- Edge-conditioned OPSD；
- Retirement Test；
- 可逆 Fold/Unfold；
- 在匹配 Token 预算下的系统性验证。

## 12.2 OPSD 训练成本

参数更新可能比外部 Skill 更昂贵。必须报告 Break-even 调用次数，并避免对低频 Skill 训练。

## 12.3 动态环境变化

过时的内化协议可能导致隐蔽回退。需要版本化 Adapter、漂移检测、周期回放和可回滚更新。

## 12.4 用户信息泄漏

用户偏好和私有约束不得进入共享 Adapter。用户特定知识应保持外部或使用独立私有参数模块。

## 12.5 Edge 参数数量

为每个 Agent 实例建立独立 Edge Adapter 会导致组合爆炸。应按角色关系或 Handoff 类型共享参数。

---

# 十三、推荐的最小实现路线

## 阶段 1：Handoff-only OPSD

只研究以下链路：

```text
Full Natural-Language Handoff
        ↓
Extract Handoff Skill + Dynamic Payload
        ↓
Edge-conditioned OPSD
        ↓
Structured Payload at Inference
        ↓
Communication Retirement Test
```

首期只使用三个固定角色：

```text
Planner → Executor → Verifier
```

重点回答：

- Handoff Skill 能否被参数化；
- 自然语言交接能否退役；
- 下游结果反馈能否改善 Edge OPSD；
- OOD 时是否可以恢复完整消息。

## 阶段 2：Role–Edge 联合内化

加入 Role Adapter，并比较 Role-only、Edge-only 和联合训练。

## 阶段 3：动态 Agent Folding

在 Retirement Test 成功后，允许条件性跳过低价值 Agent。

## 阶段 4：长时程 EdgeBench

研究外部 Skill 与通信 Token 随时间累积的成本，以及 SwarmFold 的长期 Break-even Point。

---

# 参考文献

[1] Tran, D., & Kiela, D. **Single-Agent LLMs Outperform Multi-Agent Systems on Multi-Hop Reasoning Under Equal Thinking Token Budgets.** arXiv:2604.02460, 2026.  
<https://arxiv.org/abs/2604.02460>

[2] Wunderlich, F. V., et al. **Multi-Agent Reasoning Improves Compute Efficiency: Pareto-Optimal Test-Time Scaling.** arXiv:2605.01566, 2026.  
<https://arxiv.org/abs/2605.01566>

[3] Hajimiri, S., et al. **Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents.** arXiv:2606.15017, 2026.  
<https://arxiv.org/abs/2606.15017>

[4] Gao, Y., et al. **SkillReducer: Optimizing LLM Agent Skills for Token Efficiency.** arXiv:2603.29919, 2026.  
<https://arxiv.org/abs/2603.29919>

[5] Guan, Y., et al. **MOC: Multi-Order Communication in LLM-based Multi-Agent Systems.** arXiv:2606.02359, 2026.  
<https://arxiv.org/abs/2606.02359>

[6] Zhang, X., et al. **Swarm Skills: A Portable, Self-Evolving Multi-Agent System Specification for Coordination Engineering.** arXiv:2605.10052, 2026.  
<https://arxiv.org/abs/2605.10052>

[7] Wang, H., et al. **Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents.** arXiv:2604.10674, 2026.  
<https://arxiv.org/abs/2604.10674>

[8] Yang, S., et al. **OPID: On-Policy Skill Distillation for Agentic Reinforcement Learning.** arXiv:2606.26790, 2026.  
<https://arxiv.org/abs/2606.26790>

[9] Luo, Y., et al. **AgentArk: Distilling Multi-Agent Intelligence into a Single LLM Agent.** arXiv:2602.03955, 2026.  
<https://arxiv.org/abs/2602.03955>

[10] Xu, B., et al. **From Multi-Agent to Single-Agent: When Is Skill Distillation Beneficial?** arXiv:2604.01608, 2026.  
<https://arxiv.org/abs/2604.01608>

[11] Zheng, C., et al. **SEAGym: An Evaluation Environment for Self-Evolving LLM Agents.** arXiv:2606.17546, 2026.  
<https://arxiv.org/abs/2606.17546>

[12] Xiong, K., et al. **ClawArena-Team: Benchmarking Subagent Orchestration and Dynamic Workflows in Language-Model Agents.** arXiv:2606.31174, 2026.  
<https://arxiv.org/abs/2606.31174>

[13] Ke, Z., et al. **MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks.** arXiv:2601.14652, 2026.  
<https://arxiv.org/abs/2601.14652>

[14] Zhu, D., et al. **EdgeBench: Unveiling Scaling Laws of Learning from Real-World Environments.** arXiv:2607.05155, 2026.  
<https://arxiv.org/abs/2607.05155>
