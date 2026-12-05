# Desafio — Arquitetura de venda de ingressos em alta concorrência

Diagrama: [abrir arquitetura-venda-ingressos.svg](./arquitetura-venda-ingressos.svg)

## Decisões arquiteturais

- **Fila justa:** os clientes entram em uma sala de espera antes da abertura. Todos os tokens válidos registrados dentro da janela pré-venda participam de um sorteio auditável para definir a ordem inicial. Depois do sorteio, o atendimento segue FIFO. Assim, a velocidade da conexão não determina a posição na disputa.
- **Proteção de capacidade:** CDN, WAF, rate limiting e balanceador absorvem tráfego e distribuem requisições. O autoscaling aumenta a capacidade dos serviços stateless; a fila controla a taxa de entrada no checkout.
- **Estoque consistente:** o banco transacional é a fonte da verdade. A reserva usa transação ACID e atualização condicional (por exemplo, decrementar somente quando `available_quantity >= requested_quantity`). A operação é atômica: se não houver saldo, nenhuma reserva é criada.
- **Reserva temporária:** o ingresso fica reservado por um TTL durante o pagamento. Pagamento aprovado confirma a venda; falha ou expiração libera o saldo. Webhooks e comandos usam chaves de idempotência para evitar duplicidade.
- **Emissão segura:** o ingresso e seu QR Code único só são emitidos após a confirmação do pagamento. Processos assíncronos usam retentativas e dead-letter queue.
- **Resiliência e operação:** Redis acelera leituras e mantém estado efêmero da fila, mas não substitui o banco transacional para decidir o estoque. Métricas, logs distribuídos, tracing e alertas permitem acompanhar fila, latência, erros e disponibilidade.

## Observação sobre justiça

Uma fila FIFO baseada apenas no instante em que a requisição chega ao servidor ainda pode favorecer quem tem menor latência de rede. Por isso, este desenho usa uma **janela de pré-entrada e sorteio auditável** para os participantes que chegaram dentro dela; a partir da ordem sorteada, o processamento é FIFO. A regra, a janela e o algoritmo devem ser publicados antes da venda.

## Invariante de negócio

**Ingressos confirmados + ingressos reservados nunca podem exceder o estoque total.** A validação final ocorre no banco transacional, não no cache, no navegador ou na fila.
