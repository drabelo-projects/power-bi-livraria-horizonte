# Livraria Horizonte | Dashboard de Catálogo de Livros

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-594800?style=flat-square)
![Status](https://img.shields.io/badge/Projeto%20de%20estudo-Concluído-2E7D32?style=flat-square)

Projeto de estudo em **análise de dados e Business Intelligence**, desenvolvido no Power BI Desktop para explorar o catálogo de uma livraria fictícia. O painel permite analisar preços, gêneros e anos de publicação por meio de indicadores e filtros interativos.

## Visualização do dashboard

![Dashboard Livraria Horizonte — indicadores, catálogo, distribuição por gênero e preços](dashboard.png)

[Baixar relatório Power BI (.pbix)](LAB%201%20BI.pbix)

## Objetivo

Transformar uma base CSV em um relatório visual que facilite a compreensão da composição do catálogo e da distribuição de preços dos livros.

## Indicadores e resultados

| Indicador | Resultado na base completa |
| --- | ---: |
| Total de livros | 20 |
| Preço médio | R$ 23,64 |
| Gêneros distintos | 10 |
| Livros publicados após 2010 | 15 |
| Livros publicados após 2015 | 10 |
| Livros com preço acima de R$ 15,00 | 18 |

O gênero Technology representa 40% dos livros publicados após 2010 (6 de 15).

## Etapas do projeto

1. **Importação:** carregamento da base CSV no Power Query.
2. **Tratamento (ETL):** promoção dos cabeçalhos, definição dos tipos de dados e conversão de preços utilizando a localidade Inglês (Estados Unidos), respeitando o ponto decimal da fonte.
3. **Transformação:** mesclagem dos campos Título e Autor e criação da classificação Recente ou Clássico.
4. **Cálculos:** criação de medidas DAX para quantidade de livros e preço médio.
5. **Visualização:** construção e estilização do dashboard com cartões, tabela, gráfico de pizza, gráfico de colunas e segmentação de dados.

## Medidas DAX

```dax
total_livros = COUNTROWS(livros)

preço_médio = AVERAGE(livros[Preço])
```

Coluna calculada de classificação:

```dax
Categoria = IF(livros[Ano Publicação] > 2015, "Recente", "Clássico")
```

## Componentes do dashboard

- Cartões de preço médio e total de livros.
- Tabela de títulos e autores, filtrada para livros recentes.
- Gráfico de pizza com a proporção de livros por gênero, considerando publicações após 2010.
- Gráfico de colunas com preços por título, considerando valores acima de R$ 15,00.
- Segmentação interativa por gênero.

## Arquivos

| Arquivo | Descrição |
| --- | --- |
| [LAB 1 BI.pbix](LAB%201%20BI.pbix) | Relatório editável no Power BI Desktop |
| [dados/livros.csv](dados/livros.csv) | Base de dados do exercício |
| [dashboard.png](dashboard.png) | Prévia do relatório final |

## Como executar

1. Baixe o arquivo [PBIX](LAB%201%20BI.pbix).
2. Abra-o no Power BI Desktop.
3. Explore os indicadores, gráficos e a segmentação por gênero.

O GitHub não executa relatórios PBIX interativamente; utilize o Power BI Desktop para explorar o painel.

## Aprendizados

- Tipagem de dados e interpretação de separadores decimais.
- Diferença entre transformação no Power Query, coluna calculada e medida DAX.
- Aplicação de filtros no nível do visual.
- Construção de indicadores e organização visual de um dashboard.

Projeto educacional de portfólio, com base fornecida no exercício. A etapa de estilização final contou com apoio de IA.
