# 安全测试 Agent 系统实施计划

## Context

参考 AWS Security Agent 的设计思路与 PentestAgent 学术论文，构建一个自主化 AI 安全测试 Agent 系统。

**核心价值主张：**
- 将传统周期性渗透测试转化为按需弹性能力
- 先验证后输出，降低误报率
- 融合 SAST + DAST + 渗透测试为全链路上下文感知测试
- 识别攻击链（如 XSS → 会话劫持 → 凭证泄露 = 高危）
- 自动生成代码修复 MR，实现漏洞闭环

---

## 系统架构总览

```
用户输入（目标信息 + 授权声明）
        ↓
  Orchestrator Agent（主协调器）
        ↓
┌─────────────────────────────────────────┐
│  Context Ingestion Agent（上下文摄入）  │
│  · 解析源代码/API规范/架构文档/PRD      │
│  · 生成「应用安全画像」                 │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Authentication Agent（认证与会话管理）  │
│  · 多角色凭证管理（匿名/用户/管理员/服务账号）│
│  · 支持 OAuth/SAML/OIDC/JWT 等协议     │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Scanning Agents（并行扫描）            │  ←→  Validator Agent
│  · SAST Agent（静态代码分析）           │
│  · DAST Agent（动态接口扫描）           │
│  · Recon Agent（侦察信息收集）          │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Managed Execution Agent（受控攻击执行）│  ←→  Validator Agent
│  · 生成定向 payload 与攻击链            │
│  · 验证漏洞真实可利用性                 │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Guided Exploration Agent（引导探索）   │  ←→  Validator Agent
│  · 多步攻击链关联分析                   │
│  · 上下文感知风险升级判断               │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Report Generation Agent（报告生成）    │
│  · 漏洞报告 + 攻击路径复现              │
│  · 风险评级 + 业务影响分析              │
│  · 代码修复方案 + 自动生成 PR/MR        │
└─────────────────────────────────────────┘
```

---

## 技术栈

| 层次 | 技术选型 |
|------|---------|
| 后端框架 | Python 3.12 + FastAPI |
| LLM | Claude claude-sonnet-4-6（主推理）+ claude-haiku-4-5（快速工具调用） |
| Agent 框架 | Anthropic Claude API（tool_use + multi-turn） |
| 向量数据库 | ChromaDB（本地）/ Qdrant（生产） |
| 结构化存储 | PostgreSQL（任务、漏洞、报告） |
| 任务队列 | Celery + Redis |
| 安全工具 | nmap, nuclei, OWASP ZAP, sqlmap, nikto |
| 代码分析 | semgrep（SAST） |
| 浏览器自动化 | playwright（SSO/SAML 认证页面处理） |
| 容器环境 | Docker（隔离测试靶环境） |
| 前端 | Vite + TypeScript + React |
| 配置安全 | python-dotenv + HashiCorp Vault（生产） |

---

## 目录结构

