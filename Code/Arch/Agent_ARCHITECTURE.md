# 推理集群测算智能体 · 系统架构

> 更新：2026-12-16（基线 `Code/roi_agent` v2.11.0，144 项测试全绿）。旧版（描述 `cluster_agent` 与本地 `modules/design.py`、`econ.py` 的版本）见 `bak/ARCHITECTURE_20261215.md`。
>
> 本文描述 `Code/roi_agent` 这套推理集群测算智能体的分层结构、各层职责、接口契约与数据流。前端对话层用 **Claude 做自然语言理解与工具编排**；实测/仿真数据来自站点 `http://172.28.14.50:3000`，组网与收益计算由 agent 本地无头调用站点同源的确定性计算模块（Backend `lib/*.js`）完成——**Python 侧不再保留任何测算公式**。

## 0. 后端地址：`http://172.28.14.50:3000/`

**这是本 agent 唯一的业务后端。** 实测数据、仿真缓存、组网与收益页面的原始素材（计算源码）全部来自这台机器；agent 本地只保留机型目录（`roi_agent/data/*.json`，由 `scripts/sync_backend_data.py` 从 Backend yaml 生成）与计算桥。下文所有接口路径都是这个基地址下的相对路径。


Agent总体架构：

整体Agent分如下三个模块：
1. 成本测算Agent，具体功能如下：
	分析需求是已有集群还是新集群
	根据交互提取用户的性能，平台，成本需求		
	根据用户需求调用后端平台的实测数据或仿真（核验是否支持仿真，如果支持则进行仿真测算）功能评估客户需求需要的算力、存储、网络规模
	根据系统架构设计Agent设计的完整算力、存储、网络测算满足用户需求的ROI
  不做任何本地测算，所有测算依赖后端
  测算过程如果有数据缺失，第一时间通过对话交互要求用户输入，同时给出相应的可行选择。

2. 系统架构设计Agent，具体功能如下：
	根据成本测算Agent获得的算力、存储、网络规模，调用集群设计模块生成相应的基础架构
  网络架构设计根据服务器数量参考多轨、多平面、clos架构设计思路。

3. 仿真任务Agent
  调用仿真模块，具体负责M种模型在N种卡上的仿真任务下发。

3个Agent的结果汇总后，由平台Agent统一汇总输出。

**配置点**：

| 位置 | 用途 | 说明 |
| --- | --- | --- |
| `roi_agent/site.py::DEFAULT_BASE` | 默认基地址 | `http://172.28.14.50:3000` |
| CLI `--site-url http://host:port` | 单次运行覆盖 | `python3 -m roi_agent estimate --site-url ... "…"` |
| `POST /api/agent/estimate` 的 `site_url` 字段 | 单次请求覆盖 | 逐请求下传，不写全局状态 |
| GUI「配置 → 后端站点 → 检测并应用」 | 运行期切换 | `POST /api/agent/site {site_url}`：先探活（`/api/sim/health`），成功才切换并持久化到 `~/.roi_agent/config.json`，重启后恢复 |
| 数据目录 | `ROI_BACKEND_SRC`（Backend lib 路径）、`ROI_REPORTS_DIR`（历史报告目录） | 默认自动向上查找 `Backend/infra-recipes/src/lib`；报告默认 `~/.roi_agent/reports` |

**接口清单**：

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/sim/health` | 探活：服务、worker、profile 数、并发上限 |
| GET | `/infer` | 实测曲线库（返回 HTML，RSC payload 内嵌曲线/点数据） |
| POST | `/api/sim/lookup` | 查某 (模型, 硬件, ISL/OSL, 并行度, 并发) 的仿真缓存 |
| POST | `/api/sim/jobs` | 下发仿真作业（补未测工况，分钟级，需显式确认） |
| GET | `/api/sim/jobs/{id}` · `/result` | 作业状态 / 逐点结果 |
| `/hld`、`/roi` | 组网与收益页面 | **禁止抓取式调用**；组网/ROI 计算通过 Node 无头 import 其源码库（`lib/hld-calc.js`、`lib/roi-calc.js`、`lib/fabric/engine.js`）完成，与页面同口径、同单一真源 |

**三个容易踩的坑**（沿用）：

1. `/infer` 不是 OpenAI 兼容的 chat completions，`POST` 也只能拿回一张 200 的 HTML 页面。
2. 基地址不要写成 `http://172.28.14.50:3000/infer`——代码里会再拼相对路径。
3. 站点不在线或超时，结果状态是 `site_error` 并回传 `base_url`；**不会静默退回任何本地估算**。

