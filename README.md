# Fluminense Sports Store - Dashboard Comercial Power BI

Projeto de Business Intelligence desenvolvido em Power BI para análise de desempenho comercial de uma loja fictícia do Fluminense FC, cobrindo vendas, promoções, clientes e vendedores com modelagem dimensional, DAX avançado e Row Level Security.

---

## Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Arquitetura do Modelo de Dados](#arquitetura-do-modelo-de-dados)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Páginas do Dashboard](#páginas-do-dashboard)
- [Insights](#insights)
- [Medidas DAX](#medidas-dax)
- [Row Level Security (RLS)](#row-level-security-rls)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Como Usar](#como-usar)
- [Autor](#autor)

---

## Sobre o Projeto

Este projeto implementa um dashboard comercial completo para uma loja esportiva fictícia do Fluminense FC, simulando um ambiente real de varejo com dados de vendas, metas, promoções e segmentação de clientes.

O objetivo é demonstrar boas práticas em engenharia analítica com Power BI, incluindo:

- Modelagem dimensional em **esquema estrela (Star Schema)**
- Medidas DAX com inteligência de tempo, ranking e segmentação RFM
- Controle de acesso a dados por perfil via **Row Level Security**
- Visualizações interativas com **tooltips customizados**
- Análise de promoções com impacto real na margem

---

## Arquitetura do Modelo de Dados

```
                             ┌─────────────┐
                             │   Vendas    │  ← Tabela Fato principal
                             └──────┬──────┘
                                    │
       ┌──────────┬─────────────────┼──────────────────┬──────────┐
       │          │                 │                  │          │
       ▼          ▼                 ▼                  ▼          ▼
┌──────────┐ ┌─────────┐   ┌──────────────┐   ┌──────────┐ ┌──────────┐
│ Produtos │ │Clientes │   │  dVendedores │   │Calendario│ │ dEstados │
└──────────┘ └─────────┘   └──────┬───────┘   └──────────┘ └──────────┘
                                  │
                          ┌───────┴────────┐
                          │                │
                          ▼                ▼
                    ┌──────────┐    ┌────────────┐
                    │  Metas   │    │ MetaMensal │
                    └──────────┘    └────────────┘

┌────────────┐   ┌─────────┐
│  dUsuarios │   │ Medidas │  ← Tabelas auxiliares (sem relação direta)
│  (RLS) ←   │   │         │
└────────────┘   └─────────┘
```

**Tabelas do modelo:**

| Tabela | Tipo | Descrição |
|---|---|---|
| `Vendas` | Fato | 10.905 transações com produto, vendedor, cliente, data e desconto |
| `Produtos` | Dimensão | 15 produtos com categoria, preço, custo, margem e estoque |
| `Clientes` | Dimensão | 20 clientes com dados cadastrais e métricas RFM |
| `dVendedores` | Dimensão | 5 vendedores com meta anual, nível e time de atuação |
| `Calendario` | Dimensão | Tabela de datas gerada via `CALENDARAUTO()` |
| `dEstados` | Dimensão | 10 estados com nome e região (criada via `DATATABLE`) |
| `Metas` | Dimensão | Acompanhamento mensal de meta por vendedor (realizado, status, ranking) |
| `MetaMensal` | Dimensão | Meta mensal, realizado, faltou e número do mês por vendedor |
| `dUsuarios` | Segurança | 5 gerentes regionais por estado para controle de acesso via RLS |
| `Medidas` | Auxiliar | Tabela centralizada com todas as medidas DAX do projeto |
| `Dashboard` | Auxiliar | Resumo estático importado do Excel (sem relacionamento no modelo) |

---

## Tecnologias Utilizadas

- **Power BI Desktop** - Modelagem, DAX e publicação
- **DAX** - Medidas de negócio, KPIs e segmentação
- **Power Query (M)** - Transformação e limpeza dos dados
- **Excel (.xlsx)** - Fonte de dados fictícia estruturada
- **Row Level Security** - Controle de acesso por perfil de usuário

---

## Páginas do Dashboard

### 1. Relatório de Vendas
Visão geral do desempenho comercial da loja.

**KPIs exibidos:**
- Vendas Totais | Qtde de Pedidos | Ticket Médio | Itens Vendidos | Vendas Entregues

**Visuais:**
- Gráfico de linha: Venda por mês
- Gráfico de pizza: Vendas por categoria (Vestuário · Equipamentos · Acessórios)
- Tabela: Top 5 vendedores por receita
- Tabela: Produtos mais vendidos com quantidade de pedidos

---

### 2. Relatório de Promoções
Análise do impacto das faixas de desconto na margem bruta.

**KPIs exibidos:**
- Margem Geral | Valor Total de Desconto | Desconto % sobre Vendas Brutas

**Visuais:**
- Gráfico de barras: Margem % por faixa de desconto (Sem desconto / Baixo / Alto)
- Gráfico de barras: Quantidade vendida por faixa de desconto
- Gráfico de barras: Vendas líquidas por faixa de desconto
- Tabela detalhada: Vendas Brutas · Desconto · Margem R$ · Margem %

---

### 3. Relatório de Clientes
Segmentação RFM da base de clientes.

**Segmentos RFM:**

| Segmento | Critério |
|---|---|
| 🏆 Champion | Alta recência, frequência e monetário |
| ⭐ Leal | Frequência e monetário elevados |
| 🔄 Regular | Comportamento mediano |
| 💤 Hibernando | Sem compra recente |
| ⚠️ Em Risco | Queda acentuada no engajamento |

**Visuais:**
- Cards de contagem por segmento
- Tabela: Nome · Status · Recência · Frequência · Monetário
- Gráfico de barras horizontal: Receita por segmento de cliente

---

### 4. Relatório de Vendedores
Acompanhamento individual de performance vs. meta.

**KPIs exibidos:**
- Total Vendas | Meta Mensal | % Atingimento | Falta pra Meta | Ticket Médio

**Visuais:**
- Slicer de mês (lateral)
- Slicer de vendedor (com destaque por cor: atingiu / não atingiu a meta)
- Tabela: Meta Anual · Total Vendas · Nível · Margem Bruta % · Faixa Desconto
- **Tooltip interativo:** ao passar o mouse sobre um vendedor, exibe Ranking, Vendas Entregues, Status Meta e breakdown de Vendas por Categoria

---

### 5. Detalhe de Clientes *(página auxiliar com RLS)*
Página com visão detalhada por cliente, acessível apenas ao perfil autorizado via Row Level Security.

--- 
## Insights

O faturamento de R$ 6,31 Mi, 11 mil pedidos e ticket médio de R$ 578 parece positivo à primeira vista mas quando olhamos para a meta, o atingimento está em 77,93%, com um gap de R$ 83 mil que o faturamento bruto esconde.

A performance dos vendedores não está distribuída de forma uniforme. Tem vendedor batendo meta com folga e tem vendedor bem abaixo. Isso não é só questão de talento individual, é sinal.

A base de clientes "Regular" sustenta a receita, mas o volume significativo de clientes "Hibernando" e "Em Risco" acende um alerta: o custo de aquisição vai subir. Pode não ser agora, mas uma hora vai.

O insight de promoções foi o mais interessante. Campanhas com pouco ou nenhum desconto mantêm margem perto de 45%. Quando o desconto aumenta, as vendas crescem mas a margem cai para 35%. Existe um limite em que o desconto ajuda a vender sem prejudicar o lucro.

**Três pontos merecem atenção:**
- Identificar a estratégia dos vendedores de alta performance e replicar para o time
- Trabalhar a reativação dos clientes antes que eles parem de comprar
- Rever a política de descontos, buscando manter volume de vendas sem comprometer a margem

O papel do BI é entender o que os dados estão mostrando e transformá-los em decisão.

---

## Medidas DAX

### KPIs Principais

```dax
Vendas Brutas = SUMX(Vendas, Vendas[Qtd] * Vendas[Preço Unit (R$)])

Vendas Líquidas = SUMX(Vendas, Vendas[Qtd] * Vendas[Preço Unit (R$)] * (1 - Vendas[Desconto (%)]/100))

Quantidade Vendida = SUM(Vendas[Qtd])
```

### Custo e Margem

```dax
Custo Total = SUMX(Vendas, Vendas[Qtd] * RELATED(Produtos[Custo (R$)]))

Margem = [Vendas Líquidas] - [Custo Total]

% Margem = DIVIDE([Margem], [Vendas Líquidas])
```

### Descontos

```dax
Valor Total Desconto = [Vendas Brutas] - [Vendas Líquidas]

% Desconto sobre Vendas Brutas = DIVIDE([Valor Total Desconto], [Vendas Brutas])
```
### Metas e Atingimento

```dax
Meta Vendedor = 
DIVIDE(SUM(dVendedores[MetaAnual]), 12) * 
DISTINCTCOUNT(Vendas[Nome do Mês])

Atingimento da Meta % = DIVIDE([Vendas Brutas], [Meta Vendedor])

Falta para Meta = [Meta Vendedor] - [Vendas Brutas]
```

### Inteligência de Tempo

```dax
Vendas Mês Anterior = CALCULATE([Vendas Brutas], PREVIOUSMONTH(Calendario[Date]))

% Crescimento vs Mês Anterior = DIVIDE([Vendas Brutas] - [Vendas Mês Anterior], [Vendas Mês Anterior])

```

### Participação

```dax
% Participação por Categoria = 
DIVIDE([Vendas Brutas], CALCULATE([Vendas Brutas], ALLEXCEPT(Vendas, Vendas[Categoria])))

% Participação Total = DIVIDE([Vendas Brutas], CALCULATE([Vendas Brutas], ALL(Vendas)))
```

---

## Row Level Security (RLS)

O acesso aos dados é controlado por perfil via a tabela `dUsuarios`, sem necessidade de filtros manuais.

**Papel configurado:** `Gerente Regional`

**Regra DAX aplicada na tabela `dUsuarios`:**

```dax
[Email] = USERPRINCIPALNAME()
```

**Como funciona:**
1. Cada usuário é cadastrado na tabela `dUsuarios` com seu e-mail corporativo
2. Ao acessar o relatório, o Power BI filtra automaticamente os dados pelo e-mail do usuário logado
3. Cada gerente regional vê apenas os dados da sua região - sem acesso cruzado

**Como o filtro propaga:**

A `dUsuarios` contém o e-mail e o estado de cada gerente regional. O campo `Estado` cria a relação com as demais tabelas, restringindo os dados de `Vendas` ao estado do usuário logado.


---

## Estrutura do Projeto

```
Fluminense_SportsStore/
│
├── Dashboard.pbix                        # Arquivo principal do Power BI
├── Fluminense_SportsStore_dados.xlsx     # Base de dados fictícia
├── tema_fluzao.json                      # Tema customizado do dashboard
└── README.md                             # Documentação do projeto
```

---

## Como Usar

### Pré-requisitos

- [Power BI Desktop](https://powerbi.microsoft.com/pt-br/desktop/) instalado
- Microsoft Excel (para visualizar/editar os dados fonte)

### Passo 1: Clone o repositório

```bash
git clone https://github.com/MayaraCAlmeida/dashboard-fluminense-sports-store.git
cd dashboard-fluminense-sports-store
```

### Passo 2: Abra o arquivo no Power BI Desktop

```
Abrir → Dashboard.pbix
```

### Passo 3: Atualize a fonte de dados (se necessário)

> Página Inicial → Transformar dados → Configurações da fonte de dados

Aponte o caminho para `Fluminense_SportsStore_dados.xlsx` na sua máquina local.

### Passo 4: Atualize os dados

```
Página Inicial → Atualizar
```

### Testar o RLS localmente

> Modelagem → Exibir como → Selecione o papel `Gerente Regional`

Insira um e-mail cadastrado em `dUsuarios` para simular a visão filtrada.

---

## Autor

Mayara C. Almeida

- GitHub: [@MayaraCAlmeida](https://github.com/MayaraCAlmeida)
- Projeto de Business Intelligence com foco em Power BI

---

