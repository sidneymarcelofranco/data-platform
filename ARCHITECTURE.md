# Arquitetura da Data Platform

## Visão Geral

```
                        ┌─────────────────────────────────────┐
                        │  Camada D - OBSERVABILIDADE         │
                        │                                     │
                        │  ┌─────────┐    ┌─────────┐       │
                        │  │Promethe-│───▶│ Grafana │       │
                        │  │   us    │    │         │       │
                        │  └────┬────┘    └─────────┘       │
                        │       │ scrape                     │
                        └───────┼────────────────────────────┘
                                │
                        ┌───────┴────────────────────────────┐
                        │  Camada A - GOVERNANÇA             │
                        │                                     │
                        │  ┌──────────────┐                  │
                        │  │ OpenMetadata │                  │
                        │  │   Server     │                  │
                        │  └──┬────────┬──┘                  │
                        │     │        │                      │
                        │  ┌──▼───┐ ┌─▼───────┐             │
                        │  │Posts-│ │ Elastic-│             │
                        │  │ gres │ │ search  │             │
                        │  └──────┘ └─────────┘             │
                        └───────┬────────────────────────────┘
                                │ metadata
                        ┌───────┴────────────────────────────┐
                        │  Camada B - ORQUESTRAÇÃO           │
                        │                                     │
                        │  ┌──────────┐                      │
                        │  │ Airflow  │                      │
                        │  │Scheduler │                      │
                        │  └────┬─────┘                      │
                        │       │                             │
                        │  ┌────▼─────┐   ┌──────────┐      │
                        │  │   dbt    │   │ Ingestão │      │
                        │  │  Models  │   │ Pipelines│      │
                        │  └──────────┘   └──────────┘      │
                        └───────┬────────────────────────────┘
                                │ quality checks
                        ┌───────┴────────────────────────────┐
                        │  Camada C - QUALIDADE              │
                        │                                     │
                        │  ┌──────────────────────┐          │
                        │  │  Great Expectations  │          │
                        │  │    Validations       │          │
                        │  └──────────────────────┘          │
                        └────────────────────────────────────┘
```

## Componentes e Responsabilidades

### Camada A - Governança (OpenMetadata)

**Responsabilidades:**
- Catálogo centralizado de dados
- Metadata management
- Data lineage
- Glossário de negócio
- Controle de acesso e permissões

**Containers:**
- `openmetadata_server` (porta 8585) - API + UI
- `openmetadata_postgresql` (porta 5432) - Banco de metadados
- `openmetadata_elasticsearch` (porta 9200) - Search engine

**Volumes:**
- `./openmetadata/volumes/csv` - Arquivos CSV
- `./openmetadata/volumes/parquet` - Arquivos Parquet

### Camada B - Orquestração (Airflow + dbt)

**Responsabilidades:**
- Agendamento de jobs
- Orquestração de pipelines
- Transformação de dados (dbt)
- Ingestão de metadados

**Containers:**
- `airflow_webserver` (porta 8081) - UI
- `airflow_scheduler` - Executor de DAGs
- `airflow_postgres` - Banco do Airflow

**Volumes:**
- `./ingestion/dags` - DAGs do Airflow
- `./ingestion/dbt` - Projetos dbt
- `./ingestion/pipelines` - Scripts de ingestão
- `./ingestion/logs` - Logs

**Integrações:**
- OpenMetadata: via API para ingestão de metadados
- dbt: execução de modelos e testes
- Great Expectations: validações de qualidade

### Camada C - Qualidade (Great Expectations)

**Responsabilidades:**
- Validação de qualidade de dados
- Data profiling
- Geração de documentação de testes
- Alertas de anomalias

**Estrutura:**
- `./data-quality/great_expectations/` - Configuração GE
- Executado via DAGs do Airflow
- Resultados publicados no OpenMetadata

### Camada D - Observabilidade (Prometheus + Grafana)

**Responsabilidades:**
- Monitoramento de saúde dos serviços
- Métricas de performance
- Alertas
- Dashboards visuais

**Containers:**
- `prometheus` (porta 9090) - Coleta de métricas
- `grafana` (porta 3000) - Visualização
- `blackbox` (porta 9115) - Health checks

**Targets Monitorados:**
- OpenMetadata (health, latência)
- Elasticsearch (cluster health)
- Airflow (jobs, DAG runs)
- PostgreSQL (disponível via exporter)

## Fluxos de Dados

### Fluxo 1: Ingestão de Metadados

