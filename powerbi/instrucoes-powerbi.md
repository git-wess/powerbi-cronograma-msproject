# Páginas visuais — montar no Power BI Desktop

Modelo, dados e medidas prontos. Páginas abaixo estão documentadas para
montagem no Desktop (mesmo padrão dos demais projetos).

## Página 1 — Visão executiva (físico-financeiro)
- Cartões: BAC, % Avanço físico, SPI (prazo), CPI (custo), Atraso da entrega (dias), Próximo marco.
- Gráfico de linhas: curva_s[mes] x PV/EV/AC acumulado (curva S).
- Barras: % Físico da fase por cronograma[fase].
- Semáforo condicional nos cartões SPI/CPI: < 0,95 vermelho, 0,95–1,0 amarelo, ≥ 1,0 verde.

## Página 2 — Cronograma e caminho crítico
- Tabela/Gantt (visual Gantt da Microsoft): tarefa, inicio_baseline, fim_previsto,
  percentual_concluido, destaque caminho_critico = 1 em vermelho.
- Barras: desvio_prazo_dias por tarefa (ordenado desc), cor por caminho_critico.
- Cartões: Tarefas no caminho crítico, Críticas atrasadas, Maior desvio de prazo.
- Segmentadores: fase, responsavel, caminho_critico.

## Página 3 — Baseline x replanejado
- Tabela: wbs, tarefa, fim_baseline, fim_previsto, desvio_prazo_dias, folga_total_dias, marco.
- Barras divergentes: desvio por tarefa (negativo verde, positivo vermelho).
- Cartões: Entrega baseline, Entrega prevista, Marcos.

## Página 4 — Riscos
- Matriz: probabilidade (eixo) x impacto, contagem de riscos, cor por status.
- Tabela: risco, categoria, tarefa_afetada, plano_resposta, status.
- Cartões: Riscos abertos, Riscos altos abertos.
- Segmentador: categoria, status.
