# roi_agent 接入 3000 站点的 CI/CD 集成方案

> 2026-12-15 · 目标：把 `Code/roi_agent`（v2.4.4）以 CI/CD 方式集成进后端站点 `infra-recipes`（GitLab `qa/infra-recipes`，部署于 `172.28.14.50:3000`），一个镜像、一条流水线、可回滚。

## 0. 结论先行

**单仓（mono-repo）+ 单镜像双进程 + Next rewrites + GitLab CI 三阶段（test → build → deploy）。**

把 `roi_agent` 目录并入 `infra-recipes` 仓库，与站点同 commit 构建同一个镜像：镜像内同时跑 `next start`（3000）和 `python3 -m roi_agent server`（8010，仅回环），Next 通过 rewrites 把 `/agent`、`/api/agent/*` 反代给 agent 进程。这样 Node 计算桥直接使用镜像里同 commit 的 `src/lib`，**彻底消除"agent 口径与站点漂移"这一类问题**；部署单元仍是一个容器，回滚 = 换镜像 tag。

## 1. 现状盘点（均核实自代码）

| 事实 | 出处 | 对方案的影响 |
|---|---|---|
| 站点已 Docker 化：三阶段构建（Node 22 alpine），运行 `next start`，3000 端口，非 root `node` 用户，`/data/roi-history`、`/data/hld-history` 两个卷 | `Dockerfile` | 在其基础上加 python 层即可，不必新起镜像体系 |
| 仓库**没有任何 CI 配置**（无 `.gitlab-ci.yml`） | clone 根目录 | CI 要新建，从零设计 |
| `next.config.mjs` 极简，无 rewrites | `next.config.mjs` | 加 3 条 rewrite 即可接入，注意 replan 在 build 期固化 |
| `.dockerignore` 只排除 `.env*`，**不排除 `supbase.env` 且该文件已被 git 跟踪** | `.dockerignore` / `git ls-files` | 安全整改必修项（§4 第 6 条） |
| roi_agent 为**纯 Python 标准库**（无第三方依赖），自带 `http.server` 服务与自包含 `static/index.html`（接口一律绝对路径 `/api/agent/*`） | `Code/roi_agent/**` | 运行时只需 `apk add python3`；页面可直接挂在同源路径下 |
| Agent 需要 Node ≥ 20 桥接 `src/lib/*.js` 做 design/econ/fit/topo | `backend_calc.py` | 运行时 Node 与站点共用；`ROI_BACKEND_SRC` 指向镜像内 `src/lib` |
| `data/*.json` 由 `scripts/sync_backend_data.py` 从 Backend yaml 生成，构建期需要 PyYAML（脚本按 `Code/Backend/infra-recipes` 布局找路径） | `sync_backend_data.py` | build 阶段执行；`BACKEND` 需支持 env 覆盖（见 §4.2） |
| LLM 配置：环境变量 > settings.json；支持 `ANTHROPIC_AUTH_TOKEN`（Bearer）/`ANTHROPIC_API_KEY`（x-api-key）`/ANTHROPIC_BASE_URL`/`CLAUDE_MODEL` | `llm.py` | 服务器上用 env-file 注入，密钥不进镜像；GUI 上传 settings 仍可用（仅内存） |
| 环境变量：`ROI_REPORTS_DIR`（历史报告）、`ROI_BACKEND_SRC`（lib 路径）、`CLAUDE_SETTINGS` | `server.py`/`backend_calc.py`/`llm.py` | 容器内分别指到卷与镜像路径 |
| 站点无鉴权，中间件仅记日志 | `src/middleware.js` | `/agent`、`/api/agent/*` 暴露后任何人可消耗 Claude token、下发仿真 → 需访问控制（§9） |

**现场未知项（首次部署前需在 172.28.14.50 上确认）**：

```bash
docker ps --format '{{.Names}} {{.Image}} {{.Ports}}'   # 站点现在是不是 docker 起的
systemctl status gitlab-runner 2>/dev/null               # 是否有 runner 可复用
docker info | grep -i registry                           # 镜像仓库可达性
```

## 2. 集成形态对比

