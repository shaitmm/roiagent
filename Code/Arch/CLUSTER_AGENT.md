# roi_agent —— 推理集群测算智能体（实现与使用）

> 更新：2026-12-15（基线 v2.4.4）。本文原名 `CLUSTER_AGENT.md`，对应代码包已由 `cluster_agent` 重写为 `roi_agent`；旧版本文档见 `bak/CLUSTER_AGENT_20261215.md`。

一句话定位：**agent 只负责听懂、编排、解释；实测/仿真数据来自站点 `http://172.28.14.50:3000`，组网与收益计算由 agent 无头调用站点同源的后端计算源码完成。**

不想看长文，先跑这几条：

```bash
cd Code && python3 -m roi_agent server            # Web 控制台 http://localhost:8000
python3 -m roi_agent estimate "已有 16 台 H200 8 卡，跑 GLM-5，输入 8k 输出 512，并发 256"
python3 -m roi_agent estimate "新建推理集群支持 GLM-5.3，8192/1024，并发 64，目标输出 200000 tok/s，总预算 3000 万，机房总功耗上限 500kW"
```

设计与分层见 `ARCHITECTURE.md`；功能边界与开发约束见 `inference_cluster_agent_spec.md`、`inference_cluster_agent_constraints.md`。

---

## 1. 职责边界

| 做 | 不做 |
| --- | --- |
| 把中文需求抽成 `Requirement`（Claude 工具编排，validate_requirement 强校验） | 不自己编性能数字 |
| 路由到「已有集群评估 / 新建集群选型」 | 不模拟浏览器点击站点页面（约束 §1.1） |
| 按型号×硬件网格探测站点实测库与仿真缓存 | 不自动下发仿真作业（单点 20~40 分钟，需用户点头） |
| 组网/功耗/CapEx/单位成本/回本的确定性计算（后端源码无头调用） | 不在预测数据上装成实测结论 |
| 预算/功耗撞墙时返复算，产出放宽路径；组网+BOM 输出 | 不把缺数据说成"已适配" |

数据只有两种来路：**站点给的真实点**（`measured` 0.90 / `simulated` 0.60），或**确定性计算**（`computed` 0.50，来自 Backend `lib/*.js`）。任何 `assumed` 都会进「关键假设」，任何缺口都会进「待验证与复测」。

## 2. 三种用法

### 2.1 命令行

```bash
python3 -m roi_agent estimate [--site-url URL] [--settings FILE] \
        [--max-iterations 4] [--timeout 90] [--json] "需求文本"
python3 -m roi_agent chat [--site-url URL] [--settings FILE]     # 交互式对话（Claude）
python3 -m roi_agent health [--site-url URL]                      # 站点/计算/Claude 状态
python3 -m roi_agent catalog                                      # 机型目录
python3 -m roi_agent server [--host 0.0.0.0] [--port 8000]        # Web 控制台
```

退出码：`0` 成功、`3` 需要补充信息、`5` 其他错误（estimate/health 同口径）。

注：旧版文档中的 `--backend site|auto|upstream|hybrid|web`、`--anthropic-key`、`--claude-config` 参数**已废止**——通道体系整体移除，Claude 凭据统一走 settings.json / 环境变量（§7）。

### 2.2 HTTP（Web 控制台，`python3 -m roi_agent server`）

| 接口 | 用途 |
| --- | --- |
| `GET /api/agent/health` | 版本、Claude/站点/计算桥状态、工具清单、当前端口 |
| `POST /api/agent/chat` | 对话主入口 `{message, session_id?, site_url?}` → reply + tool_events |
| `POST /api/agent/estimate` | 一次性测算，`text` 与 `requirement` 二选一 |
| `GET /api/agent/catalog` | 机型/模型/机房参数 |
| `GET /api/agent/reports` · `GET /api/agent/reports/{id}` | 历史报告列表（新→旧）/ 单份报告 |
| `DELETE /api/agent/reports/{id}` · `POST /api/agent/reports/delete` | 删除历史报告（单个 / 批量，GUI「管理」模式） |
| `GET /api/agent/reports/{id}/export?format=md\|html\|pdf` | 报告导出（测算 `rp_` 与组网/BOM `tp_` 通用） |
| `GET /api/agent/reports/{id}/topo` | 矢量拓扑图视图（站点同款 SVG） |
| `GET /api/agent/site/health\|capabilities`、`POST /api/agent/site/lookup\|jobs` | 站点探活 / 能力矩阵 / 仿真缓存查询 / 作业提交（`confirm=true` 门槛） |
| `POST /api/agent/site` | 切换后端站点（先探活，成功后持久化到 `~/.roi_agent/config.json`） |
| `POST /api/agent/config` | GUI 上传 Claude settings.json（仅进程内存，不落盘） |
| `POST /api/agent/server/port` | 服务端口热切换 |
| `GET\|DELETE /api/agent/sessions[/{id}]` | 会话列表 / 读取 / 删除 |

```bash
curl -s -X POST http://127.0.0.1:8000/api/agent/estimate \
  -H 'Content-Type: application/json' \
  -d '{"text":"新建推理集群支持 GLM-5.3，8192/1024，并发 64，目标输出 200000 tok/s，总预算 3000 万"}'
```