## 0.1 Agent 总体架构（3 个业务 Agent + 平台 Agent 汇总）

| Agent | 职责 | 实现位置 | 现状 |
| --- | --- | --- | --- |
| 成本测算 Agent | 判定已有/新建 → 提取性能/平台/成本需求 → 调站点实测/仿真评估算力、存储、网络规模 → 基于完整架构测算 ROI。**不做任何本地测算** | `agents/cost.py`（assess_scale + roi，全部经 backend_calc） | ✅ |
| 系统架构设计 Agent | 按算力/存储/网络规模生成基础架构；网络按服务器数量参考**多轨 / 多平面 / CLOS** 设计 | `agents/architect.py`（build 完整设计、topo 组网+BOM）+ 无头 `lib/fabric/engine.js` | ✅ |
| 仿真任务 Agent（M 模型 × N 卡仿真下发） | 调用仿真模块，负责微调/补齐未测工况的仿真任务 | 现状为**工具化能力**：`sim_capabilities` / `sim_lookup` / `submit_sim_job`（confirm 门槛）/ `sim_job`；批量 M×N 编排**尚未实现**（见 §9 待补） | ◐ |
| 平台 Agent | 调度上述 Agent（含返复算/护栏），统一口径汇总候选方案 | `agents/platform.py` | ✅（仿真侧缺批量编排） |

需求数据缺失时，agent 第一时间通过对话追问（`need_input` + 中文问句 + 可行选项如 `supported_hardware`、并发档位），不猜测、不编造。

## 1. 设计原则

**agent 不做测算，只做翻译和编排。** 卡数、吞吐、延迟来自站点的实测库与仿真缓存；组网、成本、功耗、回本来自确定性计算模块（本地无头运行 Backend 源码）。agent 的活儿是：听懂需求 → 校验完整性 → 拼候选 → 调对接口 → 排好序 → 说清不确定的地方。

三条硬边界，来自约束文档（`inference_cluster_agent_constraints.md`）与踩坑经验：

- **禁止模拟前端点击。** `/infer`、`/hld`、`/roi` 是页面不是接口；核心测算只能走结构化接口（`GET /infer` 的 RSC 数据、`POST /api/sim/*`）或后端源码库的本地无头调用。`backend=web`（CDP 操作页面）已整体移除。
- **缺数据不许编。** 站点没有的工况要么标“缺失”、要么进“待验证与复测”，不做静默插值。
- **改动要显式。** 型号被替换、并发档位不匹配、卡数是外推上界，全部写进报告正文，不藏在 JSON 里。

## 2. 分层架构

```
┌──────────────────────────────────────────────────────────────────────┐
│ L1 对话层（Web 控制台 / CLI / Claude 工具编排）                        │
│   static/index.html ⇄ ChatAgent（Claude function calling：            │
│   validate_requirement → estimate_cluster / bom_topo → 转述报告）      │
│   职责：意图分类、槽位抽取、缺失项追问、报告呈现                       │
└───────────────────────────────┬──────────────────────────────────────┘
                                │ Requirement JSON（§3 契约）
┌───────────────────────────────▼──────────────────────────────────────┐
│ L2 契约层                                                            │
│   roi_agent/contracts.py — Requirement / SLA / ExistingCluster        │
│   职责：字段校验、missing() 判定、单位归一；拒绝非法组合                  │
└───────────────────────────────┬──────────────────────────────────────┘
┌───────────────────────────────▼──────────────────────────────────────┐
│ L3 编排层                                                            │
│   orchestrator.py  — Estimator（测算主流程 / 报告仓 / topo_for）      │
│   planner.py       — 型号×硬件网格探测、候选排序                       │
│   guard.py / state.py — 轮次/超时/指纹护栏、SharedState 白名单          │
│   agents/          — cost / architect / platform 三角色                │
│   职责：候选生成、口径统一（§6）、返复算、报告拼装                       │
└──────────────┬────────────────────────────────┬──────────────────────┘
               │ 取性能数据                      │ 算组网/ROI/BOM（无头）
┌──────────────▼───────────────┐   ┌────────────▼──────────────────────┐
│ L4 数据接入层                │   │ L5 计算层（后端源码，零公式）        │
│   site.py                    │   │  backend_calc.py → _node/shim.mjs  │
│   GET  /infer（RSC 解析）     │   │  op design/econ/fit（roi/hld-calc）│
│   POST /api/sim/lookup       │   │  _node/fabric_headless.mjs         │
│   GET  /api/sim/health       │   │  op topo（fabric/engine.js 无头）  │
│   catalog.py 机型目录         │   │  export.py 报告导出（md/html/pdf）  │
└──────────────┬───────────────┘   └───────────────────────────────────┘
               │ HTTP
┌──────────────▼───────────────────────────────────────────────────────┐
│ L6 站点后端  http://172.28.14.50:3000                                 │
│   /infer 实测库 · /api/sim/* 仿真缓存与作业 · lib/*.js 计算源码         │
└──────────────────────────────────────────────────────────────────────┘
```

