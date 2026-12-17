# Avaliação diária do checklist · ZR3

Dashboard da nota diária de utilização do Cheki por setor (Obras, Projetos, Comercial e Demais setores), com média dos últimos 30 dias e pontuação por utilização do sistema.

**Página:** https://projetoszr3.github.io/zr3-dashboard-avaliacao-checklist/

## Regras
- Nota de cada indicador por faixa: até 10% das demandas fora do critério = 10; até 20% = 8; até 30% = 6; até 40% = 4; até 50% = 2; acima = 0.
- Indicadores: vencidas +7 dias, sem planejamento +7 dias, chamados sem triagem +7 dias, replanejadas mais de 3 vezes, sem login +7 dias e, só em Obras, documentos pendentes +7 dias.
- Nota individual do setor = média dos indicadores. Nota do setor = 75% da individual + 25% da individual de Demais setores.
- Nota global = média de Obras, Projetos e Comercial (25% de peso real para cada um dos 4 setores).
- Pontuação mensal = 2/3 × (média dos últimos 30 dias ÷ 10) para Obras, Projetos e Comercial; total máximo 2,00. Demais setores não pontua.

## Dados
Página estática (`index.html`, arquivo único) com os dados reconstruídos do Cheki desde 01/07/2026. A data da extração aparece no topo da página. Para atualizar, substituir o `index.html` por uma nova versão gerada.
