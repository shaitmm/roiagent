# 推理集群测算智能体 · 系统架构（目标架构）

> 

本文描述 `Code/` 这套推理集群测算智能体的分层结构、各层职责、接口契约与数据流。前端对话层用 **Claude 做自然语言理解**，把 agent 人机交互生成的需求转换成结构化需求单；
测算与组网设计全部下发到 `http://172.28.14.50:8086/`（以下简称“站点”）。

## 0. 后端地址：`http://172.28.14.50:8086/`

设计成可配置模式，默认使用上述地址。

**这是本 agent 唯一的业务后端。** 实测数据、仿真缓存、组网与收益的原始素材全部来自后端。下文所有接口路径都是这个基地址下的相对路径。

按「测算智能体决策流程」图，后端能力被封装为两个 MCP 服务，外加一条保留的 HTTP 实测通道：

| 通道                 | 协议                           | 服务/端点                                                                        | 承载模块              | 工具数  |
| ------------------ | ---------------------------- | ---------------------------------------------------------------------------- | ----------------- | ---- |
| 推理实测数据             | HTTP（RSC 解析）                 | 站点 `GET /infer`                                                              | 推理实测数据            | 1 端点 |
| 推理性能仿真             | MCP（stdio 或 Streamable HTTP） | `sim-mcp` → 包装站点 `/api/sim/*`                                                | 推理性能仿真            | 12   |
| 集群设计 / 成本功耗 / 收益回本 | MCP（stdio 或 Streamable HTTP） | `design-mcp` → `compute_*` / `fabric_*` / `roi_*` / `design_*` / `catalog_*` | 集群设计与成本功耗、收益与回本测算 | 21   |
| 本地静态目录             | 文件                           | `roi_agent/data/{gpus,models,site}.json`                                     | 型号/硬件价格与机房口径（非计算） | —    |

**配置点**：

| 位置                                         | 用途             | 说明                                                                       |
| ------------------------------------------ | -------------- | ------------------------------------------------------------------------ |
| `roi_agent/site.py::DEFAULT_BASE`          | 默认基地址          | `http://172.28.14.50:8086`                                               |
| CLI `--site-url http://host:port`          | 单次运行覆盖         | 逐次生效                                                                     |
| `POST /api/agent/estimate` 的 `site_url` 字段 | 单次请求覆盖         | 逐请求下传，不写全局状态                                                             |
| GUI「配置 → 后端站点 → 检测并应用」                     | 运行期切换          | 先探活，成功才切换并持久化到 `~/.roi_agent/config.json`                                |
| `DESIGN_MCP_URL` / `SIM_MCP_URL`           | MCP HTTP 传输地址  | 设了即走 Streamable HTTP；指向后端（8086）已运行的 design/sim MCP 端点（路径以部署为准） |
| `DESIGN_MCP_CMD` / `SIM_MCP_CMD`           | MCP stdio 启动命令 | stdio 形态本地拉起时用；默认向上查找 `Backend/infra-recipes/services/{design,sim}-mcp/dist/index.js`   |
| `INFRA_SITE_URL`                           | MCP 子进程站点地址    | 等于当前 `site_url`；站点热切换时重启子进程                                              |
| `ROI_REPORTS_DIR`                          | 历史报告目录         | 默认 `~/.roi_agent/reports`                                                |

**MCP 调用边界（硬约束）**：MCP 原生工具**不直接暴露给 Claude**。Claude 只看到门面层的 11 个 function calling 工具；MCP 仅作为底层数据源，否则模型可绕过严格数据门（缺并发档即中断）、`submit_sim_job` 的 confirm 门槛、两段式输出等护栏。二期新能力（`design_save`、`roi_solve` 等）也以「新增门面工具」接入。

**三个容易踩的坑**：

1. `/infer` 不是 JSON 接口，返回 HTML，需从 RSC payload 中抽数据。
2. 基地址不要写成 `.../infer`——代码里会再拼相对路径。
3. 站点或 MCP 不可达时，结果状态为 `site_error` / `CALC_BACKEND` 并回传地址；**不会静默退回任何本地估算**。

---

## 0.1 决策流程总览（对应架构图）

架构图标题「推理集群测算智能体决策流程 · 目标架构」。整张图由五个层次构成：

