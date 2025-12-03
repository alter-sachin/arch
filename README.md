flowchart TD

  %% ========= TITLE / ENTRY =========
  C[Clients\n(Web, Mobile, MS Teams)]


  %% ========= LAYER 1 =========
  subgraph L1[Layer 1: Global Edge & Traffic Management]
    CDN[Global CDN\nCloudflare / CloudFront]
    GLB[Global DNS Load Balancer\nRoute 53 Traffic Policy]
    DDOS[DDoS Protection + WAF\nAWS Shield / WAF Rules]
    APIGW[API Gateway\nKong / AWS API Gateway]
  end

  C --> CDN --> GLB --> DDOS --> APIGW


  %% ========= LAYER 2 =========
  subgraph L2[Layer 2: Multi-Region Application Layer]
    RLB[Regional Load Balancers\nALB (US / EU / APAC)]

    subgraph API_CLUSTER[IT Sensei API Cluster]
      API1[FastAPI Service\nECS / Kubernetes]
      API2[FastAPI Service\nReplica]
      APIN[FastAPI Service\nN Instances]
    end

    WS[WebSocket Manager\nSocket.io + Redis Adapter]
    TEAMS_GW[Teams Integration Gateway\nMS Teams Bot / Azure Bot Service]
  end

  APIGW --> RLB
  RLB --> API1
  RLB --> API2
  RLB --> APIN

  API1 <-->|real-time| WS
  API2 <-->|real-time| WS
  APIN <-->|real-time| WS

  API1 <-->|Teams chat| TEAMS_GW
  API2 <-->|Teams chat| TEAMS_GW
  APIN <-->|Teams chat| TEAMS_GW


  %% ========= LAYER 3 =========
  subgraph L3[Layer 3: Message Queue & Asynchronous Processing]
    MQ[RabbitMQ Cluster\nPrimary Message Queue]
    KAFKA[Apache Kafka\nEvent Streaming Bus]
    CELERY_Q[Task Queue\nCelery + Redis Backend]
    DLQ[Dead Letter Queue\nSQS DLQ + Alerts]
  end

  API1 -->|publish events| MQ
  API2 -->|publish events| MQ
  APIN -->|publish events| MQ

  API1 -->|analytics events| KAFKA
  API2 -->|analytics events| KAFKA
  APIN -->|analytics events| KAFKA

  API1 -->|enqueue background jobs| CELERY_Q
  API2 -->|enqueue background jobs| CELERY_Q
  APIN -->|enqueue background jobs| CELERY_Q

  MQ --> DLQ
  KAFKA --> DLQ
  CELERY_Q --> DLQ


  %% ========= LAYER 4 =========
  subgraph L4[Layer 4: Worker Pools & AI Processing]

    subgraph AI_WORKERS[AI Processing Workers]
      AIW1[AI Worker 1\nOpenAI GPT-4]
      AIW2[AI Worker 2]
      AIWN[AI Worker N]
    end

    subgraph FRESH_WORKERS[Freshservice Workers\nMCP Server]
      FR1[Freshservice Worker 1]
      FRN[Freshservice Worker N]
    end

    subgraph ZBX_WORKERS[Zabbix Workers\nMCP Server]
      ZB1[Zabbix Worker 1]
      ZBN[Zabbix Worker N]
    end

    subgraph ANALYTICS_WORKERS[Analytics Workers]
      AN1[Analytics Worker 1\nPandas / Reports]
      ANN[Analytics Worker N]
    end

    OPENAI[OpenAI GPT-4 / OpenAI APIs]
    FRESHSVC[Freshservice API]
    ZABBIX[Zabbix API]
  end

  %% Workers consume from queues
  MQ --> AIW1
  MQ --> AIW2
  MQ --> AIWN

  MQ --> FR1
  MQ --> FRN

  MQ --> ZB1
  MQ --> ZBN

  CELERY_Q --> AN1
  CELERY_Q --> ANN

  KAFKA --> AN1
  KAFKA --> ANN

  %% Workers call external services
  AIW1 --> OPENAI
  AIW2 --> OPENAI
  AIWN --> OPENAI

  FR1 --> FRESHSVC
  FRN --> FRESHSVC

  ZB1 --> ZABBIX
  ZBN --> ZABBIX


  %% ========= LAYER 5 =========
  subgraph L5[Layer 5: Distributed Caching & Session Management]
    REDIS_CLUSTER[Redis Cluster\nMulti-Region + Sentinel]

    L1CACHE[Redis L1 Cache\nUser Sessions & Conversations\n~30 min TTL]
    L2CACHE[Redis L2 Cache\nFreshservice / Zabbix / API Responses\n5–60 min TTL]
    SEARCH_CACHE[Search Cache\nElasticsearch Query Cache\n~15 min TTL]
  end

  %% API & workers use caches
  API1 --> L1CACHE
  API2 --> L1CACHE
  APIN --> L1CACHE

  API1 --> L2CACHE
  API2 --> L2CACHE
  APIN --> L2CACHE

  AIW1 --> L2CACHE
  AIW2 --> L2CACHE
  AIWN --> L2CACHE

  FR1 --> L2CACHE
  FRN --> L2CACHE

  ZB1 --> L2CACHE
  ZBN --> L2CACHE

  L1CACHE --> REDIS_CLUSTER
  L2CACHE --> REDIS_CLUSTER
  SEARCH_CACHE --> REDIS_CLUSTER


  %% ========= LAYER 6 =======
