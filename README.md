# LPs Stabille Advogados — BPC/LOAS e Auxílio-Acidente

Recriação das páginas de anúncio `sepadv.com.br/loas-lc` e `sepadv.com.br/auxilio-acidente-lc` com a identidade nova (fontes, dourado e botões do site modelo 1).

| Página | Arquivo | No ar |
|---|---|---|
| BPC/LOAS | `bpc-loas/index.html` | negocioscreators.com/stabille/lp/bpc-loas/ |
| Auxílio-Acidente | `auxilio-acidente/index.html` | negocioscreators.com/stabille/lp/auxilio-acidente/ |

As duas saem de `_gerar_lps.py` (fora do git). Para mudar o texto, edite o dicionário `BPC` ou `AUX` e rode `python _gerar_lps.py`. O estilo fica em `assets/css/lp.css` e o motor (quiz, UTMs, animações) em `assets/js/lp.js`.

## Como o lead chega

- A capa tem a foto do caso e o formulário em etapas: 3 perguntas de um toque, depois nome e WhatsApp.
- Ao enviar, abre o WhatsApp do escritório (62 9 8165-8049) com a mensagem padrão das páginas antigas, *"Olá! Vim pelo anúncio e quero saber sobre o … (LC)"*, seguida das respostas. O "(LC)" mostra ao atendimento que o lead veio dos anúncios da Luana.
- As UTMs do anúncio são guardadas e vão junto quando o webhook for ligado.

## Ainda NÃO ligado (de propósito, regra de tráfego: só com pedido da Luana)

- [ ] **Pixel Meta** `1792885105056291` e GTM `GTM-PTPNBK7`, que as páginas antigas usam. O lugar está marcado no `<head>`; o envio do formulário dispara o evento `lp:lead` para o pixel ouvir.
- [ ] **Webhook do Zap (S&P)**: em cada página, `window.LP.webhook` está vazio. As páginas antigas enviam via GreatPages para o Zap `(S&P) LOAS-GP->Moskit`.
- [ ] Trocar o link dos anúncios das páginas antigas para estas.

## Ficou para a segunda rodada

- Copy completa pelo método do Benchmarking Academy (Vibehub). Nesta versão, a copy é a das páginas antigas com ajuste leve e sem promessas que a OAB proíbe ("Garantir meu benefício!", "Não perca tempo").
- Confirmar com a firma: a regra "desempregado há menos de 1 ano" e os "últimos 5 anos" de atrasados (vieram do FAQ antigo). A lista antiga de "quem não tem direito" incluía o empregado doméstico, que tem direito desde 2015; por isso ela não entrou.
