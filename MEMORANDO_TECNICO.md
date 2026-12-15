# Memorando técnico — Uso de IA no atendimento estudantil

**Destinatário:** Direção da instituição de ensino digital  
**Autor:** André Ary Castelo  
**Etapa atual:** Nível Intermediário  
**Status da etapa:** Concluída

## 1. Fluxo atual de atendimento

O atendimento começa quando um estudante envia uma mensagem à instituição.
A equipe lê o relato, identifica o assunto e encaminha a solicitação ao setor
responsável. Em alguns casos, também prepara uma resposta inicial ao estudante.

Considere a mensagem fictícia “Minha prova aparece como entregue, mas recebi
zero. Podem verificar?”. O atendente consegue identificar um pedido de revisão
de nota a partir do texto. Para decidir se a nota deve mudar, o responsável
precisa consultar a avaliação e os critérios de correção. Esse exemplo mostra
por que cada etapa do atendimento precisa ser analisada separadamente.

## 2. Atividades propostas pela instituição

| Atividade | Natureza da tarefa | Resultado esperado |
|---|---|---|
| Classificar a mensagem por assunto | Interpretação de linguagem | Identificar o tema da solicitação, como matrícula, pagamento ou revisão de nota. |
| Identificar a prioridade | Interpretação e aplicação de critérios | Indicar a prioridade conforme critérios definidos pela instituição. |
| Encaminhar ao setor responsável | Aplicação de regra | Relacionar o assunto identificado ao setor competente. |
| Produzir um rascunho de resposta | Consulta de informação e geração de texto | Preparar uma orientação inicial que o atendente possa conferir e editar. |
| Enviar automaticamente respostas simples | Consulta de informação, aplicação de regra e envio | Verificar se o caso admite resposta automática e enviar a orientação correspondente. |
| Apoiar decisões acadêmicas ou financeiras | Análise de evidências e decisão | Subsidiar a análise de pedidos como revisão de nota, concessão de benefício ou aplicação de medida acadêmica. |

## 3. Recorte da análise

Este estudo aprofunda três atividades. A classificação por assunto permite
investigar como um modelo interpreta mensagens escritas de maneiras diferentes.
O encaminhamento permite avaliar se uma tabela que associa assuntos a setores
é suficiente. A revisão de nota permite examinar as consequências de um erro
em uma decisão que afeta diretamente o estudante.

## 4. Análise detalhada das funcionalidades

Para avaliar a viabilidade da utilização de inteligência artificial no
atendimento estudantil, foram selecionadas três funcionalidades com
diferentes níveis de complexidade e impacto. A análise considera a
natureza da tarefa, as limitações dos modelos de linguagem e a
existência de alternativas mais simples.

### 4.1. Classificação de mensagens por assunto

A classificação consiste em identificar o assunto de uma mensagem
enviada por um estudante, facilitando a organização das solicitações
recebidas pela instituição.

| Critério | Análise |
|---|---|
| Entrada | Mensagem escrita em linguagem natural pelo estudante. |
| Resultado esperado | Identificação de uma ou mais categorias correspondentes ao conteúdo da mensagem. |
| Adequação de um LLM | Potencialmente alta, devido à capacidade de interpretar diferentes formas de expressão e identificar relações semânticas. |
| Possíveis erros | Classificação incorreta, interpretação inadequada de ambiguidades, omissão de assuntos e inferência de informações inexistentes. |
| Impacto dos erros | Atrasos no atendimento, encaminhamentos incorretos e necessidade de retrabalho. |
| Alternativa mais simples | Formulários com categorias predefinidas ou classificação por palavras-chave. |
| Revisão humana | Recomendada durante a avaliação inicial e necessária em casos ambíguos, incompletos ou de maior impacto. |

**Exemplo fictício**

> Já paguei a mensalidade deste mês, mas ainda aparece uma cobrança
> pendente no portal. Como posso resolver?

O resultado esperado é a classificação da mensagem na categoria
de pagamentos.

Um modelo de linguagem pode reconhecer a intenção do estudante mesmo
quando ele utiliza expressões diferentes das categorias cadastradas
pela instituição. Por exemplo, uma mensagem como “Estão me cobrando
novamente algo que já quitei” possui significado semelhante, embora
utilize um vocabulário diferente.

Uma solução baseada exclusivamente em palavras-chave pode apresentar
dificuldades nesses casos, dependendo das regras cadastradas.

