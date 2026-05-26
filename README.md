# Fluminense Sports Store - Dashboard Executivo (Power BI)

> Projeto baseado em um pedido real de análise. Para preservar a confidencialidade da empresa, todos os dados foram substituídos por dados fictícios de uma loja esportiva fictícia do Fluminense FC.

---

## Contexto

Uma empresa de varejo esportivo investia fortemente em promoções, mas não tinha clareza sobre:

- Quais promoções realmente funcionavam
- Quais produtos traziam mais resultado
- Se os descontos estavam impactando positivamente a receita

O objetivo foi estruturar um dashboard executivo completo para responder essas perguntas com dados.

---

## Estrutura do Dashboard

O relatório é composto por 4 páginas temáticas + páginas de drill-through e tooltips customizados:

| Página | Conteúdo |
|---|---|
| **Relatório de Vendas** | Evolução mensal, KPIs gerais, top produtos e ranking de vendedores |
| **Relatório de Promoções** | Margem por faixa de desconto, impacto na receita e volume vendido |
| **Relatório de Clientes** | Segmentação RFM com receita por segmento |
| **Relatório de Vendedores** | Meta, % atingimento, ticket médio e margem por nível |

---

## Modelagem de Dados

Esquema estrela com separação clara entre tabelas fato e dimensões:

```
fVendas (fato)
├── dProdutos
├── dClientes
├── dVendedores
├── dEstados
├── dUsuarios
├── Calendario
├── Metas
└── MetaMensal
```

---

## Medidas DAX

### Métricas principais
```dax
Vendas Brutas = SUMX(fVendas, fVendas[Qtd] * fVendas[Preco Unitario])

Custo Total = SUMX(fVendas, fVendas[Qtd] * fVendas[Custo Unitario])

Vendas Líquidas = [Vendas Brutas] - [Valor Total Desconto]

Quantidade Vendida = SUM(fVendas[Qtd])
```

### Descontos
```dax
Valor Total Desconto = SUMX(fVendas, fVendas[Qtd] * fVendas[Desconto Unitario])

% Desconto sobre Vendas Brutas = DIVIDE([Valor Total Desconto], [Vendas Brutas])
```

### Análise temporal
```dax
Vendas Brutas LY = CALCULATE([Vendas Brutas], SAMEPERIODLASTYEAR(Calendario[Data]))

% Crescimento vs LY = DIVIDE([Vendas Brutas] - [Vendas Brutas LY], [Vendas Brutas LY])
```

### Margem
```dax
Margem = [Vendas Líquidas] - [Custo Total]

% Margem = DIVIDE([Margem], [Vendas Líquidas])
```

### Participação
```dax
% Participação por Categoria = DIVIDE([Vendas Brutas], CALCULATE([Vendas Brutas], ALLSELECTED(dProdutos[Categoria])))

% Participação Total = DIVIDE([Vendas Brutas], CALCULATE([Vendas Brutas], ALL(fVendas)))
```

---

## Segurança (RLS)

RLS dinâmico implementado via tabela `dUsuarios`:

```dax
[Email] = USERPRINCIPALNAME()
```

Cada gerente regional acessa apenas os dados da sua região, sem necessidade de relatórios separados.

---

## Segmentação RFM

Clientes classificados em 5 perfis com base em Recência, Frequência e Valor Monetário:

| Segmento | Descrição |
|---|---|
| 🏆 Champion | Alta recência, frequência e valor |
| ⭐ Leal | Compra com frequência, bom valor |
| 🔵 Regular | Comportamento médio |
| 🟠 Hibernando | Sem compras recentes |
| ⚠️ Em Risco | Risco de churn |

---

## Insights

- Produtos com desconto alto têm margem ~10pp menor que os sem desconto e com volume de vendas 3x menor. As promoções de alto desconto não estavam funcionando.
- Clientes do segmento Regular respondem por quase 30% da receita total.
- A vendedora líder atingiu R$1,4Mi em vendas anuais.

---

## Stack

- Microsoft Excel (fonte de dados)
- Power BI Desktop
- DAX
- Modelagem dimensional (esquema estrela)
- Row-Level Security (RLS)

---

## Autora

**Mayara Almeida**  
[LinkedIn](https://www.linkedin.com/in/mayara-almeida)
