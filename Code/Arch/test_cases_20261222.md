# roi_agent 测试项清单（v2.11.0 · 144 项）

> 导出日期：2026-12-22 · 基线 `Code/roi_agent` **v2.11.0** · 144 项离线测试全绿
> 运行方式：`cd Code && python3 -m unittest discover -s roi_agent/tests -t .`（假站点 + mock Claude，不联网）

## 总览

| 测试模块 | 项数 | 覆盖范围 | 环境 |
| --- | --- | --- | --- |
| `test_agent.py` | 11 | L1 Claude 工具编排与 settings 解析 | mock /v1/messages（本地假 Anthropic 服务） |
| `test_agents.py` | 10 | 多 Agent 拆分：成本测算 / 系统架构设计 / 平台汇总 | 需 Node ≥20 与 Backend 源码（缺则整类自动跳过） |
| `test_contracts.py` | 14 | L2 需求契约：QPS 换算、并发折算、字段校验 | 纯单测 |
| `test_export.py` | 10 | 报告导出（md/html/pdf）与历史报告持久化 | 假站点生成报告后导出 |
| `test_llm_config.py` | 6 | Claude 配置解析（settings.json / 上传文档） | 纯单测，屏蔽宿主机环境变量 |
| `test_modules.py` | 16 | 计算桥与后端模块：design / econ / fit / SharedState | 多数需 Node 后端（缺则跳过）；SharedState 为纯单测 |
| `test_pipeline.py` | 39 | L3 编排链路集成：新建选型 / 已有集群 / 硬件锁定与基线 / 严格数据门 | 假站点 FakeAPI，全链路 |
| `test_server.py` | 22 | HTTP 服务：端点 / 站点热切换 / 端口热切换 | 本机临时端口 + 假站点 + mock Claude |
| `test_site.py` | 14 | L4 站点解析：RSC 抽取、选点口径、型号族 | 纯单测 |
| `test_site_http.py` | 2 | SiteAPI 真实 HTTP 链路 | 本机起 stdlib 假站点，真发 HTTP |
| **合计** | **144** | | |

说明：标「需 Node 后端」的用例通过 `@skipUnless(backend_calc.available())` 控制——无 Node ≥20 或 Backend 源码时自动跳过，其余用例不受影响。

## test_agent（11 项）— L1 Claude 工具编排与 settings 解析

### TestNoRealNetwork（1 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 1 | `test_unconfigured_llm_raises_before_network` | 未配置 key 时在发网络请求前就抛 LLMError（防真实外呼） |

### TestSettings（4 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 2 | `test_env_precedence_over_settings` | 环境变量优先于 settings.json 文件中的同名项 |
| 3 | `test_find_settings_path_no_crash` | 回归：settings 向上查找在 Python 3.9 下不崩（Path.parents 不可切片） |
| 4 | `test_resolve_from_settings_env_block` | settings.json 的 env 块解析：AUTH_TOKEN→Bearer 认证、BASE_URL、MODEL；masked_key 带省略号 |
| 5 | `test_tolerant_comma_fix` | settings.json 少逗号等语法错的容错解析 |

### TestToolLoop（6 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 6 | `test_estimate_tool_result_contains_report` | estimate_cluster 工具结果：面板直接展示报告 markdown；模型漏贴报告时服务层自动补全 |
| 7 | `test_llm_failure_falls_back_to_rules` | Claude 401 失败 → 回退规则解析 + 后端测算照常出报告 |
| 8 | `test_llm_failure_with_missing_fields_asks` | Claude 失败且信息缺失 → 用追问话术列出缺项 |
| 9 | `test_loop_executes_tool_and_returns_text` | 工具循环：tool_use → 本地执行 → tool_result 回传 → 文本回复；Bearer 头 / anthropic-version / system prompt 契约 |
| 10 | `test_reply_with_pasted_report_not_duplicated` | 模型已原样贴出报告 → 不再重复追加 |
| 11 | `test_session_memory_across_turns` | 多轮会话记忆：历史 messages 全量回传（user/assistant/user） |

## test_agents（10 项）— 多 Agent 拆分：成本测算 / 系统架构设计 / 平台汇总

### TestArchitectAgent（1 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 12 | `test_builds_infra` | ArchitectAgent.build 出 design：chips / topology 含叶 / BOM≥6 行 / deltas |

