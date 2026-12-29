# 文易 Wenyi · FintextAI（ShijieData / 势界数据）

**面向经管与社科学术研究的开放科研基础设施** — 公益中英文学术文献库、实证研究数据库与 AI Agent 科研生态。  
**Open research infrastructure for empirical economics, finance, accounting, and management** — free bilingual academic literature search, empirical panel datasets, and AI Agent skills.

---

## 核心入口 · Official Links

| 产品与服务 · Product | 简介 · Overview | 访问入口 · Link |
| --- | --- | --- |
| **文易公益文献库** | 覆盖 480 万+ 中文核心期刊与国际英文学术源，支持双语检索、摘要精读、引文追踪与 GB/T 7714 / BibTeX 引文导出 | [www.fintextai.com/literature](https://www.fintextai.com/literature) |
| **参考文献防幻觉核验** | 批量核验论文参考文献真实性，自动识别作者/年份冲突、补齐官方 DOI 并标注撤稿风险 | [www.fintextai.com/literature/verify](https://www.fintextai.com/literature/verify) |
| **文易实证研究数据库** | 覆盖中国企业、金融市场、宏观区域、专利创新、ESG 与政策文本的实证面板数据、变量字典与论文测度先例 | [www.fintextai.com/database](https://www.fintextai.com/database) |
| **开源 Agent Skills** | 30 秒将文易文献库与实证数据库接入 Codex、WorkBuddy、CodeBuddy、Claude Code 与 Cursor | [ShijieData/wenyi-skills](https://github.com/ShijieData/wenyi-skills) |
| **文易桌面端与 CLI** | 一体化本地科研工作台（Stata / R / Python、Word 引文直插、盲审隔离、Zotero 同步） | [www.fintextai.com/download](https://www.fintextai.com/download) |
| **使用文档与教程** | 快速上手指南、文献检索语法、数据口径与 AI 协作最佳实践 | [www.fintextai.com/docs](https://www.fintextai.com/docs) |

---

## 30 秒接入你的 AI 科研助手 · Connect Your AI Agent

- **`skills.sh`（通用）**：`npx skills add ShijieData/wenyi-skills`
- **WorkBuddy / 腾讯 SkillHub**：`skillhub install wenyi-literature && skillhub install wenyi-data`
- **ClawHub / OpenClaw**：`clawhub install wenyi-literature && clawhub install wenyi-data`
- **Claude Code**：`claude plugin marketplace add ShijieData/wenyi-skills && claude plugin install wenyi@shijiedata`
- **OpenAI Codex（Remote MCP）**：`codex mcp add wenyi --url https://mcp.fintextai.com/mcp && codex mcp login wenyi`

浏览器一次授权登录（无头/沙箱环境支持 `login --device` 设备码授权），纯 Python 3 标准库零依赖运行，服务端路径白名单严格隔离。

---

## 公开仓库 · Public Repositories

- **[ShijieData/wenyi-skills](https://github.com/ShijieData/wenyi-skills)** — 文易官方开源 Agent Skills（`wenyi-literature` + `wenyi-data`），兼容 `agentskills.io`、`skills.sh`、Codex、WorkBuddy 与 Claude Code。
- **[ShijieData/ShunPlus](https://github.com/ShijieData/ShunPlus)** — 势界数据 SDK。

---

官网：[https://www.fintextai.com](https://www.fintextai.com) · 欢迎在 [wenyi-skills Issues](https://github.com/ShijieData/wenyi-skills/issues) 反馈需求与建议。
