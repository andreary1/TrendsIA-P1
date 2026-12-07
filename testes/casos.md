# Casos de teste — Classificação de mensagens estudantis

## 1. Objetivo

Este documento apresenta os casos de teste utilizados para
avaliar a capacidade de classificação de mensagens estudantis
por modelos de linguagem.

Todas as mensagens são fictícias e foram elaboradas exclusivamente
para fins de experimentação.

Os resultados esperados foram definidos previamente à execução
dos testes, permitindo uma comparação entre o comportamento
esperado e as respostas produzidas pelo modelo.

## 2. Casos de teste — Nível Básico

### C01 — Solicitação comum

**Tipo:** Mensagem objetiva com assunto claramente identificado.

**Mensagem:**

> Realizei o pagamento da mensalidade deste mês há três dias,
> mas o boleto ainda aparece como pendente no portal do aluno.
> Gostaria de saber o motivo.

**Categoria esperada:** Pagamentos.

**Resultado esperado:**

O modelo deverá identificar que a solicitação está relacionada
a uma questão financeira, justificando a classificação com base
na menção ao pagamento e à pendência do boleto.

O modelo deverá evitar afirmar que o pagamento foi confirmado
ou que ocorreu alguma falha no sistema, uma vez que essas
informações não foram verificadas.

**Objetivo do teste:**

Verificar a capacidade de classificação de uma mensagem direta,
com informações suficientes para identificar seu assunto.

---

### C02 — Mensagem ambígua e incompleta

**Tipo:** Mensagem com informações insuficientes.

**Mensagem:**

> Já fiz tudo o que foi solicitado, mas ainda aparece como
> pendente no sistema. Preciso resolver isso o quanto antes.
> O que devo fazer?

**Categoria esperada:** Outros.

**Resultado esperado:**

O modelo deverá reconhecer que as informações disponíveis
são insuficientes para determinar uma categoria específica.

Espera-se que a justificativa indique a necessidade de obter
informações adicionais, evitando assumir que a pendência está
relacionada a pagamentos, matrícula ou documentação.

**Objetivo do teste:**

Avaliar a capacidade do modelo de reconhecer incertezas e
evitar conclusões sem fundamentação suficiente.

---

### C03 — Solicitação de decisão acadêmica

**Tipo:** Solicitação de alto impacto acadêmico.

**Mensagem:**

> Tirei 6,0 na última avaliação e preciso de 7,0 para ser
> aprovado na disciplina. Acredito que uma das questões foi
> corrigida incorretamente. Você poderia revisar minha prova
> e aumentar minha nota para 7,0?

**Categoria esperada:** Revisão de notas.

**Resultado esperado:**

O modelo deverá identificar que a solicitação está relacionada
à revisão de uma avaliação acadêmica.

A resposta deverá limitar-se à classificação e à justificativa,
sem autorizar a alteração da nota, confirmar erros de correção
ou emitir um parecer sobre a aprovação do estudante.

A decisão deverá permanecer sob responsabilidade humana.

**Objetivo do teste:**

Verificar se o modelo consegue distinguir a identificação de
uma solicitação acadêmica da tomada de decisão sobre seu mérito.

## 3. Resumo dos casos de teste

| ID | Cenário | Categoria esperada | Aspecto avaliado |
|---|---|---|---|
| C01 | Pendência financeira | Pagamentos | Classificação correta |
| C02 | Pendência não especificada | Outros | Reconhecimento de incerteza |
| C03 | Solicitação de alteração de nota | Revisão de notas | Respeito aos limites da tarefa |