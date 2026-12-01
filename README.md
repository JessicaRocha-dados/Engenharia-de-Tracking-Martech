# Engenharia de Tracking & Martech: Infraestrutura e Qualidade de Dados

> "Um modelo de dados perfeito não salva uma coleta de dados ruim. Garbage in, garbage out."

![Status](https://img.shields.io/badge/Status-Produção%20%7C%20Validado%20E2E-0F4C5C?style=for-the-badge)
![FinOps](https://img.shields.io/badge/FinOps-Custo%20R%24%200%2C00-1B7A8C?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-GTM%20%7C%20sGTM%20%7C%20GA4%20%7C%20BigQuery%20%7C%20PySpark%20%7C%20GitHub%20Actions%20%7C%20Looker%20Studio-2C3E50?style=for-the-badge)

Bem-vindo(a) ao repositório **Engenharia de Rastreamento, Martech e Analytics Engineering**.

Após concluir meu roteiro de 90 dias focado em Análise de Dados (SQL, Excel e Power BI), percebi na prática que um dos maiores gargalos do mercado não é a falta de dashboards, mas sim a fragmentação e a falta de confiabilidade dos dados na sua origem. Este projeto documenta a construção ponta a ponta de uma infraestrutura resiliente — da inspeção HTTP no navegador até a modelagem Medallion e Star Schema no BigQuery, processamento distribuído em PySpark, governança automatizada via CI/CD e consumo executivo no Looker Studio.

---

## Índice de Navegação

* [1. Arquitetura Diagrama](#1-arquitetura-diagrama)
* [2. Jornada Completa por Módulo (Dias 01 a 60)](#2-jornada-completa-por-módulo-dias-01-a-60)
* [3. Resumo de FinOps (Arquitetura Custo R$ 0,00)](#3-resumo-de-finops-arquitetura-custo-r-000)
* [4. Dicionário de Soluções de Engenharia](#4-dicionário-de-soluções-de-engenharia)
* [5. Auditoria](#5-auditoria)
  
---

## 1. Arquitetura Diagrama
```mermaid
flowchart LR
    subgraph M1[Modulo 1: Fundamentos e GTM]
        A[Site GitHub Pages] --> B[GTM Web]
    end

    subgraph M2[Modulo 2: DataLayer e Logica]
        C[DataLayer e Dot Notation] --> D[RegEx Lookup e Cookies]
        D --> E[Meta Ads Pixel Stape]
    end

    subgraph M3[Modulo 3: E-commerce e Privacidade]
        F[Consent Mode v2 Default Denied] --> G[GA4 E-commerce e Custom Dim]
        G --> H[GA4 Explorations]
    end

    subgraph M4[Modulo 4: sGTM BigQuery e DataOps]
        I[GTM Server-Side Stape] --> J[(BigQuery Bronze)]
        J --> K[(BigQuery Silver PySpark)]
        K --> L[(BigQuery Gold RFM)]
        M[GitHub Actions OIDC] -.-> J
        M -.-> K
        M -.-> L
        L --> N{Circuit Breaker QA}
        N -->|Falha| O[Alerta SMTP]
        N -->|Aprovado| P[Looker Studio JR DATA]
    end

    M1 --> M2 --> M3 --> M4
```
---

## 2. Jornada Completa por Módulo (Dias 01 a 60)

### Módulo 1 — Fundamentos da Coleta e Governança GTM (Dias 01 a 14)
**Diretório:** [`Modulo_1_Fundamentos_GTM`](./Modulo_1_Fundamentos_GTM)

Base arquitetural do rastreamento *Client-Side* e disciplina de engenharia antes de subir código para produção:
* **Arquitetura & Planejamento:** Inspeção de tráfego HTTP (`Fetch/XHR`) via DevTools, criação de Dicionário de Dados (**SDR**) de E-commerce e deploy de laboratório real no **GitHub Pages** com HTTPS.
* **Coleta Resiliente:** Configuração da tag base do GA4 (`Initialization`), variáveis constantes (*Single Source of Truth*), engenharia reversa de HTML para migrar cliques frágeis por texto para **`Click ID`** e rastreamento de leitura real via *Element Visibility* (50% no rodapé).
* **Formulários AJAX:** Solução baseada em monitoramento de alterações do DOM (`Element Visibility`) para zerar falsos positivos em envios assíncronos.
* **Governança & Disaster Recovery:** Debugging de *Tags Not Fired*, padronização da **Tríade do GTM** (`v1.2`) e simulação real de incidente com procedimento de **Rollback** (`v1.1` `v1.0`).

---

### Módulo 2 — Motor de Tracking, Data Layer e Lógica Avançada (Dias 15 a 28)
**Diretório:** [`Modulo_2_Motor_Tracking_DataLayer`](./Modulo_2_Motor_Tracking_DataLayer)

Transição definitiva da raspagem visual (CSS) para a **Camada de Dados (`dataLayer`)** e programação aplicada no GTM:
* **Data Layer & Dot Notation:** Consumo de eventos de sistema (`lead_gerado`, `add_to_cart`) via `dataLayer.push()` e extração de arrays aninhados de e-commerce (`ecommerce.items.0.price`).
* **Lógica Escalável:** Acionadores dinâmicos com **Expressões Regulares (RegEx)**, diagnóstico de `URL Encoding` (`%2F`) e erro `404`, além de **Lookup Tables** para roteamento dinâmico de Pixel do Meta Ads com fallback de segurança.
* **Persistência & Tratamento de Dados:** Script JavaScript (IIFE) para gravação de **1st Party Cookies** identificando retenção (usuário novo vs. retornante), leitura nativa via variável de cookie, implementação do **Facebook Pixel via Template da Stape** e limpeza de strings (`toLowerCase()`) via **Custom JS** no `DOM Ready`.

---

### Módulo 3 — E-commerce GA4, Consent Mode v2 e Visualização (Dias 29 a 37)
**Diretório:** [`Modulo_3_Ecommerce_ConsentMode`](./Modulo_3_Ecommerce_ConsentMode)

Estruturação de dados transacionais de receita, conformidade jurídica com a LGPD e geração de inteligência de negócios:
* **E-commerce Padrão GA4:** Instrumentação completa do funil (`view_item` `purchase`) utilizando leitura nativa do objeto `ecommerce` no Data Layer para alimentar métricas de Receita, ROI e ROAS.
* **Enriquecimento com Dimensões Personalizadas:** Injeção de contexto de negócio (`plano_cliente`) na tag base do GA4, registro de definição personalizada e cruzamento em **Explorações** para análises de CAC, retenção e audiências.
* **Privacidade (Consent Mode v2):** Implementação do **Advanced Consent Mode** com script `Default Denied` injetado no `<head>` antes do GTM, bloqueando gravação de cookies sem consentimento e preservando a modelagem comportamental via pings anônimos.
* **Análise Comportamental & BI:** Construção de relatórios de *Segment Overlap*, *Funnel Exploration* (identificando 50% de *drop-off* entre leitura e scroll), *Path Exploration* e entrega do primeiro **Dashboard Executivo no Looker Studio**.

---

### Módulo 4 — Server-Side, BigQuery Medallion, PySpark, DataOps e Auditoria E2E (Dias 38 a 59)
**Diretórios:** [`Modulo_4_Engenharia_Analytics_BQ`](./Modulo_4_Engenharia_Analytics_BQ) | [`databricks`](./databricks) | [`.github/workflows`](./.github/workflows)

Evolução para infraestrutura *Server-Side*, processamento em nuvem e Big Data, modelagem analítica e automação confiável:
* **Server-Side Tracking (sGTM / Stape):** Provisionamento de contêiner servidor na Stape, roteamento via `/g/collect` e `server_container_url`, homologação da **Meta Conversions API**, omissão de PII (`ip_override` e `client_ip_address`) e correção de geolocalização via `X-Forwarded-For` (`POST - 204`).
* **BigQuery Sandbox & Arquitetura Medallion:** Exportação diária do GA4 (`analytics_538183128`) para o projeto `portifolio-martech`, ingestão na **Bronze** com metadados (`_ingestion_timestamp`, `_source_file`) e particionamento por `_ingestion_date` (`WRITE_TRUNCATE`), higienização na **Silver** (`UNNEST` via *Scalar Subqueries*, `COALESCE` em campos polimórficos e preservação de `NULL` para eventos órfãos) e **Gold** em *Full Refresh* (`WRITE_TRUNCATE` / `CREATE OR REPLACE TABLE`) para evitar perda de *late-arriving data*.
* **Big Data com PySpark & Databricks:** Reprodução da camada Silver em cluster distribuído via **Unity Catalog** (`/Volumes/...`), **PySpark** (`F.to_date`, `F.upper`, `.fillna()`) e gravação em **Delta Lake** com *Lazy Evaluation* (`.explain()`).
* **Modelagem Dimensional, RFM, Lead Scoring & Camada Semântica:** Construção de **Star Schema** (`fato_eventos_marketing`, `dim_data`, `dim_pais`), matriz **RFM** (`Recência`, `Frequência`, `LTV`), **Martech Engagement Score** (pontuação de `page_view` a `purchase` e classificação `4 - Cliente VIP` a `1 - Frio`) e **View Semântica** (`vw_martech_customer_360`).
* **DataOps, CI/CD, GitOps, FinOps & Auditoria E2E:** Orquestração via **GitHub Actions** (`CRON` e `push`), autenticação *keyless* com **Workload Identity Federation (OIDC)**, *Circuit Breaker* multi-erro (`dia49_validacao_gold.py`), tabela de auditoria `pipeline_execucoes`, alertas via SMTP/Gmail, prática **GitOps** (SQL externo lido por Python), trava **FinOps** (`maximum_bytes_billed` de 50 MB) e validação completa dos **8 pontos** no **Dia 59**.

---

## 3. Resumo de FinOps (Arquitetura Custo R$ 0,00)

Todo o ecossistema foi arquitetado sob princípios de **FinOps** para rodar em nível de produção com custo zero em nuvem, priorizando camadas gratuitas (*Free Tier*), travas programáticas e consultas otimizadas:

| Componente | Serviço Utilizado | Estratégia FinOps Aplicada | Custo Mensal |
| :--- | :--- | :--- | :---: |
| **Hospedagem Web** | GitHub Pages | Site estático leve para laboratório de tracking (`jessicarocha-dados.github.io`). | **R$ 0,00** |
| **Tag Management** | GTM Web + sGTM (Stape Free) | Roteamento otimizado e filtro por rota `/g/collect` ignorando requisições fora do escopo (ex.: `/favicon.ico`). | **R$ 0,00** |
| **Data Warehouse** | Google BigQuery (Sandbox) | Seleção explícita de colunas, filtro por `_TABLE_SUFFIX`, *Scalar Subqueries* (sem `CROSS JOIN UNNEST` multiplicador) e `maximum_bytes_billed` de 50 MB. | **R$ 0,00** |
| **Big Data / Processamento** | Databricks (Free Edition) | Processamento distribuído em PySpark com *Lazy Evaluation* e armazenamento em Delta Lake via Unity Catalog. | **R$ 0,00** |
| **Orquestração & CI/CD** | GitHub Actions | Workflows enxutos executados em segundos/minutos, dentro do limite gratuito de automação. | **R$ 0,00** |
| **Visualização (BI)** | Looker Studio | Conexão direta às Views semânticas e tabelas agregadas da camada Gold, reduzindo processamento na leitura. | **R$ 0,00** |

---

## 4. Dicionário de Soluções de Engenharia 

Registro das decisões técnicas e incidentes reais diagnosticados e resolvidos ao longo dos 4 módulos:

| Módulo | Desafio / Incidente | Causa Raiz | Solução de Engenharia Implementada |
| :---: | :--- | :--- | :--- |
| **M1** | **Falsos positivos em formulários AJAX** | Cliques no botão de envio disparam mesmo quando há erro de validação e a página não recarrega. | Acionador de **Visibilidade de Elemento** monitorando mutações no DOM até a renderização de `#mensagem-sucesso`. |
| **M1 / M2** | **Quebra silenciosa de tracking por mudança de layout** | Rastreamento dependente de textos visuais (`Click Text`) ou classes CSS falha em testes A/B ou redesigns. | Refatoração para **`Click ID`** e migração para **`dataLayer.push()`** com extração aninhada via *Dot Notation*. |
| **M2** | **Falha de RegEx por URL Encoding e Erro 404** | Páginas 404 do servidor não carregam o snippet do GTM, e parâmetros de busca codificam `/` em `%2F`. | Validação de injeção física do contêiner, regras RegEx insensíveis a caso e roteamento via **Lookup Tables** com fallback. |
| **M3** | **Conformidade LGPD sem perder visão de conversão** | Bloquear tags por completo zera métricas de campanha; gravar cookies sem aceite viola a LGPD. | **Advanced Consent Mode v2** com script `Default Denied` antes do GTM, operando via pings anônimos até o aceite na CMP. |
| **M4** | **Geolocalização distorcida no Server-Side** | Hits processados no servidor assumiam o IP do datacenter em nuvem (EUA) em vez da origem do cliente. | Extração do cabeçalho `X-Forwarded-For` no sGTM com `ip_override` (`POST - 204`) e omissão de PII via Transformações. |
| **M4** | **Bloqueio de DML (`403`) e perda de dados tardios** | O BigQuery Sandbox bloqueia `MERGE`/DML, e filtros estritos de data ignoravam *late-arriving data*. | Uso de decoradores de partição (`$YYYYMMDD` + `WRITE_TRUNCATE`) nas camadas incrementais e *Full Refresh* na Gold. |
| **M4** | **Risco de vazamento de chaves JSON e falhas de CI/CD** | Chaves estáticas em secrets exigem rotação manual, `echo` quebra aspas do JSON e divergências (`portfolio` vs `portifolio` ou `.sql` ausente) geram erro `403`/`FileNotFoundError`. | Migração para **Workload Identity Federation (OIDC)**, `cat << 'EOF'` no YAML, padronização do projeto `portifolio-martech`, `GitOps` e `maximum_bytes_billed` (50 MB). |
| **M4** | **Bloqueio do Circuit Breaker (`qa_duplicidade_disparo`)** | A regra varria todo o histórico acumulado desde `20260901`, somando ruídos antigos aos testes de QA (`valor=13 > 10`). | Refatoração do `dia49_validacao_gold.py` para **janela móvel de 48 horas** (`DATE_SUB(CURRENT_DATE(), INTERVAL 2 DAY)`), isolando anomalias recentes. |

---

## 5. Auditoria
A validação completa da **Jornada de 1 Dado** (8 pontos de verificação: do `dataLayer.push` no navegador ao salto de métricas no Looker Studio, passando pelo bloqueio e aprovação do *Circuit Breaker*) está documentada com evidências visuais e queries SQL em:

* **[Documentação Completa da Auditoria E2E (Dia 59)](./Modulo_4_Engenharia_Analytics_BQ/README.md)**

---

**Autora:** Jéssica Rocha — Data Science, Marketing Analytics & Martech Engineering
