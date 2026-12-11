# Análise de vendas de videogames — loja Ice

Projeto integrado do bootcamp de Análise de Dados da TripleTen.

## Objetivo

A loja online Ice vende videogames no mundo todo. A análise busca padrões que
mostrem **o que faz um jogo vender bem**, para planejar as campanhas de
publicidade de **2017** usando o histórico de vendas até 2016.

## Perguntas respondidas

- Como as vendas variam por plataforma, e quanto tempo uma plataforma dura?
- Quais plataformas e gêneros são os mais lucrativos?
- As notas de críticos e de usuários influenciam as vendas?
- Como o perfil do público muda entre América do Norte, Europa e Japão?
- Os gêneros e as plataformas têm notas médias diferentes? (testes de hipótese)

## Principais resultados

- O mercado muda de geração a cada 6 ou 7 anos, então a análise usa só
  **2013 a 2016** para planejar 2017.
- **PS4** e **Xbox One** são as plataformas mais promissoras. O 3DS ainda
  vende, principalmente no Japão.
- **Shooter** é o gênero mais lucrativo por jogo. Adventure, Strategy e Puzzle
  vendem pouco.
- A nota dos **críticos** tem correlação moderada com as vendas (cerca de 0,4).
  A nota dos **usuários** quase não tem.
- O **Japão** é um mercado diferente: 3DS à frente e Role-Playing em primeiro.
- Testes de hipótese (alfa = 0,05): não há diferença entre as notas médias dos
  usuários de Xbox One e PC, mas Action e Sports têm notas diferentes (Action é
  mais bem avaliada).

## O que foi feito

1. Conhecer os dados e preparar o arquivo (nomes de colunas, tipos, valores
   `TBD`, ausentes, duplicados e a coluna `total_sales`).
2. Análise por ano, plataforma, gênero, notas e vendas.
3. Perfil de cada região e efeito da classificação ESRB.
4. Testes de hipótese.
5. Conclusões e recomendações para 2017.

## Ferramentas

Python, pandas, NumPy, Matplotlib e SciPy, em Jupyter Notebook.

## Arquivos

- `project_games.ipynb`: o notebook com toda a análise.
- `games.csv`: os dados usados (material do curso).

## Como rodar

```
pip install pandas numpy matplotlib scipy jupyter
jupyter notebook project_games.ipynb
```

Mantenha o `games.csv` na mesma pasta do notebook.
