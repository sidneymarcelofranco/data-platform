# Data Platform - Stack Completa

Plataforma integrada de Engenharia de Dados com Governança, Qualidade, Orquestração e Observabilidade.

## 📊 Arquitetura em Camadas

```
┌─────────────────────────────────────────────────────────────┐
│                    Camada D - Observabilidade                │
│              Prometheus + Grafana + Blackbox                 │
│                    (observability/)                          │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│            Camada A - Catálogo & Governança                  │
│              OpenMetadata + Postgres + Elastic               │
│               (docker-compose-postgres.yml)                  │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│              Camada B - Orquestração & Ingestão              │
│                  Airflow + dbt + Pipelines                   │
│               (ingestion/docker-compose-airflow.yml)         │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│              Camada C - Qualidade de Dados                   │
│                   Great Expectations                         │
│                    (data-quality/)                           │
└─────────────────────────────────────────────────────────────┘
```

## 🚀 Início Rápido

### 1. Criar Network Compartilhada

```powershell
# Windows PowerShell
.\create-network.ps1

# Ou manualmente:
docker network create --driver bridge --subnet 172.20.0.0/16 data_platform_net
```

### 2. Subir OpenMetadata (Camada A - Governança)

```powershell
docker-compose -f docker-compose-postgres.yml up -d
```

**Acesso:**
- UI: http://10.39.52.121:8585
- Admin Port: http://10.39.52.121:8586
- User: admin@open-metadata.org / Pass: admin

### 3. Subir Observabilidade (Camada D - Monitoramento)

```powershell
cd observability/Grafana/monitoring
docker-compose up -d
```

**Acesso:**
- Grafana: http://localhost:3000 (admin/admin) - 70432
- Prometheus: http://localhost:9090

### 4. Subir Airflow (Camada B - Orquestração)

```powershell
cd \ingestion

# Copiar .env de exemplo
cp .env.example .env

# Inicializar (primeira vez)
docker-compose -f docker-compose-airflow.yml up airflow-init

# Subir serviços
docker-compose -f docker-compose-airflow.yml up -d
```

**Acesso:**
- Airflow UI: http://10.39.52.121:8081 (admin/admin)

### 5. Configurar Great Expectations (Camada C - Qualidade)

```powershell
cd data-quality
# Configurar seus checkpoints e validações
```

## 📁 Estrutura de Diretórios

```
data-platform/
├── docker-compose-postgres.yml     # OpenMetadata + Postgres + Elastic
├── create-network.ps1              # Script para criar network
│
├── openmetadata/
│   └── volumes/
│       ├── csv/                    # Dados CSV
│       └── parquet/                # Dados Parquet
│
├── ingestion/
│   ├── docker-compose-airflow.yml  # Airflow + dbt
│   ├── .env.example
│   ├── dags/                       # DAGs do Airflow
│   │   └── example_dbt_dag.py
│   ├── pipelines/                  # Pipelines de ingestão
│   ├── dbt/                        # Projetos dbt
│   ├── logs/                       # Logs do Airflow
│   └── plugins/                    # Plugins customizados
│
├── data-quality/
│   └── great_expectations/         # Validações DQ
│
└── observability/
    └── Grafana/
        └── monitoring/
            ├── docker-compose.yml  # Prometheus + Grafana
            ├── prometheus/
            │   └── prometheus.yml  # Config scrape targets
            └── blackbox/
                └── blackbox.yml
```

## 🔌 Integrações

### OpenMetadata ↔ Airflow
- Airflow pode disparar pipelines de ingestão do OpenMetadata
- Variável `AIRFLOW__OPENMETADATA__HOST` configurada no compose

### OpenMetadata ↔ dbt
- Linhagem automática dos modelos dbt
- Documentação centralizada no OpenMetadata

### Prometheus ↔ Todos os Serviços
Targets configurados:
- `openmetadata_server:8586/healthcheck`
- `openmetadata_elasticsearch:9200/_cluster/health`
- Airflow (quando habilitado)

## 🛠️ Comandos Úteis

### Parar Tudo
```powershell
docker-compose -f docker-compose-postgres.yml down
cd observability/Grafana/monitoring && docker-compose down
cd ../../../ingestion && docker-compose -f docker-compose-airflow.yml down
```

### Ver Logs
```powershell
# OpenMetadata
docker logs openmetadata_server -f

# Airflow
docker logs airflow_scheduler -f
docker logs airflow_webserver -f

# Prometheus
docker logs prometheus -f
```

### Reiniciar Serviço Específico
```powershell
docker restart openmetadata_server
docker restart airflow_scheduler
docker restart prometheus
```

### Verificar Network
```powershell
docker network inspect data_platform_net
```

## 📊 Dashboards

### Grafana
1. Acesse http://localhost:3000
2. Add Data Source → Prometheus → http://prometheus:9090
3. Importe dashboards da comunidade:
   - **1860** - Node Exporter
   - **3662** - Prometheus 2.0 Stats
   - Custom: Criar dashboard para OpenMetadata

### OpenMetadata
- Acesse http://localhost:8585
- Configure conectores (Settings → Services)
- Adicione fontes de dados
- Explore lineage e documentação

## 🔐 Segurança

**⚠️ AVISO**: Configurações padrão para desenvolvimento!

Para produção:
- [ ] Alterar todas as senhas padrão
- [ ] Configurar TLS/SSL
- [ ] Usar secrets management
- [ ] Configurar autenticação SSO no OpenMetadata
- [ ] Restringir acesso de rede
- [ ] Backup automático dos bancos

## 🐛 Troubleshooting

### Containers não se comunicam
```powershell
# Verificar se todos estão na mesma network
docker network inspect data_platform_net
```

### OpenMetadata não sobe
```powershell
# Verificar se Postgres e Elastic estão healthy
docker ps
docker logs openmetadata_postgresql
docker logs openmetadata_elasticsearch
```

### Airflow não inicia
```powershell
# Verificar permissões (Linux/Mac)
# Ou no Windows, verificar AIRFLOW_UID no .env
docker logs airflow_init
```

### Prometheus não coleta métricas
```powershell
# Verificar targets em http://localhost:9090/targets
# Verificar se os containers estão acessíveis pelo nome
docker exec prometheus ping openmetadata_server
```

## 📚 Documentação

- [OpenMetadata Docs](https://docs.open-metadata.org/)
- [Apache Airflow Docs](https://airflow.apache.org/docs/)
- [dbt Docs](https://docs.getdbt.com/)
- [Great Expectations Docs](https://docs.greatexpectations.io/)
- [Prometheus Docs](https://prometheus.io/docs/)
- [Grafana Docs](https://grafana.com/docs/)

## 🤝 Contribuindo

1. Documente mudanças neste README
2. Mantenha `.env.example` atualizado
3. Teste integração entre camadas

## 📝 Roadmap

- [ ] Dashboard Grafana customizado para OpenMetadata
- [ ] Templates dbt prontos
- [ ] Great Expectations integrado com OpenMetadata
- [ ] CI/CD para validações
- [ ] Backup automatizado
- [ ] High Availability

---

**IP da Máquina**: 10.39.52.121  
**Network**: data_platform_net (172.20.0.0/16)