### TestArchitectTopo（4 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 13 | `test_render_topo_markdown` | render_topo 输出「组网拓扑」「BOM 设备清单」章节 |
| 14 | `test_topo_ascii_and_bom` | 组网 topo：128 卡=16 节点，8×400G 双平面每平面 1 Leaf、线缆计数、字符图与 BOM |
| 15 | `test_topo_for_rejects_unknown_hardware` | topo_for 未知硬件 → UNKNOWN_HARDWARE |
| 16 | `test_topo_large_cluster_has_spine_redundancy` | 128 主机×16 接入点：2 层 CLOS，每平面 16 Leaf + 8 Spine 叶脊冗余 |

### TestCalcBackendGate（1 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 17 | `test_unavailable_returns_structured_error` | 后端计算不可用 → 结构化报错 CALC_BACKEND（不静默退回本地估算） |

### TestCostAgent（3 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 18 | `test_roi_uses_design` | CostAgent.roi 调后端 econ：返回 opex / 单位成本等 |
| 19 | `test_scale_existing_fixed` | 已有集群：卡数固定 32 不反推（basis=existing_fixed） |
| 20 | `test_scale_new_build` | 新建：规模按目标吞吐 ceil(100000/300)=334 卡、对齐整机 8 卡；存储/网络链路随规模 |

### TestPlatformAggregation（1 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 21 | `test_report_carries_two_agent_results` | 报告带 agents 快照（成本/架构/平台三角色）+「Agent 分工」小节 |

## test_contracts（14 项）— L2 需求契约：QPS 换算、并发折算、字段校验

### TestDemand（6 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 22 | `test_concurrency_only_existing_has_no_demand` | 已有集群并发-only：无 demand，missing 为空 |
| 23 | `test_concurrency_only_new_build_is_missing` | 新建只给并发 → missing 提示需补目标吞吐或 SLA |
| 24 | `test_concurrency_with_interactivity_derives` | 并发+interactivity_min_tps → TPOT=1000/速度 折算吞吐 |
| 25 | `test_concurrency_with_sla_derives_throughput` | 并发+SLA → Little 定律折算吞吐（basis=concurrency_x_sla） |
| 26 | `test_explicit_tps_wins_over_qps` | 显式 target_output_tps 优先于 QPS |
| 27 | `test_qps_conversion_basis` | QPS 折算：basis=qps_x_osl，target=50×1024 |

### TestValidate（8 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 28 | `test_from_dict_coerces_strings` | from_dict 字符串数字强转（"" → None） |
| 29 | `test_isl_range_rejected` | ISL 过小（8）→ ContractError |
| 30 | `test_missing_existing_config` | existing_cluster 缺硬件配置 → missing_existing |
| 31 | `test_missing_volume` | 缺业务量 → missing 列出「业务量（并发 / 目标输出吞吐 / QPS 任一）」 |
| 32 | `test_negative_budget_rejected` | 负预算 → ContractError |
| 33 | `test_questions_mapped` | questions_for 映射为中文追问话术 |
| 34 | `test_to_requirement_rejects_bad_scenario` | to_requirement 非法 scenario → ContractError |
| 35 | `test_utilization_range` | utilization=1.5 超范围 → ContractError |

## test_export（10 项）— 报告导出（md/html/pdf）与历史报告持久化

### TestExport（6 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 36 | `test_html_standalone` | html 独立单文件：markdown→HTML、表格、内嵌配色、无 window.print |
| 37 | `test_markdown_converter_blocks` | markdown 转换器：标题/引用/表格/列表/分隔线/HTML 转义 |
| 38 | `test_md` | md 导出：text/markdown 附件，含文字总结与 Agent 分工 |
| 39 | `test_pdf_variant_auto_print` | pdf = HTML + window.print 自动打印 |
| 40 | `test_report_is_table_first_with_summary_tail` | 报告以表格为主体（>40% 行），「文字总结」固定最后 |
| 41 | `test_unsupported_format` | 不支持的导出格式（docx）→ ValueError |

### TestReportPersistence（2 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 42 | `test_delete_reports_single_and_batch` | 删除历史报告：内存+磁盘同步移除；不存在的 id 归入 missing |
| 43 | `test_reports_survive_restart` | 历史报告持久化：写盘、重建 Estimator 仍可列出/导出、新报告倒序在前 |

