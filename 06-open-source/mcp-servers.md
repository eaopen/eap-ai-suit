# MCP 生态与选型清单（2026）

> 文档版本：v2026.02.18  
> 知识截止：2026-02-18  
> 适用范围：中小企业 / 工作室 / 超级个体优先

## 目标

本清单用于支持以下实践：

- 使用 `new-api` + MCP 组合统一接入本地与云能力
- 延续既有 `Dify/n8n` 流程，减少重复建设
- 优先开源方案，按需接入商业服务

## 推荐落地组合

### 组合 A：最小可用（1-30人）
- 网关：`new-api`
- MCP 聚合：`metamcp` 或 `mcp-gateway`
- 常用服务器：`filesystem + postgres/mysql + github`
- 工作流：`n8n`

### 组合 B：标准生产（30-300人）
- 网关：`new-api` + 限流与鉴权策略
- MCP 聚合：`metamcp` + `mcp-oauth-gateway`
- 常用服务器：`dbhub`、`supabase-mcp`、`playwright-mcp`、`mcp-redis`
- 应用：`openclaw / Dify` + `n8n`

### 组合 C：扩展架构（300+，扩展参考）
- 网关：`new-api` 多租户与配额治理
- MCP 聚合：多网关分域部署（研发域/业务域）
- 常用服务器：数据库与浏览器类分层部署，统一审计出口

## MCP 资源导航

### 1) 生态总览
- [Awesome-MCP-ZH](https://github.com/yzfly/Awesome-MCP-ZH)
- [Model Context Protocol Servers](https://github.com/modelcontextprotocol/servers)
- [GitHub MCP Server (Official)](https://github.com/github/github-mcp-server)

### 2) 网关与代理（重点）
- [metamcp](https://github.com/metatool-ai/metamcp)
- [mcp-gateway](https://github.com/docker/mcp-gateway)
- [mcp-oauth-gateway](https://github.com/atrawog/mcp-oauth-gateway)
- [mcp-manager](https://github.com/zueai/mcp-manager)

### 3) 浏览器自动化
- [playwright-mcp](https://github.com/microsoft/playwright-mcp)
- [mcp-server-browserbase](https://github.com/browserbase/mcp-server-browserbase)

### 4) 文件与对象存储
- [mcp-filesystem-server](https://github.com/mark3labs/mcp-filesystem-server)
- [sample-mcp-server-s3](https://github.com/aws-samples/sample-mcp-server-s3)

### 5) 数据库（SQL）
- [dbhub](https://github.com/bytebase/dbhub)
- [db-mcp-server](https://github.com/FreePeak/db-mcp-server)
- [mcp-server-mysql](https://github.com/benborla/mcp-server-mysql)
- [supabase-mcp](https://github.com/supabase-community/supabase-mcp)

### 6) 数据库（NoSQL）
- [mcp-redis](https://github.com/redis/mcp-redis)
- [mcp-mongo-server](https://github.com/kiliczsh/mcp-mongo-server)
- [mongodb-lens](https://github.com/furey/mongodb-lens)
- [mcp-clickhouse](https://github.com/ClickHouse/mcp-clickhouse)
- [mcp-neo4j](https://github.com/neo4j-contrib/mcp-neo4j)

### 7) Dify 相关 MCP 支持
- [Dify MCP Tools Guide](https://docs.dify.ai/en/guides/tools/mcp)
- [Dify v1.6.0 Two-Way MCP](https://dify.ai/blog/v1-6-0-built-in-two-way-mcp-support)
- [dify-mcp-client](https://github.com/3dify-project/dify-mcp-client)

## 选型原则

- **优先可运维**：先选有活跃社区、发布节奏稳定的项目
- **优先可审计**：所有 MCP 调用经过统一网关和日志链路
- **优先可替换**：避免与单一供应商深度绑定
- **优先渐进迁移**：先接入现有 Dify/n8n 流程，再逐步标准化

## 实施检查清单

- 是否已定义 MCP 服务器分级（核心/可选/实验）
- 是否已配置鉴权、限流、超时和重试策略
- 是否已统一审计字段（用户、租户、来源、成本）
- 是否已设置失败降级路径（本地模型/备用服务）
- 是否已定义下线与替换流程（防止技术债务累积）
