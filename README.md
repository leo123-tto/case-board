# 案件看板 · CaseBoard

> **免费律师案件管理软件 & 本地优先法律 AI 办案工作台（macOS · Windows）**  
> **不动你的源文件（原始文件只读）**，把散落在几十个文件夹里的案卷、开庭/保全期限、法律文书写作与 AI 助手，收进同一块桌面看板。

[![Website](https://img.shields.io/badge/官网免费下载-lawtools.top-c6f36b?style=flat-square&labelColor=121212)](https://lawtools.top/?utm_source=github&utm_medium=readme&utm_campaign=caseboard)
[![Online Demo](https://img.shields.io/badge/免下载在线演示-15步体验-2ea44f?style=flat-square)](https://lawtools.top/demo/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)
[![Video Tutorials](https://img.shields.io/badge/视频教程-9集从零上手-blue?style=flat-square)](https://lawtools.top/tutorials/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)
[![Author Site](https://img.shields.io/badge/作者主页-ajkb.app-555555?style=flat-square)](https://ajkb.app/?utm_source=github&utm_medium=readme&utm_campaign=caseboard)
[![License](https://img.shields.io/badge/0.4.x_源码许可-PolyForm_Noncommercial_1.0.0-orange?style=flat-square)](./LICENSE)

[中文文档](#定位与核心价值) · [English Summary](#english-summary) · [English Overview (lawtools.top)](https://lawtools.top/en/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard) · [下载 v0.6 免费新版](https://lawtools.top/download/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard) · [横向对比](#与-excel飞书网页版-ai-有什么区别) · [常见问题 FAQ](#常见问题-faq)

---

> [!IMPORTANT]
> ### Looking for the latest Caseboard (案件看板)? Download free v0.6 at [lawtools.top](https://lawtools.top/en/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)
> - **现役最新版**：案件看板 New（`0.5 / 0.6` 系列，当前 `v0.6.0`，推倒重写的新一代桌面办案工作台），**安装包持续免费更新**，支持 **macOS 13+（Apple 芯片）** 与 **Windows 10/11（64 位）**，可与 0.4 老版并排安装、数据互不影响。
> - **官方直达入口**：
>   - 中文官网 & 免费下载：**[lawtools.top/download](https://lawtools.top/download/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)** · **[English Overview (Caseboard)](https://lawtools.top/en/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)**
>   - 先看效果（免下载）：**[15 步在线交互演示](https://lawtools.top/demo/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)** · **[9 集从零上手视频教程](https://lawtools.top/tutorials/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)** · **[作者个人站 ajkb.app](https://ajkb.app/caseboard/?utm_source=github&utm_medium=readme&utm_campaign=caseboard)**
>   - 不会装 / 怕系统拦截：支持让 WorkBuddy 等 AI 软件读取 [`install/agent.txt`](https://lawtools.top/install/agent.txt) 一句话自动代装。
> - **关于本仓库**：本仓库仅保存 **Caseboard `0.4.x` 历史版本的开源源码**（Tauri 2 + React 19 + Rust，PolyForm Noncommercial 1.0.0，0.4 安装包已停止分发）；`0.5 / 0.6` 起为闭源免费桌面软件，最新功能与免费安装包请以 `lawtools.top` 为准。

---

## 0.4.x 开源底座 vs 0.5「案件看板 New」怎么选？

| 对比项 | 案件看板 New（0.5 系列 · 推荐日常办案） | 本仓库（0.4.x 历史开源源码） |
|---|---|---|
| **获取方式** | **[lawtools.top](https://lawtools.top/download/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)** 免费下载安装包（持续更新） | 本仓库源码自编译（0.4 安装包已停止分发） |
| **源码与许可** | 闭源免费桌面软件（核心办案链路全部免费，少数高级能力需授权码） | 公开源码（PolyForm Noncommercial 1.0.0，非商业免费，非 OSI 开源许可） |
| **核心能力范围** | 推倒重写：三大场景（管诉讼全流程 + 项目化写材料 + 独立 Agent 与本地知识库） | 诉讼/执行可视化看板 + LLM 全局抽 + 元典查被执行人 + 法律小工具 |
| **平台支持** | macOS 13+（Apple 芯片）、Windows 10/11（64 位）；Intel Mac 停在 0.5.36 旧版 | 源码支持 macOS / Windows 自行构建 |
| **适合谁** | **99% 的执业律师与办案小组**（开箱即用、零代码） | 想研究 Tauri + Rust + Legal AI 架构的开发者与技术型律师 |

---

## 定位与核心价值

**案件看板 CaseBoard** 是由一线民商事诉讼与执行律师为自己和同行打造的**本地优先（Local-First）律师案件管理软件与法律 AI 办案工作台**，目标很直接：**取代纯靠手填的 Excel 案件登记表，让 AI 真正接进你的真实案卷文件夹。**

- **不动你的源文件（原始文件只读）**：直接读取你电脑里原有的案件文件夹，不移动、不重命名、不覆盖原文件。随时卸载，卷宗分毫未损。
- **一眼看清所有在办案件进展**：自动抽取案号、法院、案由、标的额、原被告、法官联系与关键节点，开庭、举证、上诉、财产保全续封与分期付款到期提前置顶提醒。
- **BYOK 自备云端能力，不卖平台模型积分池**：软件本身免费，推理模型（如 DeepSeek，亦支持自定义接口 / 自部署模型）、OCR、法律数据库（如元典）由你填自己的服务商账号，按实际用量直接付给服务商；不用就不花钱。
- **专为零代码法律人设计**：不需要懂编程、不需要建数据库，把案件文件夹拖进去就能用。

## 界面预览（0.4 开源版截图 · 0.5 新版请看[官网在线演示](https://lawtools.top/demo/index.html)）

| | |
|:---:|:---:|
| ![诉讼首页：个性化问候 + 重要日期提醒 + 在办案件卡片](./.github/assets/shot-1-dashboard.png) | ![案件详情 + 案件 AI 助手：确认案情、定位争议焦点、自动检索法规与类案](./.github/assets/shot-2-ai-agent.png) |
| 诉讼首页 · 重要日期 + 在办案件卡片 | 案件详情 + AI 助手定位争议焦点 |
| ![AI 生成的类案检索分析文书，所见即所得编辑、导出 HTML / Word](./.github/assets/shot-3-doc-editor.png) | ![工具模块：法律计算工具、本地知识库共享、案件自动化](./.github/assets/shot-4-toolbox.png) |
| AI 生成文书 · 所见即所得编辑 / 导出 Word | 法律工具箱 · 计算器 / 知识库 / 自动化 |

---

## 与 Excel、飞书、网页版 AI 有什么区别？

| 维度 | 案件看板 CaseBoard | Excel 案件登记表 | 飞书 / 传统律所 SaaS | 网页版 DeepSeek / ChatGPT |
|---|---|---|---|---|
| **如何对待原案件文件** | **直接扫描现有文件夹，原始文件只读不动** | 纯手工维护路径与表格 | 多需上传云端或按平台目录重建 | 每次对话需手动重传文件 |
| **开庭 / 保全续封提醒** | 从传票、裁定自动提取并汇总置顶 | 手填，漏填即漏期 | 需人工填写或搭复杂流程 | 无跨案台账与到期提醒 |
| **文书写作与案卷联动** | 同屏看案卷 + AI 辅助 + 导出 Word | 不支持 | 偏审批与固定模板 | 生成后需手动复制到 Word 重排 |
| **费用机制** | **安装包持续免费，BYOK 按量直付服务商** | 免费 / Office 订阅 | 按人头年费或平台积分池 | 网页免费额度或月度会员 |
| **推荐配合方式** | **个人与办案小组的日常 AI 办案主工作台** | 高度自定义的辅助统计表 | 多人审批与团队通知协作 | 零散临时问答 |

> 更详细的律师选型分析见官网指南：[《律师案件管理软件怎么选》](https://lawtools.top/guides/lawyer-case-management.html) · [《案件看板与 Excel、飞书怎么选》](https://lawtools.top/guides/caseboard-vs-excel-feishu.html) · [《隐私、联网与费用说明》](https://lawtools.top/guides/privacy-and-cost.html)

---

## 本仓库（0.4.x 源码）核心架构与模块

| 模块 | 核心实现 |
|---|---|
| **诉讼看板** | 11 档审理与执行状态机（接案 / 立案中 / 仲裁中 / 待开庭 / 审理中 / 已调解 / 上诉期 / 二审 / 再审 / 执行中 / 已结案），支持仲裁 → 一审 → 二审 → 再审历程 |
| **执行专项** | 独立筛选执行案件，聚合被执行人信息、执行标的、执行节点时间轴与履行约定；支持接入元典查询企业工商、失信、限消、股权冻结与关联投资并生成风险提示报告 |
| **LLM 全局抽** | 在上下文预算内汇总全案文字与 OCR 结果，输出结构化案件字段 JSON 与律师助理视角案件分析报告；人工修改的字段受保护不被下次覆盖 |
| **法律计算工具箱** | 内置诉讼费、利息与执行款（LPR 历史）、律师费、天数、数字大写等工具（浏览器免安装版同样开放于 [lawtools.top/tools](https://lawtools.top/tools/index.html)） |

### 技术栈与本地构建（0.4.x）

- **框架**：Tauri 2 + React 19 + TypeScript + Rust + SQLite
- **构建前提**：Node.js 20+、Rust Toolchain（stable）、macOS Xcode Command Line Tools 或 Windows MSVC + WebView2

```bash
git clone https://github.com/leo123-tto/case-board.git
cd case-board
npm install
npm run tauri dev      # 本地开发运行
npm run tauri build    # 打包桌面应用
```

---

## 隐私、联网边界与人工复核声明

1. **不动你的源文件**：软件仅只读访问用户选择的本地案件文件夹，不改动原件；派生索引与数据库存在用户本机。
2. **本地优先不等于永不联网**：案件材料不经过软件作者服务器。启用云端大模型（如 DeepSeek）、云端 OCR 或法律数据库时，任务所需内容会按你的配置直接发送给对应服务商（费用由服务商按量收取）。支持自定义兼容接口以接入自部署本地模型。
3. **非法律意见**：AI 提取的案情、期限、法条、案例与起草的文书均须由执业律师人工核对确认。

---

## 常见问题 FAQ

- **Q：下载 0.5 新版后，Mac 提示「无法验证开发者 / 已损坏」或 Windows 提示「已保护你的电脑」怎么办？**  
  A：因为未购买苹果/微软付费代码签名证书，首次拦截属正常现象，安装包没坏。请只从 `lawtools.top` 下载，按 [安装教程](https://lawtools.top/install/index.html) 放行，或让 WorkBuddy 等 AI 软件按 [`agent.txt`](https://lawtools.top/install/agent.txt) 代装。
- **Q：我在用 0.4 老版，怎么升级到 0.5 新版？**  
  A：0.5 是推倒重写的「案件看板 New」，不会通过 0.4 的检查更新自动升级，直接去 [lawtools.top/download](https://lawtools.top/download/index.html) 安装即可，新老版本并排共存、数据互不影响。
- **Q：为什么本仓库 0.4.x 源码不接受新功能 PR？**  
  A：0.4.x 已作为历史源码留档，日常功能演进集中在 0.5 案件看板 New；欢迎提使用反馈与文档修正。

---

## English Summary

**Caseboard** (also styled **CaseBoard**; Chinese name: **案件看板** / **案件看板 New**) is a **free, local-first desktop case management app and Legal AI workbench** built by Chinese litigation lawyer Liu Cheng ([ajkb.app](https://ajkb.app/?utm_source=github&utm_medium=readme&utm_campaign=caseboard)) for Chinese solo practitioners and boutique litigation teams (macOS Apple Silicon & Windows 64-bit). *Disambiguation: Caseboard (案件看板) at `lawtools.top` is an independent desktop Legal AI workbench for Chinese legal practice and is unrelated to overseas tools sharing the word "Caseboard" (such as `caseboard.ai`, `caseboard.io`, or `caseboardapp.org`).*

- **Read-only on original case files**: Point Caseboard to your existing local case folders—it never moves, renames, or overwrites your original documents.
- **Three core workflows (v0.5 / v0.6 "Caseboard New", currently v0.6.0)**: End-to-end litigation & enforcement tracking (hearings, deadlines, asset preservation renewals), project-based legal drafting with Word export, and an autonomous Agent powered by your local legal knowledge base.
- **BYOK (Bring Your Own Key), zero platform credit lock-in**: The desktop installer is free and continuously updated. Cloud LLM inference (DeepSeek, OpenAI-compatible, or self-hosted models), OCR, and legal database APIs connect directly to your own provider accounts.
- **What's in this repository**: This repository preserves only the historical open source code of **Caseboard v0.4.x** (Tauri 2 + React 19 + Rust, licensed under PolyForm Noncommercial 1.0.0; v0.4 installers discontinued). For the latest rewritten **v0.6 free desktop binary**, English overview, live interactive web demo, and documentation, visit **[lawtools.top/en](https://lawtools.top/en/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)** or **[lawtools.top/download](https://lawtools.top/download/index.html?utm_source=github&utm_medium=readme&utm_campaign=caseboard)**.

---

## 作者与更多开源项目

- **作者**：刘成（笔名「不折腾的刘律」），上海邦信阳律师事务所合伙人，2016 年起执业，主做民商事诉讼与执行，微信公众号「零代码法律人」主理人。
- **产品官网与免费法律计算器**：[https://lawtools.top/](https://lawtools.top/)
- **作者个人网站与 90+ 篇法律 AI 实战文章**：[https://ajkb.app/](https://ajkb.app/)
- **更多开源作品**：
  - [legal-ai](https://github.com/leo123-tto/legal-ai) — 中国法律人本地 AI 知识库与元典检索 Agent 技能包（MIT）
  - [mempack](https://github.com/leo123-tto/mempack) — 记忆行李箱：跨 AI 个人记忆收回与启动包技能（MIT）
  - [deck-kit](https://github.com/leo123-tto/deck-kit) — 演讲者遥控大屏视频的断网可用网页幻灯（AGPL-3.0）
  - [claudio](https://github.com/leo123-tto/claudio) — 大模型当 DJ 的可自部署网页版个人 AI 电台（MIT）
  - [api-usage-monitor](https://github.com/leo123-tto/api-usage-monitor) — 隐私优先的 macOS 菜单栏 AI 用量监控工具（Apache-2.0）

## License

本仓库 `0.4.x` 源码采用 [PolyForm Noncommercial License 1.0.0](./LICENSE)（非商业用途免费；商业分发、二次上架销售或企业级私有化商用需获得作者另行授权）。
