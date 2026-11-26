# API de gerenciamento de servidores

API REST desenvolvida com ASP.NET Core para operações de gerenciamento de servidores, órgãos e lotações. O projeto utiliza Entity Framework Core e possui controllers, DTOs, modelos, serviços e migrations.

## Recursos identificados
- Endpoints para servidores
- Endpoints para órgãos
- Endpoints para lotações
- DTOs para criação, consulta e atualização de servidores
- Persistência com Entity Framework Core
- Migrations do banco de dados

## Tecnologias
- C#
- ASP.NET Core (.NET 8)
- Entity Framework Core 8
- Providers para SQL Server e MySQL
- Swagger / Swashbuckle

## Executar localmente
1. Instale o SDK .NET 8.
2. Configure a conexão de banco de dados local.
3. Execute:
```bash
cd GerenciamentoServidores
dotnet restore
dotnet run
```
A URL e a porta serão exibidas no console. Acesse Swagger, se habilitado, pela rota informada pela aplicação.

## Estrutura
- `Controllers/`: endpoints HTTP
- `DTOs/`: contratos de entrada e saída
- `Data/`: contexto do Entity Framework
- `Models/`: entidades
- `Repository/`: interfaces e serviços
- `Migrations/`: versionamento do schema

## Segurança
Não publique credenciais, tokens ou strings de conexão com senhas. Use variáveis de ambiente ou secrets para valores sensíveis.