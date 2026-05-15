# Script SDR — Legado Schools

Ferramenta de apoio às ligações de prospecção do Arthur, SDR da Legado Schools.

## O que é

Um sistema web portátil (arquivo único) que funciona como:
- **Script interativo de ligação** — navega por fluxos de recepcionista, dono e follow up, com respostas para cada objeção.
- **CRM integrado** — lista as 100 escolas da Fase 1 (Interior de SP), permite registrar o status de cada ligação e calcula o pipeline e a comissão do SDR em tempo real.
- **Base de dados em nuvem** — os status das escolas são salvos via JSONBlob para persistência entre dispositivos.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `index.html` | Aplicação completa (HTML + CSS + JS) |
| `leads.js` | Base de 100 escolas pré-carregada |

## Como usar

Abra o `index.html` diretamente no navegador **ou** acesse pelo link da Vercel.

1. Na aba **📞 Script de Venda** — use o script durante a ligação.
2. Na aba **📊 Base CRM** — clique em "Ligar" em qualquer escola para carregar o script com os dados dela.
3. Ao final da ligação, abra as **Anotações** (botão flutuante), preencha o status e clique em **Atualizar no CRM**.

## Deploy

Hospedado via [Vercel](https://vercel.com) — qualquer push na `main` faz o deploy automaticamente.
