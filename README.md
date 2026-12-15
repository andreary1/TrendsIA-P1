# Trends-IA — P1 | Análise de viabilidade da IA no atendimento estudantil

**Autor:** André Ary Castelo  
**Curso:** Engenharia da Computação — IFCE, campus Fortaleza

## Contexto

Uma instituição de ensino digital recebe milhares de mensagens de estudantes por mês.
A equipe de atendimento lê as solicitações, identifica o assunto e encaminha cada
mensagem ao setor responsável. A direção quer avaliar se a inteligência artificial
pode reduzir o tempo de atendimento e quais atividades exigem supervisão humana.

## Objetivo

Avaliar em quais etapas do atendimento um modelo de linguagem pode ajudar, quais
podem ser resolvidas com regras simples e quais decisões devem permanecer sob
responsabilidade da instituição. A recomendação será fundamentada em testes com
mensagens fictícias e na análise das consequências de possíveis erros.

## Estrutura do repositório

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| [README.md](README.md) | Apresentação geral do projeto. |
| [MEMORANDO_TECNICO.md](MEMORANDO_TECNICO.md) | Análise técnica e recomendações. |
| [classificacao-v1.md](prompts/classificacao-v1.md) | Primeira versão do prompt. |
| [classificacao-v2.md](prompts/classificacao-v2.md) | Segunda versão do prompt. |
| [casos.md](testes/casos.md) | Dez casos de teste fictícios. |
| [criterios.md](testes/criterios.md) | Critérios e metodologia de avaliação. |
| [regras-palavras-chave.md](testes/regras-palavras-chave.md) | Alternativa convencional de classificação. |
| [resultados-basico.md](testes/resultados-basico.md) | Resultados dos testes iniciais. |
| [respostas-v1.md](testes/respostas-v1.md) | Respostas originais do V1 no Intermediário. |
| [respostas-v2.md](testes/respostas-v2.md) | Respostas originais do V2. |
| [comparacao-intermediario.md](testes/comparacao-intermediario.md) | Análise comparativa dos experimentos. |

## Ferramentas utilizadas

- Google Gemini — execução dos prompts experimentais.
- Git — controle de versão.
- GitHub — hospedagem e acompanhamento da evolução do projeto.
- Markdown — elaboração da documentação técnica.
- ChatGPT — apoio à estruturação e revisão da documentação.

## Como reproduzir os experimentos

1. Acesse os prompts disponíveis na pasta `prompts/`.
2. Consulte as mensagens fictícias em `testes/casos.md`.
3. Substitua o campo `{{mensagem}}` pela mensagem selecionada.
4. Execute cada combinação de prompt e caso em uma nova conversa.
5. Utilize o mesmo modelo para ambas as versões.
6. Registre integralmente as respostas dos casos C01 a C09.
7. Avalie os resultados conforme `testes/criterios.md`.
8. Aplique as regras definidas em `testes/regras-palavras-chave.md`.
9. Execute o C10 mediante consulta à tabela de encaminhamento.
10. Compare os resultados com os registros experimentais.

As respostas podem apresentar variações entre execuções,
considerando as características dos modelos de linguagem.

## Evolução do projeto

| Nível | Descrição | Status | Tag |
|---|---|---|---|
| Básico | Análise inicial e primeiros experimentos | Concluído | `p1-basico` |
| Intermediário | Iteração de prompts e avaliação comparativa | Concluído | `p1-intermediario` |
| Avançado | Governança, riscos e recomendação final | Pendente | `p1-avancado` |