对应架构图四模块：**推理实测数据检索（L4）/ 推理性能仿真（L4）/ 集群设计与成本功耗（L5：hld-calc + fabric engine）/ 收益与回本测算（L5：roi-calc）**；L3 把四者串成一次决策并做闭环校验。

## 3. L1：Claude 编排契约

### 3.1 为什么把 NLU 交给 Claude

中文需求里真正难的是“听懂”。一句话可能同时含场景、机型、负载、SLA、预算、机房约束六类信息，还可能夹着“4 机 32 卡”“8k/512”“TTFT 小于 300ms”这类半结构化表达。把这一段交给 Claude，产出**固定的 Requirement 契约**，后链路就变成纯工程问题。

### 3.2 工具调用协议（现状）

Claude 通过 function calling 与系统交互，不直接返回需求 JSON。协议固定为：

1. `validate_requirement`：把对话整理出的 `requirement` 放进工具入参；返回 `ok / need_input / invalid` + `missing` + 中文追问话术 + 归一化结果。**任何测算之前必须先调用**。
2. 校验 `ok=true` 后调 `estimate_cluster`（完整测算）或 `bom_topo`（组网拓扑 + BOM）。
3. 拿回结果只做**转述与解释**，不得改动任何数字，也不得替报告里的 ⚠️ 打圆场。

契约字段（`Requirement`，与工具 schema 一一对应）：`scenario / model_id / isl / osl / concurrency / target_output_tps / target_qps / sla{ttft_p90_ms, tpot_ms, interactivity_min_tps} / budget_cny / rack_kw_max / facility_kw_max / electricity_cny_per_kwh / utilization / unit_price_cny_per_mtok / framework / existing{hardware, chips}`。

规则：

- **不要猜硬性 SLA。** 用户没说就留空，进 `missing` 追问，不填默认值。
- **场景判定看动词。** “现有/已有/存量/扩容评估” → `existing_cluster`；“新建/规划/选型/建设” → `new_build`。已有集群必须带 `existing.hardware` 与 `existing.chips`。
- **业务量三选一**：并发、目标输出 tok/s、QPS，至少一个；新建只给并发必须补目标吞吐或 TTFT+TPOT（Little 定律折算）。
- **型号照抄用户说法**，站点版本对齐由 L3 处理并在报告里告警。
- 历史版本中的 `custom_model`（“32B dense”结构兜底）**当前未实现**（见 §9）。

### 3.3 交互形态

两段式：先判完整性，再测算。

1. `missing` 为空 → 调 `estimate_cluster` / `bom_topo`；
2. `missing` 非空 → 回复追问（服务端 `_questions()` 内置中文问法）；
3. 结果输出固定两段式：**测算数据**（markdown 原样呈现，Markdown 表格为主体，开头是「测算需求」表）＋ **文字总结**（100~250 字，只能引用报告数字）。

## 4. L2：契约层

`Requirement` 是整条链路的唯一真相。它的 `missing()` 决定要不要追问，`to_dict()` 决定报告里“需求回显”长什么样（报告标题下的「测算需求」表），`from_dict()` 让前端传来的 JSON 和内部对象无差别。

子结构：`SLA`（ttft_p90_ms / tpot_ms / interactivity_min_tps）、`ExistingCluster`（hardware / chips）。

## 5. L4：站点接口与时序