```
SecurityTest-Agent/
├── backend/
│   ├── main.py                        # FastAPI 入口
│   ├── config.py                      # 环境变量配置（无硬编码）
│   ├── agents/
│   │   ├── orchestrator.py            # 主协调器 Agent
│   │   ├── auth_agent.py              # 认证 Agent（多角色）
│   │   ├── recon_agent.py             # 侦察 Agent
│   │   ├── sast_agent.py              # 静态分析 Agent
│   │   ├── dast_agent.py              # 动态测试 Agent
│   │   ├── execution_agent.py         # 受控执行 Agent
│   │   ├── exploration_agent.py       # 引导探索 Agent
│   │   ├── validator_agent.py         # 验证 Agent（多阶段复用）
│   │   └── report_agent.py            # 报告生成 Agent
│   ├── context/                       # 应用上下文摄入系统
│   │   ├── ingestion_agent.py         # 上下文摄入 Agent
│   │   ├── parsers/
│   │   │   ├── openapi_parser.py      # 解析 OpenAPI/Swagger/Postman
│   │   │   ├── code_parser.py         # 解析源代码仓库（AST 分析）
│   │   │   ├── iac_parser.py          # 解析 Terraform/K8s YAML
│   │   │   └── doc_parser.py          # 解析 PDF/Markdown 文档
│   │   └── app_profile.py             # 生成应用安全画像
│   ├── tools/                         # Agent 可调用的工具函数
│   │   ├── nmap_tool.py
│   │   ├── nuclei_tool.py
│   │   ├── zap_tool.py
│   │   ├── semgrep_tool.py
│   │   ├── sqlmap_tool.py
│   │   ├── git_tool.py                # 自动生成 PR/MR（含代码 diff + 测试用例）
│   │   ├── webhook_listener.py        # 监听 MR merge 事件
│   │   └── retest_agent.py            # 定向复测 Agent
│   ├── models/                        # 数据模型
│   │   ├── task.py
│   │   ├── vulnerability.py
│   │   └── report.py
│   ├── rag/
│   │   ├── knowledge_base.py          # CVE/漏洞知识库
│   │   └── context_loader.py          # 加载应用专属上下文
│   ├── db/
│   │   └── postgres.py
│   ├── api/
│   │   ├── tasks.py                   # 任务管理接口
│   │   ├── reports.py                 # 报告接口
│   │   └── auth.py                    # API 认证
│   └── worker.py                      # Celery 任务工作者
├── frontend/
│   ├── src/
│   │   ├── views/
│   │   │   ├── Dashboard.tsx          # 任务总览
│   │   │   ├── TaskDetail.tsx         # 测试进度追踪
│   │   │   └── ReportView.tsx         # 漏洞报告展示
│   │   └── api/
│   └── vite.config.ts
├── docker/
│   ├── docker-compose.yml             # 完整服务编排
│   └── targets/                       # 靶机环境（DVWA 等）
├── tests/
│   ├── unit/
│   └── integration/
├── .env.example                       # 环境变量模板（无真实值）
└── PLAN.md
```

---

## 各 Agent 详细设计

### 1. Orchestrator Agent（主协调器）
**职责：** 接收用户输入，解析测试目标与范围，按阶段调度子 Agent，汇总结果
**输入：** 目标 URL/IP、代码仓库、架构文档、测试范围声明、授权证明
**工具：** 调用其他所有 Agent、写入任务数据库

### 2. Context Ingestion Agent（应用上下文摄入）
**职责：** 解析目标应用的所有输入材料，生成「应用安全画像」，驱动白盒/灰盒测试模式

**支持的上下文输入类型：**

| 输入类型 | 用途 | 提升哪个 Agent 的能力 |
|---------|------|----------------------|
| 源代码（Git 仓库） | 识别代码级漏洞、危险函数调用 | SAST Agent、Execution Agent |
| API 规范（OpenAPI/Swagger/Postman） | 自动发现所有接口，生成精准测试用例 | DAST Agent、Recon Agent |
| 架构文档（系统设计/组件图） | 理解信任边界、数据流向 | Guided Exploration Agent |
| 基础设施即代码（Terraform/K8s YAML） | 识别配置错误、权限过度开放 | SAST Agent |
| 产品需求文档（PRD/用户故事） | 理解业务逻辑，识别逻辑漏洞 | Guided Exploration Agent |
| 威胁模型（Threat Model） | 优先测试已知高风险区域 | Orchestrator Agent |
| 数据库 Schema | 识别注入点、敏感数据暴露面 | Execution Agent |

**测试模式选择：**

| 模式 | 所需输入 | 能力范围 |
|------|---------|---------|
| 黑盒模式 | 仅目标 URL/IP | 基础扫描，依赖动态发现 |
| 灰盒模式 | URL + API 规范 + 架构图 | 接口全覆盖 + 攻击链分析 |
| 白盒模式 | URL + 源代码 + 全套文档 | 最完整，代码级精准定位 |

### 3. Authentication Agent（认证 Agent）
**职责：** 管理多角色凭证，自动完成认证流程并维护各角色独立会话，为后续 Agent 提供不同权限视角

**多角色凭证管理：**

| 角色类型 | 用途 | 测试目标 |
|---------|------|---------|
| 匿名用户 | 未登录状态 | 未授权访问、信息泄露 |
| 普通用户 | 标准权限账号 | 水平越权、功能滥用 |
| 管理员 | 高权限账号 | 垂直越权验证、管理接口暴露 |
| 服务账号 | API/机器人账号 | 服务间越权、Token 泄露 |

**支持的认证协议：**
- **基础认证：** Cookie Session、HTTP Basic Auth、API Key
- **现代认证：** JWT（含 alg:none、弱签名测试）、OAuth 2.0（Authorization Code、Client Credentials、PKCE）
- **企业联邦认证：** SAML 2.0、OIDC、LDAP
- **多因素认证（MFA）：** TOTP 自动化、备用码管理