### TestTopoDocExport（2 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 44 | `test_list_reports_marks_topo` | list_reports 标记 kind=topo |
| 45 | `test_topo_doc_export_roundtrip` | 组网/BOM 文档同样支持 md/html/pdf 导出（含冗余与可用性） |

## test_llm_config（6 项）— Claude 配置解析（settings.json / 上传文档）

### TestConfigureFromDoc（6 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 46 | `test_describe_masks_key` | describe 脱敏：响应不出现明文 key |
| 47 | `test_env_block_applies` | GUI 上传 settings.json 的 env 块生效（source=upload） |
| 48 | `test_flat_doc_and_api_key` | 扁平文档 ANTHROPIC_API_KEY → x-api-key 认证 |
| 49 | `test_invalid_json_raises` | 非法 JSON / 空串 → LLMError |
| 50 | `test_json_string_with_missing_comma` | 文本粘贴形式（少逗号）容错解析 |
| 51 | `test_non_object_raises` | 非对象 JSON（数组）→ LLMError |

## test_modules（16 项）— 计算桥与后端模块：design / econ / fit / SharedState

### TestBridge（2 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 52 | `test_describe_reports_available` | describe 报告可用：node / lib 路径 |
| 53 | `test_unknown_op_propagates_error` | 未知 op → CalcBackendError |

### TestDesign（5 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 54 | `test_bandwidth_check_reachable` | TP 跨机带宽校核可达：有效带宽 < 需求 → delta |
| 55 | `test_budget_delta_when_over` | 预算不足 →「建设投资 CapEx」delta（hard） |
| 56 | `test_chips_aligned_to_nodes` | 卡数对齐整机：100→104（13 节点×8）；无约束 deltas 为空；含 hld 快照 |
| 57 | `test_existing_skips_budget_check` | 已有集群跳过预算校核 |
| 58 | `test_facility_power_delta` | 机房功耗超限 →「机房总功耗」delta |

### TestEcon（3 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 59 | `test_catalog_price_used` | 目录单价 → price_source=catalog |
| 60 | `test_payback_math` | 按 /roi 口径复算回本 = 净投资÷(月收入−月现金成本)，误差 ≤0.2 |
| 61 | `test_price_missing_no_payback` | 无单价 → price_source=missing、回本为空 |

### TestRecalc（3 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 62 | `test_budget_shrinks_aligned` | 预算缩容：卡数缩小且对齐 8 卡 |
| 63 | `test_existing_never_resized` | 已有集群永不缩容 |
| 64 | `test_floor_marks_stuck` | 已到最小部署单元 → stuck 标记 |

### TestSharedState（3 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 65 | `test_block_and_fingerprint` | 指纹去重 + blocked 黑名单 + snapshot 含 blocked/history |
| 66 | `test_physical_validation` | 物理校验：chips=0 拒绝；source=bogus 拒绝 |
| 67 | `test_write_whitelist` | SharedState 字段写白名单：越权写入抛 StateError |

## test_pipeline（39 项）— L3 编排链路集成：新建选型 / 已有集群 / 硬件锁定与基线 / 严格数据门

### TestExistingCluster（6 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 68 | `test_concurrency_only_capacity` | 并发-only：并发容量校核 + 明说仅按并发维度 |
| 69 | `test_concurrency_only_insufficient` | 并发容量不足 → capacity_ok=false |
| 70 | `test_measured_mismatch_kept_with_downgrade` | 已有集群不走严格门：借用低并发点标 below 并降置信度 |
| 71 | `test_p0_2_catalog_hardware_without_site_data` | 目录有但站点无数据 → NO_HARDWARE_DATA |
| 72 | `test_p0_2_unknown_hardware_no_substitution` | 未知硬件不顶替 → need_input UNKNOWN_HARDWARE + 支持列表 |
| 73 | `test_target_throughput_gap` | 已有集群 32 卡产能不足 → gap / 扩容 / 共 32 卡 |

### TestFailures（3 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 74 | `test_site_down` | 站点不可用 → site_error |
| 75 | `test_validate_payload_complete` | validate_payload 完整需求 ok |
| 76 | `test_validate_payload_need_input` | validate_payload 缺项 → need_input |

