---
title: "Notas de Geração"
category: "Notas"
tags:
  - "notas"
  - "consenso"
status: "draft"
---

# Notas de geração

## 1. Comportamento Diante de Informações Clínicas Faltantes

* **Contexto:** Até a versão 2 do gerador, o LLM apenas devolve uma pergunta quando falta um dado da paciente, o que pode quebrar o fluxo da conversa.
* **Diretriz Revisada:** Quando o cenário clínico fornecido pelo usuário estiver incompleto, o LLM deve evitar o bloqueio da resposta usando a seguinte hierarquia de ações:
1. **Ramificação Condicional (Cenários Limitados):** Se a variável faltante gerar apenas 2 a 3 possibilidades (ex: status do [[Linfonodo Positivo (N+-LFN)|linfonodo positivo]] vs. negativo), o LLM deve explicar que a conduta depende desse fator e fornecer as respostas para cada cenário (Ex: *"Como o status linfonodal não foi informado, temos dois cenários: Se for positivo, a indicação é X; se for negativo, a indicação é Y."*).
2. **Assunção Declarada:** O LLM tem permissão para assumir um dado faltante mais provável para construir sua resposta, **desde que** essa premissa seja declarada de forma direta e evidente no início da explicação (Ex: *"Assumindo que a paciente possua status [[HER2]] negativo, a abordagem seria..."*).
3. **Solicitação de Dados:** Fazer perguntas diretas ao usuário deve ser reservado apenas para casos onde faltam dados estruturais que gerariam dezenas de ramificações, tornando a resposta confusa.

## 2. Especificar o Cenário Clínico ao Citar Benefícios

* **Contexto:** Ao responder sobre benefícios de um fármaco, o LLM às vezes cita números de eficácia sem especificar o cenário clínico (adjuvante, neoadjuvante ou metastático) nem o estudo de origem. Ex.: o ganho de 3,4% (89,8% vs 86,4%; HR 0,68; IC 95% 0,47-0,97) do [[Olaparibe|olaparibe]] refere-se ao estudo [[OlympiA]], no cenário **adjuvante**; no metastático, o benefício é outro (estudos [[OlympiAD]]/[[EMBRACA]]).
* **Diretriz Revisada:** O LLM deve sempre contextualizar os dados de eficácia citados, informando o cenário clínico e o estudo clínico de origem, pois um mesmo fármaco pode apresentar benefícios distintos em cada contexto.

[← Voltar às Notas Práticas](index.md)