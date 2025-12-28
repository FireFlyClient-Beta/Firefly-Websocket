## 🏗️ Arquitetura Técnica

O Shindo Websocket opera como uma camada de sinalização e persistência leve:

1.  **Transporte**: Utiliza WebSockets sobre HTTPS para garantir baixa latência e segurança.
2.  **Validação**: Toda entrada de dados é sanitizada via **Zod**, prevenindo injeções e payloads malformados.
3.  **Persistência**: O estado de presença é sincronizado com o **Firebase Firestore**, permitindo que o broadcast seja distribuído de forma consistente.
4.  **Runtime**: Executado na Edge (Cloudflare Workers), garantindo que o gateway esteja geograficamente próximo ao usuário final.

### Fluxo de Autenticação
- Rotas administrativas (`/broadcast`, `/connected-users`) exigem a `x-admin-key`.
- Conexões WebSocket requerem handshake seguro.

---
*Agradecimentos ao desenvolvedor original pelo excelente trabalho na infraestrutura do Shindo Client.*