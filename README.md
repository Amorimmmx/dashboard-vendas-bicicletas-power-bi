# Dashboard de Vendas de Bicicletas — Power BI

Dashboard de análise de vendas de bicicletas entre 2013 e 2016, feito no Power BI. O projeto cobre o caminho completo: tratamento e junção das bases no Power Query, criação de uma tabela Calendário, medidas em DAX e a montagem dos visuais.

![Dashboard completo](dash.png)

## Sobre o projeto

Parti de quatro planilhas (vendas e manufatura, divididas em 2013–2014 e 2015–2016) e montei um relatório para responder perguntas simples de negócio: como as vendas evoluem, onde elas se concentram e qual a margem de lucro.

[Ver relatório em PDF](docs/relatorio-vendas-bicicletas.pdf)

Este é um projeto de estudo. Os dados originais não estão publicados neste repositório; o foco aqui é mostrar o processo, as decisões e as medidas.

## O que o dashboard responde

- Como as vendas evoluem mês a mês?
- E ano a ano?
- Quais segmentos de cliente, países e produtos vendem mais?
- Qual a margem de lucro do período?

Os filtros de **País**, **Mês** e **Ano** atualizam todos os visuais.

## Resultados principais (2013–2016)

| Indicador | Valor |
| --- | --- |
| Total de vendas | 230,9 Mi |
| Lucro | 33,3 Mi |
| Margem de lucro | 14,4% |
| Unidades vendidas | 2,18 Mi |

Destaques:

- **Segmento:** Government lidera, com 105,0 Mi em vendas.
- **País:** Estados Unidos aparece na frente (48,7 Mi), mas os cinco países ficam próximos (de 39,4 Mi a 48,7 Mi).
- **Produto:** Paseo é o mais vendido (59,4 Mi).
- **Ano:** 2014 foi o de maior venda (92,3 Mi). 2013 tem dados só de setembro a dezembro, então não dá para comparar com os outros anos de forma direta.

## Como foi feito

### 1. Tratamento no Power Query

1. **Importação das 4 planilhas** e renomeação das consultas (Sales e Manufacturing, de 2013–14 e 2015–16). Limpar antes de carregar mantém o projeto organizado.
2. **Divisão da coluna "Country,Product"** por vírgula nas planilhas de 2013–14, para ficarem com a mesma estrutura das de 2015–16.
3. **Junção das planilhas** (Acrescentar Consultas como Novas), gerando duas tabelas: `Sales` e `Manufacturing`. Assim a limpeza e as medidas são feitas uma vez só, e um novo ano entra apenas acrescentando uma consulta.
4. **Remoção de linhas em branco** no fim das planilhas, para não aparecer "(Em branco)" nos filtros.
5. **Correção de erros de digitação** com Substituir Valores. Em `Segment`, por exemplo, havia "Governmemt", "Smal Business", "Enterrise" e "Chanel Partners". Sem a correção, o relatório mostrava 10 segmentos em vez de 5 e parte das vendas ficava em barras erradas.
6. **Remoção de 15 linhas duplicadas.** Eram cópias exatas das primeiras linhas, coladas em bloco no fim das planilhas de 2013–14. Removi com a tabela inteira selecionada (não só uma coluna), depois de corrigir os erros de digitação. Elas inflavam as vendas em cerca de 3%.
7. **Remoção da coluna `Product_Name`** (vazia nas 4 planilhas) e renomeação de `" Sales"` (com espaço no nome) para `Sales`, para facilitar a escrita das medidas.
8. **Ajuste dos tipos de dados.** `Units Sold` ficou como decimal porque há valores como 943,5; os valores monetários como Número Decimal Fixo.
9. **Desativação da carga das consultas de apoio.** Só `Sales` e `Manufacturing` vão para o modelo, evitando usar por engano dados de metade do período.

### 2. Modelagem

Criei uma tabela `Calendario` com todas as datas de 2013 a 2016. A coluna de data da `Sales` só tem dias com venda, o que deixaria buracos nas comparações por mês e por ano.

```dax
Calendario =
ADDCOLUMNS(
    CALENDAR(DATE(2013, 1, 1), DATE(2016, 12, 31)),
    "Ano", YEAR([Date]),
    "Mês Nº", MONTH([Date]),
    "Mês", FORMAT([Date], "mmm"),
    "Ano-Mês", FORMAT([Date], "yyyy-mm")
)
```

Depois:

- relacionei `Calendario[Date]` com `Sales[Date]` (um para muitos, filtro em uma direção);
- marquei `Calendario` como tabela de datas;
- classifiquei a coluna `Mês` pela coluna `Mês Nº`, para os meses não aparecerem em ordem alfabética.

### 3. Medidas DAX

```dax
Total de Vendas = SUM(Sales[Sales])

Lucro = SUM(Sales[Profit])

Unidades Vendidas = SUM(Sales[Units Sold])

Margem de lucro =
DIVIDE(
    SUM(Sales[Profit]),
    SUM(Sales[Sales])
)
```

Por que medidas, e não colunas calculadas: a conta é escrita uma vez, recalcula sozinha conforme os filtros e pode ser reaproveitada em qualquer visual.

Na **margem de lucro**, a conta é lucro total dividido por vendas totais, e não a média das margens de cada linha. A média daria o mesmo peso para vendas de tamanhos muito diferentes. O `DIVIDE` evita erro quando o total de vendas é zero.

### 4. Visuais

- Quatro cartões: Total de Vendas, Lucro, Margem de lucro e Unidades Vendidas.
- Linha: vendas mês a mês, usando `Calendario[Date]` como eixo contínuo (40 meses em ordem cronológica).
- Colunas: vendas por ano.
- Barras: vendas por segmento de cliente, por país e por produto.
- Filtros de País, Mês e Ano.

## Decisões e limitações

- **Moeda:** as bases não informam a moeda, então os visuais não usam símbolo (R$, US$ etc.).
- **Duplicadas:** não há ID de pedido, então a premissa foi que linhas idênticas em bloco no fim da planilha são duplicidade de carga.
- **2013 incompleto:** só tem dados de setembro a dezembro. O relatório traz um aviso sobre isso.
- **Manufacturing:** foi carregada como apoio, mas o relatório usa só a `Sales`, que já traz vendas, descontos e lucro. Ligar as duas tabelas para analisar custo e margem por produto seria uma evolução natural.

## Ferramentas

Power BI Desktop · Power Query · DAX

## Autor

**Henrique Jesus Amorim da Cruz** — estudante de Análise e Desenvolvimento de Sistemas, em busca de estágio em Dados e Business Intelligence.

[LinkedIn](https://linkedin.com/in/amorimmmx) · [GitHub](https://github.com/Amorimmmx)
