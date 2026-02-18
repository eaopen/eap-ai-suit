# 企业智能体框架与市场 - 技术架构文档

> 文档版本：v2026.02.18  
> 知识截止：2026-02-18  
> 适用范围：中小企业 / 工作室 / 超级个体优先
> 主线口径：openclaw + opencode + new-api，兼容延续 Dify/n8n 资产

## 1. 架构设计

```mermaid
graph TD
    A[用户浏览器] --> B[React前端应用]
    B --> C[API网关 Kong]
    C --> D[智能体框架服务]
    C --> E[智能体市场服务]
    C --> F[协作编排服务]
    
    D --> G[智能体运行时]
    D --> H[模板管理器]
    E --> I[市场管理器]
    E --> J[审核引擎]
    F --> K[工作流引擎 n8n]
    
    G --> L[Supabase数据库]
    H --> L
    I --> L
    J --> L
    K --> L
    
    G --> M[Redis缓存]
    D --> N[OAuth2认证 Authelia]
    E --> N
    F --> N
    
    G --> O[MCP协议服务]
    K --> O

    subgraph "前端层"
        B
    end

    subgraph "API网关层"
        C
    end

    subgraph "业务服务层"
        D
        E
        F
        G
        H
        I
        J
        K
    end

    subgraph "数据层"
        L
        M
    end

    subgraph "集成层"
        N
        O
    end
```

## 2. 技术描述

- 前端：React@18 + TypeScript + Tailwind CSS + Vite
- 后端：Node.js@20 + Express@4 + TypeScript
- 数据库：Supabase (PostgreSQL)
- 缓存：Redis@7
- 认证：OAuth2 (集成现有Authelia)
- 工作流：n8n (集成现有实例)
- 协议：MCP (集成现有MCP服务)

## 3. 路由定义

| 路由 | 用途 |
|------|-----|
| /agent-market | 智能体市场首页，展示智能体列表和分类导航 |
| /agent-market/detail/:id | 智能体详情页，显示智能体信息、评价和使用指南 |
| /agent-studio | 智能体开发工作台，提供可视化开发环境 |
| /agent-studio/template | 模板库页面，展示可用的智能体模板 |
| /agent-management | 智能体管理中心，生命周期管理和监控 |
| /agent-store | 企业智能体商店，内部发布和审核管理 |
| /collaboration | 协作编排平台，多智能体协作和工作流设计 |
| /login | 登录页面，OAuth2认证入口 |
| /profile | 用户个人中心，查看使用统计和权限信息 |

## 4. API定义

### 4.1 核心API

#### 智能体管理相关

```
GET /api/agents
```

获取智能体列表

请求参数：
| 参数名 | 参数类型 | 是否必需 | 描述 |
|--------|----------|----------|------|
| category | string | false | 智能体分类筛选 |
| keyword | string | false | 搜索关键词 |
| page | number | false | 页码，默认1 |
| limit | number | false | 每页数量，默认20 |

响应：
| 参数名 | 参数类型 | 描述 |
|--------|----------|------|
| success | boolean | 请求是否成功 |
| data | AgentList | 智能体列表数据 |
| total | number | 总数量 |

```
POST /api/agents
```

创建新智能体

请求：
| 参数名 | 参数类型 | 是否必需 | 描述 |
|--------|----------|----------|------|
| name | string | true | 智能体名称 |
| description | string | true | 智能体描述 |
| category | string | true | 所属分类 |
| config | object | true | 智能体配置信息 |
| template_id | string | false | 基于的模板ID |

响应：
| 参数名 | 参数类型 | 描述 |
|--------|----------|------|
| success | boolean | 创建是否成功 |
| data | Agent | 创建的智能体信息 |

#### 智能体市场相关

```
GET /api/market/featured
```

获取推荐智能体

响应：
| 参数名 | 参数类型 | 描述 |
|--------|----------|------|
| success | boolean | 请求是否成功 |
| data | Agent[] | 推荐智能体列表 |

```
POST /api/market/install
```

安装智能体

请求：
| 参数名 | 参数类型 | 是否必需 | 描述 |
|--------|----------|----------|------|
| agent_id | string | true | 智能体ID |
| workspace_id | string | true | 安装到的工作空间ID |

响应：
| 参数名 | 参数类型 | 描述 |
|--------|----------|------|
| success | boolean | 安装是否成功 |
| data | Installation | 安装信息 |