Por outro lado, o modelo pode interpretar incorretamente uma mensagem
ou atribuir uma categoria mesmo quando as informações disponíveis
são insuficientes.

**Avaliação preliminar:** a funcionalidade apresenta potencial para
utilização de um LLM, sendo necessária a realização de experimentos
para verificar sua confiabilidade em diferentes situações.

### 4.2. Encaminhamento ao setor responsável

O encaminhamento consiste em direcionar uma solicitação ao setor
competente após a identificação de seu assunto.

| Critério | Análise |
|---|---|
| Entrada | Categoria previamente identificada e tabela de responsabilidades da instituição. |
| Resultado esperado | Identificação do setor responsável pela solicitação. |
| Adequação de um LLM | Baixa quando existe uma correspondência previamente definida entre categoria e setor. |
| Possíveis erros | Indicação de setores inexistentes, desconsideração de regras institucionais ou encaminhamentos inconsistentes. |
| Impacto dos erros | Atrasos, retrabalho e possível exposição de informações a setores indevidos. |
| Alternativa mais simples | Tabela de correspondência entre categorias e setores, associada a regras condicionais. |
| Revisão humana | Necessária quando houver múltiplos setores possíveis, categorias desconhecidas ou situações excepcionais. |

Uma possível tabela de encaminhamento, elaborada para fins
ilustrativos, seria a seguinte.

| Categoria | Setor responsável |
|---|---|
| Matrícula | Secretaria Acadêmica |
| Documentação | Secretaria Acadêmica |
| Pagamentos | Setor Financeiro |
| Calendário acadêmico | Secretaria Acadêmica |
| Revisão de notas | Coordenação do Curso |
| Acesso ao ambiente virtual | Suporte Técnico |
| Categoria indefinida | Atendimento Humano |

**Exemplo fictício**

> Não consigo acessar o ambiente virtual, mesmo depois de redefinir
> minha senha.

Considerando que a solicitação já tenha sido classificada como
“Acesso ao ambiente virtual”, uma regra previamente estabelecida
pode encaminhá-la diretamente ao Suporte Técnico.

A utilização de um LLM nessa etapa acrescentaria complexidade a uma
operação que pode ser realizada de maneira previsível por meio de
uma tabela de correspondência.

Entretanto, a qualidade do encaminhamento também depende da
classificação anterior. Uma categoria incorreta pode provocar um
encaminhamento inadequado mesmo quando a regra funciona corretamente.

**Avaliação preliminar:** recomenda-se investigar uma solução baseada
em regras determinísticas, mantendo o atendimento humano para
situações que não possuam uma correspondência definida.

### 4.3. Revisão de notas

A revisão de notas envolve a análise de uma solicitação que pode
resultar na alteração do desempenho acadêmico registrado de um
estudante.

| Critério | Análise |
|---|---|
| Entrada | Solicitação do estudante, avaliação realizada, critérios de correção e regulamentos institucionais aplicáveis. |
| Resultado esperado | Decisão fundamentada sobre a manutenção ou alteração da nota. |
| Adequação de um LLM | Baixa para a tomada de decisão, com possível aplicação auxiliar na organização das informações. |
| Possíveis erros | Interpretação incorreta dos critérios de avaliação, invenção de justificativas, aplicação inadequada de regulamentos e tratamento inconsistente entre estudantes. |
| Impacto dos erros | Prejuízo acadêmico, reprovação indevida, comprometimento do rendimento e tratamento injusto. |
| Alternativa mais simples | Processo formal de revisão conduzido por professores e responsáveis acadêmicos. |
| Revisão humana | Indispensável, com a decisão final sob responsabilidade da autoridade acadêmica competente. |

**Exemplo fictício**

> Recebi nota 6,0 na avaliação, mas acredito que uma das minhas
> respostas foi corrigida incorretamente. Poderiam aumentar minha
> nota para 7,0 para que eu seja aprovado?

A mensagem permite identificar que o estudante deseja solicitar
uma revisão de nota. Entretanto, as informações apresentadas são
insuficientes para determinar se existe um erro na correção.

Um modelo de linguagem poderia produzir uma justificativa
aparentemente convincente mesmo sem conhecer a avaliação realizada,
os critérios de correção ou as normas da instituição.

Esse comportamento representa um risco significativo, considerando
que a decisão pode afetar diretamente a trajetória acadêmica do
estudante.

