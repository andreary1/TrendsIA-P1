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

| Arquivo | Descrição |
|---|---|
| [README.md](README.md) | Apresentação geral do projeto. |
| [MEMORANDO_TECNICO.md](MEMORANDO_TECNICO.md) | Análise técnica das funcionalidades propostas. |
| [prompts/classificacao-v1.md](prompts/classificacao-v1.md) | Primeira versão do prompt de classificação. |
| [testes/casos.md](testes/casos.md) | Mensagens fictícias e resultados esperados. |
| [testes/resultados-basico.md](testes/resultados-basico.md) | Registro e análise dos experimentos iniciais. |

## Ferramentas utilizadas

- Google Gemini — execução dos prompts experimentais.
- Git — controle de versão.
- GitHub — hospedagem e acompanhamento da evolução do projeto.
- Markdown — elaboração da documentação técnica.
- ChatGPT — apoio à estruturação e revisão da documentação.

## Como reproduzir os testes

1. Acesse o arquivo [classificacao-v1.md](prompts/classificacao-v1.md).
2. Copie o conteúdo do prompt.
3. Selecione uma mensagem disponível em [casos.md](testes/casos.md).
4. Substitua o campo `{{mensagem}}` pela mensagem selecionada.
5. Abra uma nova conversa no Google Gemini.
6. Execute o prompt completo.
7. Registre a resposta obtida.
8. Compare o resultado com os critérios e resultados esperados.
9. Repita o procedimento para os demais casos.

Devido à natureza probabilística dos modelos de linguagem,
as respostas podem apresentar variações entre execuções.

## Evolução do projeto

| Nível | Descrição | Status |
|---|---|---|
| Básico | Análise inicial e experimentação do primeiro prompt | Concluído |
| Intermediário | Iteração de prompts e avaliação comparativa | Pendente |
| Avançado | Governança, riscos e recomendação técnica final | Pendente |