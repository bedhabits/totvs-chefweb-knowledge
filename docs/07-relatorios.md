# Relatórios do TOTVS Chef Web — Catálogo

Catálogo consolidado dos relatórios numerados do Chef Web (retaguarda) e das
telas de consulta relacionadas. Os relatórios ficam no menu **Relatórios**
(ou Retaguarda > Relatório e Consultas), buscáveis por **código ou nome**.

> **Nota de confiabilidade**: nesta sessão o acesso direto a `tdn.totvs.com`,
> `produtos.totvs.com` e `centraldeatendimento.totvs.com` está bloqueado pela
> rede do ambiente (confirmado diversas vezes — `EGRESS_BLOCKED`/`ENOTFOUND`).
> Tudo abaixo vem de **resumos de busca** (WebSearch), não da leitura direta
> dos artigos. Vários artigos de origem têm anos (alguns ~6 anos), então
> nomes de tela/menu podem ter mudado em versões recentes (CW 3.x/4.x).
> Confirme no TDN/Central de Atendimento antes de basear uma decisão crítica
> nisso — ou, se você já está logado nesses sites no seu navegador local,
> pode colar aqui o conteúdo do artigo que eu confirmo e atualizo a fonte.

## Como localizar um relatório

- Menu **Relatórios** → buscar por **número** ou **nome**.
- Botão **Propriedades** (ou "Mostrar Campos"): customiza quais colunas
  aparecem e permite reorganizar; alguns relatórios usam isso para habilitar
  a **Curva ABC** sobre o resultado (visto nos relatórios 1, 27 e 31).
- Impressão/exportação: Excel, CSV, PDF, formato vertical ou horizontal
  (botão "Imprimir" nas propriedades do relatório).
- Rotina correlata: **"Gerar Relatório WISR"** (artigo específico no suporte,
  função não detalhada nas fontes consultadas — confirmar propósito no TDN).

## Catálogo de relatórios numerados (o que já é confirmado)

| Nº | Relatório | O que mostra |
|---|---|---|
| 1 | Venda de Produtos (Grupo, Subgrupo e Fornecedor) | Vendas com filtro por grupo/subgrupo/fornecedor/período/loja/caixa; suporta **Curva ABC** via Propriedades |
| 2 | Comissões de Atendente | Atendente, código, data, loja, serviços, valor esperado x realizado, % de comissão e gorjeta (usa a mesma base de "Caixas Conciliados") |
| 3 | Faturamento por Tipo de Pagamento | Receita por período e forma de pagamento (vendas líquidas); **requer conciliação de caixa do período** para os valores saírem corretos |
| 4 | Resumo de Movimento | Resumo do movimento (sem detalhe de conteúdo confirmado — a validar) |
| 9 | Produtos Cancelados | Itens cancelados no PDV (cancelamento total ou de item avulso) |
| 21 | Contas a Pagar | Relatório de contas a pagar, executado pelo menu Relatórios |
| 23 | Estoque de Produtos | Grupo, subgrupo, código, produto, quantidade, unidade, preço de venda/compra, mínimo e valor em estoque |
| 24 | Lista de Produtos | Lista de cadastro; opção de trazer só produtos de venda (padrão) ou todos os produtos cadastrados |
| 27 | Cortesias | Itens/consumos dados como cortesia; aceita Curva ABC via Propriedades |
| 31 | Descontos | Descontos concedidos; aceita Curva ABC via Propriedades |
| 35 | PIVOT — Análise de Vendas | Análise cruzada customizável (produto, categoria, período, operação) |
| 39 | Contas Canceladas | Contas/comandas canceladas (distinto do 9, que é por produto) |
| 48 | Giro de Mesas | Quantas vezes cada mesa foi usada no período e o faturamento gerado — **fonte: manual de usuário, sem artigo oficial "TC - CW" confirmado** |
| 49 | Faturamento por Período | Faturamento no período; mesma ressalva de conciliação de caixa do relatório 3; opção de exibir nº do caixa |
| 56 | Sugestão de Produção/Compra | Sugestão baseada na média semanal de vendas |
| 63 | Dashboard Vendas por Tipo de Operação | Pré-pago, pós-pago, encomenda, tablet na mesa, delivery |
| 65 | Cupons (ECF/PED/CNFM/NF-e/NFC-e/SAT) | Documentos fiscais emitidos em todos os modelos |
| 66 | Venda de Produtos por Data e Hora | Granularidade de data e hora da venda |
| 70 | DRE — Demonstrativo de Resultados | Filtro **"Produtos Compostos CMV"** (monta o DRE a partir do custo de insumos do grupo CMV) e **"Incluir Percentual"** (cada despesa como % da receita do período) |
| 87 | Registro Analítico de Movimento Diário | Data, tributo, CFOP, CST/CSOSN, alíquota, valor total, base de cálculo e valor de ICMS/ISS; customizável via "Mostrar Campos" |
| 131 | Auditoria de Estoque | Compara vendas com a diferença entrada − saída |
| 144 | Caixas Conciliados | Status de conciliação dos caixas |
| 175 | Vendas Diárias de Produtos | Movimento diário por produto, com coluna de ticket médio |

### Gaps conhecidos (não documentados ainda)
Faixas inteiras do índice não foram varridas (ex.: 5–8, 10–20, 22, 25–26,
28–30, 32–34, 36–38, 40–47, 50–55, 57–62, 64, 67–69, 71–86, 88–130,
132–143). Se precisar de um relatório específico fora da tabela acima, peça
e eu busco o número/nome pontualmente.

## Consulta por mesa/comanda específica (não é um relatório numerado)

Pergunta recorrente: "qual o valor da mesa/comanda X no dia Y?"

- **Caminho confirmado**: no **PDV (Touch Screen)**, função **"Visualiza
  Cupons"** — permite buscar por **número do caixa, número do cupom, número
  da mesa ou CPF/CNPJ do cliente**. É a única busca direta por número de
  mesa encontrada nas fontes consultadas.
- **Caminho a testar**: Relatório 1 ou 87, usando "Mostrar Campos" para
  tentar incluir uma coluna de mesa/comanda e filtrar pela data — não
  confirmado se esses relatórios expõem esse campo.
- **Evidência de que o dado existe no sistema**: a API interna tem um campo
  **`NumeroMesa`** nos pedidos e um endpoint citado como **"Consultar
  Movimentação Mesa"** — confirma que a informação é rastreada, mesmo sem
  uma tela de retaguarda confirmada para consultá-la diretamente.
- **Se nenhum dos caminhos acima resolver**: abrir chamado na TOTVS
  perguntando especificamente se existe relatório de retaguarda com filtro
  por número de mesa/comanda e data.

## APIs relacionadas a vendas/fechamento

- **`CapaVenda/ListPorNumeroFechamento`** (`POST /Chefwebapi/api/CapaVenda/ListPorNumeroFechamento`):
  retorna as vendas de um fechamento de caixa específico (loja + número do
  fechamento + número do caixa), incluindo valor total líquido e formas de
  pagamento. Não filtra por data diretamente — precisa do número do
  fechamento.
- **`CapaVenda/ListPorDataIntegracaoChefweb`**: já documentada em
  `docs/04-integracoes-e-apis.md` — janela máxima de 1 dia.
- **`FechamentoCaixa/ObterFechamentoCaixa`**: já documentada em
  `docs/04-integracoes-e-apis.md` — janela máxima de 30 dias.

## Fontes

Ver `docs/99-fontes.md`, seção "Relatórios numerados (Central de
Atendimento)".