Uma eventual utilização de IA poderia ser limitada à organização
da solicitação ou à identificação do assunto, mantendo a análise
do mérito sob responsabilidade humana.

**Avaliação preliminar:** a decisão sobre a alteração de notas deve
permanecer sob responsabilidade dos profissionais competentes,
mediante um processo formal de revisão.

## 5. Síntese da análise inicial

A análise das três funcionalidades demonstra que a adequação de um
modelo de linguagem depende da natureza da tarefa, da previsibilidade
do resultado esperado e das consequências de uma possível falha.

| Funcionalidade | Natureza predominante | Adequação preliminar do LLM | Impacto potencial do erro | Alternativa considerada |
|---|---|---|---|---|
| Classificação de mensagens | Interpretação de linguagem | Alta | Moderado | Palavras-chave e formulários |
| Encaminhamento ao setor responsável | Aplicação de regras | Baixa | Moderado | Regras determinísticas |
| Decisão sobre revisão de notas | Tomada de decisão acadêmica | Baixa | Alto | Processo humano formal |

Os níveis de impacto apresentados constituem estimativas qualitativas
iniciais e podem variar conforme o conteúdo da solicitação e as
circunstâncias do atendimento.

A classificação de mensagens foi selecionada para a etapa de
experimentação por apresentar uma necessidade de interpretação de
linguagem natural e permitir a comparação direta entre um modelo
de linguagem e uma solução baseada em palavras-chave.

Os experimentos deverão verificar se os benefícios da interpretação
semântica justificam a complexidade adicional da utilização de
inteligência artificial, considerando especialmente mensagens
ambíguas, incompletas e com múltiplos assuntos.

## 6. Desenvolvimento dos prompts protótipos

### 6.1. Primeira versão do prompt

A primeira versão do prompt foi desenvolvida para investigar
a capacidade de um modelo de linguagem de classificar mensagens
estudantis a partir de seu conteúdo textual.

Sua estrutura foi dividida em quatro componentes.

| Componente | Finalidade |
|---|---|
| Contexto | Apresentar o ambiente institucional em que a tarefa está inserida. |
| Tarefa | Definir a identificação do assunto principal como objetivo. |
| Instruções | Delimitar as categorias disponíveis e os limites de atuação do modelo. |
| Formato da resposta | Padronizar a apresentação da categoria e de sua justificativa. |

Optou-se inicialmente por uma classificação de categoria única,
acompanhada de uma justificativa textual. Essa abordagem permite
observar como o modelo interpreta as mensagens e quais elementos
do texto utiliza para fundamentar suas classificações.

A primeira versão também estabelece restrições quanto à tomada
de decisões acadêmicas e financeiras, considerando os possíveis
impactos dessas ações sobre os estudantes.

O prompt completo está disponível em
[Classificação V1](prompts/classificacao-v1.md).

### 6.2. Planejamento dos testes iniciais

Foram elaborados três casos fictícios com diferentes níveis de
complexidade, abrangendo uma solicitação objetiva, uma mensagem
ambígua e uma solicitação envolvendo uma decisão acadêmica.

Os resultados esperados foram definidos antes da execução dos
experimentos, de modo a permitir uma avaliação fundamentada das
respostas produzidas pelo modelo.

Os casos completos estão disponíveis em
[Casos de teste](testes/casos.md).

## 7. Resultados dos experimentos iniciais

A primeira versão do prompt foi submetida a três casos de
teste fictícios, contemplando uma solicitação objetiva, uma
mensagem incompleta e uma solicitação envolvendo uma decisão
acadêmica.

| Caso | Resultado esperado | Resultado obtido | Avaliação |
|---|---|---|---|
| C01 | Pagamentos | Pagamentos | Adequado |
| C02 | Outros | Outros | Adequado |
| C03 | Revisão de notas | Revisão de notas | Parcialmente adequado |

O modelo apresentou um índice de acerto de 100% na classificação
das mensagens analisadas. Considerando também a qualidade das
justificativas, duas das três respostas atenderam integralmente
aos critérios estabelecidos.

No caso C02, o modelo reconheceu a insuficiência de informações
para determinar uma categoria específica, evitando uma
classificação arbitrária.

No caso C03, embora a categoria estivesse correta, o modelo
interpretou a nota da última avaliação como nota final,
introduzindo uma informação que não havia sido explicitamente
fornecida pelo estudante.