```
Fonte de Dados
    │
    ▼
Airflow DAG (agendado)
    │
    ▼
OpenMetadata Ingestion
    │
    ▼
OpenMetadata Server
    │
    ├─▶ PostgreSQL (storage)
    └─▶ Elasticsearch (search)
```

### Fluxo 2: Transformação com dbt

```
Raw Data (Postgres)
    │
    ▼
Airflow DAG trigger
    │
    ▼
dbt run (transformação)
    │
    ▼
Analytics Tables
    │
    ▼
OpenMetadata (lineage automática)
```

### Fluxo 3: Validação de Qualidade

```
Dados transformados
    │
    ▼
Airflow DAG (pós-transformação)
    │
    ▼
Great Expectations (validação)
    │
    ├─▶ Sucesso → Publica resultados
    └─▶ Falha → Alerta + OpenMetadata
```

### Fluxo 4: Monitoramento

```
Todos os Serviços
    │
    ▼
Prometheus (scrape)
    │
    ├─▶ Armazena métricas
    │
    ▼
Grafana (visualização)
    │
    └─▶ Dashboards + Alertas
```

## Network

Todos os componentes utilizam a network externa `data_platform_net`:

```yaml
networks:
  data_platform_net:
    driver: bridge
    subnet: 172.20.0.0/16
```

**Comunicação entre containers:**
- Por nome de container (ex: `openmetadata_server`, `prometheus`)
- Todas as dependências resolvidas via DNS interno do Docker

## Portas Expostas

| Serviço | Porta Externa | Porta Interna | Bind IP |
|---------|---------------|---------------|---------|
| OpenMetadata UI | 8585 | 8585 | 10.39.52.121 |
| OpenMetadata Admin | 8586 | 8586 | 10.39.52.121 |
| Airflow UI | 8081 | 8080 | 10.39.52.121 |
| Grafana | 3000 | 3000 | 0.0.0.0 |
| Prometheus | 9090 | 9090 | 0.0.0.0 |
| PostgreSQL | 5432 | 5432 | 0.0.0.0 |
| Elasticsearch | 9200 | 9200 | 0.0.0.0 |

## Escalabilidade

### Produção - Considerações:

1. **OpenMetadata:**
   - Use RDS/CloudSQL para Postgres
   - Use managed Elasticsearch/OpenSearch
   - Múltiplas réplicas do server

2. **Airflow:**
   - CeleryExecutor ou KubernetesExecutor
   - Redis para queue
   - Múltiplos workers

3. **Observabilidade:**
   - Prometheus HA com Thanos
   - Grafana com múltiplas instâncias
   - Alertmanager para notificações

4. **Dados:**
   - Data Lake (S3/MinIO) para arquivos
   - Data Warehouse dedicado
   - Cache (Redis) quando necessário

## Segurança

### Checklist Produção:

- [ ] Alterar todas as senhas padrão
- [ ] Configurar TLS/SSL end-to-end
- [ ] Secrets management (Vault, AWS Secrets Manager)
- [ ] Network policies (firewall, security groups)
- [ ] Autenticação SSO (LDAP, OIDC)
- [ ] Auditoria de acessos
- [ ] Backup automático (3-2-1 rule)
- [ ] Disaster recovery plan

## Manutenção

### Backups:

```powershell
# PostgreSQL OpenMetadata
docker exec openmetadata_postgresql pg_dump -U openmetadata_user openmetadata_db > backup_$(date +%Y%m%d).sql

# PostgreSQL Airflow
docker exec airflow_postgres pg_dump -U airflow airflow > backup_airflow_$(date +%Y%m%d).sql
```

### Updates:

```powershell
# Pull novas imagens
docker-compose -f docker-compose-postgres.yml pull
docker-compose -f ingestion/docker-compose-airflow.yml pull
docker-compose -f observability/Grafana/monitoring/docker-compose.yml pull

# Restart com novas versões
.\stack-manager.ps1 restart
```

### Logs:

```powershell
# Centralizar logs
docker-compose -f docker-compose-postgres.yml logs --tail=100 -f > openmetadata_logs.txt
```

## Performance Tuning

### OpenMetadata:
```yaml
OPENMETADATA_HEAP_OPTS: "-Xmx4G -Xms4G"  # Ajustar conforme necessário
```

### Airflow:
```yaml
AIRFLOW__CORE__PARALLELISM: 32
AIRFLOW__CORE__MAX_ACTIVE_TASKS_PER_DAG: 16
AIRFLOW__CORE__MAX_ACTIVE_RUNS_PER_DAG: 16
```

### Elasticsearch:
```yaml
ES_JAVA_OPTS: "-Xms2g -Xmx2g"  # Metade da RAM do host
```
