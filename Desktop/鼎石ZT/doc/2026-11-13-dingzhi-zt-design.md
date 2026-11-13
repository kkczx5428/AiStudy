# 鼎石ZT 中台系统设计文档

> 日期：2026-11-13 ｜ 版本：v1.0 ｜ 状态：已确认（用户逐节审批通过）

## 0. 定位与目标

- 全新中台系统，业务域与易码付相近但模块更精简；整体规范**优于易码付**。
- 支持 PC（管理端）、微信小程序、Android、iOS 四端。
- 内置智能体（AI 助手 + 业务流程自动化）与 MCP 双向能力（Server 对外出口 + Client 对内接入）。

## 1. 已确认决策

| 决策点 | 结论 |
|---|---|
| 智能体定位 | D 混合：全局助手 + 业务流程自动化 |
| 一期业务模块 | RBAC 组织权限、商户、设备/SN、作业闭环、结算分润、数据看板导出、通知（不含学习课堂） |
| MCP | 双向：Server（能力标准化出口）+ Client（可配置接入外部工具） |
| LLM | DeepSeek（收敛在 `LlmClient` 接口后，代码结构留替换点） |
| 运行时架构 | 全 Java 单体：Spring Boot 3 + Spring AI（DeepSeek）+ Spring AI MCP（Server/Client） |
| 实施路线 | B 改良版：底座与智能体骨架先行，业务模块逐批上线并同步注册 MCP 工具 |
| 项目名 | 鼎石ZT（代号 `dingzhi-zt`） |

## 2. 总体架构与环境

### 2.1 目录结构

```
鼎石ZT/
├── doc/                    # 设计文档、规格
├── prototype/              # 高保真原型（原型先行，确认后开发）
├── project/
│   ├── frontend/           # Vue 3 + TypeScript + Vite + Element Plus（PC 管理端，端口 1701）
│   ├── mobile/             # uni-app + Vue 3（微信小程序 + Android + iOS，一套代码）
│   └── backend/            # Spring Boot 3.x + JDK 17（单体，端口 2701）
│       └── ai/             # 内置模块：LlmClient(DeepSeek) / Agent 会话 / MCP Server+Client
├── database/               # MySQL 8（Docker，端口 3371）+ Flyway 迁移脚本
└── utils/                  # 工具脚本
```

### 2.2 架构要点

- 单体分层：`controller → service → domain`；模块按包划分（merchant、device、task、settle、report、notify、ai）。
- 智能体能力不拆微服务，作为 `ai` 包内聚在主应用；MCP 对外通过 Streamable HTTP 端点（`/mcp`）暴露，内部用标准 MCP Client SDK 接外部工具。
- 权限沿用 RBAC（角色 → 权限码 → 接口/按钮/数据范围三层校验）。
- 鉴权：Session Cookie（后台）+ JWT（小程序/App）。

### 2.3 环境与端口（已排查无冲突）

| 项 | 值 |
|---|---|
| PC 前端 | http://localhost:1701 |
| 后端 API | http://localhost:2701 |
| MySQL | localhost:3371，库 `dingzhi_zt`，账号 `dingzhi / dz_dev_password` |
| 移动端 | 微信小程序（微信开发者工具）+ Android/iOS（uni-app 云打包） |
| 依赖版本 | JDK 17、Maven 3.9、Node.js 22+、pnpm、Docker、MySQL 8 |

> 端口排查记录：鼎石平台占用 1601/2601/3361；易码付占用 3306/5173/8080；鼎石ZT 使用 1701/2701/3371，无冲突。

## 3. 数据模型（核心表）

### 3.1 组织与权限（RBAC）

| 表 | 说明 |
|---|---|
| `sys_employee` | 员工（登录账号、手机号、部门、状态） |
| `sys_department` | 部门（树形） |
| `sys_role` | 角色（超级管理员保护：至少保留一名启用超管） |
| `sys_permission` | 权限码（菜单/按钮/接口三级） |
| `sys_role_permission` | 角色-权限关联（多角色权限取并集） |
| `sys_employee_role` | 员工-角色（多对多） |
| `sys_audit_log` | 审计日志（append-only，敏感操作、变更前后 JSON） |
| `sys_dict` | 字典表（枚举与字典全部走此表，前后端同源） |

### 3.2 商户与设备

| 表 | 说明 |
|---|---|
| `mch_merchant` | 商户（入网申请、状态、手机号不唯一、省市区+详细地址） |
| `mch_merchant_change_log` | 商户资料变更历史（客服修改需留原因与前后值） |
| `dev_product` | 产品（"产品型号"统一术语） |
| `dev_device` | 设备 SN 档案（归属商户/代理商、状态、关联产品） |
| `dev_sn_batch` | SN 批次导入记录 |

### 3.3 作业与结算