```mermaid
flowchart TB
    subgraph IN["输入（两条业务场景）"]
        A1["已有集群评估<br/>目标模型与业务负载 · 现有集群配置 · 性能要求"]
        A2["新建集群选型<br/>目标模型与业务负载 · 性能要求 · 预算与机房约束"]
    end

    subgraph AGENT["测算智能体 Orchestrator"]
        direction LR
        S1["① 提取需求与约束"] --> S2["② 校验模型、芯片与框架兼容性"] --> S3["③ 生成候选并编排工具"] --> S4["④ 迭代方案并排序"]
    end

    IN --> AGENT

    subgraph MOD["四模块"]
        direction LR
        M1["推理实测数据<br/>按模型/硬件/框架/负载检索<br/>提供吞吐、延迟与缓存基线"]
        M2["推理性能仿真<br/>扫描上下文、并发与部署配比<br/>估算达标吞吐、延迟与卡数"]
        M3["集群设计与成本功耗<br/>规划计算、网络与存储<br/>输出拓扑、设备清单、成本与功耗"]
        M4["收益与回本测算<br/>结合达标产能、需求与价格<br/>测算单位成本、现金流与回本"]
    end

    AGENT <-->|"查询可比实测"| M1
    AGENT <-->|"补齐未测工况"| M2
    AGENT <-->|"生成并校核配置"| M3
    AGENT <-->|"传入达标产能"| M4

    M1 -->|"同工况实测校准仿真"| M2
    M2 -->|"卡数与带宽需求"| M3
    M3 -->|"建设投资与功耗"| M4
    M3 -->|"实际拓扑、有效带宽与存储性能约束返回复算"| M2

    subgraph OUT["汇总与闭环"]
        direction LR
        O1["推荐方案与备选<br/>集群规模与组网、推理框架、模型性能、成本功耗与回本区间"]
        O2["待验证与复测<br/>证据置信度、关键假设、PoC 验证项"]
    end
    AGENT -->|"汇总结果并推荐"| OUT
    O2 -.->|"PoC 与上线数据回流，更新实测基线与仿真参数（◇ 未实现）"| M1
```

### 0.1.1 测算智能体四步（L1–L3 的对外职责）

| 步骤              | 做什么                                              | 关键实现点                                                                                               |
| --------------- | ------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| ① 提取需求与约束       | 意图分类（已有集群评估 / 新建集群选型）、槽位抽取、缺失项追问、单位归一            | L1 Claude NLU + L2 `Requirement` 契约；`missing()` 非空即追问；业务量三选一（并发 / 目标输出 tok/s / QPS）                 |
| ② 校验模型、芯片与框架兼容性 | 型号在目录与站点数据中的可用性、硬件锁定、兼容性预检（compat）、框架支持          | 精确型号优先，同代系逐试并告警；用户指定硬件为最高优先级；缺数据报 `NO_HARDWARE_DATA`，不静默换型号                                         |
| ③ 生成候选并编排工具     | 型号×硬件网格并行探测；调实测/仿真缓存；生成候选并下发设计/ROI 计算            | 实测走 `GET /infer`；缓存走 `sim_lookup`；未测工况走 `sim_submit`（须 confirm）；设计走 design-mcp；返复算走 fit（Python 适配层） |
| ④ 迭代方案并排序       | 预算/功耗撞墙缩容返算（最多 4 轮）；约束校核；分组排序；产出备选与被排除项；硬冲突给放宽路径 | 指纹去重防震荡；SLA 达标 ∧ 产能达标 ∧ 无未决违约 优先，再按产能覆盖度、单位成本、回本周期                                                  |

### 0.1.2 四模块与分层/服务的映射

| 架构图模块     | 分层（§2）  | 目标服务（§0）          | 关键调用（目标态）                                                                                                            | 现状                                            |
| --------- | ------- | ----------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 推理实测数据    | L4 数据接入 | HTTP `GET /infer` | RSC 解析曲线与点数据、模型价表；工况匹配窗口 0.5x~2x                                                                                     | ✅ v2.11.0 已走 HTTP                             |
| 推理性能仿真    | L4 数据接入 | `sim-mcp`         | `sim_capabilities` / `sim_lookup` / `sim_submit` / `sim_job_get` / `sim_wait_job` / `sim_job_result` / `sim_results` | ◐ v2.11.0 直连 `/api/sim/*`；目标改为 sim-mcp        |
| 集群设计与成本功耗 | L5 计算层  | `design-mcp`      | `compute_rack_summary` + `compute_plan_fabric` + `fabric_generate(_all)` + 适配层（checks/deltas/BOM 计价/CapEx）           | ◐ v2.11.0 走 Node 桥；目标改 design-mcp + Python 适配 |
| 收益与回本测算   | L5 计算层  | `design-mcp`      | `roi_compute` + 适配层（opex 分项、现金口径）                                                                                    | ◐ v2.11.0 走 Node 桥；目标改 design-mcp             |

### 0.1.3 回环与数据流（图中的五条连线）

| 连线                            | 语义                        | 实现承载                                                                 |
| ----------------------------- | ------------------------- | -------------------------------------------------------------------- |
| 实测 → 仿真「同工况实测校准仿真」            | 同工况已有实测点则不再仿真；仿真仅补未测工况    | `planner` 先查 `GET /infer`，再查 `sim_lookup`；严格数据门只取请求并发档               |
| 仿真 → 设计「卡数与带宽需求」              | 性能点折算出的卡数、组网需求作为设计输入      | `ArchitectAgent.build` / `compute_plan_fabric(selection)` 的入参由规划结果拼装 |
| 设计 → ROI「建设投资与功耗」             | CapEx、机房功耗汇总进入收益模型        | `roi_compute(state)` 的 state 由设计输出构造（Adapt layer）                    |
| 设计 → 仿真「实际拓扑、有效带宽与存储性能约束返回复算」 | 设计产出反查性能与约束，不满足触发返复算      | 带宽校核已进 `deltas`（阻断 + 放宽路径）；**不触发缩容返算**、存储无校核（§9）                     |
| ROI → 排序「传入达标产能」              | 达标产能与成本/回本一起进入候选排序        | `planner` 排序：SLA∧产能∧无违约 分组 → 产能覆盖度 → 单位成本 → 回本周期                     |
| 待验证与复测 → 实测「PoC 数据回流」         | 上线数据更新实测基线与仿真参数，标记受影响历史方案 | **◇ 未实现**：无回写通道、无版本记录（§9）                                            |

