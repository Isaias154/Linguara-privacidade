# Linguara — Anexo de Privacidade e Uso em Plataformas de Chat Online

> **Versão 1.4.5 — Atualizado em 20 de dezembro de 2026.**  
> Documento de referência técnica; deve ser avaliado pelo DPO/jurídico antes de uso em ambientes com dados reais de pacientes. Complementa `PRIVACY.md`.

---

## Principais recursos na versão 1.4.5

- **Alternância API pública / Modo Offline (`Typo.js`):** o usuário pode escolher no popup entre a API pública do LanguageTool e o modo local `Typo.js` (`pt_BR`), com bloqueio automático do Modo Formal / Exigente quando o Modo Offline está ativado.
- **Circuit Breaker (15 minutos):** após 3 falhas seguidas da API, pausa novas chamadas por 15 minutos (com botão de reconexão manual no popup) e recorre ao corretor `Typo.js` local.
- **Cache em memória e normalização:** reduz chamadas repetidas na aba ativa, normaliza abreviações informais comuns localmente e verifica a integridade do texto após a aplicação da correção.

## Fluxo de dados

- **API pública:** envia o texto do campo de chat a `https://api.languagetool.org/v2/check` (serviço externo).
- **Modo Offline (`Typo.js`):** verifica ortografia localmente no navegador, sem envio para servidores externos.

## Pontos de atenção (LGPD)

- Dados de saúde envolvem dados pessoais sensíveis (LGPD, art. 5º, II e art. 11).
- O envio a API pública de terceiro deve ser avaliado quanto à base legal, RIPD e termos/DPA aplicáveis.
- Recomenda-se orientar a equipe a evitar dados sensíveis desnecessários e desligar a extensão (`OFF`) quando não for necessária.

## Histórico

| Versão | Data | Mudança |
| :--- | :--- | :--- |
| 1.4.5 | 2026-12-20 | Atualização para o fluxo com alternância API/Modo Offline, bloqueio mútuo com Modo Formal, Circuit Breaker de 15 min, cache em memória e verificação pós-correção |
