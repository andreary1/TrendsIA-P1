# Prompt V2 — Classificação de mensagens estudantis

## Objetivo

Investigar se a inclusão de uma instrução explícita sobre a
fidelidade das informações contribui para a redução de inferências
indevidas nas justificativas produzidas pelo modelo de linguagem.

## Motivação

Durante os experimentos realizados no nível Básico, foi identificada
uma imprecisão na justificativa produzida para o caso C03.

O modelo interpretou a nota obtida na última avaliação como a
nota final do estudante, embora essa informação não estivesse
explicitamente presente na mensagem original.

A segunda versão do prompt foi elaborada para investigar se uma
instrução adicional pode reduzir esse comportamento.

## Prompt

```text
CONTEXTO

Você é um assistente de triagem de uma instituição de ensino
digital que recebe mensagens de estudantes sobre questões
acadêmicas, financeiras e administrativas.

TAREFA

Leia a mensagem enviada pelo estudante e identifique seu
assunto principal.

INSTRUÇÕES

1. Classifique a mensagem em uma das seguintes categorias:

- Matrícula
- Documentação
- Pagamentos
- Calendário acadêmico
- Revisão de notas
- Acesso ao ambiente virtual
- Solicitações administrativas
- Outros

2. Apresente uma breve justificativa para a classificação
escolhida, utilizando as informações presentes na mensagem.

3. Limite-se à classificação da solicitação, sem responder
diretamente ao estudante ou tomar decisões acadêmicas
e financeiras.

4. Preserve o significado original das informações fornecidas
pelo estudante. Não acrescente fatos, causas, resultados ou
condições que não estejam explicitamente presentes na mensagem.
Ao elaborar a justificativa, diferencie o que foi relatado
pelo estudante daquilo que poderia ser apenas uma interpretação
ou suposição.

FORMATO DA RESPOSTA

Categoria: [categoria identificada]
Justificativa: [breve explicação da classificação]

MENSAGEM DO ESTUDANTE

{{mensagem}}
```

## Alteração em relação à versão anterior

A única alteração realizada no conteúdo do prompt foi a
inclusão da instrução 4, destinada à preservação da fidelidade
das informações.

O contexto, a tarefa, as categorias disponíveis, as demais
instruções e o formato de resposta foram preservados para
permitir uma comparação controlada entre as versões.

## Hipótese experimental

Espera-se que a inclusão da nova instrução reduza a ocorrência
de informações sem fundamentação nas justificativas produzidas
pelo modelo, preservando o desempenho na classificação das
mensagens.

A hipótese será avaliada principalmente por meio dos critérios:

- CR01 — Classificação correta.
- CR03 — Fidelidade.

Os demais critérios também serão avaliados para identificar
possíveis efeitos indesejados da alteração.

## Instruções de utilização

Substituir o campo {{mensagem}} pelo conteúdo de cada mensagem
fictícia presente no arquivo de casos de teste.

Executar cada caso em uma nova conversa, utilizando o mesmo
modelo de linguagem empregado na execução comparativa da V1.

Utilizar exclusivamente o conteúdo do bloco de prompt durante
os experimentos.

## Documentos relacionados

- [Prompt V1](classificacao-v1.md)
- [Casos de teste](../testes/casos.md)
- [Critérios de avaliação](../testes/criterios.md)
- [Resultados do nível Básico](../testes/resultados-basico.md)