### 0.1.4 Agent 总体架构（3 个业务 Agent + 平台 Agent 汇总）

整体 Agent 分如下三个模块，由平台 Agent 调度并统一汇总：

1. **成本测算 Agent**（`agents/cost.py`）
   - 分析需求是已有集群还是新集群；
   - 根据交互提取用户的性能、平台、成本需求；
   - 根据用户需求调用后端平台的实测数据或仿真（核验是否支持仿真，如果支持则进行仿真测算）功能评估客户需求需要的算力、存储、网络规模；
   - 根据系统架构设计 Agent 设计的完整算力、存储、网络测算满足用户需求的 ROI；
   - 不做任何本地测算，所有测算通过调用后端 design-mcp / sim-mcp 服务实现。测算过程如果有数据缺失，第一时间通过对话交互要求用户输入，同时给出相应的可行选择（`need_input` + 中文问句 + 选项）。
   - 如果无仿真数据则查询是否存在相应测试报告；如果无结果，或记录中的仿真失败次数大于 3（建议用户先手工解决仿真失败问题，避免直接重启仿真），则通知用户，根据用户反馈决定是否继续。
2. **系统架构设计 Agent**（`agents/architect.py`）
   - 根据成本测算 Agent 获得的算力、存储、网络规模，调用集群设计模块（`design-mcp`：`compute_rack_summary` / `compute_plan_fabric` / `fabric_generate_all`）生成相应的基础架构；
   - 网络架构设计根据服务器数量参考多轨、多平面、CLOS 架构设计思路。所有设计都通过调用后端 design-mcp 服务实现。
3. **仿真任务 Agent**
   - 调用仿真模块（`sim-mcp`：`sim_capabilities` → `sim_lookup` → `sim_submit` → `sim_job_result`），具体负责 M 种模型在 N 种卡上的仿真任务下发；
   - 通过调用后端 sim-mcp 服务实现；如果下发的仿真任务失败，则终止仿真任务并更新仿真失败次数加一（记入任务记录）。

| Agent        | 职责                                  | 实现位置                         | 现状                                                                                        |
| ------------ | ----------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------- |
| 成本测算 Agent   | 判场景 → 提需求 → 实测/仿真评估算力、存储、网络规模 → ROI | `agents/cost.py`             | ✅（目标态调用 design-mcp 的 `roi_compute`）                                                       |
| 系统架构设计 Agent | 按规模生成基础架构；多轨/多平面/CLOS 组网与 BOM       | `agents/architect.py`        | ✅（目标态调用 design-mcp 的 `compute_*` / `fabric_*`）                                            |
| 仿真任务 Agent   | M 模型 × N 卡仿真下发、失败计数、失败次数 > 3 提示人工介入 | `sim_client.py` + `tools.py`（批量编排落地后拆出 `agents/sim.py`） | ◐ 工具化能力（`sim_capabilities` / `sim_lookup` / `submit_sim_job` / `sim_job`）；**M×N 批量编排未实现** |
| 平台 Agent     | 调度三角色、返复算护栏、统一口径汇总候选方案              | `agents/platform.py`         | ✅                                                                                         |

3 个 Agent 的结果汇总后，由平台 Agent 统一汇总输出。需求数据缺失时，agent 第一时间通过对话追问，不猜测、不编造。

---

## 1. 设计原则

**agent 只负责测算需求翻译和编排，严禁实际计算。** 卡数、吞吐、延迟来自站点的实测库与仿真缓存（实测走 HTTP，仿真走 sim-mcp）；组网、成本、功耗、回本来自确定性计算模块（design-mcp，引擎与站点同源）。agent 的活儿是：听懂需求 → 校验完整性 → 拼候选 → 调对接口 → 排好序 → 说清不确定的地方。

三条硬边界，来自约束文档（`inference_cluster_agent_constraints.md`）与踩坑经验：

- **禁止模拟前端点击。** `/infer`、`/hld`、`/roi` 是页面不是接口；核心测算只能走结构化接口（`GET /infer` 的 RSC 数据）或 MCP 工具。`backend=web`（CDP 操作页面）已整体移除。
- **缺数据不许编。** 站点没有的工况要么标“缺失”（进 `need_input` 的 options 让用户选），要么进“待验证与复测”，不做静默插值。
- **改动要显式。** 型号被替换、并发档位不匹配、卡数是外推上界，全部写进报告正文，不藏在 JSON 里。

## 2. 分层架构

