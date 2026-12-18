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
- Sem dicas automáticas: só a 💡 lâmpada mostra jogadas, quando a pessoa toca nela.
- Layout: tela em pé = jogadoras em cima e embaixo; tela deitada/computador = jogadoras nas laterais.

## Telas
- Início (nome + Criar sala / Personalizar / Simular) → Personalizar → Sala criada (link) → Conectando.
- No jogo: ← (sair, com confirmação), 💡 dica, 😊 reações, ☰ regras e perfil.
- As cartas diminuem sozinhas se não couberem na tela (`fitScale`).

## Personalização (perfil)
- Ícone: só bichos (10 opções). Cor: pinta o nome, o anel do ícone e os balões de reação.
- Fundo da mesa (só na própria tela): Feltro, Noite, Vinho, Terracota, Lilás.
- Versos: Costela-de-adão, Gatinho robô (verde e roxo), Holanda (louça azul e branca de Delft).
- Reações (botão 😊): emojis, frases e sons sintetizados (Plim, Palmas, Ba-dum-tss, Fom-fom,
  Trombone triste, Croac). Dá pra desligar o som.
- Nome da aba do navegador: "Nana & Nat".

## Pendências / a observar
- A conexão real Brasil–Holanda ainda não foi testada pelas duas; em algumas redes de celular
  o WebRTC pode falhar.
