# test-skills

AI Test Skills Collection — 一套完整的 QA 智能体技能系统，涵盖测试设计、覆盖审查与全链路编排。

## 概览

本仓库包含一组相互协作的 AI Skills，用于自动化测试流程：

| Skill | 文件 | 职责 |
|-------|------|------|
| **test-case-designer** | `test-case-designer.md` | 测试用例设计师 — 分析业务流程、拆解测试场景、区分测试层次、标注优先级 |
| **test-coverage-reviewer** | `test-coverage-reviewer.md` | 测试覆盖审查员 — 对照测试计划检查覆盖情况、输出未覆盖清单、评估发版风险 |
| **qa-orchestrator** | `qa-orchestrator.md` | QA 编排器 — 协调测试设计、覆盖审查与执行的工作流 |

## 工作流程

```
用户触发 qa-orchestrator
        │
        ▼
   ┌─────────────┐
   │  Step 0     │ ← 环境检查（Playwright + .env + 工程配置）
   └─────────────┘
        │
        ▼
   ┌─────────────┐
   │  Step 1     │ ──→ test-case-designer 生成测试计划
   └─────────────┘     specs/00-test-strategy.md
        │              specs/NN-*-test-plan.md
        ▼
   ┌─────────────┐
   │  Step 2     │ ──→ tdd-guide 生成测试代码
   │             │ ──→ code-reviewer 审查代码质量
   └─────────────┘
        │
        ▼
   ┌─────────────┐
   │  Step 3     │ ──→ e2e-runner 执行 Playwright 测试
   │             │     build-error-resolver 修复构建错误
   └─────────────┘
        │
        ▼
   ┌─────────────┐
   │  Step 4     │ ──→ test-coverage-reviewer 输出覆盖报告
   └─────────────┘     qa/coverage/coverage-report.md
        │
        ▼
   ┌─────────────┐
   │  Step 5     │ ← 输出执行摘要 + 发版建议
   └─────────────┘
```

## 入口命令

| 场景 | 触发关键词 |
|------|-----------|
| 运行完整 QA 流程 | `qa 全链路`、`run qa pipeline`、`full qa` |
| 检查测试覆盖 | `检查测试覆盖`、`哪些场景没测`、`能上线吗` |
| 设计测试用例 | `设计测试用例`、`写测试计划`、`怎么测` |

## 目录结构约定

```
项目根目录/
├── specs/                              ← 测试计划文档
│   ├── 00-test-strategy.md            ← 全局策略（首先生成）
│   ├── 01-auth-test-plan.md
│   ├── 02-repair-request-test-plan.md
│   └── ...
├── src/                                ← 业务代码
├── tests/                              ← Playwright 测试文件
│   ├── smoke/
│   ├── e2e/
│   ├── api/
│   └── edge/
├── test-results/                       ← 测试运行结果
└── qa/coverage/
    └── coverage-report.md              ← 覆盖报告
```

## 测试分层

| 层次 | 用途 | 框架 |
|------|------|------|
| `smoke` | 核心功能冒烟，发版前必跑 | Playwright / Cypress |
| `e2e` | 完整业务流程，模拟真实用户操作 | Playwright / Cypress |
| `api` | 接口契约、响应码、错误码验证 | Vitest / Jest (supertest) |
| `unit` | 工具函数、纯逻辑单元 | Vitest / Jest |
| `edge` | 边界值、异常分支、罕见场景 | Vitest / Jest / Playwright |

## 支持的功能

- **.env 环境变量检查** — 确保 `BASE_URL` 和 `API_BASE` 等关键变量已配置
- **移动端测试** — 支持生成 `-mobile.spec.ts` 文件，验证移动端特有交互
- **Mock 登录模式** — 优先使用 Mock 登录接口，提升测试稳定性
- **Playwright 配置最佳实践** — 自动建议 timeout、retries、workers 等配置
- **SonarQube 合规** — 确保新增代码测试覆盖率 ≥ 80%

## 使用前提

- Node.js / npm
- Playwright (`npx playwright install`)
- `.env` 文件（包含 `BASE_URL`、`API_BASE` 等变量）

## 相关资源

- [Playwright 官方文档](https://playwright.dev/)
- [Vitest 官方文档](https://vitest.dev/)