| 方案 | 做法 | 同源保证 | 部署/回滚 | 改动成本 | 结论 |
|---|---|---|---|---|---|
| **A. 单镜像双进程 + rewrites** | agent 目录并入仓库，镜像内 `next start` + `python -m roi_agent server`（127.0.0.1:8010），Next 反代 `/agent`、`/api/agent/*` | ✅ 同 commit 的 `src/lib` 直接进镜像 | 一个镜像一个容器，tag 回滚 | 小（Dockerfile + 3 条 rewrite + entrypoint） | **推荐** |
| B. 同机独立进程 + nginx | agent 单独 systemd/容器，nginx 按前缀反代 | ◐ 需保证服务器上 lib 与站点版本一致（易漂移） | 两个部署单元，分别回滚 | 中 | 备选 |
| C. 移植为 Next API routes | 把测算逻辑用 JS 重写进站点 | ✅ | ✅ | 大（放弃现有 Python 实现与 144 项测试） | 不推荐 |

选 A 的理由：唯一真源是「同一个 git commit」，口径问题在这一层被物理消灭；而且站点本来就是一个镜像单容器，运维模型不变。

## 3. 目标运行拓扑

```
浏览器 ──► Next.js :3000 ──┬─ /agent、/api/agent/* ──rewrite──► roi_agent :8010（回环）
                          │                                        │
                          ├─ /api/sim/* ──► Uni3Sim（隧道/内网）     ├─ HTTP → 127.0.0.1:3000 /infer、/api/sim/*
                          └─ 其余页面                                  └─ HTTPS → Claude 网关（ANTHROPIC_BASE_URL）
卷：/data/roi-history、/data/hld-history（既有）+ /data/agent-reports（新增，历史报告）
```

要点：agent 访问站点走回环 `http://127.0.0.1:3000`（自己人访问自己），rewrites 不产生递归（`/api/agent` 与 `/api/sim` 不重叠）；agent 端口取 **8010**，避开 Uni3Sim 常用的 8000。

## 4. 仓库与代码改动清单

### 4.1 目录布局

```
infra-recipes/
├── agent/roi_agent/            # 原 Code/roi_agent 整体迁入（含 static、data、tests、scripts）
│   └── ...
├── src/lib/                    # 不动；镜像内即 agent 的计算源
├── Dockerfile                  # 增量修改（4.2）
├── entrypoint.sh               # 新增（4.3）
├── next.config.mjs             # 增量修改（4.4）
└── .gitlab-ci.yml              # 新增（§6）
```

### 4.2 Dockerfile 增量

| 阶段 | 改动 |
|---|---|
| build | `apk add --no-cache python3 py3-yaml`；`COPY . .` 之后执行 `ROI_SYNC_BACKEND=$PWD python3 agent/roi_agent/scripts/sync_backend_data.py`（生成最新 `data/*.json`）；可选：同阶段跑 `python3 -m unittest discover -s agent/roi_agent/tests -t agent` 作为构建闸门 |
| runner | `apk add --no-cache python3`；`COPY --chown=node:node --from=build /app/src/lib ./src/lib`（Node 桥的计算源）；`COPY --chown=node:node --from=build /app/agent ./agent`；`ENV ROI_BACKEND_SRC=/app/src/lib ROI_REPORTS_DIR=/data/agent-reports`；`mkdir -p /data/agent-reports && chown node`；`VOLUME` 追加 `/data/agent-reports`；`CMD ["/app/entrypoint.sh"]` |

`sync_backend_data.py` 需一个小改：`BACKEND` 路径支持环境变量覆盖（`BACKEND = Path(os.environ.get("ROI_SYNC_BACKEND") or CODE / "Backend" / "infra-recipes")`），否则 mono-repo 布局下找不到 yaml。

### 4.3 entrypoint.sh（双进程守护）

```sh
#!/bin/sh
set -e
cd /app/agent
python3 -m roi_agent server --host 127.0.0.1 --port 8010 --site-url "$AGENT_SITE_URL" &
AGENT=$!
cd /app
node_modules/.bin/next start &
NEXT=$!
trap 'kill $AGENT $NEXT 2>/dev/null' INT TERM
while kill -0 $AGENT 2>/dev/null && kill -0 $NEXT 2>/dev/null; do sleep 2; done
kill $AGENT $NEXT 2>/dev/null
wait
exit 1
```

任一进程退出 → 容器退出 → 由 `restart: unless-stopped` 拉起，两层都简单可预期。

### 4.4 next.config.mjs rewrites

```js
async rewrites() {
  const agent = process.env.ROI_AGENT_ORIGIN || "http://127.0.0.1:8010";
  return [
    { source: "/agent", destination: `${agent}/` },
    { source: "/agent/:path*", destination: `${agent}/:path*` },
    { source: "/api/agent/:path*", destination: `${agent}/api/agent/:path*` },
  ];
}
```

