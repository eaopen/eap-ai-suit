# MCP Server 接入 OAuth 授权服务器完整指南

> 文档版本：v2026.02.18  
> 知识截止：2026-02-18  
> 适用范围：中小企业 / 工作室 / 超级个体优先
> 定位：作为 07/08 模块的安全集成专项参考，配合 new-api + MCP 网关使用

## 概述

在企业级MCP（模型上下文协议）架构中，确保只有经过授权的员工才能访问特定的MCP资源是一个关键安全需求。本文档详细介绍如何在MCP Server中集成OAuth 2.0授权认证，实现安全的用户身份验证和权限控制。

## 1. OAuth 2.0 核心概念

### 关键角色

- **资源拥有者**：通常指用户，即受保护资源的所有者
- **客户端**：要访问资源的第三方应用（MCP Client）
- **授权服务器**：验证用户身份并发放授权码和令牌的服务器
- **资源服务器**：实际存放受保护资源的服务器（MCP Server）

### 授权码模式流程

1. **用户授权**：客户端将用户重定向到授权服务器
2. **用户登录并同意**：用户登录并授权应用访问权限
3. **授权码返回**：授权服务器返回授权码给客户端
4. **交换令牌**：客户端用授权码换取访问令牌
5. **访问资源**：客户端使用访问令牌请求资源

## 2. MCP 对 OAuth 2.0 的支持架构

### 架构映射关系

- **资源服务器** ↔ MCP Server
- **客户端应用** ↔ MCP Client（如带UI的ChatBot）

### MCP 标准授权流程特点

1. **代理授权**：MCP Server代理客户端完成OAuth认证流程
2. **令牌管理**：MCP Server获取第三方令牌并生成MCP自有令牌
3. **标准化接口**：提供元数据发现和动态客户端注册接口

```mermaid
graph TD
    A[MCP Client] -->|请求授权| B[MCP Server]
    B -->|重定向| C[OAuth授权服务器]
    C -->|授权码| B
    B -->|交换令牌| C
    B -->|MCP令牌| A
    A -->|访问资源| B
```

## 3. 实战：集成 Google OAuth 2.0

### 3.1 环境准备

#### 安装依赖

```bash
# 安装MCP Python SDK
pip install mcp

# 或使用 uv 包管理器
uv sync
```

#### Google OAuth 配置

