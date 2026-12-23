<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="KrLito7 — AI Workflow & Developer Tools Builder" src="assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <b>把 AI 从聊天框推进真实工作流：自己搭环境、自己写工具、自己做实跑验收。</b><br>
  <sub>Building local-first AI developer tools, deterministic data pipelines, and interactive web projects.</sub>
</p>

<p align="center">
  <a href="https://krlito7.github.io/resume/"><b>个人简历 / Resume</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KrLito7/memloom"><b>memloom (v0.2.0)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KrLito7/trendlens"><b>trendlens (AI Radar)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KrLito7/phantom-jam"><b>phantom-jam (v1.0.0)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KrLito7/resume"><b>resume-site</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KrLito7?tab=repositories"><b>All Repositories</b></a>
</p>

---

### 关于我 / About

- **在读背景**：宁波大学 2026 级本科生（主修化学），专注 **AI 应用开发、Python 工具链与全栈工程**，走工程作品驱动的实习与就业路线。
- **在做什么**：围绕每天真实遇到的效率与表达需求做可复用工程——把多来源 AI 编程会话织成可检索知识图谱（`memloom`），搭建带实时 SSE 推送的 GitHub Trending AI 架构雷达（`trendlens`），以及交互式物理仿真与代码驱动音视频渲染管线。
- **工程原则**：**可复现大于玄学** —— 能用纯标准库和确定性规则跑通的，不强行上重型依赖；上线前先过测试、实跑与边界检查，不把未验证的结论写进文档。

---

### 代表项目 / Featured Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/KrLito7/memloom">memloom（织忆）</a> · <code>v0.2.0</code></h4>
      <p><b>把本地 AI 编程会话档案织成可导航的 Obsidian 记忆库与本地 Web 检索台。</b></p>
      <ul>
        <li>支持 <code>DSH</code> / <code>Claude Code</code> / <code>Codex</code> / <code>Google Antigravity</code> 四类会话解析，按工作目录与共享文件并查集自动聚类项目。</li>
        <li><b>零第三方运行时依赖</b>（纯 Python 3.9+ 标准库）· 内置 <code>memloom serve</code> 本地只读 Web 检索台（全文搜索、活跃趋势图与双链跳转）及可选 <code>--enrich</code> 摘要增强。</li>
        <li><b>89 项单元测试</b>（<code>unittest</code>）+ 7 道发布前自检闸门 + GitHub Actions 多系统/多版本 CI。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/KrLito7/phantom-jam">phantom-jam</a> · <a href="https://krlito7.github.io/phantom-jam/">Live Demo</a></h4>
      <p><b>幽灵堵车交互式物理流模拟器 + 代码驱动科普视频工程。</b></p>
      <ul>
        <li>零依赖单文件交互模拟（Bando OVM / Sugiyama 2008 / Stern 2018），支持车流密度与反应灵敏度实时调参及「海绵车」消波验证。</li>
        <li>完整 <code>video-project/</code> 渲染工程：<code>Node.js</code> + <code>playwright-core</code> 4 路并行 60fps 逐帧绘制、TTS 旁白对齐与 <code>ffmpeg</code> 音画合流。</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/KrLito7/trendlens">trendlens</a> · <a href="https://trendlens-i0qb.onrender.com/">Live App</a> · <a href="https://krlito7.github.io/trendlens/">Pages Demo</a> · <code>FastAPI + SSE</code></h4>
      <p><b>GitHub Trending AI 架构雷达与项目精读全栈工作台。</b></p>
      <ul>
        <li><b>FastAPI + Pydantic v2 + SQLite（WAL）</b>：支持榜单抓取分类、任意 <code>owner/repo</code> 异步拆解，及按用户隔离（<code>PBKDF2</code> + <code>HMAC</code>）的精读收藏与 Markdown 笔记库。</li>
        <li><b>SSE 实时推送 + 双模引擎</b>：后台线程通过 <code>EventSource</code> 实时推送进度，支持 OpenAI 兼容网关四维架构分析与规则引擎兜底。</li>
        <li><b>公网全栈上线与工程验收</b>：基于 <code>Dockerfile</code> 部署至 <b>Render</b>（实测实时抓榜 16 仓），并上线 <b>GitHub Pages / <a href="https://huggingface.co/spaces/Kirito0918/trendlens">HF Space</a></b> 零冷启动版；<b>29 项 pytest</b> 全绿（14 项集成 + 15 项四维离线评测）+ 无头 Edge 5 视口验收。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/KrLito7/resume">resume-site</a> · <a href="https://krlito7.github.io/resume/">Live Site</a></h4>
      <p><b>零构建、数据驱动的个人简历站点与 A4 打印排版方案：</b></p>
      <ul>
        <li>纯原生 HTML / CSS / JS（自适应深浅双主题、流式板块配置与移动端响应式断点）。</li>
        <li>通过无头 Chromium（<code>CDP</code>）自动截图、校验视口零溢出并导出验证 3 页 A4 PDF。</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><b>更多本地工程实践 / Other Engineering Practice（自动化与协议工具，持续整理开源中）</b></summary>

- **桌面消息转发与诊断工具（<code>wechat-forwarder</code>）**：Python 桌面端 GUI + 消息清洗转发 + `doctor` / `selftest` 自检脚本，解决真实编码与发送链路校验。
- **协议与浏览器自动化工具链**：`qq-bridge`（OneBot + MCP 接入）与基于无头 Chrome / CDP 的只读巡检、回读核实工作流。

</details>

---

### 技术栈与下一步 / Tech Stack & Roadmap

| 维度 | 当前主力与在用工具 | 下一步进阶（2027 实习冲刺） |
|---|---|---|
| **编程语言** | `Python` · `C` · `JavaScript / Node.js` · `HTML / CSS` · `PowerShell` | 深化 Python 工程与算法（`C` / `Python` 刷题） |
| **AI 与自动化** | 多 Agent 工具链（`Claude Code` / `Codex` / `Antigravity` / `DSH`）· `MCP` · `CDP` · `SSE` | 接入真实工作流的多仓库 Agent / RAG 服务化与线上部署 |
| **工程与测试** | `FastAPI` · `SQLite` · `GitHub Actions` · `pytest / unittest` · `Playwright` · `ffmpeg` | Docker 容器镜像构建联调 · `PostgreSQL` · 生产可观测性 |
| **开源协作** | 独立发布 `memloom` / `trendlens` / `phantom-jam`（CI / 文档 / 实跑验收） | 向社区活跃 `Python` / `Agent` / `Obsidian` 仓库贡献真实 PR |

---

<p align="center">
  <sub>Open to <b>AI Application / Python / Full-Stack Engineering</b> internships · <a href="https://krlito7.github.io/resume/">查看完整简历 →</a></sub>
</p>
