# Controle financeiro de projetos e sistemas

Planilhas substituídas por tabelas alimentadas pelas próprias requisições.

**Situação:** Projetos em produção · **Área:** Automação de processos

![Protótipo](tela.png)

## Problema
O acompanhamento de pagamentos era feito em planilhas fora do ServiceNow.

## Solução
- Registro criado quando lançamento de nota e pedido de compra terminam com sucesso
- Regra de entrada por centro de custo
- Campos de referência, anexos e importação do histórico
- Perfil de acesso dedicado com ACLs

## Como funciona
```mermaid
flowchart LR
  N[Lançamento de nota] --> R{Centro de custo?}
  P[Pedido de compra] --> R
  R -- projetos --> T[(Financeiro de Projetos)]
  R -- sistemas --> S[(Financeiro de Sistemas)]
```

## Tecnologias
Tabelas customizadas · Automação a partir das requisições · ACLs · Importação de dados

## Neste repositório
- `prototipo.html`: protótipo navegável no navegador (baixe e abra)

> Projeto desenvolvido na Agro Amazônia. Telas recriadas para portfólio no padrão visual do ConectAA, com dados fictícios; trechos de código, quando há, foram reescritos e resumidos e não são o código de produção.