#### 协作编排相关

```
POST /api/workflows
```

创建智能体工作流

请求：
| 参数名 | 参数类型 | 是否必需 | 描述 |
|--------|----------|----------|------|
| name | string | true | 工作流名称 |
| agents | string[] | true | 参与的智能体ID列表 |
| flow_config | object | true | 工作流配置 |

响应：
| 参数名 | 参数类型 | 描述 |
|--------|----------|------|
| success | boolean | 创建是否成功 |
| data | Workflow | 工作流信息 |

示例请求：
```json
{
  "name": "客户服务智能体",
  "description": "处理客户咨询和问题解答",
  "category": "customer_service",
  "config": {
    "model": "gpt-4",
    "temperature": 0.7,
    "max_tokens": 2000,
    "system_prompt": "你是一个专业的客户服务助手..."
  }
}
```

## 5. 服务架构图

```mermaid
graph TD
    A[客户端/前端] --> B[API网关层]
    B --> C[业务服务层]
    C --> D[数据访问层]
    D --> E[(Supabase数据库)]

    subgraph 业务服务层
        C1[智能体框架服务]
        C2[智能体市场服务]
        C3[协作编排服务]
        C4[审核管理服务]
    end

    subgraph 数据访问层
        D1[智能体仓库]
        D2[市场仓库]
        D3[用户仓库]
        D4[工作流仓库]
    end

    C1 --> D1
    C2 --> D2
    C3 --> D4
    C4 --> D1
    C4 --> D2
```

## 6. 数据模型

### 6.1 数据模型定义

```mermaid
erDiagram
    USERS ||--o{ AGENTS : creates
    USERS ||--o{ INSTALLATIONS : installs
    USERS ||--o{ REVIEWS : writes
    AGENTS ||--o{ INSTALLATIONS : installed
    AGENTS ||--o{ REVIEWS : reviewed
    AGENTS ||--o{ AGENT_VERSIONS : has
    CATEGORIES ||--o{ AGENTS : contains
    TEMPLATES ||--o{ AGENTS : based_on
    WORKFLOWS ||--o{ WORKFLOW_AGENTS : includes
    AGENTS ||--o{ WORKFLOW_AGENTS : participates

    USERS {
        uuid id PK
        string email
        string name
        string role
        jsonb permissions
        timestamp created_at
        timestamp updated_at
    }

    AGENTS {
        uuid id PK
        string name
        text description
        string category_id FK
        uuid creator_id FK
        uuid template_id FK
        jsonb config
        string status
        integer usage_count
        float rating
        timestamp created_at
        timestamp updated_at
    }

    CATEGORIES {
        uuid id PK
        string name
        text description
        string icon
        integer sort_order
    }

    TEMPLATES {
        uuid id PK
        string name
        text description
        jsonb config_schema
        jsonb default_config
        string preview_image
        timestamp created_at
    }

    INSTALLATIONS {
        uuid id PK
        uuid user_id FK
        uuid agent_id FK
        uuid workspace_id
        timestamp installed_at
        timestamp last_used_at
    }

    REVIEWS {
        uuid id PK
        uuid user_id FK
        uuid agent_id FK
        integer rating
        text comment
        timestamp created_at
    }

    AGENT_VERSIONS {
        uuid id PK
        uuid agent_id FK
        string version
        jsonb config
        text changelog
        timestamp created_at
    }

    WORKFLOWS {
        uuid id PK
        string name
        text description
        uuid creator_id FK
        jsonb flow_config
        string status
        timestamp created_at
        timestamp updated_at
    }

    WORKFLOW_AGENTS {
        uuid id PK
        uuid workflow_id FK
        uuid agent_id FK
        jsonb node_config
        integer execution_order
    }
```

### 6.2 数据定义语言

#### 用户表 (users)
```sql
-- 用户表继承现有OAuth2用户体系
-- 扩展智能体相关权限字段
ALTER TABLE users ADD COLUMN IF NOT EXISTS permissions JSONB DEFAULT '{}';
ALTER TABLE users ADD COLUMN IF NOT EXISTS role VARCHAR(50) DEFAULT 'user';

-- 创建索引
CREATE INDEX IF NOT EXISTS idx_users_role ON users(role);
CREATE INDEX IF NOT EXISTS idx_users_permissions ON users USING GIN(permissions);
```