| 表 | 说明 |
|---|---|
| `task_job` | 作业单（提交→分配→执行→审核，附件走 OSS object_key） |
| `settle_bill` | 结算账单（周期、金额、状态） |
| `settle_record` | 结算明细/分润记录 |

### 3.4 智能体与 MCP

| 表 | 说明 |
|---|---|
| `ai_agent` | 智能体定义（名称、提示词、绑定权限范围、启用状态） |
| `ai_session` / `ai_message` | 会话与消息（含工具调用轨迹） |
| `ai_tool_registry` | 已注册 MCP 工具（内置业务工具 / 外部 MCP Server 来源） |
| `ai_mcp_server` | 外部 MCP Server 接入配置（URL、鉴权密钥加密存储） |
| `ai_tool_call_log` | 工具调用审计（谁、哪个智能体、调了什么、参数/结果脱敏摘要，可回放） |

## 4. 优于易码付的规范基线

| 维度 | 易码付现状 | 鼎石ZT 升级 |
|---|---|---|
| 数据生命周期 | 常规软删 | 全核心表统一 `deleted + deleted_at + deleted_by`，删除走审计 |
| 幂等与并发 | 部分接口有 | 写接口统一幂等键（`Idempotency-Key`）+ 乐观锁 `version` 列 |
| 主数据编码 | 业务自增/混合 | 雪花 ID + 前缀可读单号（如 `MC20261113-0001`） |
| 审计 | 操作日志表 | 统一注解式审计：谁/何时/接口/业务对象/变更前后 JSON，append-only 防篡改 |
| 权限模型 | 角色→权限码 | 新增**数据范围**维度（全部/所属部门/本人负责），接口校验自动收敛查询条件 |
| 枚举与字典 | 硬编码 | 全部走 `sys_dict` 字典表 |
| 迁移规范 | Flyway | Flyway + 每次迁移附带回滚说明，禁止不可逆 DDL |
| 接口契约 | 各自约定 | 统一 `R<T>` + OpenAPI 导出 + 错误码字典表 |
| 文件存储 | 私有 OSS | 私有 OSS + 大小/MIME/内容三重校验 + 孤儿对象定时清理任务 |
| 智能体审计 | —（无） | `ai_tool_call_log` 参数/结果脱敏摘要，支持会话回放 |

## 5. 智能体与 MCP 详细设计

### 5.1 模块结构（后端 `ai` 包）

```
ai/
├── llm/            # LlmClient 接口 + DeepSeekLlmClient 实现（唯一替换点）
├── agent/          # AgentRuntime：会话编排、tool-calling loop、上下文裁剪、
│                   #   流式输出（SSE）、停止/超时控制
├── tool/           # 工具定义层：业务方法 → MCP Tool 声明（参数 JSON Schema 自动生成）
├── mcpserver/      # MCP Server：/mcp 端点（Streamable HTTP + SSE），会话隔离
├── mcpclient/      # MCP Client：外部 Server 注册、工具发现、调用代理
└── audit/          # 工具调用审计与脱敏
```

### 5.2 双向能力

**MCP Server（对外出口）**
- 工具分两批注册：底座期（员工查询、权限校验、字典查询）；业务期随模块上线自动暴露（商户详情/列表、设备查询、作业审核（带写权限校验）、结算汇总、看板数据）。
- 每个工具声明所需权限码；调用方必须携带 API Key，Key 绑定"虚拟身份"继承 RBAC 数据范围，外部调用不越权。
- 写操作类工具默认只读开放，写工具需后台显式启用。

**MCP Client（对内接入）**
- `ai_mcp_server` 表配置外部 Server（URL + 加密密钥），后台提供"连接测试 + 工具发现"。
- 发现的工具自动进入 `ai_tool_registry`，可分配给指定智能体。

### 5.3 内置智能体（一期 3 个）

| 智能体 | 类型 | 能力 |
|---|---|---|
| 全局助手「鼎小石」 | 对话助手 | PC 管理端右下角 + 小程序"助手"页：查数据、按权限回答、引导操作 |
| 作业预审员 | 流程自动化 | 新作业提交后自动预审（图片可读性、字段完整性、风险提示），结果挂审核页供人工采纳，不代做终审 |
| 异常播报员 | 流程自动化 | 定时巡检（结算差异、作业超时、设备归属冲突），摘要推送通知中心 |

### 5.4 安全边界

- 智能体继承发起用户的 RBAC 数据范围，工具调用前强制鉴权。
- 所有工具调用入 `ai_tool_call_log`（参数/结果脱敏摘要），支持会话回放。
- Prompt 注入防护：业务数据注入上下文前标记数据边界；工具循环最大步数（默认 8）与 token 预算。
- DeepSeek Key 走环境变量或后台加密配置，不入库明文、不回传前端。

## 6. 接口与页面设计

### 6.1 PC 管理端页面清单（Element Plus）