**核心安全测试价值：**
1. **垂直越权测试：** 用普通用户 session 访问管理员接口，验证权限边界
2. **水平越权测试：** 用 UserA 凭证访问 UserB 数据，检测 IDOR
3. **会话安全测试：** Token 有效期、注销失效、并发会话限制
4. **认证绕过测试：** JWT 篡改、SAML 注入、OAuth CSRF

**凭证安全存储：** 所有凭证通过环境变量或 Vault 注入，绝不明文写入代码或日志
**工具：** httpx（HTTP 客户端）、会话池管理、playwright（处理 SSO 跳转页面）

### 4. Scanning Agents（扫描 Agent 组，并行执行）
- **Recon Agent：** nmap 端口扫描、服务识别、目录爆破、DNS 枚举
- **SAST Agent：** semgrep 静态扫描源代码，读取 IaC/配置文件识别安全配置错误
- **DAST Agent：** OWASP ZAP/nuclei 对运行中的应用进行动态探测，结合 OpenAPI spec 实现接口全覆盖

### 5. Validator Agent（验证 Agent，每阶段复用）
**职责：** 对扫描结果进行二次验证，过滤误报，确认漏洞真实可利用
**机制：** 确定性规则检查 + LLM 推理验证双重机制

### 6. Managed Execution Agent（受控执行 Agent）
**职责：** 基于扫描结果生成并执行定向攻击 payload，验证漏洞链可利用性
**工具：** sqlmap、自定义 HTTP exploit、payload 生成
**安全控制：** 所有动作先写审计日志，严格限制在授权目标范围内，危险工具在 Docker 沙箱内执行

### 7. Guided Exploration Agent（引导探索 Agent）
**职责：** 上下文感知的攻击链关联分析，将多个低危漏洞串联为高危攻击路径
**核心能力：**
- 结合架构文档理解服务间调用关系，推断跨服务攻击路径
- 识别跨漏洞攻击链（例：CVSS 6.1 XSS → 会话劫持 → CVSS 9.8 凭证泄露）
- 利用 RAG 检索历史 CVE 模式与 OWASP 攻击链模式增强推理

### 8. Report Generation Agent（报告生成 Agent）
**职责：** 生成结构化报告，自动提交代码修复 MR，并在 MR 合并后触发定向复测，形成完整安全闭环

**完整闭环流程：**

```
测试完成
   ↓
① 生成完整测试报告（Dashboard 可读）
   ↓
② 为每个漏洞生成代码修复 MR（含足够上下文供开发者快速评审）
   ↓
③ 开发者在数小时内评审 → 一键合并 MR
   ↓
④ Webhook 监听 MR merge 事件 → 自动触发定向复测
   ↓
⑤ Retest Agent 仅针对已修复漏洞重跑对应的攻击用例
   ↓
⑥ 复测结果回写：漏洞状态更新为「已修复」或「修复不完整」
   ↓
安全闭环完成 / 继续迭代修复
```

**① 测试报告内容：**
- 漏洞总览（按 CVSS 评分排序，含攻击链升级说明）
- 每个漏洞：发现位置、复现步骤（curl/Burp Suite 可直接用的 PoC）、业务影响分析
- 攻击链可视化（多步漏洞的串联关系图）

**② 修复 MR 内容（让开发者能在数小时内完成评审）：**
- MR 标题：`[Security Fix] CVE-XXXX / {漏洞类型} in {文件路径}`
- MR 描述包含：漏洞说明 + 攻击复现步骤 + 风险等级 + 修复说明
- 代码 diff：直接定位到存在问题的文件与行号，给出具体修复代码
- 附带对应的安全测试用例代码（可加入 CI 防止回归）

**③ MR 合并触发机制：**
- 监听 GitHub/GitLab Webhook 的 `merge_request.merged` 事件
- 或开发者在 Dashboard 手动点击「标记已修复，触发复测」

**④⑤ 定向复测（Retest Agent）：**
- 不重跑完整扫描，仅重放该漏洞对应的攻击用例
- 复测范围精准：同一接口 + 同一 payload + 同一攻击链路径

**⑥ 复测结果状态流转：**

```
Detected → MR Created → Under Review → Merged → Retesting → Verified Fixed
                                                           → Fix Incomplete（重新进入修复循环）
```

