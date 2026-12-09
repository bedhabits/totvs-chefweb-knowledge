# Releases e Novidades (evolução do produto)

Consolidado a partir dos posts "Novidades" (produtos.totvs.com) e dos
release notes do TDN (espaço TChef). Última revisão: **setembro/2026**.

## Como a TOTVS publica as novidades da Linha Chef

- **TDN — "Novidades do Release TOTVS Food Services (Linha Chef) Retaguarda"**:
  fonte principal e mais completa; releases agrupados por **Expedição**
  (há páginas "Expedição 2025" e "Expedição 2026 Food Retaguarda").
- **produtos.totvs.com** — série de posts "Novidades do TOTVS Food Service –
  Linha Chef": publicação esporádica (2–3 posts/ano); o último post
  identificado é de **novembro/2024** — depois disso as novidades
  concentram-se no TDN.

### Esquema de versões da retaguarda (Chef Web)

- Linha antiga: `CW 2.xx.00` (ex.: 2.36.00, 2.43.00, 2.49.00).
- Linha atual: **`CW 3.AAMM.NNNN`** — o número embute ano e mês:
  `3.2310.0001` = out/2023, `3.2407.0001` = jul/2024,
  `3.2410.0002` = out/2024.
- Releases marcados como **Inovação** (novas funcionalidades) ou
  **Manutenção** (correções).
- Linha mais recente observada no ambiente do Virtuoso: **`CW 4.AAMM.NNNN`**,
  mesmo padrão ano/mês — `4.2605.0002` (mai/2026, verificada em 12/08/2026) e
  `4.2609.0007` (set/2026, vista no rodapé da tela em 31/10/2026). O conteúdo
  dos releases 4.x **não foi levantado** no TDN: confirmar lá antes de afirmar
  novidades dessa linha.
- Rastreabilidade no TDN: documentos técnicos ("DT") com prefixo
  **DVARHAN-** (antigos) e **DFOODCHEF-** (a partir do ciclo 3.23xx/3.24xx).
- PDV tem versionamento próprio (ex.: 2.28.03 introduziu as APIs Mobile/
  Pagamento/Finaliza Venda; integrações citam mínimos como 2.28.09 e
  2.28.11).

## 2023

### Janeiro/2023
- Envio do cupom fiscal por e-mail ao cliente no modelo **SAT** (SP e CE).
- iFood: descrição de **descontos e taxas adicionais** no cupom; tratamento
  de **motivos de cancelamento** no padrão da plataforma.
- Contingência fiscal (CE): roteamento para **impressora SAT** em falha de
  emissão da NFC-e, sem parar as vendas.
- **SiTef multi-IP**: mais de um IP no servidor TEF para failover.
- Configuração da apresentação das **formas de pagamento** na tela de
  recebimento.

### Agosto/2023
- **PDV com duas telas** (tela do cliente com totais/subtotais no checkout).
- Relatório de Movimentação Financeira com visão por **data de depósito**
  (facilita conciliação).
- **API de consulta ao cadastro de produtos** para integração com sistemas
  externos (validações fiscais/contábeis).
- Homologação de impressoras via **spooler do Windows** com protocolo
  **ESC-POS**.
- Atualização de **código de benefício fiscal (GO)**.
- Novo **guia de usuário** do módulo de Retaguarda.

### Outubro/2023
- Release **Inovação CW 3.2310.0001** — estreia da linha 3.x da retaguarda.
  Entre os temas do ciclo: **conciliação bancária via importação de OFX**.

## 2024

### Março/2024
- Integração com **Anota Aí** (iFood) — novo canal de pedidos.
- Integração com **Entrega Fácil** (logística iFood).
- Múltiplas lojas na plataforma de delivery com o **mesmo CNPJ**.

### Julho/2024
- Release **Manutenção CW 3.2407.0001** (correções — inclui ajustes na
  importação de OFX).

### Outubro–Novembro/2024
- Release **Manutenção CW 3.2410.0002**.
- Entrada de mercadorias com **data de validade, lote e data de
  fabricação**.
- Novo **Relatório de Controle de Vencimento de Produtos** (itens próximos
  do vencimento).
