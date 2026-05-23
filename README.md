flowchart TD
    %% 定义样式
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef database fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef security fill:#fff3e0,stroke:#ff9800,stroke-width:2px;
    classDef external fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px;
    classDef ui fill:#e8f5e9,stroke:#4caf50,stroke-width:2px;

    %% 🌐 定向采集与容灾层
    subgraph Layer1 [🌐 定向采集与容灾层]
        direction TB
        A1(GitHub Trending)
        A2(ArXiv API)
        A3(手动种子 / RSS)
        
        B{Tenacity <br/> 防崩塌重试}
        
        A1 --> B
        A2 --> B
        A3 --> B
        
        DLQ[(📦 死信队列 DLQ <br/> 持久化 & 告警收敛)]:::database
        B -- 采集失败 / 限流 --> DLQ
    end

    %% 🧠 FastAPI 后端核心 & 安全路由层
    subgraph Layer2 [🧠 FastAPI 后端核心 & 安全路由层]
        direction TB
        C[(🗃️ SQLite 数据库 <br/> 情报去重与关联)]:::database
        D[Pydantic 数据强校验]
        
        B -- 采集成功 --> C
        C --> D
        
        E{{两阶段 LLM 评测 Agent}}
        D --> E
        
        %% 第一阶段
        E -- 阶段一: 低成本初筛 --> LLM_Public[☁️ 公有大模型 API]:::external
        
        %% 第二阶段与安全路由
        E -- 阶段二: 深度评分 --> Gateway{🔐 核心防御: <br/> 模型网关隔离}:::security
        
        Gateway -- 注入内部管线 (首选) --> LLM_Private[🏢 企业私有模型]:::external
        Gateway -- 私有模型不可用 (降级) --> Mask[⚠️ Prompt 脱敏掩码]:::security
        Mask -- 隐藏机密信息 --> LLM_Public
    end

    %% 📱 交互与推送层
    subgraph Layer3 [📱 交互与推送层]
        direction TB
        API((FastAPI 核心接口))
        
        LLM_Public -- 初筛/降级结果 --> API
        LLM_Private -- 深度评分结果 --> API
        
        UI_Board[📊 Streamlit 决策看板 <br/> 待审核 / 决策 / Prompt沙箱]:::ui
        UI_IM[💬 IM 每日推送 <br/> 一键决策回调]:::ui
        UI_Report[📑 Jinja2 周报引擎 <br/> 决策摘要 / 行动建议]:::ui
        
        API <--> UI_Board
        API <--> UI_IM
        API --> UI_Report
    end