1. 访问 [Google API Console](https://console.cloud.google.com/)
2. 创建 OAuth 2.0 客户端 ID（Web应用类型）
3. 配置重定向 URI：
   - `http://localhost:3000/callback`（服务器回调）
   - `http://localhost:3030/callback`（客户端回调）

### 3.2 项目结构

```
mcp-oauth-demo/
├── __main__.py                   # 应用程序入口点
├── mcp_oauth_server.py          # 主服务器实现
├── server_settings.py           # 服务器配置设置
├── google_oauth_provider.py     # Google OAuth 提供者实现
├── mcp_oauth_client.py          # OAuth 客户端示例
├── pyproject.toml              # Python 项目配置
└── .env                        # 环境变量配置
```

### 3.3 核心配置

#### 环境变量 (.env)

```env
MCP_CLIENT_ID=你的_Google_客户端_ID
MCP_CLIENT_SECRET=你的_Google_客户端_密钥
```

#### 服务器配置

```python
# server_settings.py
from pydantic import AnyHttpUrl
from typing import Optional

class ServerSettings:
    server_url: AnyHttpUrl = "http://localhost:3000"
    host: str = "localhost"
    port: int = 3000
    callback_path: str = "/callback"
  
    # OAuth 设置
    client_id: str
    client_secret: str
    auth_url: str = "https://accounts.google.com/o/oauth2/auth"
    token_url: str = "https://oauth2.googleapis.com/token"
    scopes: list = [
        "https://www.googleapis.com/auth/userinfo.email",
        "https://www.googleapis.com/auth/userinfo.profile",
        "openid"
    ]
```

### 3.4 核心代码实现

#### MCP OAuth 服务器

```python
# mcp_oauth_server.py
import asyncio
from mcp.server import Server
from mcp.server.models import InitializationOptions
from mcp.server.stdio import stdio_server
from google_oauth_provider import GoogleOAuthProvider

class MCPOAuthServer:
    def __init__(self):
        self.server = Server("mcp-oauth-server")
        self.oauth_provider = GoogleOAuthProvider()
        self.setup_tools()
  
    def setup_tools(self):
        """配置可用工具"""
        @self.server.list_tools()
        async def list_tools():
            return [
                {
                    "name": "get_google_profile",
                    "description": "获取已认证用户的 Google 个人资料",
                    "inputSchema": {
                        "type": "object",
                        "properties": {}
                    }
                }
            ]
      
        @self.server.call_tool()
        async def call_tool(name: str, arguments: dict):
            if name == "get_google_profile":
                return await self.oauth_provider.get_user_profile()
            raise ValueError(f"Unknown tool: {name}")
  
    async def run(self):
        """运行服务器"""
        async with stdio_server() as (read_stream, write_stream):
            await self.server.run(
                read_stream,
                write_stream,
                InitializationOptions(
                    server_name="mcp-oauth-server",
                    server_version="0.1.0",
                    capabilities=self.server.get_capabilities()
                )
            )
```

#### Google OAuth 提供者

```python
# google_oauth_provider.py
import httpx
import json
from typing import Optional, Dict

class GoogleOAuthProvider:
    def __init__(self):
        self.access_token: Optional[str] = None
        self.user_info: Optional[Dict] = None
  
    async def exchange_code_for_token(self, code: str, redirect_uri: str):
        """用授权码交换访问令牌"""
        async with httpx.AsyncClient() as client:
            response = await client.post(
                "https://oauth2.googleapis.com/token",
                data={
                    "code": code,
                    "client_id": "你的客户端ID",
                    "client_secret": "你的客户端密钥",
                    "redirect_uri": redirect_uri,
                    "grant_type": "authorization_code"
                }
            )
          
            if response.status_code == 200:
                token_data = response.json()
                self.access_token = token_data["access_token"]
                return token_data
            else:
                raise Exception(f"Token exchange failed: {response.text}")
  
    async def get_user_profile(self):
        """获取用户Google个人资料"""
        if not self.access_token:
            raise Exception("No access token available")
      
        async with httpx.AsyncClient() as client:
            response = await client.get(
                "https://www.googleapis.com/oauth2/v2/userinfo",
                headers={"Authorization": f"Bearer {self.access_token}"}
            )
          
            if response.status_code == 200:
                self.user_info = response.json()
                return self.user_info
            else:
                raise Exception(f"Failed to get user profile: {response.text}")
```

### 3.5 运行和测试

#### 启动服务器

```bash
# 启动MCP OAuth服务器
uv run .

# 或指定端口
uv run . --port 3000 --host localhost
```

#### 启动客户端测试

```bash
# 启动OAuth客户端
python mcp_oauth_client.py

# 或指定服务器端口
MCP_SERVER_PORT=3000 python mcp_oauth_client.py
```

#### 交互式命令

连接成功后，可以使用以下命令：

- `list` - 列出可用工具
- `call get_google_profile` - 获取用户Google个人资料
- `quit` - 退出客户端

## 4. 认证流程详解

### 完整流程步骤

1. **客户端发起授权请求**
2. **MCP Server重定向到Google授权页面**
3. **用户登录并授权**
4. **Google重定向回MCP Server回调地址**
5. **MCP Server交换访问令牌**
6. **MCP Server生成自有令牌**
7. **客户端使用MCP令牌访问资源**

### API端点

- `GET /callback` - 处理OAuth回调
- `GET /.well-known/oauth-authorization-server` - 认证服务器元数据
- `GET /authorize` - MCP客户端授权端点
- `GET /token` - 令牌交换端点
- `GET /register` - 客户端注册端点

## 5. 企业级安全考虑

### PKCE 增强安全

OAuth 2.1要求使用PKCE（Proof Key for Code Exchange）防止授权码被拦截：

- 客户端生成code_verifier和code_challenge
- 授权服务器验证challenge和verifier匹配

### 企业SSO集成

- 可替换Google OAuth为企业自有OAuth服务
- 支持SAML、OpenID Connect等标准协议
- 与企业现有身份管理系统集成

### 访问控制

- 基于角色的访问控制（RBAC）
- 细粒度权限管理
- 审计日志记录

## 6. 故障排除

### 常见问题

1. **环境变量配置错误**

   - 检查 `.env` 文件中的客户端ID和密钥
2. **端口冲突**

   - 确保端口3000（服务器）和3030（客户端）未被占用
3. **Google OAuth配置问题**

   - 验证重定向URI配置正确
   - 检查客户端ID和密钥有效性
4. **网络连接问题**

   - 确保可以访问Google OAuth服务

### 调试建议

- 启用详细日志记录
- 使用浏览器开发者工具跟踪重定向
- 检查服务器控制台输出

## 7. 扩展应用

### 多OAuth提供者支持

- 支持多个OAuth服务（Google、Microsoft、GitHub等）
- 统一的用户身份管理
- 跨平台单点登录

### API集成

- 保护RESTful API端点
- 微服务架构中的认证传递
- 服务间调用认证

## 参考资料

- [MCP官方文档](https://modelcontextprotocol.io/)
- [Google OAuth 2.0文档](https://developers.google.com/identity/protocols/oauth2)
- [OAuth 2.0规范](https://oauth.net/2/)
- [MCP Server接入OAuth授权服务器全流程](https://mp.weixin.qq.com/s/vm-7JBh6zu1YSYUS-0Y6Hw)
- [Github mcp-oauth-demo](https://github.com/pingcy/mcp-oauth-demo)
- [GitHub mcp-b2c-oauth](https://github.com/ksankaran/mcp-b2c-oauth)


---

本指南提供了MCP Server集成OAuth授权服务器的完整解决方案，适用于企业级AI应用的安全认证需求。通过标准化的OAuth 2.0协议，可以实现安全可靠的用户身份验证和权限控制。