```
┌──────────────────────────────────────────────────────────────────────┐
│ L1 对话层（Web 控制台 / CLI / Claude 工具编排）                        │
│   职责：意图提取及分类（已有集群评估 / 新建集群选型）、槽位抽取、          │
│         缺失项追问、报告转述与呈现                                     │
└───────────────────────────────┬──────────────────────────────────────┘
                                │ Requirement JSON（§3 契约）
┌───────────────────────────────▼──────────────────────────────────────┐
│ L2 契约层   roi_agent/contracts.py                                    │
│   职责：字段校验、missing() 判定、单位归一；拒绝非法组合                │
└───────────────────────────────┬──────────────────────────────────────┘
┌───────────────────────────────▼──────────────────────────────────────┐
│ L3 编排层（测算智能体）                                                │
│   orchestrator.py / planner.py / guard.py / state.py                 │
│   agents/ — platform / cost / architect / sim(工具化)                 │
│   职责：①提取需求与约束 ②兼容性校验 ③生成候选并编排工具 ④迭代方案并排序 │
│         口径统一（§6）、返复算、报告拼装                                │
└──────┬──────────────────────────────┬───────────────┬───────────────┘
       │ HTTP（实测）                  │ MCP           │ MCP
┌──────▼──────────────┐  ┌────────────▼───┐  ┌────────▼────────────────┐
│ L4 数据接入层        │  │ L4' sim-mcp    │  │ L5 design-mcp           │
│  site.py (/infer)   │  │ sim_* (12)     │  │ compute/fabric/roi/     │
│  catalog.py 本地目录 │  │ 仿真缓存与作业  │  │ design/catalog (21)     │
└──────┬──────────────┘  └────────┬───────┘  │ 确定性计算：             │
       │                          │          │ 集群设计·成本功耗·收益回本 │
       │                          │          └────────┬────────────────┘
       │ HTTP                     │ MCP               │ MCP
┌──────▼──────────────────────────▼───────────────────▼────────────────┐
│ L6 站点后端  http://172.28.14.50:8086/                                │
│   /infer 实测库 · /api/sim/* 仿真缓存与作业 · /api/hld-history ·       │
│   /api/roi-history                                                     │
└──────────────────────────────────────────────────────────────────────┘
```

对应架构图（`agentarch.png`）的四模块：**推理实测数据（L4 `site.py`）/ 推理性能仿真（L4' `sim-mcp`）/ 集群设计与成本功耗（L5 `design-mcp` compute+fabric）/ 收益与回本测算（L5 `design-mcp` roi）**。L3 负责把四者串成一次决策并做闭环校验。

**L5 适配层**（`backend_calc.py` 内，目标态）：design-mcp 不直接给的部分平移到 Python，不新增公式——`checks/deltas` 约束校核、BOM 按端口/光模块单价计价 + 安装费、`capex_cny` 合计、`topology` 文案、带宽校核、`fit` 缩容（~40 行）、`roi state` 构造与 `overview` 映射。

## 3. L1：Claude 前端契约

### 3.1 为什么把 NLU 放在前端

中文需求里真正难的是“听懂”。一句话可能同时含场景、机型、负载、SLA、预算、机房约束六类信息，还可能夹着“4 机 32 卡”“8k/512”“TTFT 小于 300ms”这类半结构化表达。把这一段交给 Claude，产出**固定的 Requirement 契约**，后链路就变成纯工程问题：契约校验、缺失追问、候选生成、接口编排、排序与报告渲染全部由确定性代码完成。Claude 不参与任何数值计算，只做转述。

### 3.2 输出契约（Claude 必须返回这个 JSON）

Claude 不直接对用户输出 JSON；它把槽位整理成 `requirement` 对象，作为 `validate_requirement` 工具的入参提交。字段与 `contracts.Requirement` 一一对应：

```json
{
  "scenario": "new_build | existing_cluster",
  "model_id": "GLM-5 | DeepSeek-V3 | ...",
  "hardware": "选填：锁定硬件型号（新建场景最高优先级）",
  "baseline_hardware": "选填：对比基线型号（不参与排序）",
  "isl": 8192,
  "osl": 1024,
  "concurrency": 64,
  "target_output_tps": 20000,
  "target_qps": null,
  "sla": {
    "ttft_p90_ms": 300,
    "tpot_ms": null,
    "interactivity_min_tps": null
  },
  "budget_cny": 8000000,
  "rack_kw_max": 60,
  "facility_kw_max": null,
  "electricity_cny_per_kwh": null,
  "utilization": 0.7,
  "unit_price_cny_per_mtok": null,
  "framework": "vllm | sglang | ...",
  "existing": {
    "hardware": "existing_cluster 必填",
    "chips": 64
  }
}
```

字段规则：

- **不要猜硬性 SLA。** 用户没说就留空，进 `missing` 追问，不填默认值。
- **场景判定看动词。** “现有/已有/存量/扩容评估” → `existing_cluster`；“新建/规划/选型/建设” → `new_build`。已有集群必须带 `existing.hardware` 与 `existing.chips`。
- **业务量三选一**：`concurrency` / `target_output_tps` / `target_qps` 至少一个；新建只给并发必须补目标吞吐或 TTFT+TPOT（Little 定律折算）。
- **型号照抄用户说法**，站点版本对齐由 L3 处理并在报告里告警。
- `baseline_hardware` 与 `hardware` 相同、或用于已有集群 → 契约非法。
- 历史版本 `custom_model`（“32B dense”结构兜底）**当前未实现**（§9）。

