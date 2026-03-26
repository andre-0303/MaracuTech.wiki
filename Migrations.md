# Migrations

O projeto usa TypeORM. Recomenda-se controlar alterações de schema via migrations.

Gerar migration (quando `DataSource` estiver configurado):

```bash
# Exemplo (depende do script no package.json)
pnpm run typeorm:migration:generate -- -n NomeDaMigration
pnpm run typeorm:migration:run
```

Se a geração automática não estiver disponível (problemas de `DataSource`/env), existe uma migration manual no repositório (ex.: `src/migrations/*`) que pode ser aplicada via script customizado ou executando o SQL direto no banco.

Ao usar Neon ou serviços com SSL, confirme `sslmode` na `DATABASE_URL` conforme aviso do driver Postgres.
