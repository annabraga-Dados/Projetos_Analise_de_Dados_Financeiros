

<h1 align="center">📊 Orçado x Realizado</h1>

<p align="center">
  Dashboard financeiro gerencial desenvolvido em Power BI
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-yellow?style=for-the-badge&logo=powerbi"/>
  <img src="https://img.shields.io/badge/DAX-Fórmulas-black?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Análise-Financeira-green?style=for-the-badge"/>
</p>

-----

## 📌 Sobre o Projeto

Dashboards financeiros eficazes não apenas apresentam números. Eles orientam decisões.

Este projeto foi desenvolvido para acompanhar a execução orçamentária de uma empresa ao longo de 6 meses, estruturado em três páginas estratégicas. Cada página responde a uma pergunta específica e conduz o gestor a uma conclusão acionável.

🔗 [Acessar projeto no Power BI](https://app.powerbi.com/links/R77FoFO49b?ctid=001142fd-c2ac-4dd3-888c-2ec5dc269041&pbi_source=linkShare&bookmarkGuid=8b6eb781-4d67-45a8-9272-f04192dd43c6)

-----

## 🖥️ Páginas do Dashboard

### 🔍 Página 1 — Visão Geral

![Visão Geral](Vis%C3%A3o%20Geral.jpeg)

Consolidação do desempenho financeiro dos seis meses analisados, permitindo uma leitura imediata do comportamento entre valores orçados e realizados.

A estrutura da página foi desenvolvida para fornecer uma visão executiva do período, destacando:

desempenho financeiro consolidado; setores com maiores desvios; comportamento geral da execução orçamentária; principais pontos de atenção operacional.

Objetivo analítico: reduzir o tempo de interpretação gerencial e direcionar rapidamente a análise para os setores com maior impacto financeiro.

KPIs: Valor Orçado · Valor Realizado · Resultado Operacional · % de Execução

-----

### 📉 Página 2 — Análise Orçamentária

![Análise Orçamentária](Analise_Orcament%C3%A1ria.jpeg)

Aprofundamento dos desvios identificados na visão executiva, permitindo analisar o comportamento orçamentário por setor e por período.

A análise evidenciou que o setor de Logística concentrou os maiores desvios ao longo dos meses analisados. Entretanto, a interpretação dos dados demonstrou que o problema não estava necessariamente associado à ineficiência operacional.

O dashboard foi estruturado para ir além da identificação do desvio e buscar sua causa operacional.

Insight gerado: o crescimento do volume de vendas elevou significativamente a demanda operacional da Logística, enquanto o orçamento do setor permaneceu dimensionado para uma realidade anterior de operação.

Leitura estratégica: o desvio orçamentário, nesse contexto, não representa apenas aumento de custo. Representa incompatibilidade entre crescimento comercial e capacidade operacional planejada.

KPIs: Desvio Total · Principal Ofensor · Maior Impacto Positivo · % de Execução

-----

### 💰 Página 3 — Receitas e Despesas

![Receitas e Despesas](Receita%20e%20Despesa.jpeg)

A terceira página conecta os desvios orçamentários ao impacto real na margem financeira da empresa, permitindo uma leitura mais estratégica do cenário apresentado nas páginas anteriores.

A análise demonstra que, embora a Logística tenha sido o principal ofensor orçamentário do período, o desvio não ocorreu isoladamente. O crescimento das vendas de produtos, impulsionado pelo desempenho comercial e pelos investimentos em marketing, elevou significativamente a demanda operacional da empresa.

No entanto, a estrutura orçamentária da Logística permanecia baseada em um volume de vendas inferior ao realizado no período. Como consequência, o setor passou a absorver custos acima do previsto para atender ao aumento da operação, impactando diretamente a margem líquida.

Mais do que apontar desvios, esta análise permite identificar oportunidades de ajuste para os próximos períodos, oferecendo à diretoria uma visão clara sobre quais setores precisam ser reestruturados para sustentar o crescimento da empresa com maior eficiência operacional e financeira.

KPIs: Receita Total · Despesa Total · Saldo · Margem Financeira

-----

## 🛠️ Ferramentas Utilizadas

- *Power BI* — modelagem, visualização e publicação
- *DAX* — criação de medidas e lógica analítica
- *Excel* — estruturação da base de dados

-----

## 🚧 Portfólio em Construção

Este é o *1º projeto de 5* que compõem este portfólio de análise de dados financeiros. Os próximos projetos estão em desenvolvimento e serão publicados em breve.



## 🧮 Medidas DAX

**Algumas das medidas utilizadas neste dashboard**:

-----

``` Orçado por Cenário

Orçado Por Cenário = 
IF(
    SELECTEDVALUE('Cenário'[Cenário]) = "Realizado",
    BLANK(),
    [Total Orçado]
)


-----

Realizado por Cenário

Realizado Por Cenário = 
IF(
    SELECTEDVALUE('Cenário'[Cenário]) = "Orçado",
    BLANK(),
    [Total Realizado]
)


-----

Execução Orçamentária

Execução = DIVIDE([Total Realizado], [Total Orçado], 0)


-----

Desvio Operacional

Desvio Operacional =
SUMX('dPlano_Contas',
    VAR tipo = 'dPlano_Contas'[Cenário]
    RETURN
    SWITCH(TRUE(),
        tipo = "Receita", [Total Realizado] - [Total Orçado],
        tipo = "Despesa", [Total Orçado] - [Total Realizado]
    )
)


-----

Principal Ofensor

Principal Ofensor = 
VAR TabelaDesvios =
    CALCULATETABLE(
        ADDCOLUMNS(
            VALUES('dPlano_Contas'[Descrição Curta]),
            "ValorDoDesvio", [Desvio Operacional],
            "RankingDeRisco",
                VAR _Descricao = 'dPlano_Contas'[Descrição Curta]
                RETURN
                SWITCH(_Descricao,
                    "Aluguel", 1, "Salarios", 2, "Marketing", 3,
                    "Logistica", 4, "Venda de Serviços", 5, "Venda de Produtos", 6, 0)
        ),
        ALL('dPlano_Contas')
    )
VAR ApenasNegativos = FILTER(TabelaDesvios, [ValorDoDesvio] < 0)
VAR LinhaMaisLongeDoZero = TOPN(1, ApenasNegativos, [ValorDoDesvio], ASC, [RankingDeRisco], ASC)
RETURN CONCATENATEX(LinhaMaisLongeDoZero, 'dPlano_Contas'[Descrição Curta], ", ")


-----

Maior Impacto Financeiro

Maior Impacto Financeiro = 
VAR TabelaDesvios =
    CALCULATETABLE(
        ADDCOLUMNS(
            VALUES('dPlano_Contas'[Descrição Curta]),
            "ValorDoDesvio", [Desvio Operacional],
            "RankingDeRisco",
                VAR _Descricao = 'dPlano_Contas'[Descrição Curta]
                RETURN
                SWITCH(_Descricao,
                    "Aluguel", 1, "Salarios", 2, "Marketing", 3,
                    "Logistica", 4, "Venda de Serviços", 5, "Venda de Produtos", 6, 0)
        ),
        ALL('dPlano_Contas')
    )
VAR ApenasPositivos = FILTER(TabelaDesvios, [ValorDoDesvio] > 0)
VAR LinhaMaisLongeDoZero = TOPN(1, ApenasPositivos, [ValorDoDesvio], DESC, [RankingDeRisco], ASC)
RETURN CONCATENATEX(LinhaMaisLongeDoZero, 'dPlano_Contas'[Descrição Curta], ", ")


-----

Receita Total

Receita Total = CALCULATE([Total Realizado],
    'dPlano_Contas'[ID_Conta] = 100 || 'dPlano_Contas'[ID_Conta] = 101)


-----

Despesa Total

Despesa Total = CALCULATE([Total Realizado],
    'dPlano_Contas'[ID_Conta] >= 200)


-----

Saldo Final

Saldo Final = [Receita Total] - [Despesa Total]


-----

Margem Financeira

Margem Financeira = DIVIDE([Saldo Final], [Receita Total], 0)´´´







