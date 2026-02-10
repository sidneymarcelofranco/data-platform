# dbt Project Structure

Coloque seus projetos dbt aqui.

## Estrutura recomendada:
```
dbt/
  └── my_project/
      ├── dbt_project.yml
      ├── profiles.yml
      ├── models/
      ├── tests/
      └── macros/
```

## Exemplo profiles.yml:
```yaml
my_project:
  outputs:
    dev:
      type: postgres
      host: postgresql  # Nome do container no docker-compose
      user: openmetadata_user
      password: openmetadata_password
      port: 5432
      dbname: openmetadata_db
      schema: dbt_analytics
      threads: 4
  target: dev
```
