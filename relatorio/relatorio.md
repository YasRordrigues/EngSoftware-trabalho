# Relatório (2 páginas)

1. **Como o PDF foi interpretado e transformado em arquitetura**
   - Descrever decisões de manter um único backend backend local com dois modos (REST/Realtime).
   - Destacar que os três frontends compartilham a mesma API/Gateway.

2. **Comparação entre MVC, MVP e MVVM**
   - MVC: divisão Model/Controller/View; impacto de React na View e no Controller.
   - MVP: Presenter centraliza a lógica; View apenas reage a setters.
   - MVVM: ViewModel (hook) concentra estados/ações; View fica mínima.

3. **Integração reativa vs REST**
   - REST exige ação manual (botão Atualizar) para sincronizar instâncias.
   - Realtime usa `postgres_changes` e `subscribe` para atualização automática.
   - Comentar percepção em cada arquitetura (onde o fluxo fica mais natural).

4. **Evidências**
   - Referenciar prints do checklist, vídeo de 40–60s e onde o código prova cada requisito (usar TRACEABILIDADE.md).

