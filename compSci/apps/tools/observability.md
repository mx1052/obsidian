```mermaid

flowchart TB
    subgraph MAIN["一个典型的微服务调用过程"]
        direction TB

        USER["<b>用户请求</b><br/>HTTP Request"]

        subgraph SERVICES[" "]
            direction LR
            G["<b>Gateway</b>"]
            O["<b>Order</b>"]
            P["<b>Payment</b>"]
        end

        DB["<b>MySQL / Redis / MQ</b>"]

        USER --> SERVICES
        SERVICES --> DB

        subgraph OBS["系统运行时，我们需要回答三个问题"]
            direction TB

            M["<b>Metrics</b>　系统现在运行得怎么样？<br/><br/>CPU、内存、QPS、错误率、P99 延迟、连接数。"]

            T["<b>Traces</b>　一次请求到底发生了什么？<br/><br/>Gateway → Order → Payment → MySQL，每个环节耗时多少？"]

            L["<b>Logs</b>　某个环节具体发生了什么？<br/><br/>错误日志、异常堆栈、SQL 执行错误、业务上下文。"]
        end
    end

    DB --> OBS

    classDef user fill:#EAF1FC,stroke:#EAF1FC,color:#111,stroke-width:1px;
    classDef service fill:#EAF1FC,stroke:#EAF1FC,color:#111,stroke-width:1px;
    classDef database fill:#FFFFFF,stroke:#FFFFFF,color:#111,stroke-width:1px;
    classDef metrics fill:#E2EEFF,stroke:#E2EEFF,color:#1677FF,stroke-width:1px;
    classDef traces fill:#DDF3E4,stroke:#DDF3E4,color:#16803D,stroke-width:1px;
    classDef logs fill:#EEE4FF,stroke:#EEE4FF,color:#722ED1,stroke-width:1px;

    class USER user;
    class G,O,P service;
    class DB database;
    class M metrics;
    class T traces;
    class L logs;

    style MAIN fill:#FFFFFF,stroke:#DDDDDD,stroke-width:1.5px
    style SERVICES fill:transparent,stroke:transparent
    style OBS fill:#FFFFFF,stroke:#EEEEEE,stroke-width:1px
```