| 菜单 | 页面 |
|---|---|
| 工作台 | 数据看板（二期接导出）、异常播报摘要卡 |
| 组织权限 | 员工管理、部门职位、角色权限（权限码树 + 数据范围）、审计日志 |
| 商户管理 | 商户列表、入网审核、详情与资料变更历史 |
| 设备管理 | 产品（产品型号）、设备 SN 列表、批次导入、归属调整 |
| 作业管理 | 作业列表、分配、审核（含预审员 AI 建议卡）、作业详情 |
| 结算管理 | 结算账单、明细、差异核对 |
| 数据中心 | 报表查询、导出任务（24h 下载） |
| 智能中心 | 智能体配置（启停/提示词/绑定工具）、MCP Server 管理、工具注册表、调用日志 |
| 系统 | 字典管理、通知中心、系统设置 |

### 6.2 移动端页面清单（uni-app）

- 登录/工作台、我的商户、设备查询（SN 图文块：SN + 产品型号 + 小图）、作业提交与审核、通知中心、AI 助手页。
- 发布形态：微信小程序 + uni-app 云打包 App。

### 6.3 接口约定

- 前缀 `/api/v1/**`，统一 `R<T>` + 错误码字典；OpenAPI 自动导出。
- 写接口：幂等键 + 乐观锁；列表：统一分页（10/20/50/100，记住用户偏好）。
- 接口组：`auth`、`employees`、`roles`、`merchants`、`products/devices`、`jobs`、`settle-bills`、`reports/exports`、`agents`、`mcp/servers`、`notify`。
- 智能体会话：`POST /api/v1/agent/sessions`、`POST /api/v1/agent/sessions/{id}/messages`（SSE 流式）、工具轨迹随消息返回。
- MCP Server 端点：`/mcp`（Streamable HTTP），API Key 鉴权，独立限流。

### 6.4 规范落实

- 列表页产品型号筛选由后端真实执行；SN 展示遵守图文块规范（SN 单独一行，第二行小图 + 产品型号，`contain` 等比显示，缺图占位）。
- `App.vue` 仅登录态/菜单/路由；业务弹窗由各业务组件自管；未接真实接口不展示假按钮。

## 7. 测试策略

- 后端：JUnit 5 + Testcontainers（MySQL 8 容器），核心链路（权限、幂等、结算计算、MCP 鉴权）必须单测 + 接口测试。
- 前端：Vitest 组件测试 + Playwright 关键流程 E2E。
- 智能体：工具调用轨迹回放测试 + 越权用例（普通账号尝试调用越权工具必须拒绝）。
- 迁移：Flyway 脚本隔离容器演练脚本。

## 8. 部署

- 本地：Docker Compose（MySQL）+ `mvn spring-boot:run` + `pnpm dev`。
- 生产：Docker Compose（Nginx + 后端 + MySQL），滚动发布脚本（主备 + 健康检查 + 自动回滚，沿用易码付 `rolling-release.sh` 模式）。
- 环境变量：`DB_*`、`FIELD_ENCRYPTION_KEY`、`TOKEN_SECRET`、`DEEPSEEK_API_KEY`、`ALIYUN_OSS_*`；提供 `.env.production.example`。

## 9. 交付顺序（路线 B 改良版，每批可验收）

| 批次 | 内容 | 验收标准 |
|---|---|---|
| 批 1 | 项目骨架 + Flyway 全量建表 + 底座（登录/RBAC/部门/审计/字典）+ AI 骨架（LlmClient、AgentRuntime、MCP Server 壳、/mcp 鉴权） | 登录、角色分配、权限码校验通过；`/mcp` 能用测试 Key 调通底座只读工具 |
| 批 2 | 商户 + 设备/SN（批次导入、归属调整）+ 注册对应 MCP 工具 | 商户入网审核闭环、SN 图文块合规、商户/设备工具可通过 MCP 调用 |
| 批 3 | 作业闭环 + 作业预审员智能体 + OSS 三重校验 | 作业全流程通过，预审建议正常展示 |
| 批 4 | 结算分润 + 数据看板导出 + 异常播报员 | 结算对账闭环、导出 24h 下载、播报推送正常 |
| 批 5 | 通知中心 + MCP Client（外部接入 + 连接测试）+ 全局助手「鼎小石」（PC + 小程序） | 外部 MCP 工具发现/调用成功，助手会话流式可用 |
| 批 6 | App 打包（Android/iOS）+ 全量回归 + 生产部署脚本 | 三端可用，回归全绿 |

**原型先行**：批 1 开发前，先在 `prototype/` 出 PC 管理端高保真原型（含智能中心页），用户确认后再进开发。

## 10. 发布门禁

- 后端测试全绿 + 前端构建通过 + 迁移演练通过 + 数据库备份完成。
- 生产公网完成核心业务验收：登录、商户入网、作业审核、MCP 调用、助手会话。
- 上述全部通过才可宣称"已部署完成"。