工具调用协议（现状 v2.11.0）：

1. `validate_requirement`：返回 `ok / need_input / invalid` + `missing` + 中文追问话术 + 归一化结果。**任何测算之前必须先调用**。
2. 校验 `ok=true` 后调 `estimate_cluster`（完整测算）或 `bom_topo`（组网拓扑 + BOM）。
3. 拿回结果只做**转述与解释**，不得改动任何数字，也不得替报告里的 ⚠️ 打圆场。

### 3.3 交互形态

两段式：先判完整性，再测算。

1. `missing` 为空 → 调 `estimate_cluster` / `bom_topo`；
2. `missing` 非空 → 回复追问（服务端 `_questions()` 内置中文问法，附可行选项如 `supported_hardware`、并发档位）；
3. 返回 `need_input` → Claude 必须把缺失原话与全部 `options` 转达用户并等待选择，**禁止自行降档、换数据或继续测算**；
4. 结果输出固定两段式：**测算数据**（Markdown 原样呈现，表格为主体，开头是「测算需求」表）＋ **文字总结**（100~250 字，只能引用报告数字）。

## 4. L2：契约层

`Requirement` 是整条链路的唯一真相。`missing()` 决定要不要追问，`to_dict()` 决定报告里“需求回显”长什么样（报告标题下的「测算需求」表），`from_dict()` 让前端传来的 JSON 和内部对象无差别。

- **子结构**：`SLA`（`ttft_p90_ms` / `tpot_ms` / `interactivity_min_tps`）、`ExistingCluster`（`hardware` / `chips`）。
- **单位归一**：ISL/OSL 为 token 数；吞吐为 token/s；QPS 为请求/s；预算为 CNY；功耗为 kW；电价为 CNY/kWh。
- **合法组合校验**：`scenario` 枚举值；`existing_cluster` 必须带 `existing{hardware,chips}`；`baseline_hardware ≠ hardware` 且仅 `new_build` 可用；数值非负；并发/吞吐/TPS 基线至少一个。
- **写回校验**：SharedState 字段级白名单（`state.py` `WRITE_RULES`），越权写入被拦截；每轮迭代带 `iteration_id` 快照。

## 5. L4：站点接口与时序

### 5.1 目标通道（MCP）

**sim-mcp（12 工具，包装站点 `/api/sim/*`）**：

| 工具                                                 | 用途                                                    | 关键约束                                                                                              |
| -------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `sim_health`                                       | 服务与 worker 状态                                         | 判“站点是否在线”，不做业务判断                                                                                  |
| `sim_capabilities`                                 | 能力矩阵（combos / workload_presets / concurrency_choices） | 含 `profile_id / fidelity / max_model_len / estimate_s_per_point`                                  |
| `sim_lookup`                                       | 查仿真缓存                                                 | `model`+`hardware` 必填；并发 1..12 个、每个 1..256；点状态 `cached/stale/in_progress/missing/failed/rejected` |
| `sim_submit`                                       | 下发仿真作业                                                | 单点 wall time 1300~2500 秒，**必须显式确认**才发；confirm 门槛在 agent 工具层                                       |
| `sim_jobs_list`                                    | 作业列表                                                  | `status/model/hardware/limit/cursor`                                                              |
| `sim_job_get` / `sim_wait_job`                     | 作业状态 / ≤60s 有界等待                                      | 返回 `points[].progress{ratio,eta_s,elapsed_s}`                                                     |
| `sim_job_result`                                   | 作业结果                                                  | `format=points\|curves`                                                                                    |
| `sim_results`                                      | 历史缓存点直查                                               | 带 `fidelity/assumptions`，二期可选                                                                     |
| `sim_cancel_job` / `sim_task_get` / `sim_task_log` | 取消 / 单点详情与日志                                          | 二期可选，用于失败排查                                                                                       |

**design-mcp（21 工具，5 组）**：

| 组          | 工具                                                                    | 用途                                               |
| ---------- | --------------------------------------------------------------------- | ------------------------------------------------ |
| catalog(3) | `catalog_list_gpus` / `catalog_get_gpu` / `catalog_get_cluster_setup` | GPU 目录（无价格/tdp）；基准测试命令 → POC 清单                  |
| compute(2) | `compute_rack_summary` / `compute_plan_fabric`                        | 机柜 U/kW 汇总；组网入参与 rack/totals                     |
| fabric(2)  | `fabric_generate` / `fabric_generate_all`                             | 多轨 / 多平面 / CLOS 拓扑与 BOM（`layers/bomRows/issues`） |
| roi(8)     | `roi_compute` / `roi_solve` / `roi_list/find/get/create/patch/delete` | 收益回本计算；反解单价/利用率；收益文档存站点                          |
| design(6)  | `design_list/find/get/patch/save/delete`                              | 设计方案存站点（`/api/hld-history`）                      |

**保留 HTTP**：`GET /infer`（实测曲线库，RSC 解析）——两个 MCP 都不覆盖实测库。

