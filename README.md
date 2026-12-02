# SUS View 360 – ETL e painel de leitos hospitalares do SUS

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-Autonomous%20Database-F80000?logo=oracle&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20evolução-yellow)

Pipeline em Python que **baixa, valida, consolida e carrega** os microdados de leitos hospitalares do SUS (CNES), publicados no portal OpenDataSUS, e um **painel HTML** para acompanhar os leitos por região, perfil e especialidade.

## Problema

Os dados de leitos do SUS são publicados em arquivos anuais compactados, com encoding e separadores que variam. Analisar vários anos exige baixar, conferir e juntar tudo manualmente.

## Solução

```
OpenDataSUS (ZIP anual)
   └─► download com cache e verificação (HEAD + SHA256)
         └─► extração e detecção de encoding e delimitador
               └─► padronização de colunas e validação de volume
                     └─► CSV consolidado por ano (coluna ANO_REFERENCIA)
                           ├─► carga opcional no Oracle Autonomous Database (em lotes)
                           └─► painel HTML (visão geral, geografia, perfil, UTI, evolução e ranking)
```

**Destaques do ETL**

- Download automático por ano, lista de anos, intervalo ou todos os anos disponíveis
- Integridade do arquivo com hash SHA256 e cache local de downloads
- Detecção automática de encoding (`utf-8-sig`, `utf-8`, `cp1252`, `latin1`) e de delimitador (`;`, `,`, `|`, tab)
- Normalização e deduplicação de nomes de colunas
- Validação de volume mínimo de registros por arquivo
- Carga no Oracle com criação automática da tabela e `executemany` em lotes
- Log em arquivo e no console

## Tecnologias

Python (`requests`, `python-dotenv`, `oracledb`) · Oracle Autonomous Database (Wallet/mTLS) · HTML, CSS e JavaScript · PowerShell

## Estrutura

```
sus-view-360/
├── ET_Base_Leitos_v7.py     # pipeline ETL
├── PainelLeitosSus.html     # painel de monitoramento
├── Abrir_Painel.bat / .ps1  # abre o painel com um servidor local
├── .env.example             # modelo de configuração (sem senha)
├── .gitignore               # impede o envio de .env, Wallet e dados
└── docs/
    ├── etl.md               # documentação completa do ETL
    └── painel.md            # instruções do painel
```

## Como executar

```bash
pip install requests python-dotenv oracledb
cp .env.example .env        # preencha com suas credenciais (nunca versione este arquivo)
python ET_Base_Leitos_v7.py --anos 2024,2025
```

Detalhes de opções, pastas e solução de problemas em [`docs/etl.md`](docs/etl.md) e [`docs/painel.md`](docs/painel.md).

## Dados

Fonte: [OpenDataSUS – CNES, leitos](https://opendatasus.saude.gov.br/) (dados públicos do Ministério da Saúde). Os arquivos de dados não ficam no repositório; o script baixa direto da fonte.

## Próximos passos

- Levar DSN, usuário e caminho da Wallet para variáveis de ambiente
- Tipar as colunas na tabela Oracle (hoje `VARCHAR2(4000)`)
- Agendar a execução e adicionar testes automatizados

## Autor

João Victor Carvalho de Souza · [Currículo online](https://joaovictocarvallho.github.io) · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-carvalho-de-souza-750ab81b8)
