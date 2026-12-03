<div align="center">

# QW · DSH WORKS -- 把 DSH 装配成你的工作台

> **基于 DeepSeek Harness（DSH）开发的应用与资源索引**
> 把 DSH 从「一个对话客户端」改造成「一套可装配的智能体工作台」——以下是过程中的应用、插件与可复用资源。

![DSH](https://img.shields.io/badge/Engine-DeepSeek%20Harness-D4AF37?style=flat-square)
![Plugin](https://img.shields.io/badge/Plugins-6%20local-2f7d5b?style=flat-square)
![Resources](https://img.shields.io/badge/Resources-4-D4AF37?style=flat-square)
![Node](https://img.shields.io/badge/Node-%3E%3D20-3a6ea5?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6f6a5f?style=flat-square)

[站点](https://qw.github.io) · [仓库](https://github.com/qw/qw.github.io) · [插件市场](https://github.com/qw/qw.github.io/tree/main/apps) · [资源库](https://github.com/qw/qw.github.io/tree/main/resources)

</div>

---

## 一、这是什么

`qw.github.io` 是一个**展示型仓库**：集中收录基于 **DeepSeek Harness（DSH）** 桌面端二次开发的应用、插件与可复用资源。

DSH 是一款以 Cordis 插件树为核心的 AI Agent 桌面端，通过 `package.json` 的 `dsh` 清单字段 + `cordis.patch.yml` + 客户端注入，允许把自写的服务端入口和 Web 面板挂进宿主。本仓库按这条链路，沉淀了从**工作台皮肤 → 业务面板 → 人格服务 → 外部桥接**的完整实践。

> **一句话定位**：这里是 DSH 的「本地应用商店 + 开发笔记」——能直接装的应用放 `apps/`，能直接抄的资源放 `resources/`。

| 维度 | 说明 |
|---|---|
| 宿主 | DeepSeek Harness 桌面端（`>=0.2.2-rc.2 <0.3.0-0`） |
| 运行环境 | Node `>=20` / Windows · macOS · Linux |
| 插件规范 | npm 包 + `dsh.manifestVersion: 1` + bundle patch + client inject |
| 当前 profile | `QWAGENT`（已装配 17 个 bundle，含 4 个本地开发插件） |

---

## 二、应用矩阵（Applications）

> 状态图例：🟢 已安装运行　🟡 搭建中　🔵 规划中　🔴 阻塞

| # | 应用 | 包名 / 标识 | 类型 | 状态 | 一句话说明 |
|---|---|---|---|---|---|
| 1 | **智能体工作台** | `@local/agent-workbench` | 客户端工作台 | 🟢 | 文件/工作区、AI 对话+模型、任务看板、插件技能四大模块一体化 |
| 2 | **文档工作台助手** | `@local/dsh-doc-workbench` | 人格 + 服务插件 | 🟢 | 文档读写、看板联动、飞书回传、多模型路由的文档处理闭环 |
| 3 | **QW AgentOS Logo** | `@local/qw-agentos-logo` | 品牌注入插件 | 🟢 | 全局替换宿主标识，沙漠金视觉统一 |
| 4 | **DSH RSS 阅读器** | `@local/dsh-rss-reader` | 客户端面板 | 🟢 | 本地化 RSS 订阅与速览面板 |
| 5 | **飞书桥** | `feishu-bridge` | 外部桥接 | 🟡 | 飞书机器人 ↔ 本机 DSH 双向常驻，消息触发执行并回传卡片 |
| 6 | **AgentOS 工作台** | `qw-agentos` | 独立软件（DSH 插件形态） | 🔵 | 类 WorkBuddy 工作台，任务/看板 + 插件市场 + 文件工作区 |

### 2.1 智能体工作台 `@local/agent-workbench`

- **定位**：DSH 客户端工作台，把 DSH 从纯对话改造成「业务整页 + 按需会话」的工作台。
- **结构**：`index.js`（服务端入口）+ `client.js`（已构建单文件客户端）+ `cordis.patch.yml` + `locale/zh|en` + `icon.svg`。
- **能力**：`immediately: true` 启动即挂载；注入 `@deepseek-ai/dsh-client-ui-conversation`，使用宿主原生会话而非自造聊天界面。
- **路径**：`apps/agent-workbench/`

### 2.2 文档工作台助手 `@local/dsh-doc-workbench`

- **定位**：提示词/人格型插件，聚焦「读取 → 执行 → 更新 → 产出」四步法。
- **结构**：`lib/index.js`（导出 `apply` / `Config` / `name`，注册 `docWorkbench.personas` 服务）+ `personas/doc-workbench-assistant.md`（人格 frontmatter + 完整提示词）+ locale + 沙漠金图标。
- **配置项**：`enabled` / `root` / `feishuCardMaxChars`（默认 800）/ `trackTokenUsage`。
- **指令**：`/读文件` `/写纪要` `/建任务` `/发飞书` `/查状态` `/收工归档`。
- **边界**：内部动作自主执行，外部动作（发消息、删文件、改共享文档）须二次确认；不越界工作区。
- **路径**：`apps/dsh-doc-workbench/`

### 2.3 QW AgentOS Logo `@local/qw-agentos-logo`

- **定位**：品牌层插件，`immediately: true` 全局注入 QW AgentOS 标识。
- **结构**：与工作台同构（服务端 + 客户端 + patch + locale + `docs/preview.svg`）。
- **路径**：`apps/qw-agentos-logo/`

### 2.4 DSH RSS 阅读器 `@local/dsh-rss-reader`

- **定位**：本地安装的 RSS 订阅面板（`local-dsh-rss-reader-3.0.0.tgz`）。
- **用途**：信息源聚合，作为智能体工作台的「输入侧」补充。
- **路径**：`apps/dsh-rss-reader/`

---

## 三、资源库（Resources）

> 可直接复用、复制或按项目微调的开发资产。

| # | 资源 | 格式 | 规模 | 适用场景 |
|---|---|---|---|---|
| 1 | [DSH 工作台开发执行清单](resources/dsh-workbench-checklist.html) | HTML（可勾选，localStorage 保存） | 13 阶段 · 77 勾选项 | 从需求确认到 UI 实测的全流程卡点 |
| 2 | [文档助手智能体提示词合集](resources/agent-prompts.md) | Markdown | 3 份 system prompt | 会议纪要 / 战报生成 / 文档工作台 |
| 3 | DSH 插件最小模板 | 目录模板 | 5 个核心文件 | 新插件冷启动 |
| 4 | 官方工作台开发规范（2026-10-27） | 参考索引 | 11 章 | 字段核对与合规审查 |

### 3.1 DSH 工作台开发执行清单

按官方《工作台开发规范》整理的**可执行 checklist**，覆盖 13 个阶段：

```
0 确认需求 → 1 检查环境 → 2 最小流程与布局 → 3 包骨架 → 4 必填字段
→ 5 patch/服务端 → 6 客户端/面板 → 7 布局边界 → 8 会话与工作区
→ 9 构建校验 → 10 安装重启 → 11 UI 自测 → 12 收尾汇报
```

内置必填字段表、patch/服务端/客户端模板、布局决策树、UI 自测清单；勾选状态本机保存，代码块一键复制。

### 3.2 文档助手智能体提示词合集

| 场景 | 角色 | 核心能力 | 关键产出 |
|---|---|---|---|
| ① 会议纪要助手 | 小会型 | 转写清洗 + 决议/待办/风险三类提取 | 纪要 + 三张表 |
| ② 报告生成助手 | 战报型 | 数据驱动 + 五段式叙事 + 去 AI 味 | 一页纸 + 完整版 |
| ③ DSH 工作台文档插件助手 | 工作台型 | 四模块联动 + 飞书回传 + 工作四步法 | 文档处理闭环 |

三份均可作为 Agent 的 `system prompt` 独立注入。

### 3.3 DSH 插件最小模板

一个可安装插件的最小文件集（以 `@local/agent-workbench` 为参照）：

```
plugin/
├── package.json          # dsh 清单：manifestVersion / bundle.patch / client.inject
├── cordis.patch.yml      # 服务注册项，- insert: [{ id, name }]
├── index.js              # 服务端入口：exports apply / Config / name
├── client.js             # 已构建的单文件客户端，window.__ModuleLoader__.load
└── locale/{zh,en}.json   # 元数据本地化
```

**必填字段速查**：`name` / `version`（完整 SemVer）/ `type: module` / `main` / `exports["."]` / `dsh.bundle.patch` / `dsh.client.platform: "web"` / `dsh.client.inject` 含 `dsh-desktop-workbenches`。

---

## 四、DSH 生态与本机环境

### 4.1 已装配插件（QWAGENT profile）

| 类别 | 插件 |
|---|---|
| 本地开发 | `@local/agent-workbench`、`@local/dsh-doc-workbench`、`@local/qw-agentos-logo`、`@local/dsh-rss-reader`、`@local/dsh-rss-reader` |
| 官方/市场 | `dsh-boot-suite`、`billion-context`、`dsh-context`、`dsh-cost-pill`、`dsh-free-search`、`dsh-mcp-connector`、`dsk-skills-manager`、`dsh-im`、`dsh-connect-workbuddy`、`dsh-brand-color`、`dsh-remotion`、`dsh-better-sidebar` |
| 桥接 | `@agents-anywhere/dsh-bridge-next`、`feishu-bridge` |

### 4.2 可用模型

`Hy4` · `DeepSeek-V4.1-Flash` · `GLM-5.4 / 5.3 / 5.2` · `Kimi-K3.1-Pro` · `MiniMax-M3.1-Flash` · `Space-Bunny`

---

## 五、快速开始

### 5.1 安装一个本地插件

```bash
# 从本地目录导入
dsh plugin add ./apps/dsh-doc-workbench

# 或先打包再安装
cd apps/agent-workbench && npm pack
dsh plugin add ./qw-local-agent-workbench-1.0.0.tgz
```

导入后插件合并进目标 profile 的 `cordis.patch.yml`：

```yaml
- insert:
    - id: doc-workbench
      name: '@local/dsh-doc-workbench'
```

在 `设置 → 插件` 中启用/停用；需要时通过 Harness 菜单重启生效。

### 5.2 新建一个插件

1. 复制 `resources/plugin-template/` 为 `apps/<你的插件名>/`
2. 改 `package.json` 的 `name` / `version` / `dsh.client.inject`
3. 在 `index.js` 暴露 `apply` / `Config` / `name`，在 `cordis.patch.yml` 注册服务
4. `pnpm pack` 生成 tarball 并核对包内容
5. `dsh plugin add` 导入 → 打开工作台做真实 UI 自测

> ⚠️ 本地自用无需 GitHub / 仓库 URL；一个包只放一个工作台；从 `.tgz` 安装而非源码启动；UI 实测才算完成。

---

## 六、目录结构

```
qw.github.io/
├── README.md
├── apps/
│   ├── agent-workbench/       # 智能体工作台
│   ├── dsh-doc-workbench/     # 文档工作台助手
│   ├── qw-agentos-logo/       # 品牌注入
│   └── dsh-rss-reader/        # RSS 面板
├── resources/
│   ├── dsh-workbench-checklist.html
│   ├── agent-prompts.md
│   └── plugin-template/
└── docs/
```

---

## 七、路线图

| 方向 | 事项 | 状态 |
|---|---|---|
| 桥接 | feishu-bridge 双向常驻稳定性与卡片回传 | 🟡 |
| 工作台 | AgentOS 独立软件（看板 + 插件市场 + 工作区） | 🔵 |
| 资源 | 补齐每个应用的 `docs/DETAIL.md` 与截图 | 🟡 |
| 分发 | 插件打包为 `.tgz` 并发布到 Releases | 🔵 |
| 治理 |  Workbench 合规检查清单自动化 | 🔵 |

---

## 八、说明

- 本仓库仅用于**展示与复用**基于 DSH 的开发成果，不含任何模型凭证、令牌或用户数据。
- 应用多以 `@local/` 命名空间开发，安装前请确认来源可信。
- 相对链接中的目录为**建议归档结构**，可按实际仓库布局调整。

---

<div align="center">

**QW · DSH WORKS** — 把 DSH 装配成你的工作台。

Maintained by **QW · © 2026

</div>
