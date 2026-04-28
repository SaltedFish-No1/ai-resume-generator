# CLAUDE.md

这是 `ai-resume-generator` 仓库的工程指南。Claude Code 与协作者请以本文为准。

> 本文取代 `DevLog/plan.md`（保留为历史归档）。两者冲突时以本文为准。
> README 部分宣传内容（如"PDF 导出已支持"）与代码不一致，待修复，详见 §6。

---

## 1. 项目简介

AI 简历生成器：用户输入职位名 + JD，结合 Firestore 中的个人资料，调用 LLM 生成定制化简历，前端实时预览。

- **当前阶段**：半成品 MVP，未上线生产。核心 builder + AI 优化链路可跑通；保存、PDF 导出、历史、i18n 均未实现。
- **主分支**：`master`
- **当前重构分支**：`claude/refactor-job-search-project-Ph1gp`（所有重构改动落在此分支）

---

## 2. 技术栈（按真实代码，非 README 宣传版）

| 类别 | 实际使用 | 备注 |
|---|---|---|
| 框架 | Next.js 15.2 App Router | React 19 / TS 5 |
| 样式 | Tailwind CSS 4 + tw-animate-css + next-themes | 暗黑模式已接 |
| 表单 | react-hook-form 7 + zod 3 | 类型与 schema 当前重复，待统一 |
| 后端 | Firebase 11（Auth + Firestore） | Storage 未配 CORS；Firestore Rules 未声明 |
| LLM | `openai` SDK 4.93 → 实际打 **DeepSeek** | 环境变量 `DEEPSEEK_API_KEY`，见 `src/lib/ai/optimizeResume.ts` |
| 动画 | framer-motion | |
| 拖拽 | @dnd-kit/* | **已装但未使用** |
| PDF | `@react-pdf/renderer` | **已装但全项目无 import**，导出未实现 |
| i18n | `next-intl` | **未真正接入**，i18n 资源文件全为空 |

---

## 3. 命令

```bash
pnpm dev       # 开发
pnpm build     # 构建
pnpm start     # 生产启动
pnpm lint      # ESLint
```

包管理：**pnpm**（仓库已有 `pnpm-lock.yaml`，请勿混用 npm/yarn）。

测试套件：暂无。

### 必备环境变量（`.env.local`）

| Key | 暴露 | 说明 |
|---|---|---|
| `NEXT_PUBLIC_FIREBASE_API_KEY` 等 | 客户端 | Firebase Web SDK，详见 `src/lib/firebase/client.ts` |
| `DEEPSEEK_API_KEY` | **服务端 only** | 仅在 `src/app/api/optimize/route.ts` 链路使用，禁止客户端导入 |
| `FIREBASE_ADMIN_*`（待加） | 服务端 | 用于 middleware 验签 firebase ID token，目前未配 |

---

## 4. 目录约定（修正版）

```
src/
├── app/
│   ├── api/optimize/                  AI 优化 API（DeepSeek）
│   ├── auth/{login,register,verify-email,verified-success}/
│   ├── builder/                       简历构建主页
│   ├── dashboard/                     预留，未实现历史列表
│   ├── debug/                         [WARN] 9 个调试页，需环境守卫或移走
│   ├── profile/{account,edit}/
│   ├── HomeHero.tsx                   [SMELL] 不应放在 app/ 根
│   ├── layout.tsx, page.tsx
│   └── [locale]/                      [MISSING] plan.md 提及但目录不存在
├── components/
│   ├── auth/
│   ├── builder/
│   │   ├── BuilerHeader.tsx           [TYPO] 应为 BuilderHeader.tsx
│   │   ├── JobDescriptionForm.tsx
│   │   ├── ResumePreview.tsx
│   │   ├── preview/                   各分区展示组件 + EditableField
│   │   └── skeletons/
│   ├── icons/
│   ├── layout/
│   │   └── UserMenu.tsx               [DUP] 与 ui/UserMenu.tsx 重复
│   ├── pdf/                           [MISSING] plan.md 提及但目录不存在
│   ├── profile/forms/
│   └── ui/
│       ├── SliderWithLable.tsx        [TYPO] 应为 SliderWithLabel.tsx
│       └── UserMenu.tsx               [DUP]
├── i18n/
│   ├── cn.json                        [EMPTY 0 字节]
│   ├── en.json                        [EMPTY 0 字节]
│   └── config.ts                      [EMPTY 0 字节]
├── lib/
│   ├── ai/{optimizeResume,promptUtils}.ts
│   ├── auth/cookies.ts                [SECURITY] cookie 非 httpOnly
│   ├── context/
│   │   ├── auth.tsx
│   │   ├── builder/ResumeBuilderContext.tsx   [GOD CONTEXT 269 行]
│   │   └── ToastProvider.tsx
│   ├── firebase/{auth,client}.ts
│   ├── hooks/useResumeAction.ts       [EMPTY 0 字节]
│   ├── utils/{formUtils,resumeUtils,utils}.ts
│   └── validators/{resume,pwd}.ts
├── middleware.ts                      [SECURITY] 仅检 cookie 是否存在，不验签
├── styles/globals.css
└── types/
    ├── resume.ts                      与 validators/resume.ts schema 重复
    └── user.ts                        [EMPTY 0 字节]

middleware.js                          [REDUNDANT] 根目录冗余，仅 re-export src/middleware.ts
```

---

## 5. 架构约定（写新代码时遵守）

### 5.1 状态管理
- Builder 全部状态集中在 `src/lib/context/builder/ResumeBuilderContext.tsx`。
- **重构后**约定：拆分成 (a) 资源数据 reducer（单一 ResumeData 状态，避免 6 段独立 state）、(b) UI 状态（loading/dialog/toast）、(c) action handlers。
- Provider value 必须 `useMemo`。消费者通过 selector hooks（如 `useBasicInfo()`、`useExperience()`）订阅，避免全量重渲染。

### 5.2 AI 调用
- LLM 请求**只能**从服务端发起（`src/app/api/optimize/route.ts`）。
- 客户端经 `src/app/api/optimize/optimizeClient.ts` 调用，禁止直接 import `optimizeResume.ts`。
- Prompt 拼装在 `src/lib/ai/promptUtils.ts`；用户输入（`jobTitle` / `jobDescription`）在拼入 prompt 前需做：长度限制 + 分隔符夹层（防 prompt injection）。
- AI 输出必须经 zod schema 校验后才能落地为 `ResumeData`。

### 5.3 类型与校验
- **单一来源**：从 zod schema `z.infer<typeof xxxSchema>` 推导 TS 类型。
- 禁止在 `src/types/resume.ts` 与 `src/lib/validators/resume.ts` 各写一份。

### 5.4 Firebase 边界
- 所有 Firestore **写入**走服务端 / Server Action。当前部分代码客户端直连，重构时迁移。
- Firestore Rules 必须声明（用户仅可访问自己的 `users/{uid}/...`）。

### 5.5 Auth & Cookie
- ID token cookie **必须** `httpOnly: true` + `secure` + `sameSite: 'strict'`。
- middleware 必须用 `firebase-admin` 服务端验签，不能仅检查 cookie 是否存在。

### 5.6 命名 & 组件复用
- 组件文件名采用 PascalCase，避免拼写错误（参见 §4 标记的 [TYPO]）。
- 通用 UI 放 `components/ui/`，业务/布局组件放对应业务目录；避免同名重复。

---

## 6. 重构 / 优化清单（按优先级）

### P0 — 安全 & 阻断生产

| # | 文件 | 问题 | 动作 |
|---|---|---|---|
| 1 | `src/lib/auth/cookies.ts:16` | `httpOnly: false`，token 暴露 JS | 改 `httpOnly: true`，配套 middleware 验签 |
| 2 | `src/middleware.ts:1-39` | 仅检 cookie 存在；生产 console.log；可能开放重定向 | 接入 `firebase-admin` 验签；移除日志；校验 redirect 白名单 |
| 3 | `src/lib/ai/promptUtils.ts` | 用户输入直接拼 prompt | 长度限制 + 转义 + 分隔符夹层 |
| 4 | `src/app/api/optimize/route.ts` | 无请求体校验、无速率限制、AI 输出无校验 | zod 双向校验；按 uid 限流 |
| 5 | `middleware.js`（root） | 与 `src/middleware.ts` 重复 | 删除 |

### P1 — 死代码清理

| # | 路径 | 动作 |
|---|---|---|
| 6 | `src/lib/hooks/useResumeAction.ts`、`src/types/user.ts`、`src/i18n/{cn,en}.json`、`src/i18n/config.ts` | 全部 0 字节，删除（连带删 import） |
| 7 | `src/app/debug/**`（9 个页面） | 整目录搬到 `src/app/(dev)/debug/` 并加 `process.env.NODE_ENV` 守卫，build 时排除 |
| 8 | `src/components/{layout,ui}/UserMenu.tsx` | 合并为单一组件 |
| 9 | `BuilerHeader.tsx` → `BuilderHeader.tsx`；`SliderWithLable.tsx` → `SliderWithLabel.tsx` | 重命名 + 更新引用 |
| 10 | 全局 33+ 处 emoji `console.log/error` | 清理或换成 logger |

### P2 — 状态层重构

| # | 位置 | 动作 |
|---|---|---|
| 11 | `ResumeBuilderContext.tsx` | 拆 reducer + UI state + actions 三层 |
| 12 | 同上 | provider value `useMemo`；新增 selector hooks |
| 13 | `handleOptimize`（约 line 117-142） | promise 链改 `async/await` |
| 14 | `useEffect`（约 line 220） | 依赖加 `user` |
| 15 | `src/types/resume.ts` ↔ `validators/resume.ts` | 类型改用 `z.infer`，删重复 |

### P3 — 校验 & 数据一致性

| # | 位置 | 动作 |
|---|---|---|
| 16 | `src/lib/validators/resume.ts:3` | 日期正则 `YYYY-MM-DD` 与错误文案 `MM/DD/YYYY` 不一致，统一格式 |
| 17 | `TagInput.tsx`、`EducationFormList.tsx`、`formUtils.ts` | 收敛 `any` |

### P4 — 文档同步

| # | 文件 | 动作 |
|---|---|---|
| 18 | `README.md` | 撤"PDF 导出已支持"、`docs/mvp4-5.md` 死链、`hchen.me`/`huntchen` 旧信息 |
| 19 | `DevLog/plan.md` | 文首加"已归档，以 CLAUDE.md 为准" |

---

## 7. Feature Roadmap（按当前现状重排）

> 不再使用 `DevLog/plan.md` 的 MVP 6/7/8 编号。Phase 之间为前后依赖关系，原则上**前一 Phase 完成才进入后一 Phase**。

### Phase A — 硬伤修复（前置）
对应 §6 的 P0 + P1。完成后才能演示给外部看。

### Phase B — 状态层重构 + 类型收敛
对应 §6 的 P2 + P3。后续 feature 都依赖此层稳定，跳过会导致 Phase C/D 反复改。

### Phase C — 完成"宣称已完成"的功能

1. **简历保存到 Firestore**
   - 路径：`users/{uid}/resumes/{resumeId}`
   - 接通 `handleSave()`（当前是 stub，仅 console.log）
   - resumeId 用 `nanoid()` 或 Firestore auto id
   - 同步写 Firestore Rules（用户仅可读写自己的简历）

2. **PDF 导出**
   - 用已装的 `@react-pdf/renderer`
   - 新建 `src/components/pdf/ResumeDocument.tsx`
   - 接通 `handleDownload()` 调用下载

3. **简历历史列表**
   - `/dashboard` 接 Firestore 查询 + 列表组件
   - 从 builder 内 `handleHistory()` 跳转

### Phase D — 完成 README 已写但未做的功能

4. **i18n（next-intl）**
   - 新建 `src/app/[locale]/` 路由
   - 把现有页面包进去
   - 填 `cn.json` / `en.json`
   - `LocaleSwitcher` 接通；middleware 处理语言协商与默认重定向

5. **PDF 上传后 GPT 解析**
   - 接通 `ResumeUpload.tsx` 中的 `handleParse`（当前 alert "未实现"）
   - 新建 `src/app/api/parse-resume/route.ts`
   - 流程：PDF → 文本 → GPT → 经 zod 校验的 ResumeData → 写回 Firestore

### Phase E — 增强（可选）

6. 分区粒度优化：每个 ResumePreview 子区独立触发 prompt 重生成
7. 多 JD 批量生成与对比
8. 分享 / 协作模式（接通 `handleShare`）
9. 上传进度条、ErrorBoundary、loading skeleton 细化
10. 测试基建（vitest + @testing-library/react）

---

## 8. 不做 / 暂缓

- **单元测试**：Phase E 之前不强制要求。
- **Server Actions 全面改造**：保留现 API route 形态；仅在 Firestore 写入路径上必要时引入。
- **多 LLM provider 抽象**：当前用 DeepSeek 即可，不做 provider 适配层。
- **DevLog 整理**：保留 `DevLog/` 历史，不删除、不重命名。

---

## 9. 给 Claude Code 的工作约定

- 默认在 `claude/refactor-job-search-project-Ph1gp` 分支开发；不要直接 push `master`。
- 每个 Phase 内部尽量按 §6 编号顺序推进；跨 Phase 改动需说明原因。
- 触及 P0 安全项时，必须同时更新 middleware + cookie + 验签三处，避免半成品状态。
- 命名修复（P1 #9）类的纯改名 PR 单独提；不与功能改动混。
- 每完成一项 §6 / §7 条目，在对应行末标注 `[done @ <commit-sha>]`，保持本文件作为活的 tracker。
