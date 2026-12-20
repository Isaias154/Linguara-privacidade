# Linguara — Política de Privacidade

> Versão 1.4.5 — Atualizado em 20 de dezembro de 2026.

## O que o Linguara faz

O Linguara é uma extensão Manifest V3 para navegador que verifica ortografia e
gramática em português do Brasil em campos de texto reconhecidos como áreas de
chat.

## Onde o Linguara age

A extensão atua apenas em campos editáveis identificados por heurística como
parte de uma área de chat (como rótulos de acessibilidade, sinais semânticos
ou controles de envio próximos). A detecção é automática e pode variar de
acordo com cada site.

## Modos de verificação e tratamento de dados

- **API pública (padrão):** quando o Modo Offline está desativado e o
  *Circuit Breaker* está fechado, o texto do campo de chat é enviado via
  HTTPS para `https://api.languagetool.org/v2/check` (serviço de terceiro),
  com `level=default` ou `level=picky` (Modo Formal / Exigente).
- **Modo Offline (`Typo.js`):** ao ativar o **Modo Offline (Typo.js)** no
  popup, a verificação ortográfica roda localmente no navegador com o
  dicionário `pt_BR` (`libs/typo.js`, `libs/pt_BR.aff` e `libs/pt_BR.dic`),
  sem envio para a API externa. Nesse modo, o Modo Formal / Exigente fica
  bloqueado por ser exclusivo da API pública.
- **Circuit Breaker (15 minutos):** após 3 falhas seguidas na API, a extensão
  pausa novas chamadas por 15 minutos (com botão de reconexão manual no popup)
  e utiliza o `Typo.js` local como fallback.
- **Cache em memória e normalização:** abreviações informais comuns (ex.:
  `vc`, `tô`) são normalizadas localmente para apoiar a verificação, e os
  resultados ficam apenas em cache temporário na memória da aba durante a
  sessão, sem salvar histórico de mensagens em disco.

## O que o Linguara NÃO faz

- Não armazena histórico permanente do texto digitado após a checagem.
- Não utiliza os textos para publicidade ou treinamento de modelos próprios.
- Não atua em campos de senha nem fora do escopo de chat.

## Atenção com dados sensíveis

Evite inserir dados sensíveis ou confidenciais (como dados de saúde,
financeiros ou pessoais sigilosos) em campos verificados pela API externa, a
menos que o uso esteja aprovado pela organização responsável pelo sistema.

## Controles do usuário

- Interruptor **Verificação ativa** no popup (`OFF` quando desligado).
- Interruptor **Modo Offline (Typo.js)** para alternar entre a API pública e o
  modo local (`OFFL` quando ativo manualmente).
- Botão para tentar reconectar quando a pausa do *Circuit Breaker* estiver ativa.

## Anexo para ambientes com dados sensíveis

Para contextos com dados sensíveis (como saúde), consulte `PRIVACY-LAB.md` ou
`privacy-lab.html`.
