# Linguara — v1.4.5

Extensão Manifest V3 para verificação ortográfica e gramatical em português do Brasil em áreas de chat.

## Novidades da versão 1.4.5

- **Alternância entre API pública e Modo Offline (`Typo.js`):** chave no popup para alternar entre a API do LanguageTool e a verificação local com dicionário `pt_BR` (`OFFL` quando ativo manualmente).
- **Bloqueio mútuo de modos:** ao ativar o Modo Offline, o Modo Formal / Exigente (`level=picky`) é desmarcado e bloqueado por ser exclusivo da API pública.
- **Circuit Breaker de 15 minutos:** após 3 falhas seguidas na API, pausa chamadas por 15 minutos (com botão de reconexão manual) e usa `Typo.js` como contingência.
- **Cache em memória, normalização e segurança:** cache temporário por aba, normalização de abreviações informais comuns, leitura protegida de campos, verificação pós-correção e botão flutuante compacto (`20px`).

## Instalação (modo desenvolvedor)

1. Extraia o pacote em uma pasta mantendo `styles.css`, `icons/` e `libs/` (`typo.js`, `pt_BR.aff`, `pt_BR.dic`).
2. Abra `chrome://extensions`.
3. Ative o **Modo do desenvolvedor**.
4. Clique em **Carregar sem compactação** e selecione a pasta.

## Arquivos incluídos

- `manifest.json` — configuração Manifest V3 (`1.4.5`).
- `background.js` — verificação via API, *Circuit Breaker* e *fallback* `Typo.js`.
- `content.js` — detecção de campos de chat, cache, normalização, correções e interface.
- `popup.html` / `popup.js` — controles de verificação ativa, Modo Formal / Exigente, Modo Offline e reconexão do circuito.
- `styles.css` — estilos do botão flutuante e do balão de sugestões.
- `privacy.html` / `PRIVACY.md` — política de privacidade.
- `privacy-lab.html` / `PRIVACY-LAB.md` — anexo para plataformas de chat online / dados sensíveis.