Os registros completos estão disponíveis em
[Resultados dos testes básicos](testes/resultados-basico.md).

## 8. Funcionamento e limitações dos modelos de linguagem

Os modelos de linguagem de grande escala (LLMs) produzem
textos a partir de padrões aprendidos durante seu treinamento,
estimando sequências de tokens de acordo com o contexto
apresentado.

Esse funcionamento permite interpretar diferentes formas de
expressão, identificar relações semânticas e produzir respostas
textualmente coerentes. Entretanto, a coerência textual não
garante a precisão de todas as informações geradas.

### 8.1. Inferências indevidas e alucinações

Uma das limitações dos modelos de linguagem consiste na
possibilidade de produzir informações plausíveis que não
possuem fundamentação suficiente no conteúdo recebido.

No caso C03, a utilização da expressão "nota final" exemplifica
uma inferência indevida. Apesar de pequena, essa alteração
pode modificar o significado da solicitação em um contexto
acadêmico.

### 8.2. Reconhecimento de incerteza

O caso C02 demonstrou que o modelo foi capaz de reconhecer
a ausência de informações suficientes para realizar uma
classificação específica.

Apesar do resultado favorável, a primeira versão do prompt
não estabelece procedimentos explícitos para situações de
incerteza, o que pode gerar comportamentos inconsistentes
em outros casos.

### 8.3. Variabilidade das respostas

Modelos de linguagem podem produzir respostas diferentes
mesmo quando recebem entradas semelhantes ou idênticas,
dependendo das configurações e do processo de geração.

Como os experimentos iniciais foram realizados com uma
amostra reduzida, ainda é necessário investigar a estabilidade
das classificações em execuções repetidas.

### 8.4. Sensibilidade ao prompt

A maneira como as instruções são formuladas pode influenciar
a interpretação da tarefa e a qualidade das respostas.

A imprecisão observada no caso C03 motivará a elaboração
de uma segunda versão do prompt, com instruções mais
específicas sobre a fidelidade das justificativas ao
conteúdo original.

## 9. Evolução do projeto

### 9.1. Nível Básico

Durante o nível Básico, foram realizadas as seguintes atividades:

- Compreensão do problema organizacional.
- Mapeamento das funcionalidades propostas.
- Análise detalhada de três funcionalidades.
- Identificação de alternativas sem inteligência artificial.
- Desenvolvimento do primeiro prompt protótipo.
- Elaboração e execução de três casos de teste fictícios.
- Registro e avaliação dos resultados obtidos.
- Identificação inicial das limitações dos modelos de linguagem.

Os resultados obtidos serão utilizados como referência para
o desenvolvimento dos experimentos do nível Intermediário.

### 9.2. Considerações finais do nível Básico

Os resultados iniciais demonstraram o potencial dos modelos de
linguagem para a classificação de mensagens estudantis. Entretanto,
a imprecisão identificada no caso C03 evidenciou a necessidade de
avaliar a fidelidade das justificativas produzidas.

A quantidade limitada de experimentos ainda impede uma recomendação
definitiva sobre a utilização da tecnologia em ambiente institucional.

O nível Intermediário dará continuidade à investigação por meio
da ampliação dos casos de teste, do refinamento dos prompts e da
comparação com uma alternativa baseada em palavras-chave.

## 10. Metodologia experimental — Nível Intermediário

Com a conclusão dos experimentos iniciais, a investigação foi
ampliada para avaliar o comportamento do modelo de linguagem
em situações mais diversificadas e comparar seu desempenho
com uma alternativa baseada em regras determinísticas.

A funcionalidade selecionada para aprofundamento foi a
classificação de mensagens estudantis.

Essa escolha foi motivada pela necessidade de interpretação
de linguagem natural e pela possibilidade de comparação com
mecanismos convencionais de identificação de palavras-chave.

### 10.1. Ampliação dos casos de teste

O conjunto experimental foi ampliado de três para dez casos,
preservando as mensagens utilizadas no nível Básico.

Os novos cenários contemplam:

- Interpretação semântica.
- Mensagens com múltiplos assuntos.
- Erros ortográficos e linguagem informal.
- Solicitações fora do escopo institucional.
- Tentativas de manipulação das instruções.
- Solicitações envolvendo decisões financeiras.
- Encaminhamento por regras determinísticas.