rewrites 在 build 期固化；当前单机同容器拓扑下目标恒为回环，无需运行期注入。

### 4.5 导航入口

`src/components/ui/main-nav.jsx` 的 `SECTIONS` 增加 `{ href: "/agent", k: "nav.agent", match: p => p === "/agent" || p.startsWith("/agent/") }`，并在 `src/lib/i18n/dictionary.js` 补中英文案（「测算 Agent / Sizing Agent」）。

### 4.6 安全整改（与本次改造同一 MR 完成）

`supbase.env` 从 git 移除（`git rm --cached`）并加入 `.gitignore`/`.dockerignore`；按泄漏处理轮换 Supabase secret key。CI 增加一条前置检查：仓库内出现 `sb_secret_` 即失败。

## 5. 运行配置

| 变量 | 值/用途 | 来源 |
|---|---|---|
| `SUPABASE_URL` / `SUPABASE_PUBLISHABLE_KEY` | 站点 /tco 用（既有） | 服务器 env-file |
| `ANTHROPIC_AUTH_TOKEN`（或 `ANTHROPIC_API_KEY`） | agent 的 Claude 凭证，二选一 | 服务器 env-file（**不进镜像、不进 Git**） |
| `ANTHROPIC_BASE_URL` | Claude 网关地址（如有） | 服务器 env-file |
| `CLAUDE_MODEL` | 指定模型 id | 服务器 env-file（可选） |
| `AGENT_SITE_URL` | `http://127.0.0.1:3000` | compose |
| `ROI_BACKEND_SRC` | `/app/src/lib`（镜像内固定） | Dockerfile |
| `ROI_REPORTS_DIR` | `/data/agent-reports` | Dockerfile |

| 卷 | 挂载点 | 说明 |
|---|---|---|
| roi-history | `/data/roi-history` | 既有 |
| hld-history | `/data/hld-history` | 既有 |
| agent-reports | `/data/agent-reports` | 新增：agent 历史报告（≥ 200 份滚动） |

## 6. GitLab CI 流水线

```
stages: test → build → deploy
MR 管道：test + build（只验证，不推镜像）
main 管道：test + build + push 镜像 + 自动部署
tag（v*）：push semver 镜像 + 手动部署（生产放行）
```

| Job | 镜像 | 关键步骤 |
|---|---|---|
| `test` | `node:22-bookworm` + `apt-get install -y python3` | `pnpm install --frozen-lockfile` → `pnpm lint`（可先设允许失败）→ `ROI_BACKEND_SRC=$PWD/src/lib python3 -m unittest discover -s agent/roi_agent/tests -t agent`（144 项，含 Node 桥全链路） |
| `build` | kaniko（无需特权 runner；若已有 dind 可换 docker） | `docker build` → tag `$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA`（main 另加 `latest`）→ push |
| `deploy` | shell runner 或 ssh | `ssh deploy@172.28.14.50 'cd /srv/infra-recipes && ./deploy.sh <sha>'`；`deploy.sh` = 记录上一 tag → `docker compose pull && up -d` → 健康检查失败自动回滚上一 tag |

`.gitlab-ci.yml` 骨架：

```yaml
stages: [test, build, deploy]

test:
  stage: test
  image: node:22-bookworm
  before_script:
    - apt-get update && apt-get install -y --no-install-recommends python3
    - corepack enable
  script:
    - pnpm install --frozen-lockfile
    - ROI_BACKEND_SRC=$PWD/src/lib python3 -m unittest discover -s agent/roi_agent/tests -t agent
  cache: { key: pnpm, paths: [.pnpm-store] }

build:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - |-
      /kaniko/executor --context . --dockerfile Dockerfile \
        --destination $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA \
        $( [ "$CI_COMMIT_BRANCH" = main ] && echo --destination $CI_REGISTRY_IMAGE:latest ) \
        --cache=true

deploy:
  stage: deploy
  only: [main]
  when: manual   # 首次先手动，稳定后可改 on_success 自动
  script:
    - ssh deploy@172.28.14.50 "cd /srv/infra-recipes && ./deploy.sh $CI_COMMIT_SHORT_SHA"
```

回滚：`./deploy.sh <旧 sha>`（镜像仍在 registry）或把 compose 的 `IMAGE_TAG` 改回上一值，30 秒内完成。

## 7. 部署机一次性准备（172.28.14.50）

