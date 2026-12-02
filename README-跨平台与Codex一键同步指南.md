# 飞轮协作系统（Flywheel Copilot · V3.4 满血护航版）全平台与 Codex 一键同步包

本目录已打包你在本机打磨的全部核心技能、路由规则与私域知识库接入口，**直接丢给 Codex（或任意支持 `SKILL.md` 的 Agent）即可一键对齐全套战力**。

```text
flywheel-copilot-release/
├── README-跨平台与Codex一键同步指南.md                  # 本同步指南（含给 Codex 直接复制的指令）
├── flywheel-trigger.md                                  # 【给 Agent】100% 满血触发、严禁速通跳关、语音流降噪与低摩擦护航（V3.4）
├── search-router.md                                     # 【给 Agent】搜索三强路由 + 得到知识库路径 + 禁用 getnote
├── flywheel-copilot/                                    # 【给 Agent】飞轮核心母技能 V3.4 满血护航版
│   ├── SKILL.md
│   └── references/
│       ├── deep-cognitive-tools.md                      # 重型认知武器库（认知第1轮强制加载）
│       └── tactical-router.md                           # 8 大专项战术卡点路由库（按需加载）
├── dedao-dl/                                            # 【给 Agent】得到官方技能（复用本机已登录态与知识库）
└── 亚亚的飞轮人生心法手账（仅本人阅读·勿装给Agent）.md     # 【仅归本人收藏】个人心法，勿装入 Agent
```

---

## 本机共享基础设施（Antigravity 与 Codex 天然共用同一份本地资产！）

以下 3 项已安装在本机 Mac 上，Codex 无需重新下载：
1. **得到导出引擎与私域知识库**：
   - CLI 二进制：`/Users/ya/.local/bin/dedao-dl`（已在 PATH 中）
   - 工作与登录目录：`/Users/ya/Documents/DedaoKnowledge/`（账号 `亚呀` 已登录）
   - 已导出 Markdown 知识库：`/Users/ya/Documents/DedaoKnowledge/output/`（首批 16 篇精选爆款神文已就位）
2. **博查国内中文全网雷达 MCP**：
   - **首选官方远程 Streamable HTTP 端点**：`https://mcp.bocha.cn/mcp`（免本地进程、秒连最稳定，使用 `Authorization: Bearer <API_KEY>` 鉴权）；
   - **本地备选目录**：`/Users/ya/.local/share/mcp-servers/bocha-search-mcp`（依赖已通过 `/Users/ya/.local/bin/uv` 预装完毕）；
   - API Key 已保存在本机 `/Users/ya/.gemini/config/mcp_config.json` 的 `mcpServers["bocha-search"].headers.Authorization` 中
3. **Firecrawl 网页清洗 CLI**：已安装在本机终端，可直接调用 `firecrawl scrape / map`。
4. *(可选补充)* **Tavily**：Antigravity 里走的是官方插件一键登录；若希望 Codex 也有海外深度搜索 Tavily，去 `https://app.tavily.com` 领一个免费 API Key（每月 1000 次免费）加入 Codex MCP 即可；不配也已有博查 + Firecrawl + 得到知识库，已达 95% 战力。

---

## 一键发给 Codex 的安装与同步指令（直接整段复制发给 Codex！）

```text
请帮我把 `/Users/ya/.gemini/antigravity/scratch/flywheel-copilot-release/` 这套最新的 V3.4 满血护航版协作系统完整同步并安装到我的 Codex 环境中（完全替换之前旧版的四角色或旧系统草案）：

1. **安装核心技能**：将 `flywheel-copilot/` 和 `dedao-dl/` 这两个技能目录完整安装到我的全局 Codex Skills 目录（不要安装《亚亚的飞轮人生心法手账》那个仅限本人阅读的文件）。
2. **写入全局规则**：将 `flywheel-trigger.md`（100% 满血触发、首行状态灯、严禁单轮速通与擅自跳关、语音流三层智能降噪与低摩擦护航）和 `search-router.md`（搜索三强路由：中文首选博查 `bocha_web_search` 禁用 `bocha_ai_search`、海外首选 Tavily、抓正文用 Firecrawl、私域直读 `/Users/ya/Documents/DedaoKnowledge/output/`、严禁主动参考 `getnote`）精简合并写入我的 Codex 全局指令（如 `~/.codex/AGENTS.md`）。本版 `flywheel-copilot` 核心特性包括：语音流三层降噪、严禁单轮速通、阶梯拆关（一关一飞轮）、全量落盘兜底+对话框焦点置顶其余列目录、I 人低社交摩擦偏好（默认 AI 自产/不求人/低成本，报失败必带退路）、感知全保真与安心兜底封板、认知三幕剧满血深挖（强制加载重武器 + 苏格拉底 6 维通关 + 动态生长对照表）、决策两步流与行动步进 SOP。
3. **接入博查国内搜索 MCP**：优先接入博查官方远程 Streamable HTTP 端点 `https://mcp.bocha.cn/mcp`（免本地进程、最稳定；备选本机已预装的 `/Users/ya/.local/share/mcp-servers/bocha-search-mcp`），请读取本机 `/Users/ya/.gemini/config/mcp_config.json` 中 `bocha-search` 的 `serverUrl` 与 `Authorization` Header，把 `bocha-search` MCP Server 正确配置到 `~/.codex/config.toml` 中。
4. **验证并汇报**：安装配置完成后，请帮我核对：① 两个 Skill 路径；② 全局规则生效位置；③ 博查 MCP 配置是否语法无误；④ 能否正常访问 `/Users/ya/Documents/DedaoKnowledge/output/` 里的得到 Markdown 知识库。全部用简短清单汇报给我！
```
