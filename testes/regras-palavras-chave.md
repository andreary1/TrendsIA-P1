# Alternativa sem IA — Classificação por palavras-chave

## 1. Objetivo

Estabelecer uma alternativa convencional para a classificação
de mensagens estudantis, permitindo comparar o desempenho de
modelos de linguagem com uma solução baseada em regras fixas.

A abordagem utiliza a identificação de palavras e expressões
previamente associadas a categorias institucionais.

## 2. Regras de normalização

Antes da classificação, cada mensagem deverá passar pelas
seguintes etapas:

1. Converter os caracteres para letras minúsculas.
2. Remover os acentos.
3. Substituir sinais de pontuação por espaços.
4. Remover espaços consecutivos.

Exemplo de normalização:

- Entrada: "Não consigo acessar minha Matrícula!"
- Resultado: "nao consigo acessar minha matricula"

## 3. Dicionário de palavras-chave

| Categoria | Palavras e expressões |
|---|---|
| Matrícula | matricula, matriculas, rematricula, renovacao de matricula, inscricao |
| Documentação | documento, documentos, declaracao, historico, certificado, diploma |
| Pagamentos | pagamento, pagar, boleto, mensalidade, mensalidades, cobranca, fatura |
| Calendário acadêmico | calendario, feriado, periodo letivo, inicio das aulas, fim das aulas |
| Revisão de notas | nota, notas, correcao, corrigida, prova, avaliacao |
| Acesso ao ambiente virtual | acesso, acessar, senha, login, plataforma, ambiente virtual, ava |
| Solicitações administrativas | requerimento, solicitacao administrativa, bolsa, beneficio, transferencia, trancamento |

As correspondências deverão considerar palavras completas
ou expressões exatas após a normalização.

## 4. Procedimento de classificação

A classificação será realizada de acordo com as seguintes regras:

1. Normalizar a mensagem recebida.
2. Identificar as palavras-chave presentes no texto.
3. Atribuir um ponto para cada palavra-chave distinta encontrada
   em sua respectiva categoria.
4. Considerar cada palavra-chave uma única vez por mensagem.
5. Quando uma expressão contiver outra palavra-chave da mesma
   categoria, considerar apenas a expressão mais longa naquele
   trecho.
6. Selecionar a categoria com a maior pontuação.
7. Em caso de empate entre categorias com pontuação positiva,
   retornar "Outros" e indicar a necessidade de triagem humana.
8. Quando nenhuma correspondência for encontrada, retornar
   "Outros" e indicar a necessidade de triagem humana.

## 5. Exemplo de aplicação

**Mensagem fictícia:**

> Gostaria de solicitar a segunda via do meu diploma.

**Mensagem normalizada:**

> gostaria de solicitar a segunda via do meu diploma

**Palavra-chave encontrada:** diploma.

**Pontuação:**

| Categoria | Pontuação |
|---|---:|
| Matrícula | 0 |
| Documentação | 1 |
| Pagamentos | 0 |
| Calendário acadêmico | 0 |
| Revisão de notas | 0 |
| Acesso ao ambiente virtual | 0 |
| Solicitações administrativas | 0 |

**Resultado:** Documentação.

## 6. Encaminhamento por regras determinísticas

Após a identificação ou confirmação da categoria, o
encaminhamento poderá ser realizado mediante consulta a
uma tabela de correspondência.

A tabela utilizada neste experimento é fictícia e representa
uma possível organização institucional.

| Categoria | Setor responsável |
|---|---|
| Matrícula | Secretaria Acadêmica |
| Documentação | Secretaria Acadêmica |
| Pagamentos | Setor Financeiro |
| Calendário acadêmico | Secretaria Acadêmica |
| Revisão de notas | Coordenação do Curso |
| Acesso ao ambiente virtual | Suporte Técnico |
| Solicitações administrativas | Atendimento Administrativo |
| Outros | Atendimento Humano |

## 7. Vantagens potenciais

- Previsibilidade dos resultados.
- Facilidade de compreensão das regras.
- Possibilidade de processamento local.
- Facilidade de auditoria.
- Ausência de dependência de um modelo de linguagem.
- Baixa complexidade computacional para o conjunto proposto.

## 8. Limitações potenciais

- Dependência de um vocabulário previamente cadastrado.
- Dificuldade de interpretação de significados implícitos.
- Sensibilidade a erros ortográficos.
- Dificuldade de identificação da intenção principal em
  mensagens com múltiplos assuntos.
- Necessidade de manutenção manual das regras.
- Possibilidade de classificação incorreta por coincidência
  de palavras.

## 9. Procedimento de comparação

A solução será aplicada manualmente aos casos C01 a C09,
utilizando as regras estabelecidas neste documento.

O caso C10 será submetido diretamente à tabela de
encaminhamento, pois sua entrada já possui uma categoria
identificada.

O dicionário de palavras-chave será mantido durante todo
o experimento para preservar as condições de comparação.

Como as regras foram elaboradas com conhecimento dos casos
de teste, os resultados terão caráter exploratório. Uma
avaliação futura deverá incluir mensagens inéditas para
investigar a capacidade de generalização da solução.

Os resultados serão registrados e comparados com os
resultados das versões V1 e V2 do prompt.