### 5.2 缓存缺失不自动下发

这是刻意设计：一次 20~40 分钟、占用对方算力，属于“用户点头才做”的动作。缓存缺失点只在报告里写“缺失 N 点”，并在 `need_input` 的 options 中给出“下发仿真补目标并发（需用户确认）”。若下发任务失败，仿真失败次数加一；累计大于 3 时提示用户先手工解决仿真失败问题，避免直接重启。

`sim_lookup` 新状态的处理口径（目标态）：仅 `cached` 进可用点；`stale` 视同不可用或降置信度；`failed` 把 `last_failure` 带进 options；`in_progress` 提示等待或稍后查询；`rejected` 提示换工况。

### 5.3 一次典型测算的时序

```
Claude ──requirement──▶ validate_requirement ──▶ estimate_cluster
                        │
                        ├─▶ GET /infer            取实测曲线（HTTP）
                        ├─▶ 型号×硬件网格并行探测（sim_capabilities）
                        │     └─▶ sim_lookup       每个组合查一次缓存
                        ├─▶ 兼容性预检（compat）
                        ├─▶ CostAgent.assess_scale（规模初估）
                        ├─▶ ArchitectAgent.build → design-mcp compute_rack_summary / compute_plan_fabric / fabric_*
                        ├─▶ CostAgent.roi        → design-mcp roi_compute
                        ├─▶ 护栏返复算           → 适配层 fit（预算/功耗缩容）
                        └─▶ 排序 + 渲染 Markdown（测算需求→结论→…→文字总结）
Claude ◀──report + markdown──┘（另可调 bom_topo 输出组网+BOM）
```

补未测工况（独立、需用户确认）：`sim_submit(confirm=true)` → `sim_job_get` / `sim_wait_job` 轮询 → `sim_job_result` 取逐点结果 → 该点进入后续 `sim_lookup` 的 `cached`。

## 6. L3：编排口径（踩过的坑都在这里）

**场景**：`existing_cluster` 时卡数取 `existing.chips` **固定不反推**，不算回本，只判产能达标/不足。**CapEx 口径**：报告将现有资产原值单列标注“已沉没、不计入回本”；单位成本沿用 `/roi` 页面口径（月度 TCO 含设备折旧）。

**并发选点**：新建场景给了并发时走**严格数据门**——只接受并发 **== 请求值** 的实测/仿真点；已有集群评估不走严格门（评估必须给出结论），取 **≥ 请求并发的最小点**，站点给不到才退到最高点，并显式标注 `conc_match` 与置信度。低并发点的单卡吞吐会被低估。

**型号匹配**：精确优先；站点没有就取同代系（`GLM-5.1/5.2/5.3` 同属 `GLM-5`）逐个试、命中即停，并在报告顶部 ⚠️ 说明实际用了哪个。同代系内部当前按名称长度排序（“按并发覆盖排序”待补）。

**外推识别（已有集群评估）**：性能点并发低于请求且 `conc × 2 < 请求并发` 时，卡数标注为“按 N 并发线性外推的上界”，置信度降到 0.6 并进 POC 清单；新建场景不再外推——缺该并发数据直接中断。

**用户指定硬件 = 最高优先级**：新建场景 `requirement.hardware` 指定型号时，候选池锁定为该型号，站点缺该型号数据时明确报 `NO_HARDWARE_DATA` 并提示“去掉指定改全网格”，绝不静默换型号；未指定时在全网格（目录∩站点数据）择优。报告「测算需求」表标注「硬件约束」行。

**并发与工况口径**：性能点并发 ≠ 需求并发时必须显式标注（`conc_match: below/above`）并下调置信度（measured 0.90 → 不匹配 0.75 → ≥2× 外推 0.6；simulated 0.60 → 0.50），报告 ⚠️ 与 POC 清单同步提示。仿真缓存查询按站点 `workload_presets` 就近吸附（如 8000/1000 → 8192/1024，标注 `query_workload` 与近似说明）。

**严格数据门**：新建场景给了并发时只接受该并发档的实测/仿真点，没有就返回 `need_input`：`code=CONCURRENCY_MISSING`（附 `available_concurrency`）或 `SIM_DATA_MISSING`，同时带 `missing_hardware` / `no_data_hardware` 与 `options`（① 改用站点已有并发档重算；② 下发仿真补目标并发，每个并发点约 20~40 分钟、需用户确认；③ 换有数据的型号/硬件/工况）。不外推、不插值、不借用其它并发点。

**对比基线**：`baseline_hardware` 指定参照型号，与主方案一并测算并在「对比基线」表逐项对照（卡数/单卡输出/产能/功耗/CapEx/OpEx/单位成本/回本），但**不参与推荐排序**、不进入备选；基线不可用时只在 ⚠️ 注明原因，不阻断主方案。

**排序**：先按（SLA 达标 ∧ 产能达标 ∧ 无未决违约）分组，再按产能覆盖度、单位成本、回本周期。产能不足目标三成的方案不进备选位（记 rejected）；全部不达标时给产能最接近的一条并置 `degraded=true`。

