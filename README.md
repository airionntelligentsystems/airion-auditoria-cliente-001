# Assinaturas diárias do livro de auditoria — cliente-001

Este repositório é público e **não contém nenhum dado de paciente, de conversa ou de agendamento**.

## O que é
A Airion mantém, para cada cliente, um **livro de auditoria** que registra cada ação da assistente virtual e das pessoas que operam o atendimento. Cada registro é encadeado ao anterior por uma impressão digital (SHA-256). Alterar ou remover qualquer registro antigo muda todas as impressões seguintes.

Ao fim de cada dia (horário de Brasília), a impressão do último registro do dia é publicada aqui como a **assinatura do dia**:

```
assinaturas/AAAA/MM/AAAA-MM-DD.txt      a assinatura do dia
assinaturas/AAAA/MM/AAAA-MM-DD.txt.ots  prova OpenTimestamps de que essa assinatura já existia naquela data
```

A mesma assinatura também é enviada por e-mail para a gestão do cliente.

## Como conferir
1. **A data é real.** Instale o cliente OpenTimestamps (`pip install opentimestamps-client`) e rode `ots verify assinaturas/AAAA/MM/AAAA-MM-DD.txt.ots`. A prova é ancorada na blockchain do Bitcoin e não depende da Airion. Nas primeiras horas a prova fica pendente, até a confirmação do bloco.
2. **O livro não foi alterado.** Numa auditoria, a Airion recalcula o livro e mostra que a impressão do último registro de cada dia é igual à assinatura publicada aqui e à recebida por e-mail. Qualquer alteração posterior, inclusive feita pela própria Airion, torna as assinaturas diferentes.

Uma assinatura formada só por zeros indica um dia em que o livro ainda não tinha registros.

## Garantias do repositório
- Só a Airion publica, com uma chave exclusiva deste repositório.
- O histórico não é reescrito: a branch `main` é protegida contra force-push e exclusão.
- As datas do git não são a prova. A prova de data é o arquivo `.ots`.
