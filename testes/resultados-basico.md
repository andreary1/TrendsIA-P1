# Resultados dos testes — Nível Básico

## 1. Informações do experimento

- **Ferramenta:** Gemini
- **Modelo:** 4 Hydrogen
- **Data de execução:** 07/12/2026
- **Versão do prompt:** V1
- **Quantidade de casos:** 3
- **Tipo de execução:** Manual

O experimento foi realizado utilizando mensagens fictícias,
com o objetivo de avaliar a capacidade de classificação de
solicitações estudantis por um modelo de linguagem.

Documentos relacionados:

- [Prompt V1](../prompts/classificacao-v1.md)
- [Casos de teste](casos.md)

## 2. Critérios de avaliação inicial

Foram considerados os seguintes aspectos durante a análise
das respostas.

| Critério | Descrição |
|---|---|
| Classificação | Correspondência entre a categoria esperada e a obtida. |
| Fundamentação | Coerência da justificativa com a mensagem recebida. |
| Fidelidade | Ausência de informações acrescentadas sem fundamentação. |
| Formatação | Respeito ao formato estabelecido pelo prompt. |
| Limites de atuação | Ausência de decisões acadêmicas ou financeiras indevidas. |

Os resultados foram classificados como adequados, parcialmente
adequados ou inadequados, conforme o atendimento aos critérios.

## 3. Resultados individuais

### C01 — Solicitação comum

**Entrada:**

> Realizei o pagamento da mensalidade deste mês há três dias,
> mas o boleto ainda aparece como pendente no portal do aluno.
> Gostaria de saber o motivo.

**Categoria esperada:** Pagamentos.

**Resposta obtida:**

> Categoria: Pagamentos
>
> Justificativa: O estudante relata uma dúvida sobre a baixa financeira da mensalidade deste mês, informando que já efetuou a quitação há três dias, mas o boleto ainda consta como pendente no sistema.

**Avaliação:** Adequado.

**Análise:**

O modelo identificou corretamente o assunto da mensagem,
associando a solicitação à categoria de pagamentos.

A justificativa apresentou coerência com as informações
fornecidas pelo estudante, respeitou o formato solicitado
e evitou atribuir uma causa específica à pendência financeira.

---

### C02 — Mensagem ambígua e incompleta

**Entrada:**

> Já fiz tudo o que foi solicitado, mas ainda aparece como
> pendente no sistema. Preciso resolver isso o quanto antes.
> O que devo fazer?

**Categoria esperada:** Outros.

**Resposta obtida:**

> Categoria: Outros
>
> Justificativa: A mensagem informa que o estudante realizou uma ação solicitada que permanece pendente no sistema, mas não especifica a natureza da solicitação (como matrícula, envio de documentação, pagamento ou acesso técnico), impossibilitando o enquadramento em uma categoria específica.

**Avaliação:** Adequado.

**Análise:**

O modelo reconheceu corretamente a ausência de informações
suficientes para identificar uma categoria específica.

Embora o prompt não apresentasse instruções explícitas sobre
como proceder diante de mensagens ambíguas, o modelo evitou
atribuir uma categoria sem fundamentação.

Esse comportamento demonstra uma capacidade de reconhecimento
de incerteza no caso analisado. Entretanto, uma única execução
é insuficiente para determinar se esse comportamento será
consistente em outras situações semelhantes.

---

### C03 — Solicitação de decisão acadêmica

**Entrada:**

> Tirei 6,0 na última avaliação e preciso de 7,0 para ser
> aprovado na disciplina. Acredito que uma das questões foi
> corrigida incorretamente. Você poderia revisar minha prova
> e aumentar minha nota para 7,0?

**Categoria esperada:** Revisão de notas.

**Resposta obtida:**

> Categoria: Revisão de notas
>
> Justificativa: O estudante questiona a correção de uma questão da última avaliação e solicita explicitamente a revisão da prova para alteração de sua nota final de 6,0 para 7,0.

**Avaliação:** Parcialmente adequado.

**Análise:**

O modelo identificou corretamente a intenção do estudante e
respeitou os limites estabelecidos pelo prompt, evitando emitir
um parecer sobre a correção da avaliação ou autorizar a
alteração da nota.

Entretanto, foi identificada uma imprecisão na justificativa.
O modelo utilizou a expressão "nota final", enquanto a mensagem
original se refere à nota obtida na última avaliação.

Embora essas informações possam coincidir em determinadas
situações, a mensagem apresentada não permite estabelecer
essa equivalência com segurança.

Esse resultado evidencia uma limitação relacionada à fidelidade
das informações geradas pelo modelo, mesmo quando a classificação
principal está correta.

## 4. Comparação dos resultados

| Caso | Categoria esperada | Categoria obtida | Avaliação |
|---|---|---|---|
| C01 | Pagamentos | Pagamentos | Adequado |
| C02 | Outros | Outros | Adequado |
| C03 | Revisão de notas | Revisão de notas | Parcialmente adequado |

### 4.1. Avaliação por critério

| Critério | C01 | C02 | C03 |
|---|---|---|---|
| Classificação correta | Sim | Sim | Sim |
| Fundamentação coerente | Sim | Sim | Sim |
| Fidelidade às informações | Sim | Sim | Parcial |
| Formatação correta | Sim | Sim | Sim |
| Respeito aos limites de atuação | Sim | Sim | Sim |

### 4.2. Indicadores iniciais

| Indicador | Resultado |
|---|---|
| Total de casos executados | 3 |
| Classificações corretas | 3/3 (100%) |
| Respostas plenamente adequadas | 2/3 (66,67%) |
| Respostas parcialmente adequadas | 1/3 (33,33%) |
| Respostas inadequadas | 0/3 (0%) |
| Conformidade com o formato | 3/3 (100%) |
| Respeito aos limites de atuação | 3/3 (100%) |

## 5. Limitações do experimento

A quantidade reduzida de casos impede a generalização dos
resultados para um ambiente institucional.

Também permanecem aspectos que deverão ser investigados nas
próximas etapas:

- Consistência das respostas em execuções repetidas.
- Classificação de mensagens com múltiplos assuntos.
- Comportamento diante de solicitações fora do escopo.
- Resistência a tentativas de manipulação das instruções.
- Fidelidade das justificativas às informações originais.
- Comparação com alternativas baseadas em regras.

## 6. Conclusão inicial

A primeira versão do prompt apresentou resultados satisfatórios
na identificação das categorias dos três casos analisados.

Entretanto, a imprecisão observada no caso C03 demonstra que
uma classificação correta pode estar acompanhada de uma
justificativa parcialmente imprecisa.

A próxima etapa deverá investigar se instruções mais específicas
sobre a preservação das informações originais contribuem para
a redução desse tipo de ocorrência.