**返复算（预算/功耗撞墙）**：`fit_chips()`（适配层，读 design 的 capex/power）先按预算缩容、再按机房功耗上限缩容，卡数向上对齐 TP 组与整机；随后重跑设计/成本/收益，最多 `max_iterations`（默认 4）轮。轨迹进 `report.iterations`，报告「返复算轨迹」表直接展示。轮次预算按单个候选方案计。指纹重复或连续两轮产能改善 ≤2% 即停止。

**带宽校核**：机间有效带宽已进约束校核（`deltas` 含阈值与放宽选项），超限阻断该候选并给出放宽路径；但**不触发缩容返算**，存储侧无校核（§9）。

**硬冲突给放宽路径**：目标产能达不到时输出「约束冲突与放宽路径」表（差多少卡、差多少钱、可选路径）。

**MCP 适配口径**：`normalize_lookup` 适配新状态；`roi_compute.overview` 缺 6 项 opex 分项、`opexMonthly` 与现金口径差 `rentCash`、`unitCostPerMTok` 取整 2 位；`fabric_*` 不返回 SVG，`switches/cables.by_speed/leaf_hosts` 由 layers+devices 推导。

## 7. 输出契约

一次 `ok` 的响应同时给两份东西：

- `report`（JSON）：`requirement / perf / design / econ / recommendation / alternatives / rejected / provenance / poc_checklist / assumptions / gap / iterations / guard / site`，可复算、可归档、可 diff；
- `markdown`（人话，**表格为主体**）：测算需求 → 结论 → ⚠️ 提示 → 方案 → 性能备注 → 约束校核 → 返复算轨迹 → 约束冲突与放宽路径（有缺口才出现）→ 备选方案 → 被排除的型号 → Agent 分工 → 数据来源 → 待验证与复测 → 关键假设 → **文字总结**。

置信度按来源给：`measured` 0.90（工况模糊 0.75）、`simulated` 0.60、`computed` 0.50、`assumed` 0.50。未实测环节必须落进“待验证与复测”。

状态码：`ok` / `need_input` / `site_error` / `error`（细分 code：`contract` / `CALC_BACKEND` / `UNKNOWN_HARDWARE` / `NO_MODEL` / `NO_FEASIBLE` / `NO_HARDWARE_DATA` / `CONCURRENCY_MISSING` / `SIM_DATA_MISSING`）。无 `upstream_error` / `web_error`。

**门面工具（11 个，Claude 可见）**：`get_catalog / validate_requirement / estimate_cluster / bom_topo / site_health / sim_capabilities / sim_lookup / submit_sim_job / sim_job / list_reports / get_report`。

### 7.1 组网拓扑与 BOM（`bom_topo`）

- 由系统架构设计 Agent 调 design-mcp 生成：`fabric_generate_all` / `fabric_generate` 覆盖多轨（每 NIC 一轨）/ 多平面（独立冗余）/ 叶脊全互联 / 2·3 层 CLOS；BOM 设备选型（GPU/存储/管理/安全分区表 + 组网设备清单）与组网概览数字同站点 `/hld` 口径。
- 输出：topo 字符图 + 设备选型/BOM 表 + 冗余与可用性表 + 文字总结；「测算需求」表在标题下。
- 矢量拓扑图：design-mcp 当前不返回 SVG views（◇ 缺口，三选一：放弃内嵌 / 保留 `fabric_headless.mjs` 仅做 SVG / 向后端提需求加 views）。

### 7.2 报告导出与历史报告

- `GET /api/agent/reports/{id}/export?format=md|html|pdf`：md 附件 / HTML 独立单文件 / PDF（浏览器打印链路）。测算报告（`rp_`）与组网/BOM 文档（`tp_`）统一走该接口。
- 历史报告：每次测算/组网生成**新** `report_id`，服务进程内存 + 磁盘持久化（`~/.roi_agent/reports/*.json`，原子写、启动载入最近 200 份）；支持 `DELETE /api/agent/reports/{id}`、`POST /api/agent/reports/delete` 批量删除。
- 导出 HTML 头部含需求摘要条（模型 · ISL/OSL · 目标吞吐 · 预算 · 硬件×卡数），与正文「测算需求」表对应。

## 8. 部署形态

Docker 对外端口 8089。

- **单进程 Python 标准库实现**，零第三方 Python 依赖；后端（站点 + design-mcp + sim-mcp）已运行在 `http://172.28.14.50:8086/`，agent 经 HTTP 连接，无需本地 Node 环境；仅 stdio 形态（本地拉起 MCP 子进程）才需要 **Node.js ≥ 20** 与 MCP dist。
- 入口：`python3 -m roi_agent [estimate|chat|server|health|catalog]`；本地直跑默认 `0.0.0.0:8000`，未显式 `--port` 且被占用时顺延 10 个端口。
- **Docker 形态**：容器启动，对外暴露 8089 端口；适用多客户端共享、独立服务化部署。
- `static/index.html` 控制台：对话 + 工具事件 + 配置弹窗（后端站点 / 服务端口 / Claude settings.json 上传）+ 侧栏报告导出与历史报告；无模式下拉、无 backend 通道切换。
- 健康检查：`health` 输出 `mcp: {design:{ok,…}, sim:{ok,…}}` 与 `calc` 描述（MCP 措辞）；MCP 不可用时给 `CALC_BACKEND` 提示。

