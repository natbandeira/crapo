# Crapô — Nana & Nat

Jogo de crapô online só para duas irmãs (Nat no Brasil, Nana na Holanda).
No ar em https://natbandeira.github.io/crapo/ (GitHub Pages, branch `main`, pasta raiz).
Simulação contra robô: https://natbandeira.github.io/crapo/?demo

## Regras de trabalho
- **Nunca mexer no repositório `natbandeira/pode-falar`.** Ele não tem nada a ver com o jogo.
- Escrever em português e usar **"você/seu/sua"**, nunca "tu/teu/tua".
- Explicar as coisas de forma simples, sem termos técnicos.
- **Toda tela tem botão de voltar.** Dentro de uma partida, sair sempre pede confirmação num modal
  (nunca usar `confirm()`/`alert()` do navegador).
- **Celular primeiro:** tudo tem que caber na tela; telas de menu precisam rolar. Testar em
  iPhone SE (320×568), celular deitado e tela baixinha antes de publicar.
- Publicar direto na `main` (o Pages lê de lá; leva 1 ou 2 min pra atualizar).

## Arquivos
- `src.html`: código-fonte (HTML + CSS + JS num arquivo só), com o marcador `/*PEERJS*/`.
- `index.html`: gerado a partir do `src.html`, trocando `/*PEERJS*/` pelo conteúdo de
  `peerjs.min.js` da versão 1.5.4 (`npm pack peerjs@1.5.4`, arquivo `package/dist/peerjs.min.js`).
  Sempre editar o `src.html` e gerar o `index.html` de novo.
- `fonts/press-start-2p.woff2`: fonte pixelada (licença OFL em `fonts/LICENSE-press-start-2p.txt`).
- `.nojekyll`: para o Pages servir o arquivo como está.

## Como funciona
- Conexão direta entre os navegadores (PeerJS/WebRTC, servidor gratuito do PeerJS).
  Quem cria a sala é a "anfitriã": guarda o estado da partida (no localStorage) e valida as jogadas.
- Teste local: `?local=1` (duas abas no mesmo navegador, via BroadcastChannel). `?demo` = contra o robô.
- Cada jogadora tem 3 pilhas: **crapô** (13 cartas), **mão** e **descarte**. A carta virada da mão
  fica por cima do descarte; o botão "Passar a vez" encerra a jogada.
- Mesa: 8 fundações no centro (Ás ao Rei, mesmo naipe) e 8 filas nas laterais (desce alternando cor).
- Prioridade: fundação antes de tudo, e jogar do crapô antes de virar a mão. Quem fura a prioridade
  pode levar um **CRAPÔ!** da outra (o jogo detecta, mas não avisa: a outra precisa apertar o botão).
- Quando alguém leva CRAPÔ!, o aviso diz o motivo e qual carta foi esquecida, e a carta + o destino
  piscam em rosa por ~3,5 s nas duas telas (`violation.src/dst`, `state.missed`).
- O bot da simulação também grita crapô (às vezes) quando você fura a prioridade.
- **Histórico:** cada partida terminada grava data/hora, quem venceu e quem perdeu (localStorage
  `crapo:history`). A anfitriã manda a lista junto com o estado e a convidada manda a dela ao entrar;
  as duas listas se juntam. Partidas contra o bot aparecem como TREINO e não contam no placar.
- Sem dicas automáticas: só a 💡 lâmpada mostra jogadas, quando a pessoa toca nela.
- Layout: tela em pé = jogadoras em cima e embaixo; tela deitada/computador = jogadoras nas laterais.

## Telas
- Início (nome + Criar sala / Personalizar / Simular) → Personalizar → Sala criada (link) → Conectando.
- No jogo: ← (sair, com confirmação), 💡 dica, 😊 reações, ☰ regras e perfil.
- As cartas diminuem sozinhas se não couberem na tela (`fitScale`).

## Visual
- Paleta: **verde, roxo e rosa** (variáveis `--verde`, `--roxo`, `--lilas`, `--rosa`, `--ink`).
- Clima **8-bit**: fonte Press Start 2P em títulos/botões/etiquetas (textos longos em fonte normal),
  botões quadrados com sombra dura, grade de pixels no fundo, sons de chiptune (moedinha, 1UP).
- A fonte pixelada desenha mal o "Ô" maiúsculo: no logo o acento é feito à parte (`.hat`).
- Números das cartas em fonte normal (o 8 da fonte pixelada fica ilegível).
- Etiquetas e contadores têm tamanho mínimo de 7px; o espaço entre pilhas garante que não encavalem.
- iPhone: a página é travada (`position: fixed`) e volta pro topo quando o teclado fecha, senão o topo some.
- Cuidado: a classe `.back` é das cartas viradas; o botão de voltar usa `.backbtn`.

## Personalização (perfil)
- Ícone: bichos menos óbvios (sapo, polvo, tartaruga, lontra, preguiça, flamingo, ouriço, foca,
  caracol, lagartixa). Manter sapo, polvo e tartaruga. Evitar emojis muito novos (não aparecem em celular antigo).
