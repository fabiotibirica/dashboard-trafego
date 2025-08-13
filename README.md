# Dashboard de Tráfego Pago — Next.js + Tailwind (Vercel Ready)

**Inclui:**
- Paleta única **azul** (consistência visual)
- Filtros de período: data inicial/final + atalhos **30d/90d/YTD**
- KPIs: Investimento, Impressões, Cliques, **Leads**, CPC, CPM, CTR, **CPL**, (Receita/ROAS se houver)
- **Segmentação por Plataforma** (tabela e gráfico)
- **Funil**: Impressões → Cliques → Leads
- **Export PNG** (gráficos) e **CSV** (tabelas)
- Formatação pt-BR (R$, separadores, %)

## Rodar localmente
```bash
npm install
npm run dev
# http://localhost:3000
```

## Deploy na Vercel
1. Faça login em https://vercel.com/.
2. Suba os arquivos para um repositório no **GitHub**.
3. Import no Vercel → Framework **Next.js** (detecção automática).
4. Deploy com as configs padrão.

## Planilha
Cabeçalhos sugeridos (ajustáveis via mapeamento automático):  
`Nome`, `Status`, `Plataforma`, `Início`, `Fim`, `Identificador`, `Gastos Totais (R$)`, `Custo por Resultado (R$)`, `Impressões`, `CPM (R$)`, `Alcance`, `Cliques Totais`, `CTR`, `CTC (R$)`, `Leads`, `Receita`.

> **Dica**: Se não houver `Leads`, o dashboard estima resultados via `Custo por Resultado (R$)` (Gasto ÷ CPR).
