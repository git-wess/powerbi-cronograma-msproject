# Dashboard Cronograma MS Project — Planejamento e Controle de Obra (fictício)

Projeto Power BI (PBIP) com um cronograma fictício no padrão do MS Project,
montado a partir dos insights que mais pedem para a função de Analista de
Planejamento — como na pergunta da ManpowerGroup (30/12/2026): elaboração e
gestão de cronogramas no MS Project, acompanhamento físico-financeiro, análise
de riscos, caminho crítico e replanejamento.

> **Dados 100% fictícios**, criados para estudo e portfólio. Nenhum dado real
> de empresa, obra ou cliente. Status date: **30/12/2026**.

## A obra fictícia

Complexo logístico/industrial de R$ 75,9 milhões, jul/2026 a dez/2027,
17 tarefas em 6 fases (Mobilização, Infraestrutura, Estrutura, Instalações,
Acabamento, Entrega), com baseline, datas reais/previstas, predecessoras,
marcos, caminho crítico, folgas e custo por tarefa.

## Insights que o dashboard responde

1. **A obra está no prazo?** SPI, desvio por tarefa, atraso da entrega.
2. **Está no custo?** CPI, EAC (estimativa no término), VAC.
3. **Físico x financeiro:** curva S (PV x EV x AC acumulado por mês) e
   % físico x % gasto do orçamento.
4. **Caminho crítico:** quais tarefas mandam na data final, folga total das
   demais, críticas atrasadas (risco direto na entrega).
5. **Replanejamento:** baseline x previsto por tarefa (desvio em dias),
   marcos e próxima entrega.
6. **Riscos:** matriz probabilidade x impacto, riscos abertos por categoria,
   plano de resposta e tarefa afetada.

## Números na status date (30/12/2026)

| Indicador | Valor |
|---|---|
| BAC (orçamento total) | R$ 75,92 mi |
| PV (planejado) | R$ 19,54 mi |
| EV (agregado) | R$ 18,40 mi |
| AC (custo real) | R$ 19,44 mi |
| SPI | 0,94 (atrasado) |
| CPI | 0,95 (acima do custo) |
| Avanço físico | 24,2% |
| Entrega | baseline 31/12/2027 → prevista +15 dias |
| Tarefas críticas | 10 de 17 |

Leitura: obra levemente atrasada e gastando acima do agregado — o combo
clássico que pede replanejamento de frentes e revisão de custos antes que o
desvio vire tendência.

## Estrutura

```
powerbi-cronograma-msproject/
├── data/
│   ├── cronograma.csv   # 17 tarefas: baseline, real, previsto, %, custo, EVM, crítica, folga
│   ├── curva_s.csv      # PV/EV/AC acumulado por mês
│   └── riscos.csv       # 8 riscos: probabilidade, impacto, resposta, status
└── powerbi/
    ├── CronogramaMSProject.pbip
    ├── CronogramaMSProject.SemanticModel/   # modelo TMDL (3 tabelas + relação riscos→cronograma)
    ├── CronogramaMSProject.Report/
    ├── medidas.dax                          # SPI, CPI, EAC, desvios, marcos, riscos
    └── instrucoes-powerbi.md                # páginas visuais documentadas p/ montar no Desktop
```

## Como abrir

1. Abra `powerbi/CronogramaMSProject.pbip` no Power BI Desktop.
2. Em Transformar dados > Gerenciar parâmetros, ajuste `CaminhoDados` para a
   pasta `data/` deste projeto.
3. Atualize e monte as páginas seguindo `powerbi/instrucoes-powerbi.md`.

As páginas visuais estão **documentadas** (não montadas) — o modelo, os dados
e as medidas DAX estão prontos.
