# Regras para alterar o Cálculo de Cabos

Aplicação do Ricardo, num só ficheiro (`index.html`), sem sincronização. Este repositório só tem esta aplicação. Responde sempre em português de Portugal.

Antes de publicar qualquer alteração (commit e push), faz sempre estes passos, sem esperar que o Ricardo peça:

1. **Código repetido e a mais.** Substitui o código que muda e apaga o que deixa de ser usado, em vez de acrescentar por cima.
2. **Interface.** Carrega a skill `anthropic-skills:web-design-guidelines` e revê com ela as partes alteradas. Usa também a `anthropic-skills:frontend-design` quando houver ecrãs novos ou mudanças de aspeto. Mantém o aspeto igual ao da Kairos e do Stylos.
3. **Testes.** Faz `node --check` ao script e ao `sw.js`. Testa o que mudou no navegador (Playwright com `/usr/bin/google-chrome`).
4. **Versão.** Sobe o número da cópia em `sw.js` (`calculo-cabos-vN`) para os aparelhos receberem a alteração.
5. **Resposta ao Ricardo.** Diz o que verificaste em cada um destes passos.

## Decisões do Ricardo

- As tabelas de cabos são só de consulta: não se podem alterar na aplicação.
- As regras seguem as RTIEBT; as quedas de tensão só têm os valores do quadro 52O.
- Só há 400, 230, 24 e 12 V, sem campo para outra tensão.
- As opções estão sempre visíveis; os condutores por fase escolhem-se sozinhos em «Auto».
- A corrente ajusta a proteção; uma proteção escolhida abaixo da corrente dá um alerta.
- As quedas em corrente alternada usam cos φ 0,8 (em contínua só conta a resistência), sem referência ao cos φ no nome dos cabos.
