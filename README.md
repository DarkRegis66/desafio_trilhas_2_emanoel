# desafio_trilhas_2_emanoel
Desafio realizado de maneira individual por: **Emanoel Privado Mendes Leal**



1. A base escolhida, Qual base usaram e por quê?

   Eu escolhi a base de dados disponibilizada pelo organizador de ciências de dados, eu escolhi a relacionada ao cursinho pois tenho uma identificação com a área pois passei dois anos de cursinho, então fiquei curioso para saber quais perguntas eu conseguiria responder através do tratamento dessa base de dados.



   2. As perguntas, Quais perguntas investigaram? Por que essas perguntas importam para o negócio que vocês escolheram? Como vimos nos encontros, a pergunta certa depende do contexto: pensem no que quem usa esses dados precisa decidir.

      As perguntas que respondi foram: organização e padronização dos dados - Haviam informações duplicadas e valores extremos que eram impossiveis, como por exemplo uma idade de 200 anos que provavelmente foi digitada errada, quando se busca a organização de um cursinho é necessário que os dados sejam fidedignos e padronizados. Como está a distribuição de notas do cursinho? - conhecer como está o desempenho dos estudantes é fundamental em um negócio que trabalha com educação e aprovação em processos seletivos, coloquei essas informaçoes em um gráfico de distribuição para melhor visualização, além de conter a media de notas também. Nota media por turno(manhã e noite), conhecer a media de notas de cada turno é importante para se questionar se há algo a ser melhorado em determinado turno ou se a realidade individual de cada estudante(trabalho, outras responsabilidades) interfere em cada turno. Nota média por Bairro - conhecer a origem dos estudantes e saber como isso impacta no desempenho em provas pode ajudar o cursinho a buscar novas ferramentas de estudo para esses estudantes de bairros com menor rendimento(por exemplo com aulas de reforço a parte ou com um material de nivelamento). correlação de simulados com notas - a análise mostrou uma correlação positiva entre a realizacao de simulados e o aumento das medias, aumentar a quantidade de simulados ou estimular a realizacao deles pela maior parte dos alunos pode ser um meio de aumentar a nota dos alunos. Relação entre horas de estudo, notas e simulados - os Estudantes com x horas de estudos e que realizavam simulados tiravam nota maior que os estudantes que faziam as mesmas horas de estudo sem realizar simulados, isso mostra que horas de estudo mais simulados são importantes marcadores para o desenvolvimento do aluno. Nota média por faltas - Mostrou uma correlação baixa, se os alunos que faltam tem media semelhante aos que vão a aula, criar um ambiente de estudo individual dentro do cursinho pode ser interessante também.



      3. Preparação dos dados, O que precisou ser tratado e como?



            Problemas encontrados na base original:

            - 8 linhas duplicadas

            - `turno` escrito de formas diferentes (`Manhã`, `manha`, `Noite`, `NOITE`)

            - `fez_simulados` com `Sim`, `Não`, `S` e `N`

            - 2 idades impossíveis (180 e 200)

segue a linha de código:



# 1) Remover duplicatas

antes = len(df)

df = df.drop_duplicates()

print("Duplicatas removidas:", antes - len(df))



# 2) Padronizar o turno

df["turno"] = (

    df["turno"].str.strip().str.lower()

    .replace({"manha": "Manhã", "manhã": "Manhã", "noite": "Noite"})

)



# 3) Padronizar fez_simulados

df["fez_simulados"] = (

    df["fez_simulados"].str.strip().str.lower()

    .replace({"s": "Sim", "sim": "Sim", "n": "Não", "não": "Não", "nao": "Não"})

)



# 4) Idades impossíveis viram vazio (NaN)

invalidas = ~df["idade"].between(10, 80)

print("Idades inválidas:", invalidas.sum())

df.loc[invalidas, "idade"] = np.nan



# 5) Notas fora de 0-100 viram vazio

fora = df["nota_final"].notna() & ~df["nota_final"].between(0, 100)

print("Notas fora de 0-100:", fora.sum())

df.loc[fora, "nota_final"] = np.nan



print("Formato final:", df.shape)

print()

print("Valores ausentes por coluna:")

print(df.isna().sum())





A questão 4 vai ser respondida com o arquivo Jupyter que vai ser disponibilizado no GitHub

5. Estatística e visualizações, O que as medidas e os gráficos revelam? foi respondido na questão 2 e vai estar comentado no Arquivo jupyter

7. Conclusões, O que os dados mostraram?
   Os dados mostram uma série de associações e não de causalidades. As principais associações encontradas foram: o turno de estudo influencia pouco a nota dos alunos, os bairros mais desenvolvidos como vinhais e turu possuem as maiores medias, os alunos que fizeram simulados possuem maiores medias, os alunos com mais horas de estudo possuem maiores medias.

   8. Reflexão, O que ficou mais fácil em Python do que em uma planilha?
      Principalmemte o tratamento, organização e visualização dos dados. O python é muito útil para o tratamento de diversos dados, permitindo a sua manipulação e obtenção de diversas correlações, permitindo aprendizado a partir deles.