| 接口 | 用途 | 关键约束 |
| --- | --- | --- |
| `GET /infer` | 实测曲线库 | 返回 HTML，需从 RSC payload 抽 JSON（`\"` 反转义 + 花括号配平）；工况匹配窗口 0.5x~2x（模糊时置信度 0.75） |
| `POST /api/sim/lookup` | 查仿真缓存 | `model`+`hardware` 必填；`workload{isl,osl}`；`parallel{tp,pp,ep,dp}`；并发 1..12 个、每个 1..256 |
| `GET /api/sim/health` | 服务与 worker 状态 | 用来判“站点是否在线”，不做业务判断 |
| `POST /api/sim/jobs` | 下发仿真作业（补未测工况） | 单点 wall time 1300~2500 秒，**必须显式确认**才发 |

**缓存缺失不自动下发。** 这是刻意设计：一次 20~40 分钟、占用对方算力，属于“用户点头才做”的动作。缺失点只在报告里写“缺失 N 点”，让用户决定要不要补。（注：`inference_cluster_agent_spec.md` 旧版“自动补齐”要求已按本口径修订。）

一次典型测算的时序：

```
Claude ──requirement──▶ validate_requirement ──▶ estimate_cluster
                        │
                        ├─▶ GET /infer            取实测曲线
                        ├─▶ 型号×硬件网格并行探测
                        │     └─▶ POST /api/sim/lookup   每个组合查一次缓存
                        ├─▶ 兼容性预检（compat）
                        ├─▶ CostAgent.assess_scale（规模初估）
                        ├─▶ ArchitectAgent.build → backend_calc.design（hld-calc）
                        ├─▶ CostAgent.roi → backend_calc.econ（roi-calc）
                        ├─▶ 护栏返复算（backend op fit）
                        └─▶ 排序 + 渲染 Markdown（测算需求→结论→…→文字总结）
Claude ◀──report + markdown──┘（另可调 bom_topo 输出组网+BOM）
```

## 6. L3：编排口径（踩过的坑都在这里）

**场景**：`existing_cluster` 时卡数取 `existing.chips` **固定不反推**，不算回本，只判产能达标/不足。**CapEx 口径**：报告将现有资产原值单列标注“已沉没、不计入回本”；单位成本沿用 `/roi` 页面口径（月度 TCO 含设备折旧）。如需“CapEx=0”口径需改 `CostAgent.roi` 入参（见 §9）。

**并发选点（v2.11.0 起）**：新建场景给了并发时走**严格数据门**——只接受并发 **== 请求值** 的实测/仿真点（见下方 v2.11.0 条目），其它并发档一律不用；已有集群评估不走严格门（评估必须给出结论），取 **≥ 请求并发的最小点**，站点给不到才退到最高点，并按下一条口径显式标注 `conc_match` 与置信度。低并发点的单卡吞吐会被低估。

**型号匹配**：精确优先；站点没有就取同代系（`GLM-5.1/5.2/5.3` 同属 `GLM-5`）逐个试、命中即停，并在报告顶部 ⚠️ 说明实际用了哪个。同代系内部当前按名称长度排序（“按并发覆盖排序”待补）。

**外推识别（已有集群评估）**：性能点并发低于请求且 `conc × 2 < 请求并发` 时，卡数标注为“按 N 并发线性外推的上界”，置信度降到 0.6 并进 POC 清单；新建场景不再外推——缺该并发数据直接中断（v2.11.0 严格数据门）。

**用户指定硬件 = 最高优先级（v2.8.0）**：新建场景 `requirement.hardware` 指定型号时，候选池锁定为该型号（不再做其它型号对比），站点缺该型号数据时明确报 `NO_HARDWARE_DATA` 并提示“去掉指定改全网格”，绝不静默换型号；未指定时按下方排序在全网格（目录∩站点数据）择优。报告「测算需求」表会标注「硬件约束」行，⚠️ 提示注明未做全网格对比。

**并发与工况口径（v2.10.0）**：性能点并发 ≠ 需求并发时必须显式标注（`conc_match: below/above`）并下调置信度（measured 0.9 → 不匹配 0.75 → ≥2× 外推 0.6；simulated 0.6 → 0.5），报告 ⚠️ 与 POC 清单同步提示，禁止把非请求并发的点包装成“N 并发实测”；仿真缓存查询按站点 `workload_presets` 就近吸附（如 8000/1000 → 8192/1024，标注 `query_workload` 与近似说明），避免“后端有数据、agent 答没有”。此口径仍适用于已有集群评估与非严格路径。