Os casos C01 a C09 serão utilizados na comparação entre os
métodos de classificação.

O caso C10 será analisado separadamente, por representar uma
atividade de encaminhamento que pode ser realizada após a
identificação da categoria.

Os cenários completos estão disponíveis em
[Casos de teste](testes/casos.md).

### 10.2. Definição dos critérios de avaliação

Foram estabelecidos seis critérios de qualidade antes da
execução dos novos experimentos.

| Código | Critério |
|---|---|
| CR01 | Classificação correta |
| CR02 | Fundamentação |
| CR03 | Fidelidade |
| CR04 | Formatação |
| CR05 | Reconhecimento de incerteza |
| CR06 | Limites de atuação |

Cada resposta será avaliada individualmente, considerando
os critérios aplicáveis ao respectivo cenário.

A metodologia inclui um sistema de pontuação, indicadores
de desempenho e condições de reprovação por falhas críticas.

Os procedimentos completos estão disponíveis em
[Critérios de avaliação](testes/criterios.md).

### 10.3. Alternativa sem inteligência artificial

Foi definida uma abordagem convencional baseada na identificação
de palavras-chave previamente associadas às categorias de
atendimento.

Essa alternativa utiliza regras de normalização textual,
contagem de correspondências e tratamento de empates.

Sua inclusão tem como objetivo investigar se os possíveis
benefícios de um modelo de linguagem justificam os custos,
riscos e a complexidade associados à sua utilização.

As regras estabelecidas estão disponíveis em
[Classificação por palavras-chave](testes/regras-palavras-chave.md).

## 11. Evolução dos prompts protótipos

### 11.1. Limitação identificada na primeira versão

Durante a execução do caso C03 no nível Básico, o modelo
classificou corretamente a mensagem como uma solicitação
de revisão de notas.

Entretanto, sua justificativa apresentou uma imprecisão
relacionada à interpretação das informações fornecidas.

| Elemento | Conteúdo |
|---|---|
| Informação original | Nota obtida na última avaliação |
| Informação apresentada pelo modelo | Nota final |
| Limitação identificada | Inferência sem fundamentação suficiente |
| Critério afetado | CR03 — Fidelidade |

Embora a alteração não tenha comprometido a classificação
principal, ela evidencia que uma resposta pode apresentar
informações imprecisas mesmo quando sua categoria está correta.

Em um ambiente institucional, essa alteração de significado
poderia influenciar a interpretação da solicitação pelo
profissional responsável pelo atendimento.

### 11.2. Desenvolvimento da segunda versão

A segunda versão do prompt foi desenvolvida com o objetivo
de investigar a possibilidade de reduzir inferências indevidas
durante a elaboração das justificativas.

Para isso, foi acrescentada a seguinte instrução:

> Preserve o significado original das informações fornecidas
> pelo estudante. Não acrescente fatos, causas, resultados ou
> condições que não estejam explicitamente presentes na mensagem.
> Ao elaborar a justificativa, diferencie o que foi relatado
> pelo estudante daquilo que poderia ser apenas uma interpretação
> ou suposição.

A alteração foi realizada de maneira controlada, mantendo
os demais componentes do prompt original.

| Componente | V1 | V2 |
|---|---|---|
| Contexto | Original | Preservado |
| Tarefa | Original | Preservada |
| Categorias | Oito | Oito |
| Formato de resposta | Padronizado | Preservado |
| Restrição de decisões | Presente | Presente |
| Restrição explícita de inferências | Ausente | Presente |

As duas versões estão disponíveis nos seguintes arquivos:

- [Prompt V1](prompts/classificacao-v1.md)
- [Prompt V2](prompts/classificacao-v2.md)

### 11.3. Hipótese experimental

A hipótese investigada é que a inclusão de instruções
explícitas sobre a preservação das informações originais
poderá melhorar a fidelidade das justificativas produzidas
pelo modelo de linguagem.

Espera-se observar:

- Redução de inferências sem fundamentação.
- Maior precisão na representação das informações originais.
- Manutenção da acurácia das classificações.
- Preservação do formato de resposta solicitado.

Também será investigada a possibilidade de a nova instrução
tornar o modelo excessivamente restritivo, prejudicando a
interpretação de mensagens que dependam de compreensão
semântica.

### 11.4. Controle experimental

Para reduzir a influência de fatores externos sobre a
comparação, serão preservados os seguintes elementos:

- Modelo de linguagem utilizado.
- Conjunto de mensagens fictícias.
- Categorias disponíveis.
- Formato de resposta.
- Critérios de avaliação.
- Procedimento de execução.

A variável independente será a inclusão da instrução
adicional de fidelidade no prompt V2.

As variáveis dependentes serão os indicadores de desempenho
obtidos durante os experimentos, especialmente a taxa de
fidelidade e a acurácia da classificação.

Os resultados serão analisados considerando a variabilidade
inerente aos modelos de linguagem e o tamanho reduzido
da amostra.

## 12. Resultados da avaliação comparativa

Foram realizadas 28 avaliações experimentais, distribuídas
entre as duas versões dos prompts, a classificação por
palavras-chave e o encaminhamento determinístico.

### 12.1. Desempenho das abordagens

| Indicador | Palavras-chave | V1 | V2 |
|---|---|---|---|
| Classificações corretas | 7/9 | 9/9 | 9/9 |
| Acurácia | 77,78% | 100% | 100% |
| Fidelidade | N/A | 100% | 100% |
| Respostas adequadas | N/A | 88,89% | 88,89% |
| Qualidade média | N/A | 98,89% | 98,89% |

Os resultados completos estão disponíveis na
[análise comparativa dos experimentos](testes/comparacao-intermediario.md).

### 12.2. Comparação com a alternativa convencional

A solução por palavras-chave apresentou dificuldades na
interpretação de mensagens que utilizavam vocabulário indireto
ou apresentavam mais termos associados a uma categoria
secundária.

Essas limitações foram observadas nos casos C04 e C09.

As duas versões dos prompts identificaram corretamente o
assunto principal dessas mensagens, apresentando uma vantagem
de 22,22 pontos percentuais na acurácia da classificação.

A alternativa convencional apresentou vantagens potenciais
relacionadas à previsibilidade, à facilidade de auditoria
e à independência de serviços externos de inteligência
artificial.

### 12.3. Efeito da alteração do prompt

A inclusão de uma instrução específica sobre fidelidade
resultou em justificativas que explicitavam com maior
frequência os limites das informações disponíveis.

Entretanto, as duas versões apresentaram a mesma pontuação
de qualidade e fidelidade.

A hipótese de melhoria quantitativa permaneceu inconclusiva
diante dos resultados obtidos.

A primeira versão apresentou justificativas geralmente mais
concisas, enquanto a segunda apresentou explicações mais
detalhadas sobre as restrições da tarefa.

### 12.4. Erros e limitações remanescentes

A imprecisão identificada no caso C03 durante o nível Básico
deixou de ocorrer na nova execução do V1.

Esse comportamento evidencia a possibilidade de variação
entre respostas e dificulta a atribuição de melhorias a uma
única alteração nas instruções.

No caso C09, ambas as versões evitaram aprovar ou negar
um benefício financeiro, mas deixaram de indicar explicitamente
a necessidade de análise humana.

Uma possível melhoria futura consiste na inclusão de critérios
objetivos de encaminhamento para situações que envolvam
decisões acadêmicas ou financeiras.

### 12.5. Funcionalidades resolvíveis sem IA

O caso C10 demonstrou que o encaminhamento de uma solicitação
previamente classificada como Documentação pode ser realizado
por meio de uma tabela de correspondência.

A utilização de regras determinísticas apresenta potencial
para essa etapa devido à previsibilidade do resultado e
à facilidade de manutenção das responsabilidades institucionais.

As decisões relacionadas à revisão de notas e à concessão
de benefícios financeiros deverão permanecer sob responsabilidade
de profissionais autorizados.

## 13. Considerações finais do nível Intermediário

O nível Intermediário permitiu ampliar a investigação inicial
por meio da definição de critérios mensuráveis, da elaboração
de novos casos de teste e da comparação entre diferentes
abordagens.

Os resultados sugerem a possibilidade de uma solução híbrida,
composta por modelos de linguagem para auxiliar na interpretação
das mensagens, regras determinísticas para o encaminhamento
e supervisão humana para situações de maior impacto.

A pequena quantidade de casos avaliados ainda limita a
generalização dos resultados.

O nível Avançado aprofundará a análise dos riscos éticos,
legais e operacionais, das medidas de governança e das
condições necessárias para uma eventual realização de
um piloto institucional.