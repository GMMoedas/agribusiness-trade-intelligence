# 🌱 Inteligência Comercial — Exportações e Importações do Agronegócio Brasileiro

## 📌 Sobre o Projeto

Este projeto consiste no desenvolvimento de um dashboard interativo no **Microsoft Power BI**, voltado à análise de dados de exportações e importações do agronegócio brasileiro, contemplando uma série histórica iniciada em 1997 e dados disponíveis até 2026.

O objetivo é transformar dados históricos do comércio exterior em informações estratégicas, permitindo acompanhar o desempenho comercial do agronegócio, analisar investimentos, comparar movimentações trimestrais e identificar tendências ao longo dos anos.

A proposta é desenvolver uma ferramenta de Business Intelligence capaz de facilitar a interpretação dos dados e apoiar a tomada de decisões por meio de indicadores e visualizações interativas.

## 🎯 Objetivos

- Analisar a evolução histórica das exportações e importações do agronegócio brasileiro.
- Acompanhar o desempenho financeiro das movimentações comerciais.
- Comparar valores de compras e faturamento.
- Identificar variações entre períodos e trimestres.
- Analisar a distribuição das movimentações por estado.
- Desenvolver indicadores para acompanhamento do desempenho comercial.
- Transformar grandes volumes de dados em informações visuais e estratégicas.

## 📊 Indicadores e Métricas

O dashboard apresenta indicadores de desempenho (KPIs) para facilitar o acompanhamento dos resultados.

| Indicador | Descrição |
|---|---|
| Faturamento Anual (YTD) | Acompanhamento do faturamento acumulado no período. |
| Média de Investimentos | Valor médio dos investimentos realizados. |
| Investimento em Compras (YTD) | Total investido em compras no período. |
| Valor Total de Exportação (KG) | Volume total exportado em quilogramas. |
| Valor Total de Importação (KG) | Volume total importado em quilogramas. |
| Valor Total Comprado por Trimestre | Evolução das compras ao longo dos trimestres. |

## 📈 Visualizações do Dashboard

O projeto conta com diferentes elementos visuais para facilitar a análise dos dados:

**1. Indicadores de desempenho**
- Faturamento anual.
- Média de investimentos.
- Investimento acumulado em compras.
- Volume total de exportações e importações.

**2. Análise trimestral**
- Compras por trimestre.
- Exportações por trimestre e ano.
- Importações por ano e trimestre.

**3. Análise geográfica**
- Distribuição das compras por estado.
- Comparação dos valores movimentados entre as unidades federativas.

**4. Filtros interativos**
- Período.
- Estados.

## 🛠️ Tecnologias e Ferramentas

| Ferramenta | Aplicação |
|---|---|
| Microsoft Power BI | Desenvolvimento do dashboard e visualização dos dados. |
| Power Query | Transformação, preparação e tratamento dos dados. |
| DAX | Criação de medidas e indicadores calculados. |
| Excel | Apoio na organização e análise de dados. |

## 🧮 Modelagem e Análise de Dados

Durante o desenvolvimento foram trabalhados conceitos de Business Intelligence, incluindo:

- Tratamento e transformação de dados.
- Organização de informações históricas.
- Criação de medidas utilizando DAX.
- Agregação de valores financeiros e quantitativos.
- Análise temporal por ano e trimestre.
- Construção de indicadores dinâmicos.
- Utilização de filtros para segmentação dos resultados.

### Exemplo de medida DAX

**Preço Médio por Tonelada**

O indicador permite acompanhar o valor médio associado ao volume exportado.

```dax
Preço Médio por Tonelada =
DIVIDE(
    SUM('Exportações'[Valor FOB]),
    SUM('Exportações'[Quantidade em Toneladas]),
    0
)
```

A medida utiliza a divisão entre o valor FOB total e a quantidade total exportada em toneladas, evitando distorções causadas pela média simples dos registros.

## 🎨 Identidade Visual

O dashboard utiliza uma identidade visual baseada em tons de verde, dourado e branco, buscando transmitir uma aparência corporativa alinhada ao setor do agronegócio.

A organização dos elementos prioriza:
- Clareza na apresentação dos indicadores.
- Hierarquia visual.
- Facilidade de interpretação.
- Padronização dos gráficos.
- Navegação intuitiva.

## 💡 Principais Conhecimentos Aplicados

Este projeto permitiu aplicar e desenvolver conhecimentos relacionados a:

- Business Intelligence (BI).
- Análise exploratória de dados.
- Data Visualization.
- Power Query.
- Linguagem DAX.
- Indicadores de desempenho (KPIs).
- Análise temporal.
- Modelagem de dados.
- Inteligência comercial.

## 📂 Estrutura do Repositório

```text
agronegocio-exportacoes-importacoes/
│
├── README.md
│
├── dashboard/
│   └── Dashboard_Agronegocio.pbix
│
├── imagens/
│   └── dashboard-preview.png
│
└── dados/
    └── README.md
```

*Estrutura sugerida para organização dos arquivos do projeto.*

## 🚀 Resultados Esperados

O dashboard busca proporcionar uma visão consolidada do comércio exterior do agronegócio brasileiro, facilitando a identificação de tendências, variações comerciais e padrões históricos.

A utilização de indicadores e visualizações interativas permite explorar diferentes perspectivas dos dados e transformar informações complexas em análises mais acessíveis.

## 🔄 Status do Projeto

🟢 Em desenvolvimento — novas análises, indicadores e melhorias visuais poderão ser incorporados ao longo da evolução do projeto.

## 👨‍💻 Desenvolvedor

**Victor Augusto**

Graduado em Análise e Desenvolvimento de Sistemas, com foco em Business Intelligence, Análise de Dados e visualização de informações.

Este projeto faz parte do meu portfólio de dados e representa a aplicação prática de conhecimentos em Power BI, Power Query e DAX.

---

**Tecnologia, dados e inteligência para transformar informações em decisões.**