**严格数据门（v2.11.0）**：数据来源必须严格取自后端——**新建场景给了并发时只接受该并发档的实测/仿真点**（planner `_strict_point`），没有就直接中断：`estimate` 返回 `need_input`，`code=CONCURRENCY_MISSING`（站点有其它并发档，附 `available_concurrency`）或 `SIM_DATA_MISSING`（该型号/硬件/工况完全没数据），同时带 `missing_hardware`/`no_data_hardware` 与 `options`（① 改用站点已有的每个并发档重算；② 下发仿真补目标并发，每个并发点约 20~40 分钟、需用户确认，params 已带 model/hardware/workload/parallel/concurrencies；③ 换有数据的型号/硬件/工况）。Claude 侧硬规则要求把缺失原话与全部 options 转达用户并等其选择，禁止自行降档、换数据或继续测算；不外推、不插值、不借用其它并发点。已有集群评估不走严格门（保留 below/above 标注 + 降置信度）。

**对比基线（v2.9.0）**：`requirement.baseline_hardware` 指定参照型号（如“H200 以 B300 为基线”），基线与主方案一并测算并在报告「对比基线」表中逐项对照（卡数/单卡输出/产能/功耗/CapEx/OpEx/单位成本/回本），但**不参与推荐排序**、不进入备选；基线不可用时只在 ⚠️ 提示注明原因，不阻断主方案。基线与锁定型号相同、或用于已有集群场景 → 契约非法。

**排序**：先按 (SLA 达标 且 产能达标 且 无未决违约) 分组，再按产能覆盖度、单位成本、回本周期。产能不足目标三成的方案不进备选位（直接记 rejected）；全部不达标时给产能最接近的一条并置 `degraded=true`。

**返复算（预算/功耗撞墙）**：`backend_calc.fit_chips()`（op fit，数字全来自后端 design）先按预算缩容、再按机房功耗上限缩容，卡数向上对齐 TP 组与整机；随后重新跑设计/成本/收益，最多 `max_iterations`（默认 4）轮。轨迹进 `report.iterations`，报告「返复算轨迹」表直接展示。轮次预算按单个候选方案计。

**带宽校核**：机间有效带宽已进约束校核（`deltas` 含阈值与放宽选项），超限阻断该候选并给出放宽路径；但**不触发缩容返算**，存储侧无校核（见 §9）。

**硬冲突给放宽路径**：目标产能达不到时输出「约束冲突与放宽路径」表（差多少卡、差多少钱、可选路径）。

**Web 通道**：已整体移除（约束 §1.1 禁止模拟前端点击），无 `backend` 参数、无 `web_error`。

## 7. 输出契约

一次 `ok` 的响应同时给两份东西：

- `report`（JSON）：`requirement / perf / design / econ / recommendation / alternatives / rejected / provenance / poc_checklist / assumptions / gap / iterations / guard / site`（另有 `demand / warnings / agents / confidence / elapsed_s / report_id` 等超集字段），可复算、可归档、可 diff；
- `markdown`（人话，**表格为主体**）：测算需求 → 结论 → ⚠️ 提示 → 方案 → 性能备注 → 约束校核 → 返复算轨迹 → 约束冲突与放宽路径（有缺口才出现）→ 备选方案 → 被排除的型号 → Agent 分工 → 数据来源 → 待验证与复测 → 关键假设 → **文字总结**（固定放表格之后）。

置信度按来源给：实测 0.90（工况模糊 0.75）、仿真 0.60、确定性计算 0.50。未实测环节必须落进“待验证与复测”。

状态码：`ok` / `need_input` / `site_error` / `error`（`error` 下细分 code：`contract` / `CALC_BACKEND` / `UNKNOWN_HARDWARE` / `NO_MODEL` / `NO_FEASIBLE` / `NO_HARDWARE_DATA` 等）。无 `upstream_error` / `web_error`（通道体系已移除）。

### 7.1 组网拓扑与 BOM（`bom_topo`）

- 由系统架构设计 Agent 调后端生成：`fabric/engine.js` **无头运行**（DOM stub 挂载 mountFabric → applyConfig → getState），多轨（每 NIC 一轨）/ 多平面（独立冗余）/ 叶脊全互联 / 2·3 层 CLOS 全部由后端引擎决定；BOM 设备选型（GPU/存储/管理/安全分区表 + 组网设备清单）与组网概览数字同站点 `/hld` 口径。
- 输出：topo 字符图 + 设备选型/BOM 表 + 冗余与可用性表 + 文字总结；「测算需求」表在标题下。
- **矢量拓扑图**：截获引擎 `renderTopo` 生成的 SVG（含图例、组网概览、交换机明细），导出 HTML/PDF 内嵌站点同款渲染；在线视图 `GET /api/agent/reports/{id}/topo`。

