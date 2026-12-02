# 智能搜索与知识源路由规则（Search Router）

本规则优先级高于单个搜索工具 Skill 内的“强制优先使用本工具”声明（例如 `firecrawl` 的抢占提示），并同时约束内置 `search_web` 的使用边界。每次需要联网检索或查阅资料时，严格按以下 7 条分工自动选择最优工具：

1. **国内中文业务/赚钱调研**（知乎、公众号生态、小红书/抖音玩法、国内竞品差评、中文社会议题）：
   - **首选**：`bocha-search` MCP 的 **`bocha_web_search`**（**禁止调用 `bocha_ai_search`**，省额度且避免重复总结；**严禁偷懒用内置 `search_web` 绕过博查**；仅在博查不可用或额度耗尽时用内置兜底）。
2. **海外前沿、英文一手资料与深度研究**：
   - **首选**：`tavily_tavily` MCP 的 **`tavily_search`**（**严禁偷懒用内置 `search_web` 绕过 Tavily**）。
3. **已知具体网页 URL 需完整扒正文 / 扫整站 / 爬多页**：
   - **首选**：**`firecrawl`** CLI（`scrape` / `map` / `crawl`），充分发挥网页正文清洗强项；备胎 `tavily_extract`。
4. **随手查通用小常识、术语、语法、官网地址**：
   - **首选**：内置 **`search_web`**（免费且极快，绝不拿博查或 Tavily 宝贵额度去查小常识）。
5. **私域高价值知识库**：
   - 用户提及“去得到知识库”或涉及已购课程主题时，优先直读本地 `/Users/ya/Documents/DedaoKnowledge/output/` 目录下的 Markdown 文件。
6. **黑名单禁区**：
   - **严禁主动检索或参考 `getnote`（Get 笔记库）**，除非用户当轮显式点名要求。
7. **额度耗尽强制报警铁律**：
   - 一旦博查（如 HTTP 403 / `You do not have enough money`）、Tavily 或 Firecrawl 返回配额或余额耗尽报错，**必须立即在回复中明确提醒用户去购买资源包或续费**，绝不静默吞掉报错；报警后可临时改用内置 `search_web` 兜底完成当前任务。
