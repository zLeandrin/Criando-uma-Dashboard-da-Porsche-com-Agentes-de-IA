# Porsche Sales Intelligence — Dashboard Interativo

Dashboard analítico em **arquivo HTML único** (`index.html`), desenvolvido para responder três perguntas de negócio sobre vendas Porsche a partir de uma base sanitizada de **100 registros** (`sale_id` 6 a 105), pronto para publicação direta no **GitHub Pages**.

## Arquivos do Repositório

- `index.html` — Aplicação completa em arquivo único (HTML, CSS, JavaScript, gráficos via Chart.js 4 CDN e base JSON sanitizada embutida).
- `README.md` — Documentação do projeto, perguntas de negócio, decisões visuais, governança de dados e instruções de publicação.

## Perguntas de Negócio Respondidas

Cada pergunta conta com visualização interativa e um bloco **Leitura dos Dados**, cujo texto se recalcula automaticamente conforme os filtros ativos:

1. **Quais linhas e modelos Porsche impulsionam o faturamento e o ticket médio?**
   - Gráfico de barras horizontais por linha Porsche (`911`, `Taycan`, `Cayenne`, `Panamera`, `718`, `Macan`) com seletor para alternar entre **Receita Total**, **Ticket Médio** e **Volume (unidades)**, acompanhado do ranking **Top 5 Modelos no Recorte**.
2. **Quais métodos de pagamento concentram a receita e os maiores tickets médios?**
   - Gráfico combinado de barras (receita total no eixo esquerdo) e linha carmim (ticket médio no eixo direito), comparando os 9 métodos de pagamento (`Wire Transfer`, `Credit Card`, `Financing`, `Cash`, `Bank Transfer`, `Lease`, `ACH Payment`, `Crypto Payment` e `Debit Card`).
3. **Como a quilometragem e o ano do modelo influenciam o preço de venda?**
   - Gráfico de dispersão (scatter plot) relacionando quilometragem (milhas) e preço de venda (USD), colorido por linha Porsche, com tooltip detalhado, comparação entre faixas de uso (`≤ 5.000 mi` vs. `> 20.000 mi`) e cálculo dinâmico do coeficiente de correlação de Pearson ($r$).

## Indicadores de Topo e Filtros

**KPIs em tempo real:**
- Total de Vendas (contagem, participação na base, entregues e canceladas)
- Receita Total em USD (% sobre a receita total da base)
- Ticket Médio e Mediana
- Taxa de Entrega (% `Delivered` e pedidos em andamento)
- Quilometragem Média e contagem de veículos 0 mi (novos)

**Filtros combináveis:**
- Linha Porsche
- Modelo (lista dependente da linha selecionada)
- Cidade / UF
- Ano do Modelo (2020 a 2026)
- Ano da Venda (2024 a 2027 ou `Data Inválida`)
- Método de Pagamento
- Status de Entrega + atalho rápido **Ocultar canceladas**
- Busca rápida e ordenação por coluna na tabela exploratória

Quando uma combinação não retorna registros, a interface exibe estado vazio com botão para redefinir os filtros.

## Identidade Visual

- **Paleta (Stuttgart Slate & Carmine):**
  - Fundo: `#F6F5F2` (Chalk / Alabastro)
  - Cards: `#FFFFFF` com borda `#E4E2DC`
  - Cabeçalho: `#111317` (Carbon Black) com detalhe em `#C8102E` (Porsche Carmine Red)
  - Cores consistentes por linha: `911` (`#C8102E`), `Taycan` (`#1E5B70`), `Cayenne` (`#2C353F`), `Panamera` (`#B07D3B`), `718` (`#4B6B4F`) e `Macan` (`#7A828E`)
- **Tipografia:** `Space Grotesk` para títulos e indicadores de destaque; `Inter` para texto, filtros e tabelas, com `tabular-nums` para alinhamento numérico.

## Privacidade e Sanitização da Base

A base embutida em `index.html` contém **apenas colunas sanitizadas e atributos analíticos não sensíveis**:

- **Incluídos:** `id`, `date` (ISO ou `null` quando inválida), `model`, `line`, `year`, `price` (USD), `mileage` (milhas), `payment`, `city`, `state` e `status`.
- **Removidos:** nomes de clientes (`customer_name`), nomes de vendedores (`salesperson`) e todas as colunas brutas pré-sanitização.
- **Datas inválidas:** os 24 registros com datas impossíveis na origem (como 30 de fevereiro, mês 15 ou dia 40) foram preservados com `date: null` e sinalizados como **Data Inválida**, mantendo a exatidão dos totais financeiros e permitindo filtrá-los separadamente.

## Como Publicar no GitHub Pages

O repositório local já está estruturado na branch `main` com `index.html` e `README.md` na raiz. Para colocar no ar com link próprio:

1. Crie um repositório público no GitHub (ex.: `porsche-sales-dashboard`).
2. Conecte o remoto e envie os arquivos:
   ```bash
   git remote add origin https://github.com/SEU-USUARIO/porsche-sales-dashboard.git
   git push -u origin main
   ```
3. No GitHub, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`, e clique em **Save**.
5. Em alguns instantes a dashboard ficará disponível em:
   `https://SEU-USUARIO.github.io/porsche-sales-dashboard/`

## Execução Local

Como toda a lógica e a base sanitizada estão em `index.html`, basta abrir o arquivo diretamente em um navegador moderno (com acesso à internet para carregar as fontes Google e o Chart.js via CDN).
