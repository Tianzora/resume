# Resume Workspace

本文件是 `project-005-resume` 的唯一子工作区活文档。工具入口文件只做跳转，长期项目上下文统一维护在这里。

## 项目身份

- 项目编号：project-005
- 子工作区类型：project
- 项目路径：`D:\ovo\Documents\workspace\project-005-resume\`
- 原始路径：`D:\ovo\Documents\Tian\resume\`
- 资料库：`D:\ovo\Documents\workspace\ObsidianVault\`
- 资料库索引页：`..\ObsidianVault\wiki\projects\project-005-resume.md`
- Workspace 登记表：`..\ObsidianVault\wiki\meta\workspace-registry.md`
- Git 状态：yes（从原项目本地 Git 仓库复制，已将 `origin` 指向迁移后的项目路径 `D:\ovo\Documents\workspace\project-005-resume`）

## 项目概述

Magic Resume / Tian Resume 是一个基于 TanStack Start 的在线简历编辑器，用于创建、编辑、预览和导出简历。核心能力包括简历编辑、多模板 A4 预览、PDF/打印/JSON/Markdown 导出、AI 润色与校对，以及可选本地目录同步。

## 技术栈

- TanStack Start + TanStack Router
- React 18
- TypeScript
- Vite 7
- Tailwind CSS
- Zustand
- Tiptap
- Framer Motion
- shadcn/radix 风格组件与 HeroUI

## 目录结构

```text
project-005-resume/
├── AGENTS.md                 # Codex 薄入口
├── CLAUDE.md                 # Claude Code 薄入口
├── REASONIX.md               # Reasonix 薄入口
├── WORKSPACE_CONTEXT.md      # 子工作区活文档
├── package.json              # 脚本与依赖
├── pnpm-lock.yaml            # pnpm 锁文件
├── vite.config.ts            # Vite 配置
├── tsconfig.json             # TypeScript 配置
├── server.mjs                # Node 生产启动入口
├── Dockerfile                # 容器构建配置
├── wrangler.toml             # Cloudflare Workers 配置
├── docs/                     # 架构等项目文档
├── public/                   # 静态资源
├── scripts/                  # 脚本工具
└── src/
    ├── routes/               # TanStack Router 文件路由
    ├── app/                  # 兼容层页面、布局与 API routes
    ├── components/           # 编辑器、预览、模板与通用组件
    ├── store/                # Zustand stores
    ├── hooks/                # 浏览器端 hooks
    ├── utils/                # 导出、打印、同步、Markdown 等工具
    ├── config/               # 常量、模板导出、AI 配置、初始数据
    ├── i18n/                 # 国际化运行时与消息文件
    ├── types/                # 领域类型
    ├── styles/               # Tiptap 样式
    └── generated/            # 模板 snapshot 产物
```

## 关键架构决策

| 日期 | 决策 | 理由 | 影响范围 |
|------|------|------|---------|
| 2026-06-24 | 以 TanStack Start 作为主框架 | 保留现有文件路由、SSR/Worker 与编辑器工作台结构 | 整个前端与部署路径 |
| 2026-06-24 | 简历主状态由 Zustand 管理 | 统一 resume、activeResumeId 和持久化入口 | `src/store/useResumeStore.ts` |
| 2026-06-24 | 保留 `src/app/**` 兼容层 | 多个 TanStack 路由仍引用其中页面与 API routes | `src/routes/**`、`src/app/**` |
| 2026-06-24 | 迁移到 workspace SOP 项目目录 | 纳入统一 AI 工作区治理、registry 和项目索引 | `project-005-resume` |

## 项目约定

- 安装依赖：`pnpm install`
- 开发：`pnpm dev`
- 构建：`pnpm build`
- 生产启动：`pnpm start`
- 本地预览：`pnpm preview`
- 模板快照：`pnpm generate:template-snapshots`
- 路由源文件以 `src/routes/**` 为准。
- 简历数据模型以 `src/types/resume.ts` 为准。
- 模板入口以 `src/components/templates/registry.ts` 为准。
- 不要绕过 `useResumeStore` 直接修改 `resume-storage`。
- `#resume-preview` 是导出链路关键 DOM，不要无意移除或隐藏。
- 可见 UI 文案默认同步 `src/i18n/locales/zh.json` 和 `src/i18n/locales/en.json`。

## 开发规范

- 保持改动小而集中，不顺手重构模板、状态、导出与 AI 路由。
- 新增简历字段时同步维护初始数据、编辑器、模板、导出与旧 JSON 兼容。
- 新增模板只改对应模板目录、registry、必要 snapshot 资源。
- API routes 不得打印 raw API key、Authorization header、完整 request body。
- 文档或配置小改至少跑 `git diff --check`；TypeScript、路由、store、模板、导出、AI 改动至少跑 `pnpm build`。
- Workbench、模板或导出 UI 改动，优先用真实简历验证 PDF、打印或关键预览路径。

## 踩坑记录

| 日期 | 问题 | 根因 | 解决方式 | 预防 |
|------|------|------|---------|------|
| 2026-06-24 | 原项目 `.env` 已入库 | 上游仓库把本地 env 文件提交进 Git | 迁移时原样保留，新工作区不新增 env 文件 | 后续发布/清理任务再单独评估是否移除 |

## 当前任务与进度

| 任务 | 状态 | 开始日期 | 备注 |
|------|------|---------|------|
| 迁移到 workspace SOP | 完成 | 2026-06-24 | 从 `D:\ovo\Documents\Tian\resume\` 复制为 `project-005-resume` |

## 会话备忘

- 2026-06-24 | Codex | 按 workspace SOP 从 `D:\ovo\Documents\Tian\resume\` 迁移到 `D:\ovo\Documents\workspace\project-005-resume\`，保留 Git 仓库、源码、静态资源、文档和已有配置文件，未额外复制 `node_modules/`。