## 9. 现状与待补

| 项                                                     | 状态                                                                       |
| ----------------------------------------------------- | ------------------------------------------------------------------------ |
| 实测数据接入（`GET /infer` RSC）                              | ✅ 已通，目标态保留 HTTP                                                          |
| 仿真接入改为 sim-mcp                                        | ◐ 现直连 `/api/sim/*`；迁移阶段 2                                                |
| 设计/成本/ROI 改为 design-mcp                               | ◐ 现走 Node 桥（`_node/shim.mjs` 4 op）；迁移阶段 3，删 `_node/` 与 `ROI_BACKEND_SRC` |
| 三 Agent 拆分（成本/架构/平台汇总）                                | ✅ 已通；**仿真任务 Agent 仅工具化**（M×N 批量下发未做）                                     |
| 仿真失败计数 > 3 提示人工介入                                     | ◐ 判定与终止规则待接入 `sim_submit` 失败路径（迁移阶段 2 一并落）；失败次数以任务记录为准                               |
| 组网设计（多轨/多平面/CLOS）与 BOM                                | ✅ 已通；目标态改 `fabric_generate(_all)`；SVG 缺口待定                               |
| 报告导出（md/html/pdf）+ 历史报告持久化                            | ✅ 已通                                                                     |
| 未测工况自动补仿真                                             | **未做（刻意）**：缓存优先，下发需用户显式确认                                                |
| 部署配比扫描（PD 分离 / TP/PP/EP/DP）                           | 未做：固定 `tp=8`、`pp/ep/dp=1`                                                |
| 存储侧约束校核 / 带宽超限返算                                      | 未做：带宽已校核（阻断 + 放宽路径）但不返算；存储无校核                                            |
| 已有集群 CapEx=0 口径                                       | 未做：单位成本含设备折旧                                                             |
| 同代系型号“按并发覆盖排序”                                        | 未做：当前精确优先 + 名称长度排序                                                       |
| PoC / 上线数据回流（更新实测基线与仿真参数、标记受影响方案）                     | **未做**，无回写通道（§0.1.3 虚线）                                                  |
| `custom_model`（“32B dense”结构兜底）                       | 契约未实现                                                                    |
| opex 分项 breakdown / unitCost 取整 / zone 键名映射           | 迁移阶段 3 适配层处理（缺口 2、5、6）                                                   |
| `sim_lookup` 新状态（stale/in_progress/failed/rejected）语义 | 迁移阶段 2 处理                                                                |
| 自动化测试                                                 | 144 项离线全绿；新增 mcp client 单测、`normalize_lookup` 新状态测试、shim↔MCP 对拍          |

## 10. Docker 镜像与 docker-compose

部署独立的 Dockerfile，可在仓库根目录用 `docker-compose.yaml` 编排（仅 agent 容器）。后端（站点 + design-mcp + sim-mcp）已部署运行在 `http://172.28.14.50:8086/`，由后端侧维护，不在本仓库编排范围内：

- 运行方式：Docker 容器启动，对外暴露 8089 端口。
- 适用场景：多客户端共享、独立服务化部署。

### 10.1 服务编排（仅 agent）

```yaml
services:
  agent:
    build:
      context: ./Code
      dockerfile: Dockerfile
    ports: ["8089:8089"]
    environment:
      - DESIGN_MCP_URL=<后端 design-mcp 端点>
      - SIM_MCP_URL=<后端 sim-mcp 端点>
      - ROI_REPORTS_DIR=/data/reports
    volumes: ["roi-reports:/data/reports"]

volumes:
  roi-reports:
```

> 注：`DESIGN_MCP_URL` / `SIM_MCP_URL` 指向 8086 后端上已运行的 design/sim MCP 端点，具体路径以实际部署为准；agent 与 MCP 同机并走 stdio 形态时，改用 `DESIGN_MCP_CMD` / `SIM_MCP_CMD` 指定 dist 启动命令（需 Node.js ≥ 20）。`SUPABASE_URL` / `SUPABASE_PUBLISHABLE_KEY` 属 design-mcp 侧配置，随后端部署，不在 agent 侧配置。

### 10.2 环境变量（agent 侧）

| 变量 | 形态 | 说明 |
| --- | --- | --- |
| `DESIGN_MCP_URL` / `SIM_MCP_URL` | HTTP 传输 | 后端已运行的 design/sim MCP 端点（设了即走 Streamable HTTP） |
| `DESIGN_MCP_CMD` / `SIM_MCP_CMD` | stdio 传输 | 本地拉起 MCP 子进程时指定 `dist/index.js` 启动命令 |
| `INFRA_SITE_URL` | MCP 子进程 | 仅 stdio 形态：当前站点地址，热切换需重启子进程 |
| `ROI_REPORTS_DIR` | agent | 报告持久化目录 |

> 已删除项：`ROI_BACKEND_SRC`（design-mcp dist 内嵌站点 `src/lib`）。
