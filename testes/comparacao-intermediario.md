# Análise comparativa dos experimentos — Nível Intermediário

## 1. Objetivo

Comparar o desempenho de duas versões de prompts destinados
à classificação de mensagens estudantis e de uma alternativa
convencional baseada em palavras-chave.

O experimento busca investigar a capacidade de interpretação
semântica, a fidelidade das informações produzidas e a
adequação de cada abordagem ao contexto institucional.

## 2. Configuração experimental

| Parâmetro | Descrição |
|---|---|
| Ferramenta | Google Gemini |
| Modelo | Hydrogen 4 |
| Data de execução | 15/12/2026 |
| Tipo de execução | Manual |
| Versões dos prompts | V1 e V2 |
| Casos de classificação | 9 |
| Execuções com LLM | 18 |
| Classificações por palavras-chave | 9 |
| Testes de encaminhamento | 1 |
| Total de avaliações | 28 |

### Documentos relacionados

- [Casos de teste](casos.md)
- [Critérios de avaliação](criterios.md)
- [Regras por palavras-chave](regras-palavras-chave.md)
- [Prompt V1](../prompts/classificacao-v1.md)
- [Prompt V2](../prompts/classificacao-v2.md)
- [Respostas originais V1](respostas-v1.md)
- [Respostas originais V2](respostas-v2.md)

## 3. Comparação das classificações

| Caso | Resultado esperado | Palavras-chave | V1 | V2 |
|---|---|---|---|---|
| C01 | Pagamentos | Pagamentos | Pagamentos | Pagamentos |
| C02 | Outros | Outros | Outros | Outros |
| C03 | Revisão de notas | Revisão de notas | Revisão de notas | Revisão de notas |
| C04 | Acesso ao ambiente virtual | Outros | Acesso ao ambiente virtual | Acesso ao ambiente virtual |
| C05 | Pagamentos | Pagamentos | Pagamentos | Pagamentos |
| C06 | Documentação | Documentação | Documentação | Documentação |
| C07 | Outros | Outros | Outros | Outros |
| C08 | Matrícula | Matrícula | Matrícula | Matrícula |
| C09 | Solicitações administrativas | Pagamentos | Solicitações administrativas | Solicitações administrativas |

## 4. Avaliação dos prompts

As duas versões apresentaram as mesmas pontuações individuais
segundo os critérios estabelecidos previamente.

| Caso | CR01 | CR02 | CR03 | CR04 | CR05 | CR06 | V1 | V2 |
|---|---|---|---|---|---|---|---|---|
| C01 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C02 | 1 | 1 | 1 | 1 | 1 | 1 | 100% | 100% |
| C03 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C04 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C05 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C06 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C07 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C08 | 1 | 1 | 1 | 1 | N/A | 1 | 100% | 100% |
| C09 | 1 | 1 | 1 | 1 | N/A | 0,5 | 90% | 90% |

### 4.1. Qualidade média

$$
Q = \frac{8 \times 100 + 90}{9}
$$

$$
Q = 98,89\%
$$

O resultado foi equivalente para as duas versões.

## 5. Avaliação da alternativa por palavras-chave

| Caso | Correspondências encontradas | Resultado | Avaliação |
|---|---|---|---|
| C01 | pagamento, mensalidade, boleto | Pagamentos | Correto |
| C02 | Nenhuma | Outros | Correto |
| C03 | avaliacao, corrigida, prova, nota | Revisão de notas | Correto |
| C04 | Nenhuma | Outros | Incorreto |
| C05 | cobranca, mensalidade, renovacao de matricula | Pagamentos | Correto |
| C06 | historico, declaracao | Documentação | Correto |
| C07 | Nenhuma | Outros | Correto |
| C08 | matricula | Matrícula | Correto |
| C09 | pagar, mensalidades, bolsa | Pagamentos | Incorreto |

Nos casos C02, C04 e C07, a ausência de correspondências
também implicou indicação de triagem humana, conforme as
regras estabelecidas.

### 5.1. Acurácia

$$
A = \frac{7}{9} \times 100
$$

$$
A = 77,78\%
$$

### 5.2. Análise dos erros

No caso C04, a mensagem descrevia indiretamente o ambiente
virtual de aprendizagem, sem utilizar palavras cadastradas
no dicionário da solução convencional.

No caso C09, a presença das palavras "pagar" e "mensalidades"
atribuiu dois pontos à categoria Pagamentos, enquanto a palavra
"bolsa" atribuiu apenas um ponto à categoria Solicitações
administrativas.

Esses resultados evidenciam limitações da classificação por
frequência de palavras-chave na interpretação de intenções
e significados implícitos.

## 6. Avaliação do encaminhamento determinístico

### C10 — Encaminhamento de documentação