### TestHardwareLock（13 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 77 | `test_baseline_not_ranked_without_lock` | 基线不参与推荐排序（无锁定场景） |
| 78 | `test_baseline_validation` | 基线=锁定型号 / 用于已有集群 → 契约非法 |
| 79 | `test_baseline_without_site_data_warns` | 基线站点无数据 → ⚠️ 不阻断主方案 |
| 80 | `test_conc_exact_keeps_measured_confidence` | 并发精确命中 → measured 置信度 0.9 |
| 81 | `test_conc_mismatch_above_interrupts` | 严格门：有 256 没 128 → 中断（不拿 256 当乐观上界） |
| 82 | `test_conc_mismatch_below_interrupts` | 严格门：站点最高 64 并发 < 请求 128 → 中断 |
| 83 | `test_locked_hardware_wins` | 锁定 H200 最高优先级：即使全网格有更优也锁定 |
| 84 | `test_locked_hardware_without_site_data` | 锁定但站点无数据 → NO_HARDWARE_DATA 不顶替 |
| 85 | `test_locked_with_baseline_comparison` | 锁定 H200 + B300 基线：对比表只对比不排序 |
| 86 | `test_sim_lookup_snaps_to_site_workload_preset` | 8k/1k 无 profile → 吸附 8192/1024 预设并命中数据 |
| 87 | `test_tool_lookup_snaps_and_reports_query_workload` | sim_lookup 工具吸附并返回 query_workload / requested_workload |
| 88 | `test_unlocked_uses_full_grid` | 未指定 → 全网格择优 + 备选 |
| 89 | `test_validate_unknown_hardware` | hardware 不在目录 → need_input + supported_hardware |

### TestNewBuild（17 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 90 | `test_budget_tight_degrades_with_blocklist` | 预算极紧 → degraded 最接近方案 + gap + blocked + 放宽路径 |
| 91 | `test_each_estimate_creates_new_report` | 每次测算新报告（id 不同），互不覆盖 |
| 92 | `test_fuzzy_workload_warning` | P1-10 工况不匹配进 ⚠️ 与 POC，置信度 0.75 |
| 93 | `test_iterations_recorded` | 返复算轨迹：≥2 轮、有 adjust/stopped |
| 94 | `test_markdown_numbers_consistent` | 报告与 markdown 数字一致（total = 单卡×卡数） |
| 95 | `test_missing_concurrency_interrupts_with_options` | 严格门 CONCURRENCY_MISSING：中断 + options 三类（改并发档 / 补仿真需确认 / 换数据） |
| 96 | `test_model_family_fallback` | 同代系型号替代 → ⚠️ 型号替代 |
| 97 | `test_ok_and_shape` | 主路径：报告结构（整机对齐、结论表 CapEx 口径、文字总结、agents 快照、rp_ id） |
| 98 | `test_p0_3_capacity_shortfall_with_gap` | 预算压缩后产能不足 → gap 与「约束冲突与放宽路径」 |
| 99 | `test_p0_3_qps_converted` | P0-3：QPS×OSL 折算，卡数随吞吐缩放（>8 卡） |
| 100 | `test_p0_4_concurrency_only_needs_input` | 并发-only 新建 → need_input 追问 |
| 101 | `test_p0_4_concurrency_sla_not_multiplied` | 并发+SLA Little 定律折算，64 并发 ≠ 512 卡 |
| 102 | `test_p8d8_label_points_estimable` | 真实站点回归：PD 分离点 tp='P8/D8' 不崩 |
| 103 | `test_sim_cache_path` | 实测没有 → 仿真缓存 0.6 置信度 + POC 要求实测 |
| 104 | `test_sim_data_missing_interrupts_with_sim_option` | 严格门 SIM_DATA_MISSING：站点完全无该型号数据 → 提示 + 中断 |
| 105 | `test_strict_uses_sim_exact_concurrency` | 严格门放行：仿真恰有该并发档 → 出报告（0.6） |
| 106 | `test_unknown_model_error` | 未知型号 → NO_MODEL + site_models |

## test_server（22 项）— HTTP 服务：端点 / 站点热切换 / 端口热切换

