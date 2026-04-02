fraud-detection-mcp/
├── data/
│   └── paysim/                        # PaySim CSV (gerado no treino)
│       └── sample_transactions.csv    # 500 transações com TX-IDs para lookup
│
├── models/
│   ├── train.py                       # Pipeline de treino:
│   │                                  #   1. Download PaySim (Kaggle) ou gera sintético
│   │                                  #   2. Feature engineering (13 features)
│   │                                  #   3. Treina XGBoost (supervisionado) + Isolation Forest (não-sup.)
│   │                                  #   4. Salva .joblib + metrics.json
│   └── artifacts/
│       ├── xgboost_fraud.joblib       # Modelo XGBoost treinado
│       ├── isolation_forest.joblib    # Modelo Isolation Forest treinado
│       ├── label_encoder.joblib       # Encoder de tipo de transação
│       ├── feature_cols.joblib        # Lista das 13 features
│       └── metrics.json               # Precision, recall, F1, AUC-ROC
│
├── mcp_server/
│   ├── __init__.py
│   ├── server.py                      # FastMCP Server (SSE :8005)
│   │                                  #   Tools expostas:
│   │                                  #   - analyze_transaction(transaction_id) → análise completa por TX-ID
│   │                                  #   - get_risk_score(amount, type, balances) → score 0-100 + classificação
│   │                                  #   - get_anomaly_explanation(transaction_id) → feature importances + motivos
│   │                                  #   - get_model_info() → métricas e metadata dos modelos
│   │
│   └── inference.py                   # Singleton FraudDetector:
│                                      #   - Carrega modelos uma vez no startup
│                                      #   - Prepara features (13 cols) para cada predição
│                                      #   - Combina XGBoost (probabilidade) + IF (anomalia)
│                                      #   - Gera score 0-100: LOW(<25) / MEDIUM(<50) / HIGH(<80) / CRITICAL(≥80)
│
├── agent/
│   ├── analyst.py                     # CrewAI Agent:
│   │                                  #   - LLM: Ollama qwen2.5:7b-instruct (local, R$0)
│   │                                  #   - Conecta no MCP Server via MCPServerAdapter (SSE)
│   │                                  #   - Role: "Senior Fraud Detection Analyst"
│   │                                  #   - Modo interativo (REPL) ou single question via CLI
│   └── memory_store/                  # EntityMemory local (persistido por sessão)
│
├── scripts/
│   ├── setup.sh                       # Automação completa:
│   │                                  #   pip install → ollama pull (qwen + nomic) → python train.py
│   └── test_tools.py                  # Testa inference.py direto, sem MCP/LLM
│                                      #   5 testes: model_info, analyze, risk_score, explanation, not_found
│
├── requirements.txt                   # pandas, numpy, scikit-learn, xgboost, joblib, kagglehub,
│                                      # fastmcp, crewai, crewai-tools[mcp], langchain-ollama, mcp, dotenv
├── .env.example                       # OLLAMA_BASE_URL, KAGGLE_USERNAME/KEY (opcional)
├── .gitignore
└── README.md

EXECUÇÃO (3 terminais):
  T1: ollama serve
  T2: python mcp_server/server.py      → FastMCP rodando em http://127.0.0.1:8005/sse
  T3: python agent/analyst.py          → REPL interativo

CUSTO TOTAL: R$ 0 (Ollama local, sem API keys obrigatórias)