### 2.3 代码里调

```python
from roi_agent import Catalog, Estimator, to_requirement

est = Estimator(catalog=Catalog(), site_url="http://172.28.14.50:3000")
req = to_requirement({"scenario": "existing_cluster", "model_id": "GLM-5",
                      "isl": 8192, "osl": 512, "concurrency": 200,
                      "existing": {"hardware": "h200", "chips": 32}})
out = est.estimate(req)
print(out["status"], out["report"]["recommendation"]["chips"])
print(out["markdown"])

topo = est.topo_for("h200", 128, tp=8, model_id="GLM-5.3")   # 组网 + BOM
print(topo["markdown"])
```

## 3. 后端通道

当前只有一条通道：**站点直连**。`GET /infer` 取实测库、`POST /api/sim/*` 查缓存/下发作业/取结果；组网与 ROI 由本地 Node 无头 import 后端 `lib/hld-calc.js`、`roi-calc.js`、`fabric/engine.js` 计算（同页面口径）。

旧版的 `auto` / `upstream` / `hybrid` / `web` 通道已移除：
- `web`（CDP 操作页面）被约束 §1.1 禁止；
- `/infer` **不是推理接口**，是 Next.js 页面，JSON 藏在 RSC payload 里；抽数据逻辑在 `site.py`（`\"` 反转义 + 按 `"curves":[` 定位 + 括号配平）。基地址不要带 `/infer`。

## 4. 返回结构

`status`：`ok` / `need_input` / `site_error` / `error`。`error` 细分 code：`contract`、`CALC_BACKEND`（缺 Node/后端源码）、`UNKNOWN_HARDWARE`、`NO_MODEL`、`NO_FEASIBLE`、`NO_HARDWARE_DATA`。

`ok` 时同时给 `report`（JSON）与 `markdown`（人话，表格为主体）。报告段落固定为：

测算需求 → 结论 → ⚠️ 提示 → 方案表 → 性能备注 → 约束校核 → 返复算轨迹 → 约束冲突与放宽路径（有缺口才出现）→ 备选方案 → 被排除的型号 → Agent 分工 → 数据来源 → 待验证与复测 → 关键假设 → 文字总结（表格之后）。

`report` 主要字段：`report_id`、`requirement`、`perf`、`design`、`econ`、`recommendation`、`alternatives`、`rejected`、`provenance`、`poc_checklist`、`assumptions`、`gap`、`iterations`、`guard`、`site`（另有 `demand`、`warnings`、`agents`、`confidence`）。

组网/BOM（`bom_topo` / `Estimator.topo_for`）返回独立文档：`markdown`（测算需求表 + topo 字符图 + 冗余与可用性 + 设备选型分区表 + 组网设备清单 + 文字总结）与结构化 `topo`（含后端引擎截获的 SVG 视图 `views` 与 `fabric_css`）。文档注册为 `tp_` 报告，可导出 md/html/pdf。

## 5. 关键口径

- **已有集群**：卡数取 `existing.chips` 固定不反推，不算回本，只判产能达标与否；现有资产原值单列（已沉没）。单位成本沿用 `/roi` 页面口径（含设备折旧）。
- **并发选点**：取 ≥ 请求并发的最小点；站点给不到才退到最高点，并明确标注"按 N 并发外推的上界"。
- **型号匹配**：精确命中优先；站点没有就取同代系（`GLM-5` → `GLM-5.1/5.2/5.3`）试，命中后报告顶部 ⚠️ 说明“用的是哪个版本，性能不等价，需复测”。
- **返复算**：预算、机房功耗撞墙时缩容并对齐 TP 组与整机，最多 4 轮（`--max-iterations`），轨迹进 `report.iterations`。
- **硬冲突**：目标产能达不到时给 `gap`（还差多少卡、多少万元），并列出放宽路径。
- **降级**：预算内一个型号都不达标时，仍给产能最接近的一条并置 `recommendation.degraded = true`。
- **组网**：多轨 / 多平面 / CLOS 由后端 fabric 引擎生成（最小拓扑 + 叶脊全互联冗余）；报告用「冗余与可用性」表自动判定单点风险。

## 6. 目录