- Campo de nome escuro (fundo roxo-escuro, borda lilás, rosa ao focar). Cor: pinta o nome, o anel do ícone e os balões de reação.
- Fundo da mesa (só na própria tela): Roxo (padrão), Verde, Rosa, Noite, Fliperama.
- Versos: Costela-de-adão, Planeta (pixel art rosa com anel verde; o gatinho robô foi descartado), Holanda (louça azul e branca de Delft).
- Reações (botão 😊): emojis, frases e sons sintetizados (Plim, Palmas, Ba-dum-tss, Fom-fom,
  Trombone triste, Croac). Dá pra desligar o som.
- Nome da aba do navegador: "Nana & Nat".

## Pendências / a observar
- A conexão real Brasil–Holanda ainda não foi testada pelas duas; em algumas redes de celular
  o WebRTC pode falhar.

- Contagem de cartas fica dentro da etiqueta da pilha ("crapô 13"), número em fonte normal (não pixel) pra ler melhor. Mais espaço entre a caixinha do jogador e as cartas.
- html tem fundo escuro (var(--felt2)) + meta theme-color + color-scheme dark: evita fundo branco no iPhone (áreas fora do body fixo).
- Botão da home: "Jogar contra bot"; selo no canto: "contra bot".
- No celular em pé, o nome da adversária fica ABAIXO das cartas dela (entre as cartas dela e a mesa), espelhando o meu. Botões sem emoji: "Histórico", "Personalizar".
- Zonas dos jogadores: #oppSide/#mySide têm caixa sutil (borda 1px translúcida, cantos arredondados, fundo levinho) na cor do jogador (--pc setado no render). sizeCards desconta o espaço das zonas.
- Celular em pé: botão CRAPÔ!/Passar a vez fica na linha do nome (acts dentro do .pinfo; esconde SUA VEZ quando há botão).
- Celular deitado (land && h<500 → body.cland): 3 pilhas lado a lado e etiquetas mostram só o número na cor da pilha (texto em .lbl .t escondido; title tem o nome).
- Pancada: jogar carta no crapô da outra grava st.hit={to,id}; render chama hitFx (carta do topo treme/brilha rosa, zona sacode, '+1' sobe, som de impacto) nas duas telas.
- Zonas no celular em pé têm a mesma largura (calc com --cw), descarte centralizado embaixo no computador, .actions vazia escondida.
- Regras da casa (Personalizar, salvas no PROFILE: start 'classico'|'moeda'|'jokenpo', wasteTop bool). Valem as de quem cria a sala (hostOpts() no deal → st.opts). wasteTop: fonte {z:'waste'} = topo do descarte quando não há carta virada; anfitriã muda ao vivo via ação 'opts'.
- Quem começa: st.phase 'moeda' (st.coin {chooser aleatório, pick, res, id}; ação 'coin') ou 'jokenpo' (st.rps {picks, last{picks,w,id}}; ação 'rps'; empate repete). Overlay #startFx: startUI()/coinFx()/rpsFx(); fxId evita repetir animação ao recarregar; bot responde e espera fxBusy.
- Purrinha: st.phase 'purrinha', st.pur {hands, guesses, first (alterna a cada rodada), last}; ações purHand (0-3) e purGuess (0-6, segunda não repete). Ninguém acerta → nova rodada. purFx() revela palitinhos.
- Celular em pé: pilhas da adversária espelhadas (descarte, mão, crapô), como sentada de frente. Seção 'Regras da casa' sem título (só 'Quem começa' e 'Seu descarte').
- Roubar a vez com CRAPÔ! é opcional: PROFILE.crapoCall (padrão false) → st.opts.crapoCall; crapoOn(st) (partidas sem opts = ligado). Desligado: sem botão, bot não grita, apply recusa. Anfitriã muda ao vivo pela ação 'opts'.
- Ícones: + corvo (🐦‍⬛, emoji novo: em aparelho antigo pode virar pássaro + quadrado) e dodô (🦤). (Verso Minas foi removido; quem tinha volta pra costela-de-adão.)
- Histórico: HistStore.load/save (localStorage hoje) — ponto único pra plugar Supabase depois. Pede navigator.storage.persist().
- Moeda: a cara mostra o ícone de quem escolhe; coroa = 👑. Frases de reação: + Hehe, Ops..., Cagona!, Vaca!! (saíram Saudade, Sorte de principiante, Tô de olho).
- Costela-de-adão redesenhada (gerador em scratchpad leaf/gen.py): folha em coração com degradê, recortes que abrem na borda, furinhos, nervuras claras, moldura lilás fina.
- "Como jogar" na home (scrHow): "Aprender jogando" (tutorial) ou "Ler as regras" (scrRules). RULES_HTML é a fonte única das regras (também no menu ☰ do jogo, em #rulesMenu).
- Tutorial: TUT={i}; startTutorial() → startDemo com tutDeal() (cartas combinadas: crapô A♥,2♥,9♠,6♣,K♣; mão 7♦ e 3♣; filas 2♣,10♥,4♠,6♠ | 8♣,Q♦,J♥,K♦; crapô do bot 5♣). TUT_STEPS: texto, hl (o que brilha, classe .tutHL), allow (ação permitida; outras são bloqueadas em act), done (avança sozinho). Balão #tut se posiciona onde cobre menos o que brilha. No fim vira partida normal contra o bot.