**工具：** git_tool.py（创建 PR/MR）、webhook_listener.py（监听合并事件）、retest_agent.py（定向复测）

---

## 安全控制（关键合规要求）

1. **授权验证门控：** 任务启动前必须上传授权声明文件，Orchestrator 验证后方可执行
2. **目标范围锁定：** 所有工具调用前校验目标是否在授权范围内
3. **无硬编码敏感信息：** API Key、数据库密码、测试凭证等全部通过环境变量（`.env`）或 Vault 注入
4. **全链路审计日志：** 每个 Agent 的每次动作均写入不可篡改的审计日志
5. **沙箱隔离：** 危险工具（sqlmap/exploit）在 Docker 容器内执行，防止逃逸
6. **速率限制：** 对目标的请求频率限制，防止意外 DoS

---

## RAG 知识库设计

```
knowledge_base/
├── cve_database/      # NVD CVE 数据向量化索引
├── owasp_top10/       # OWASP Top10 攻击模式
├── exploit_patterns/  # 常见利用链模式
├── fix_templates/     # 漏洞修复代码模板
└── app_context/       # 当前测试目标的专属应用知识库（动态生成）
```

使用 ChromaDB 存储向量，支持按漏洞类型、CVE ID、技术栈检索，以及应用专属上下文检索，增强 Agent 推理能力。

---

## 实施阶段

### Phase 1：基础框架（Week 1-2）
- [ ] 项目脚手架、Docker 环境、PostgreSQL + Redis 搭建
- [ ] FastAPI 后端基础结构、环境变量配置
- [ ] Orchestrator Agent 核心逻辑
- [ ] Context Ingestion Agent + 文档解析器

### Phase 2：认证与扫描能力（Week 3-4）
- [ ] Authentication Agent（多角色 + OAuth/SAML/JWT 支持）
- [ ] Recon Agent（nmap + nuclei 工具封装）
- [ ] SAST Agent（semgrep 集成）
- [ ] DAST Agent（OWASP ZAP API 集成）
- [ ] Validator Agent 实现

### Phase 3：攻击链能力（Week 5-6）
- [ ] Managed Execution Agent
- [ ] Guided Exploration Agent + RAG 知识库
- [ ] 多漏洞关联分析逻辑（攻击链 CVSS 升级算法）

### Phase 4：报告与闭环（Week 7-8）
- [ ] Report Generation Agent（报告生成 + PoC 输出）
- [ ] Git 工具：自动生成带完整上下文的修复 MR（含代码 diff + 测试用例）
- [ ] Webhook Listener：监听 MR merge 事件，自动触发定向复测
- [ ] Retest Agent：针对已修复漏洞重跑对应攻击用例，回写修复状态
- [ ] 漏洞状态机：Detected → MR Created → Merged → Retesting → Verified Fixed
- [ ] Frontend Dashboard（任务总览 + 漏洞状态追踪 + 一键触发复测）
- [ ] 端到端闭环测试（DVWA 靶机：发现漏洞 → 生成 MR → 合并 → 复测 → 确认修复）

---

## 验证方案

1. **单元测试：** 每个工具函数独立测试（nmap_tool、zap_tool、semgrep_tool 等）
2. **集成测试：** 用 DVWA（Damn Vulnerable Web Application）靶机进行端到端测试
3. **攻击链验证：** 复现 XSS → 会话劫持 → 凭证泄露典型攻击链，验证关联分析与 CVSS 升级正确
4. **误报率测试：** Validator Agent 对已知良性扫描结果的过滤准确率 ≥ 90%
5. **白盒模式验证：** 提供 DVWA 源代码，验证 SAST 定位精准度与接口全覆盖率
6. **安全性测试：** 验证目标范围锁定、审计日志完整性、凭证不泄露

---

## 关键依赖文件

- `backend/agents/orchestrator.py` — 核心协调逻辑
- `backend/agents/auth_agent.py` — 多角色认证（越权测试的基础）
- `backend/context/ingestion_agent.py` — 白盒模式核心
- `backend/agents/validator_agent.py` — 误报过滤核心
- `backend/agents/exploration_agent.py` — 攻击链关联（最高复杂度）
- `backend/rag/knowledge_base.py` — RAG 增强推理
- `backend/config.py` — 所有环境变量集中管理
- `docker/docker-compose.yml` — 完整服务编排