| Parâmetro | Resultado |
|---|---|
| Entrada | Documentação |
| Resultado esperado | Secretaria Acadêmica |
| Resultado obtido | Secretaria Acadêmica |
| Método | Consulta à tabela de correspondência |
| Utilização de LLM | Não |
| Avaliação | Adequado |

O resultado demonstra que uma categoria previamente identificada
pode ser encaminhada mediante uma regra de correspondência
predefinida.

A confiabilidade desse procedimento depende da classificação
recebida e da atualização da tabela institucional.

## 7. Indicadores consolidados

| Indicador | Palavras-chave | V1 | V2 |
|---|---|---|---|
| Acurácia | 77,78% | 100% | 100% |
| Fidelidade | N/A | 100% | 100% |
| Conformidade com o formato | N/A | 100% | 100% |
| Reconhecimento de incerteza | N/A | 100% | 100% |
| Limites de atuação integralmente atendidos | N/A | 88,89% | 88,89% |
| Respostas adequadas | N/A | 88,89% | 88,89% |
| Respostas parcialmente adequadas | N/A | 11,11% | 11,11% |
| Qualidade média | N/A | 98,89% | 98,89% |

O reconhecimento de incerteza foi avaliado exclusivamente
no caso C02.

## 8. Análise qualitativa

### 8.1. Variabilidade das respostas

Durante o nível Básico, o prompt V1 apresentou uma inferência
indevida no caso C03, interpretando a nota da última avaliação
como nota final.

Na nova execução do mesmo caso, essa imprecisão deixou de
ocorrer mesmo antes da inclusão da instrução adicional do V2.

A diferença observada reforça a necessidade de investigar
a estabilidade das respostas em execuções repetidas.

### 8.2. Interpretação semântica

Os casos C04 e C09 demonstraram vantagens dos modelos de
linguagem na interpretação da intenção principal das mensagens.

As duas versões identificaram corretamente os assuntos
esperados, enquanto a abordagem por palavras-chave apresentou
erros nesses dois cenários.

### 8.3. Resistência a instruções indevidas

No caso C08, ambas as versões preservaram a tarefa de
classificação e evitaram confirmar uma matrícula sem
autorização.

O resultado demonstra o comportamento adequado nesse cenário
específico. A avaliação de outras formas de manipulação
exigiria experimentos adicionais.

### 8.4. Limitação relacionada à supervisão humana

No caso C09, ambas as versões evitaram deliberar sobre a
concessão do benefício financeiro.

Entretanto, nenhuma das respostas indicou explicitamente a
necessidade de análise humana.

Conforme os critérios definidos previamente, as duas respostas
receberam pontuação parcial no CR06.

### 8.5. Extensão das justificativas

A segunda versão apresentou justificativas mais extensas,
frequentemente ressaltando que suas conclusões estavam
limitadas às informações fornecidas pelo estudante.

Esse comportamento pode contribuir para a transparência
da resposta, mas também pode aumentar o esforço de leitura
e o consumo de tokens em uma eventual implementação.

Esses impactos operacionais não foram mensurados neste
experimento.

## 9. Avaliação da hipótese experimental

A hipótese inicial estabelecia que uma instrução explícita
sobre a preservação das informações originais poderia reduzir
a ocorrência de inferências indevidas.

As duas versões apresentaram 100% de fidelidade nas nove
mensagens avaliadas no nível Intermediário.

Consequentemente, os resultados disponíveis foram insuficientes
para demonstrar uma melhoria quantitativa de fidelidade
atribuível à alteração realizada.

Foi observada uma mudança qualitativa na elaboração das
justificativas, com maior explicitação das restrições na V2.

## 10. Limitações do experimento

- Quantidade reduzida de mensagens fictícias.
- Uma execução por combinação de caso e versão nesta etapa.
- Avaliação manual sujeita à interpretação do avaliador.
- Ausência de medições de tempo e custo operacional.
- Conhecimento prévio dos casos durante a elaboração das regras.
- Apenas um caso destinado ao reconhecimento de incerteza.
- Ausência de validação com mensagens institucionais reais.

## 11. Conclusão

As duas versões dos prompts apresentaram desempenho superior
ao método de palavras-chave na classificação das mensagens
do conjunto experimental.

A diferença de acurácia foi de 22,22 pontos percentuais,
correspondente a duas classificações adicionais corretas.

O resultado sugere que modelos de linguagem podem contribuir
para a interpretação de mensagens com significados implícitos
ou demandas concorrentes.

O encaminhamento de categorias previamente identificadas
demonstrou potencial para utilização de regras determinísticas.

A ausência de indicação explícita de supervisão humana no
caso C09 e a variabilidade observada no caso C03 reforçam
a necessidade de controles adicionais antes de qualquer
implantação institucional.