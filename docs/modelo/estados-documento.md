# Estados do documento

Ciclo de vida de um documento na ingestão (RF02–RF05), com falha e reprocessamento (RF16) e remoção (RF17).

```mermaid
stateDiagram-v2
    state "enviado" as enviado
    state "extraindo_texto" as extraindo_texto
    state "fragmentado" as fragmentado
    state "gerando_embeddings" as gerando_embeddings
    state "disponível" as disponivel
    state "falha" as falha

    [*] --> enviado : documento_enviado
    enviado --> extraindo_texto : extracao_iniciada
    extraindo_texto --> fragmentado : texto_extraido
    fragmentado --> gerando_embeddings : chunks_gerados
    gerando_embeddings --> disponivel : embeddings_indexados

    enviado --> falha : arquivo_invalido
    extraindo_texto --> falha : erro_extracao
    fragmentado --> falha : erro_fragmentacao
    gerando_embeddings --> falha : erro_embedding

    falha --> enviado : reprocessar [tentativas < 3]

    disponivel --> [*] : remover
    falha --> [*] : remover

    note right of falha
        Cada falha grava o motivo e incrementa tentativas.
        Com 3 tentativas sem sucesso, o documento fica bloqueado
        e reprocessar é recusado (RF16).
    end note
```