- iFood 4.0: agendamento de entrega, código de coleta na conferência,
  autenticação via plataforma.

## 2025–2026

- **Correção importante**: a revisão anterior desta página afirmava que a
  série mensal de "Novidades" em produtos.totvs.com havia sido descontinuada
  após nov/2024. Isso estava **errado** — a série voltou a aparecer, com post
  confirmado para **outubro/2026**. Não achamos (ainda) posts de nov/dez de
  2026 nem de todo o intervalo dez/2024–set/2026; provável lacuna de
  indexação de busca, não ausência real de conteúdo.
- O produto segue ativo com releases também publicados nas páginas de
  **Expedição 2025** e **Expedição 2026 Food Retaguarda** no TDN.
- **SPED Contribuições leiaute 019** obrigatório desde jan/2025.

### Outubro/2026 — Reforma Tributária e novo emissor fiscal
- **Food Service – Linha Chef integrado ao TOTVS Emissão e Custódia**, novo
  emissor fiscal da TOTVS — anunciado como parte da adequação do produto à
  **Reforma Tributária (IBS/CBS)**. A integração promete emissão mais rápida
  de cupom e publica os XMLs em um portal online; cupom pode ser impresso ou
  enviado por e-mail ao cliente.
- **Replicação de cadastros e regras fiscais pelo Administrador de
  Franquias**: a matriz passa a replicar dados de cadastro e regras fiscais
  para as lojas franqueadas por essa ferramenta (antes a replicação cobria
  produtos/preços; agora inclui regra fiscal).
- **Bloqueio de edição em pagamentos já compensados** (trava de integridade
  financeira).
- **Recebimento antecipado na comanda eletrônica**.
- Redesenho da impressão de pedidos e contas (comandas/cupons).
- Configuração de IBS/CBS (referência geral do grupo Emissão e Custódia,
  não confirmada como idêntica na tela da Linha Chef): **IBS Estadual 0,1%**,
  **CBS 0,9%**; campo **IBS Municipal não deve ser preenchido em 2026**.
  Confirmar na tela real do seu ambiente antes de aplicar.

- **Reforma Tributária (IBS/CBS) — visão geral**: 2026 é ano de transição —
  NF-e/NFC-e ganham campos de IBS/CBS/Imposto Seletivo (NT 2025.002). Boa
  parte da documentação encontrada é dos produtos de backoffice TOTVS
  (Protheus/Datasul); o tratamento específico na Linha Chef passou a ter
  fonte própria (Emissão e Custódia, acima), mas os detalhes de tela/regra
  **ainda devem ser confirmados no TDN/suporte** antes de qualquer
  planejamento fiscal.
- Correções recentes documentadas no TDN incluem, por exemplo, recebimento
  via **PIX com QR Code** no PDV (DFOODCHEF-1195).
- **Linha de versão observada em campo (ainda não documentada no TDN)**:
  ver nota sobre `CW 4.AAMM.NNNN` acima — se corresponder ao mesmo esquema
  da linha 3.x, `4.2605` = mai/2026 e `4.2609` = set/2026.

## ⚠️ Não confundir: "TOTVS Food Service" (sem "Linha Chef")

Existe um produto distinto chamado apenas **TOTVS Food Service**, com série
de novidades própria, que foi **descontinuado em 01/01/2026** (uso permitido
até 31/12/2025). Isso **não** afeta o TOTVS Food Service **– Linha Chef**
(Chef Web/Chef PDV), que continua ativo. Fonte: Central de Atendimento,
artigo "Descontinuação do TOTVS Food Service".

## Manutenção desta página

1. Consultar o TDN (Novidades do Release Retaguarda → Expedição do ano) e
   https://produtos.totvs.com/food-service-linha-chef/ (a série mensal
   voltou a publicar, pelo menos até out/2026 — não assumir que parou).
2. Registrar aqui: versão, data, tipo (inovação/manutenção) e destaques.
3. Adicionar novas fontes em `docs/99-fontes.md`.

> **Nota de confiabilidade**: os itens de 2023–2024 vêm dos posts oficiais;
> o mapa de versões vem dos títulos das páginas do TDN. Detalhes internos de
> cada release (lista completa de correções) devem ser confirmados na página
> do release no TDN.
