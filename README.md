# Case — plataforma interna de chamados e inventário de TI

> Estudo de caso sanitizado: descreve problema, decisões e resultado de uma plataforma interna que construí e opero em ambiente corporativo. Sem código, dados, nomes ou telas da empresa.

## O problema

A operação de suporte atendia mais de **1.600 ativos de TI distribuídos em 12 municípios**, com chamados e inventário controlados de forma manual e dispersa. Sem visão consolidada, era difícil responder perguntas básicas:

- Quantos chamados estão abertos, por município e por status?
- Qual o SLA médio de atendimento?
- Onde está cada ativo e em que estado?

## A solução

Construí uma plataforma interna que centraliza chamados e inventário, integrada à planilha que a equipe já usava como fonte de dados — sem forçar migração de ferramenta no meio da operação.

```mermaid
flowchart LR
    E[Equipe de suporte<br/>12 municípios] --> P[Plataforma interna<br/>chamados + inventário]
    P <--> S[(Google Sheets<br/>fonte de dados)]
    P --> D[Dashboards<br/>SLA, volume, status]
    D --> G[Gestão]
```

## Decisões técnicas

- **Integrar com o que já existia:** a planilha virou a fonte de dados da plataforma, então a equipe não precisou reaprender o processo para ganhar visibilidade.
- **Dashboards orientados a decisão:** SLA, volume por período e status dos chamados — as três perguntas que a gestão fazia toda semana.
- **Desenvolvimento assistido por IA com revisão humana:** acelera a construção, mas arquitetura, segurança e validação continuam sendo responsabilidade de quem opera.
- **Iteração com o usuário real:** ajustes a partir do uso diário da equipe, não de especificação fechada.

## Resultado

- Visão única de chamados e ativos dos 12 municípios
- Acompanhamento de SLA e volume sem consolidação manual
- Base para priorizar atendimento e manutenção por dado, não por impressão

## O que esse case prova

Infraestrutura moderna não é só manter o serviço no ar: é construir a ferramenta que falta quando o processo manual vira gargalo. É esse perfil — operar e desenvolver — que aplico também nos projetos públicos deste GitHub:

- [Ping Monitor](https://github.com/francisco-wellington/ping-monitor-api-devops) — observabilidade com Prometheus e Grafana
- [GLPI com Docker](https://github.com/francisco-wellington/glpi-docker) — ITSM reproduzível em laboratório
- [Lab de IaC](https://github.com/francisco-wellington/lab1-iac) — AWS com Terraform

---

[Francisco Wellington](https://github.com/francisco-wellington) · [LinkedIn](https://www.linkedin.com/in/francisco-wellington/) — infraestrutura que desenvolve.