#### 智能体分类表 (agent_categories)
```sql
CREATE TABLE agent_categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    icon VARCHAR(100),
    sort_order INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 初始化数据
INSERT INTO agent_categories (name, description, icon, sort_order) VALUES
('customer_service', '客户服务', 'chat-bubble-left-right', 1),
('hr_management', '人力资源', 'users', 2),
('finance_accounting', '财务会计', 'calculator', 3),
('sales_marketing', '销售营销', 'megaphone', 4),
('project_management', '项目管理', 'clipboard-document-list', 5),
('data_analysis', '数据分析', 'chart-bar', 6);
```

#### 智能体表 (agents)
```sql
CREATE TABLE agents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    category_id UUID REFERENCES agent_categories(id),
    creator_id UUID REFERENCES users(id),
    template_id UUID REFERENCES agent_templates(id),
    config JSONB NOT NULL DEFAULT '{}',
    status VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft', 'testing', 'published', 'archived')),
    usage_count INTEGER DEFAULT 0,
    rating DECIMAL(3,2) DEFAULT 0.0,
    tags TEXT[] DEFAULT '{}',
    is_public BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 创建索引
CREATE INDEX idx_agents_category ON agents(category_id);
CREATE INDEX idx_agents_creator ON agents(creator_id);
CREATE INDEX idx_agents_status ON agents(status);
CREATE INDEX idx_agents_rating ON agents(rating DESC);
CREATE INDEX idx_agents_usage ON agents(usage_count DESC);
CREATE INDEX idx_agents_tags ON agents USING GIN(tags);
CREATE INDEX idx_agents_config ON agents USING GIN(config);

-- 权限设置
GRANT SELECT ON agent_categories TO anon;
GRANT SELECT ON agents TO anon;
GRANT ALL PRIVILEGES ON agent_categories TO authenticated;
GRANT ALL PRIVILEGES ON agents TO authenticated;
```

#### 智能体模板表 (agent_templates)
```sql
CREATE TABLE agent_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    description TEXT NOT NULL,
    category_id UUID REFERENCES agent_categories(id),
    config_schema JSONB NOT NULL DEFAULT '{}',
    default_config JSONB NOT NULL DEFAULT '{}',
    preview_image VARCHAR(500),
    usage_count INTEGER DEFAULT 0,
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 创建索引
CREATE INDEX idx_templates_category ON agent_templates(category_id);
CREATE INDEX idx_templates_featured ON agent_templates(is_featured);
CREATE INDEX idx_templates_usage ON agent_templates(usage_count DESC);

-- 权限设置
GRANT SELECT ON agent_templates TO anon;
GRANT ALL PRIVILEGES ON agent_templates TO authenticated;
```

#### 智能体安装表 (agent_installations)
```sql
CREATE TABLE agent_installations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) NOT NULL,
    agent_id UUID REFERENCES agents(id) NOT NULL,
    workspace_id UUID NOT NULL,
    config_override JSONB DEFAULT '{}',
    installed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_used_at TIMESTAMP WITH TIME ZONE,
    usage_count INTEGER DEFAULT 0,
    UNIQUE(user_id, agent_id, workspace_id)
);

-- 创建索引
CREATE INDEX idx_installations_user ON agent_installations(user_id);
CREATE INDEX idx_installations_agent ON agent_installations(agent_id);
CREATE INDEX idx_installations_workspace ON agent_installations(workspace_id);
CREATE INDEX idx_installations_last_used ON agent_installations(last_used_at DESC);

-- 权限设置
GRANT ALL PRIVILEGES ON agent_installations TO authenticated;
```

#### 工作流表 (agent_workflows)
```sql
CREATE TABLE agent_workflows (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(200) NOT NULL,
    description TEXT,
    creator_id UUID REFERENCES users(id) NOT NULL,
    flow_config JSONB NOT NULL DEFAULT '{}',
    status VARCHAR(20) DEFAULT 'draft' CHECK (status IN ('draft', 'active', 'paused', 'archived')),
    execution_count INTEGER DEFAULT 0,
    success_rate DECIMAL(5,2) DEFAULT 0.0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 创建索引
CREATE INDEX idx_workflows_creator ON agent_workflows(creator_id);
CREATE INDEX idx_workflows_status ON agent_workflows(status);
CREATE INDEX idx_workflows_execution ON agent_workflows(execution_count DESC);

-- 权限设置
GRANT ALL PRIVILEGES ON agent_workflows TO authenticated;
```
