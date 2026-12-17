# MVP — Análise de Dados e Boas Práticas

## Qualidade e preparação de dados de crédito

### Sobre o projeto

Este projeto tem como objetivo analisar a qualidade de uma base de dados de crédito, identificando possíveis inconsistências, valores ausentes, duplicidades e padrões relacionados à inadimplência.

A análise utiliza o **Credit Risk Dataset**, que reúne informações sobre clientes e empréstimos pessoais. A partir dos dados, são exploradas relações entre características dos clientes, condições dos empréstimos e ocorrência de inadimplência.

Além da análise exploratória, o projeto contempla a preparação dos dados para futuras etapas de modelagem, com atenção especial à consistência das informações e à prevenção de vazamento de dados (*data leakage*).

**Importante:** este MVP não tem como objetivo treinar ou comparar modelos de Machine Learning. O foco está na análise, qualidade e preparação dos dados.

### Objetivos

- Avaliar a estrutura e a qualidade da base de dados.
- Identificar valores ausentes, duplicidades e registros inconsistentes.
- Investigar a relação entre a nota de crédito (*loan_grade*) e a inadimplência.
- Analisar a relação entre comprometimento da renda e inadimplência.
- Avaliar se essa relação permanece quando os clientes são comparados dentro de uma mesma nota de crédito.
- Aplicar técnicas de tratamento e transformação dos dados para preparar a base para futuras modelagens.

### Base de dados

O projeto utiliza o **Credit Risk Dataset**, disponibilizado no Kaggle pelo usuário laotse.

- **Fonte:** [Credit Risk Dataset — Kaggle](https://www.kaggle.com/datasets/laotse/credit-risk-dataset)
- **Repositório utilizado para leitura dos dados:** [Analise_dados](https://github.com/cristinadias360-afk/Analise_dados)

A base original possui **32.581 registros e 12 variáveis**, com informações sobre:

- Perfil do cliente: idade, renda, situação de moradia e tempo de emprego.
- Características do empréstimo: finalidade, valor, taxa de juros e nota de crédito.
- Histórico de crédito: registros anteriores e tempo de histórico.
- Variável-alvo: situação de inadimplência (`loan_status`).

### Etapas desenvolvidas

**1. Análise exploratória**

- Avaliação das dimensões e dos tipos de dados.
- Análise estatística descritiva.
- Identificação de valores ausentes e duplicidades.
- Investigação de inconsistências e valores extremos.
- Análise das distribuições e relações entre as variáveis.
- Avaliação da distribuição da inadimplência.

**2. Investigação das hipóteses**

Foram analisadas duas questões principais:

- A inadimplência aumenta conforme a nota de crédito piora, de A até G?
- O comprometimento da renda está associado à inadimplência mesmo quando são comparados clientes com a mesma nota de crédito?

**3. Preparação dos dados**

Foram avaliadas e aplicadas estratégias de tratamento, incluindo:

- Remoção de duplicidades exatas.
- Tratamento de registros inconsistentes.
- Imputação de valores ausentes, com avaliação de alternativas.
- Criação de indicadores de ausência.
- Transformação logarítmica da renda para reduzir a assimetria.
- Codificação de variáveis categóricas.
- Padronização das variáveis numéricas.

**4. Prevenção de vazamento de dados**

A divisão entre treino e teste foi realizada antes das etapas de preparação que dependem de parâmetros aprendidos nos dados.

As medianas utilizadas na imputação, assim como os parâmetros de codificação e escalonamento, foram ajustados exclusivamente no conjunto de treino e posteriormente aplicados ao conjunto de teste.

### Principais resultados

A análise exploratória identificou alguns pontos importantes:

- Foram encontradas **165 duplicidades exatas**, representando aproximadamente 0,51% da base.
- As variáveis `person_emp_length` e `loan_int_rate` concentram os valores ausentes.
- A nota de crédito apresentou uma relação crescente com a inadimplência: quanto pior a classificação, maior a taxa observada.
- O comprometimento da renda também apresentou associação positiva com a inadimplência, inclusive nas comparações realizadas dentro das principais notas de crédito.
- A renda apresentou forte assimetria positiva, justificando a avaliação de uma transformação logarítmica.

Os resultados são descritivos e devem ser interpretados considerando as limitações da base e a ausência de testes estatísticos formais.

### Tecnologias utilizadas

- **Python:** linguagem utilizada no desenvolvimento.
- **Pandas:** manipulação e análise dos dados.
- **NumPy:** operações numéricas.
- **Matplotlib e Seaborn:** visualização de dados.
- **Scikit-learn:** divisão das amostras, codificação e padronização.

### Como executar

O notebook foi desenvolvido no Google Colab.

1. Acesse o notebook pelo link abaixo.
2. Execute as células na ordem apresentada.
3. A base de dados é carregada diretamente de um repositório público no GitHub, não sendo necessário realizar upload manual do CSV.

**[Abrir notebook no Google Colab](https://colab.research.google.com/drive/1quSDOenUFC-YUrETMXLz69X4ib0IHvU7?usp=sharing)**

### Limitações e próximos passos

Algumas limitações precisam ser consideradas na interpretação dos resultados:

- A base não possui identificador de cliente nem informações temporais.
- A origem da amostra e a unidade monetária não estão especificadas.
- Algumas variáveis, como nota de crédito e taxa de juros, podem carregar informações definidas após a análise do cliente, exigindo atenção ao risco de vazamento em futuras modelagens.
- As associações identificadas não representam relações de causalidade.
- Não foram realizados testes estatísticos formais.

Como continuidade, pretende-se desenvolver modelos de classificação para previsão de inadimplência, comparar diferentes algoritmos e avaliar o impacto das variáveis que podem apresentar vazamento de informação.

---

**Projeto desenvolvido como parte das atividades da disciplina de Ciência de Dados e Analytics.**
