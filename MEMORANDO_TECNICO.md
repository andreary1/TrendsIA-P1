# Memorando técnico — Uso de IA no atendimento estudantil

**Destinatário:** Direção da instituição de ensino digital  
**Autor:** André Ary Castelo  
**Etapa:** Nível Básico — compreensão do problema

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

A próxima etapa aprofundará três atividades. A classificação por assunto permite
investigar como um modelo interpreta mensagens escritas de maneiras diferentes.
O encaminhamento permite avaliar se uma tabela que associa assuntos a setores
é suficiente. A revisão de nota permite examinar as consequências de um erro
em uma decisão que afeta diretamente o estudante.