### TestPortSwitch（4 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 107 | `test_switch_invalid_port_400` | 非法端口（0/65536/abc）→ 400 |
| 108 | `test_switch_occupied_port_400_keeps_service` | 占用端口 400 且旧服务保持可用 |
| 109 | `test_switch_port_hot` | 端口热切换：新端口在预期时间内可访问 |
| 110 | `test_switch_same_port_noop` | 同端口切换 → noop |

### TestServer（14 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 111 | `test_catalog` | /api/agent/catalog：13 个模型 |
| 112 | `test_chat` | POST chat 回复 + sessions 日志可查 |
| 113 | `test_chat_empty_message_400` | 空消息 → 400 |
| 114 | `test_config_upload_applies_and_masks` | 上传 settings.json：生效 + 脱敏 + 非法 400 |
| 115 | `test_estimate_bad_contract_400` | 非法契约 → 400 |
| 116 | `test_estimate_needs_input` | 缺参 → need_input + questions |
| 117 | `test_estimate_requirement_and_report` | POST estimate → report；GET reports/{id} 取详情 |
| 118 | `test_health` | /api/agent/health：版本、工具清单、站点 ok |
| 119 | `test_index_page` | GET / → 200 且含 ROI Agent |
| 120 | `test_job_requires_confirm` | 仿真作业无 confirm → 400 |
| 121 | `test_report_delete_single_and_batch` | 同需求两次不同 id；DELETE 单个（幂等 404）；批量 deleted/missing；空 ids 400 |
| 122 | `test_report_export_formats` | 导出 md/html/pdf；非法格式 400；不存在 404 |
| 123 | `test_site_health_endpoint` | site/health 透传站点健康 |
| 124 | `test_static_traversal_blocked` | 静态目录穿越 → 404 |

### TestSiteSwitch（4 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 125 | `test_01_config_exposes_current_site` | GET config 暴露当前 site_url |
| 126 | `test_02_rejects_invalid_or_unreachable` | 非法 / 不可达站点 400 且旧站点不变 |
| 127 | `test_03_switch_persists_and_health_follows` | 切换生效 + 持久化 + health 跟随 |
| 128 | `test_04_verify_false_forces_apply` | verify:false 强制应用 |

## test_site（14 项）— L4 站点解析：RSC 抽取、选点口径、型号族

### TestLookupNormalize（2 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 129 | `test_job_id_checked` | job_id 防注入校验（拒绝 ../ 等） |
| 130 | `test_normalize` | lookup 归一：cached 点提取 out_tps；missing → None |

### TestParseMeasured（5 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 131 | `test_flatten_fields` | flatten：字段归一（out_tps_per_chip / conc / source=measured）；缺 out 的点丢弃 |
| 132 | `test_flatten_tolerates_garbage_numbers` | 垃圾数字容错（"x" / "n/a" / "--"） |
| 133 | `test_flatten_tolerates_pd_label_tp` | tp='P8/D8' 拓扑标注容错（tp_label 保留原文） |
| 134 | `test_parse_escaped_rsc` | Next.js RSC 转义 payload 解析出 curves / models |
| 135 | `test_parse_missing_keys_returns_empty` | 无数据页面 → 返回空结构 |

### TestPicking（7 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 136 | `test_best_from_points_falls_back_to_highest_tps` | 请求超过最高点 → 取最高吞吐点 |
| 137 | `test_best_from_points_prefers_ge_want` | 选点：≥ 请求的最小点 |
| 138 | `test_best_from_points_without_want_takes_max` | 无请求并发 → 取最大吞吐点 |
| 139 | `test_chips_needed_ceil` | 卡数向上取整；0 吞吐 → ValueError |
| 140 | `test_concurrency_grid_contains_want` | 并发网格包含请求值、≤256、≤12 个 |
| 141 | `test_family_candidates_exact_first` | 同代系候选：精确匹配优先 |
| 142 | `test_model_family` | model_family 归一（GLM-5.3-Flash→glm-5） |

## test_site_http（2 项）— SiteAPI 真实 HTTP 链路

### TestSiteHTTP（2 项）

| # | 测试方法 | 验证内容 |
| --- | --- | --- |
| 143 | `test_full_chain_over_http` | 真 HTTP 假站点：health / measured / points + 全链路 estimate ok |
| 144 | `test_sim_lookup_over_http` | 有实测走实测（Kimi-K3），不触发 lookup |