```
roi_agent/
├── __main__.py     # python3 -m roi_agent 入口
├── cli.py          # estimate / chat / server / health / catalog
├── contracts.py    # Requirement / SLA / ExistingCluster（唯一真相）
├── state.py        # SharedState：字段写白名单、指纹防震荡、blocked、快照
├── guard.py        # 轮次/超时/收敛护栏
├── catalog.py      # 机型/模型/机房参数（data/*.json）
├── site.py         # 站点客户端 + RSC 解析 + 选点工具（best_from_points 等）
├── llm.py          # Claude 配置与调用（settings.json / 环境变量）
├── agent.py        # ChatAgent：Claude 工具编排 + 会话
├── tools.py        # 11 个 function calling 工具
├── orchestrator.py # Estimator：测算主流程 / 报告仓（内存+磁盘）/ topo_for
├── planner.py      # 网格探测 + 排序 + 降级
├── compat.py       # 芯片-框架-模型兼容性预检
├── backend_calc.py # 后端计算桥（Node ≥20，stdin/stdout JSON）
├── _node/          # shim.mjs（design/econ/fit/topo）+ fabric_headless.mjs + loader
├── agents/         # cost / architect / platform（三 Agent）
├── modules/perf.py # 产能/延迟评估（并发容量）
├── report.py       # Markdown 渲染（表格化 + 文字总结）
├── export.py       # md / html / pdf 导出（含站点同款矢量拓扑页）
├── static/index.html # Web 控制台（对话/配置/导出/历史报告）
├── data/           # gpus.json / models.json / site.json（从 Backend yaml 同步）
├── scripts/sync_backend_data.py
└── tests/          # 144 项离线测试（假站点 + mock Claude + 真站链路 + 端口切换）
```

旧目录中的 `sim.py`（合并进 `site.py`）、`upstream.py`、`recalc.py`（改为后端 op fit）、`modules/design.py`/`econ.py`（v2.0 删除，改后端口径）、`nlu.py`（规则解析，已移除——Claude 工具编排为唯一解析路径）均不再存在。

## 7. 配置

| 变量 | 作用 | 默认 |
| --- | --- | --- |
| `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_API_KEY` | Claude 凭据（Bearer / x-api-key） | 读 settings.json；都没有则对话不可用（`health.claude.available=false`） |
| `ANTHROPIC_BASE_URL` | Claude 网关 | `https://api.anthropic.com` |
| `CLAUDE_MODEL` / `ANTHROPIC_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` | 模型名 | `claude-sonnet-4-5` |
| `CLAUDE_SETTINGS` | 指定 settings.json 路径 | — |
| `ROI_BACKEND_SRC` | Backend lib 目录（测算桥） | 自动向上查找 `Backend/infra-recipes/src/lib` |
| `ROI_REPORTS_DIR` | 历史报告持久化目录 | `~/.roi_agent/reports` |

settings.json 查找顺序：显式参数 > `CLAUDE_SETTINGS` > 从包位置向上查找 `settings.json`（仓库根就有）> `~/.claude/settings.json`。该文件的 `env` 块里 `ANTHROPIC_AUTH_TOKEN` 走 `Authorization: Bearer`，`ANTHROPIC_API_KEY` 走 `x-api-key`，两种都支持；少逗号等小语法错能容错解析。Web 控制台「配置」按钮支持上传/粘贴 settings.json 与「重读默认」，仅进程内存生效、不落盘、不回传密钥。

旧版配置项 `SIM_BASE`、`INFER_URL`、`INFER_MODEL`、`PORT` 环境变量**不再使用**：服务端口用 `--port` 或 GUI 热切换；端口占用自动顺延。

## 8. 测试

```bash
cd Code && python3 -m unittest discover -s roi_agent/tests -t . -v
```

144 项，不联网（`tests/fakes.py` 假站点 + 本地 mock /v1/messages），覆盖两类场景主路径、缺参追问、实测命中、仿真缺失不编数、返复算、硬冲突缺口、站点不可用、契约非法、用户指定硬件锁定（指定优先/未指定全网格/站点缺数据报错/对比基线不参与排序/并发不匹配降置信度/仿真工况吸附）、严格数据门（缺请求并发档 → 中断 + options；仿真缓存恰有该档 → 放行；已有集群评估保留降档标注）、报告与 Markdown 一致、导出三格式、历史报告持久化与单个/批量删除、端口热切换、组网/BOM（含 128 主机 ×16 NIC 叶脊冗余用例）。后端计算相关用例在没有 Node ≥20 / Backend 源码时自动跳过。

真实站点冒烟：

```bash
curl -s http://127.0.0.1:8000/api/agent/health
curl -s "http://127.0.0.1:8000/api/agent/site/health"
curl -s -X POST http://127.0.0.1:8000/api/agent/estimate -H 'Content-Type: application/json' \
  -d '{"text":"已有 16 台 H200 8 卡，跑 GLM-5，输入 8k 输出 512，并发 256"}'
```

## 9. 已知限制

1. **站点覆盖度决定备选质量**：实测库多数型号只有单一并发段的点，备选常被压缩到 1~3 个。
2. **高并发段缺数据**：如 GLM-5 系列在 h200 上只有 12 并发点，请求 256 时只能外推并标 P0 待办。
3. **部署配比扫描未做**：PD 分离 / TP/PP/EP/DP 固定 `tp=8` 聚合，`capabilities.combos` 只用于并发容量参考。
4. **存储校核与带宽返算未做**：机间带宽有约束校核（超限阻断+放宽路径），但不触发缩容返算；存储侧无校核。
5. **仿真作业不自动下发**：缺缓存只提示，需用户显式确认（对端算力是稀缺资源）；仿真任务 Agent 的 M×N 批量编排待建。
6. **PoC 回流未实现**：`poc_checklist` 只列待验证项，无回写实测库通道。
7. **已有集群 CapEx=0 口径未提供开关**：单位成本含设备折旧（`/roi` 页面口径）。