### 7.2 报告导出与历史报告

- `GET /api/agent/reports/{id}/export?format=md|html|pdf`：md 附件 / HTML 独立单文件 / PDF（浏览器打印链路）。测算报告（`rp_`）与组网/BOM 文档（`tp_`）统一走该接口；`tp_` 文档带 `_markdown`（渲染层已固化）。
- 历史报告：每次测算/组网都生成**新** `report_id`（随机、不复用覆盖——中断重试、追加/修改需求均落成独立报告）；服务进程内存 + 磁盘持久化（`~/.roi_agent/reports/*.json`，原子写、启动载入最近 200 份、`ROI_REPORTS_DIR` 可覆盖）；GUI 侧栏「历史报告」可选择任意报告导出；「管理」模式支持单选/多选批量删除（`DELETE /api/agent/reports/{id}`、`POST /api/agent/reports/delete`，v2.5.0），被删报告若正作为导出目标会自动取消选择。
- 导出 HTML 头部含需求摘要条（模型 · ISL/OSL · 目标吞吐 · 预算 · 硬件×卡数），与正文「测算需求」表对应。

## 8. 部署形态

单进程 Python 标准库实现，零第三方依赖：

- 入口：`python3 -m roi_agent [estimate|chat|server|health|catalog]`；HTTP 服务默认 `0.0.0.0:8000`，未显式 `--port` 时被占用会自动顺延 10 个端口（v1.2 行为，旧文档“报错退出”已废止）；
- `static/index.html` 控制台：对话 + 工具事件 + 配置弹窗（后端站点/服务端口热切换/Claude settings.json 上传，进程内存生效、不落盘）+ 侧栏报告导出与历史报告；配置弹窗含**界面主题**（浅色 / 深色 / 跟随系统，localStorage 记忆，跟随系统时监听系统切换）；**无模式下拉、无 backend 通道切换**；
- `tools.py` 暴露 11 个 function calling 工具：`get_catalog / validate_requirement / estimate_cluster / bom_topo / site_health / sim_capabilities / sim_lookup / submit_sim_job / sim_job / list_reports / get_report`（旧名 `estimate_inference_cluster` / `list_deployment_catalog` 已废止）；
- 运行环境：测算需要 **Node.js ≥ 20** + Backend 源码（`Code/Backend/infra-recipes`，或 `ROI_BACKEND_SRC` 指向 `src/lib`）；缺失时 `health`/启动日志给出 `CALC_BACKEND` 提示。

## 9. 现状与待补

| 项 | 状态 |
| --- | --- |
| 站点结构化接口接入（实测 + 仿真缓存） | 已通 |
| 三 Agent 拆分（成本/架构/平台汇总） | 已通；**仿真任务 Agent 仅工具化**（M×N 批量下发未做） |
| 组网设计（多轨/多平面/CLOS）与 BOM | 已通：无头 fabric engine，口径同 `/hld`；矢量拓扑导出 |
| 报告导出（md/html/pdf）+ 历史报告持久化 | 已通（v2.4.x） |
| Claude 编排 | 已接通（settings.json / 环境变量；mock 链路测试） |
| 未测工况自动补仿真 | **未做（刻意）**：缓存优先，下发需要用户显式确认 |
| 部署配比扫描（PD 分离 / TP/PP/EP/DP） | 未做：固定 `tp=8`、`pp/ep/dp=1`；`capabilities.combos` 仅作并发容量参考 |
| 存储侧约束校核 / 带宽超限返算 | 未做：带宽已校核（阻断+放宽路径）但不返算；存储无校核 |
| 已有集群 CapEx=0 口径 | 未做：单位成本含设备折旧（`/roi` 页面口径），如需开关需改 `CostAgent.roi` |
| 同代系型号“按并发覆盖排序” | 未做：当前精确优先 + 名称长度排序 |
| PoC / 上线数据回流（基线更新、版本记录、受影响方案标记） | 未做，无回写通道 |
| `custom_model`（“32B dense”结构兜底） | 契约未实现 |
| 自动化测试 | 144 项（离线全绿，覆盖公式/护栏/导出/持久化/端口切换/严格数据门） |