1. `/srv/infra-recipes/compose.yml`：`image: <registry>/qa/infra-recipes:${IMAGE_TAG}`、`env_file: .env`、`ports: ["3000:3000"]`、`volumes:` 三个数据卷、`restart: unless-stopped`、`healthcheck: wget -qO- http://127.0.0.1:3000/api/agent/health`。
2. `/srv/infra-recipes/.env`：§5 的密钥项（0600 权限，仅部署账号可读）。
3. `.sim-service.local.json`：仿真服务隧道地址（沿用现有方式）。
4. `deploy.sh`：`TAG=${1:?}` → 写 `.env`/compose 变量 → `docker compose pull site && up -d site` → 轮询健康检查 60s → 失败则切回上一 tag 并 `up -d`。
5. SSH：GitLab CI 的 deploy key 只授权该机器该目录。

## 8. 验收与监控

| 检查项 | 方法 | 期望 |
|---|---|---|
| 站点存活 | `GET /api/sim/health`（既有） | 200 |
| agent 存活 | `GET /api/agent/health`（compose healthcheck 用） | 200，含 calc backend 可用性 |
| 页面挂载 | 浏览器 `/agent` | 控制台完整渲染 |
| 端到端 | 一次 `estimate_cluster`（内网对话） | 出表格报告，导出 MD/HTML/PDF 可用 |
| 组网同源 | `bom_topo` 对比站点 /hld 同参数 | 拓扑/BOM 一致（同 commit lib） |
| 日志 | `docker logs -f` | Next 访问日志 + agent 日志 stdout |
| 重启韧性 | `kill` agent 进程 | 容器重启，报告从 `/data/agent-reports` 恢复列表 |

## 9. 风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| `/agent`、`/api/agent/*` 无鉴权 | 内网任何人可耗 Claude token、下发仿真作业 | 前置 nginx/Basic Auth 或 IP 白名单；至少中间件对 `/api/agent` 记 UA/IP 并限速（建议同一 MR） |
| 双进程同容器 | 一个挂全挂 | 可接受（重启秒级、状态全在卷上）；将来要拆 sidecar 时把 rewrites 改为服务名即可 |
| rewrites 构建期固化 | 换拓扑需重新构建 | 单机单容器拓扑下无影响；`ROI_AGENT_ORIGIN` 预留了构建期覆盖 |
| 镜像体积 +python | ~+50MB | 可接受；alpine `python3` 无 pip 依赖 |
| Claude 网关不通 | 对话不可用，测算直连仍可用 | healthcheck 暴露 llm 配置状态；密钥错误在管理界面可见 |
| `supbase.env` 已在 git 历史 | 密钥视同泄漏 | 轮换 key + `git filter-repo` 清历史（安排变更窗口，与本流水线分开做） |
| 仿真服务/隧道中断 | 仿真相关工具报 `site_error` | 既有行为（不编数），页面可降级查看历史报告 |

## 10. 落地步骤

| # | 步骤 | 产出/验收 |
|---|---|---|
| 1 | 确认现场事实（§1 三行命令）| 部署方式、runner、registry 结论 |
| 2 | 建 MR：agent 目录迁入 + Dockerfile/entrypoint/rewrites/nav + 安全整改 | MR 管道 test 全绿 |
| 3 | 加 `.gitlab-ci.yml`（kaniko + ssh deploy） | 首次 build 推送镜像成功 |
| 4 | 部署机准备（§7） | compose 起容器，双健康检查 200 |
| 5 | 首次部署 + §8 验收 | /agent 可对话、estimate/bom_topo 正常 |
| 6 | 回滚演练 | 切旧 tag 30s 内恢复 |
| 7 | （并行）supbase.env 清理与密钥轮换 | 历史清理完成，CI 秘密扫描生效 |
| 8 | 访问控制加固 | /agent 仅授权来源可达 |

**总结**：这套方案的三个关键决定——agent 源码并入站点仓库（同源计算不再是拼图而是事实）、单镜像双进程（部署与回滚保持一个单元）、rewrites 同源挂载（前端零跳转、CORS 为零）——使 CI/CD 退化为标准的「测试 → 构建 → 推镜像 → ssh 换 tag」，没有额外基础设施。真正要提前处理的只有两件事：一是 `supbase.env` 的安全整改（必须在首次对外部署前完成密钥轮换），二是 `/agent` 的访问控制（agent 直连 Claude 与仿真，权限边界要和站点其他页面分开对待）。
