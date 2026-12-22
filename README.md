# Pipo fala

> Jogo de fala em português europeu para crianças pequenas, feito para sessões curtas a dois num telemóvel ou tablet Android: o papagaio Pipo diz devagar, a criança repete, e o adulto regista o que percebeu.

**English summary:** Pipo fala is a single-file web app in European Portuguese for short, adult-guided speech practice with young children. A parrot character models slow speech word by word, the child repeats, and a confirmation step ("is that it?") teaches the child to confirm or correct what was understood. Everything runs in the browser; progress is stored only on the device.

## Porquê

Nasceu como prenda para o meu filho, a partir de uma pergunta: dá para fazer em casa, em português de Portugal e sem subscrições, um jogo de fala como os que aparecem em anúncios?

A aplicação comercial que serviu de ponto de partida é generalista, para idade pré-escolar, e vende-se por subscrição depois de um questionário. Não tratava o que interessava treinar: falar devagar para se ser percebido e aprender a dizer "é isso" ou "não é" quando o adulto repete o que entendeu.

O Pipo fala é um jogo para treinar em casa. Não avalia, não diagnostica e não substitui o acompanhamento por um terapeuta da fala.

## O que faz

Seis atividades, todas com voz sintetizada em português de Portugal:

- **Comboio.** Uma frase de três peças, uma peça por parte da frase ("O gato", "bebe", "leite"). O Pipo diz peça a peça, com pausas, e as peças acendem. A criança repete tocando numa peça de cada vez. 22 frases.
- **Sílabas.** Uma palavra partida em pedaços, com um clique por sílaba, para bater palmas e dizer. 18 palavras.
- **Quero.** Duas imagens para escolher. O gesto de apontar vale, e a seguir o Pipo modela "Quero" mais a palavra. 10 pares.
- **Histórias.** Três cartas com "primeiro, depois, no fim". O Pipo conta, baralha, a criança ordena e depois conta. 10 histórias.
- **Sons.** Pares de palavras parecidas (pato e gato, faca e vaca). A criança encontra a certa e depois diz. 9 pares.
- **Como me sinto.** Escolher uma de cinco emoções, dizer quanto, dizer porquê, e escolher uma de quatro estratégias: respirar com um balão que enche e esvazia, pedir um abraço, beber água, contar até cinco.

À volta das atividades:

- **Sessão guiada.** "Brincar com o Pipo" encadeia 12 passos e acaba sozinha, em cerca de 10 minutos. Por omissão há uma sessão por dia; depois o Pipo diz "até amanhã".
- **Passo "É isso?".** Depois de uma frase, o Pipo diz o que percebeu e a criança toca em "É isso" ou "Não é". Se não for, tenta outra vez, devagar, uma vez.
- **Dois modos.** A dois, o adulto marca o que percebeu ("percebi tudo", "percebi metade", "depressa, não percebi", "não quis"). Sozinho, não há botões de avaliação e a criança responde ao Pipo.
- **Gravar e ouvir a própria voz.** A gravação fica só em memória, nesse aparelho, e desaparece ao mudar de ecrã.
- **"Diz ao Pipo" (experimental).** Usa o reconhecimento de voz do browser para o Pipo repetir o que ouviu.
- **Estrelas.** Uma por atividade concluída, mais uma pela resposta completa, mais três por sessão.
- **Zona do adulto.** Fica atrás de uma soma simples. Tem definições, resumo por atividade, gráfico dos últimos 7 dias, palavras já ditas com clareza, registo de emoções, notas livres, relatório em texto para copiar e enviar, e um diagnóstico do microfone.

## Como funciona

É um único ficheiro HTML com CSS e JavaScript dentro, sem bibliotecas e sem servidor. Os conteúdos (frases, sílabas, histórias, emoções) são listas no topo do script e podem ser editados à mão.

- **Voz do Pipo:** `speechSynthesis`, com procura de uma voz `pt-PT` e ritmo abaixo do normal. No modo "ouvir devagar" cada peça é dita em separado.
- **Ritmo:** tocar numa peça por palavra obriga a abrandar. É a ideia de um quadro de ritmo, passada para o ecrã.
- **Gravação:** `getUserMedia` e `MediaRecorder`.
- **Reconhecimento de voz:** `webkitSpeechRecognition` em `pt-PT`, quando o browser o tem.
- **Estado:** um objeto em `localStorage` (chave `pipofala.v2`) com estrelas, sessões, definições, notas e um registo limitado a 3 000 entradas.
- **Tema claro e escuro** conforme o sistema.

O diagnóstico existe por causa de um erro real. A primeira versão foi aberta dentro de um visualizador de páginas (um `iframe`) e o microfone nunca abria, apesar de as permissões do browser estarem certas. A mensagem de erro dizia "abre no Chrome", que era um palpite errado. A causa estava na política de permissões do visualizador, que não passa o microfone para dentro. A correção teve duas partes: uma mensagem própria para cada tipo de falha (bloqueado pelo visualizador, permissão recusada, sem microfone, sem HTTPS, sem rede) e alojar o ficheiro como página de topo em HTTPS.

## Hardware e requisitos

- Telemóvel ou tablet Android com Chrome.
- Voz de síntese "Português (Portugal)" instalada (Definições do Android, Idiomas, Saída de texto para voz). Sem ela, a voz pode sair em português do Brasil.
- HTTPS, para o microfone funcionar.
- Ligação à internet para as letras (Google Fonts) e para o "Diz ao Pipo". O resto funciona sem rede depois de a página carregar.

## Instalação

Usar a versão publicada: abrir https://stonedgelight.github.io/Pipo/pipo-fala.html no Chrome e escolher "Adicionar ao ecrã principal".

Alojar uma cópia:

1. Fazer fork do repositório.
2. Settings, Pages, "Deploy from a branch", ramo `main`, pasta raiz.
3. Se o ficheiro se chamar `index.html`, a página fica em `https://<conta>.github.io/Pipo/`.

Em local, para experimentar (o microfone funciona em `localhost`):

```bash
python3 -m http.server 8000
```

## Utilização

- Sentar ao lado da criança. Tocar em "Brincar com o Pipo".
- Em cada passo: ouvir, repetir devagar, marcar o que se percebeu.
- Quando a criança acelera, dizer "comboio, uma peça de cada vez" e tocar nas peças com ela, em vez de pedir "repete".
- No fim, na Zona do adulto, "Copiar relatório" dá um texto para colar numa mensagem.

## Estrutura do repositório

```
pipo-fala.html    a aplicação inteira
README.md
```

## Objetivos e decisões

- **Medir o que se percebe.** A primeira versão contava palavras por frase. A segunda passou a registar se o adulto percebeu, porque é isso que interessa numa conversa.
- **O adulto faz parte do jogo.** O reconhecimento de voz não é fiável com crianças, por isso quem avalia é quem está ao lado. O "Diz ao Pipo" ficou como experiência, desligável.
- **Dez minutos e acabou.** A sessão tem fim e, por omissão, só há uma por dia. O objetivo é pouco tempo de ecrã, todos os dias.
- **Sem conta, sem servidor, sem anúncios.** Um ficheiro que se abre e funciona.
- **Emoções com saída.** Quando a emoção escolhida é difícil, a atividade segue para uma coisa que se pode fazer a seguir e pergunta no fim se ficou melhor.

## Estado e limitações

- Versão 2, de setembro de 2026. Protótipo funcional.
- Os conteúdos são poucos e fixos. Ao fim de algumas semanas repetem-se.
- A qualidade da voz depende do motor de síntese do aparelho.
- O reconhecimento de voz precisa de internet e envia o áudio ao serviço do browser. Está ligado por omissão e pode ser desligado na Zona do adulto.
- Não foi validado por terapeutas da fala.
- Não há service worker: sem rede, a página tem de já estar aberta ou em cache.
- Os registos ficam num só aparelho e perdem-se se os dados do browser forem apagados.

## Segurança e privacidade

- Nenhum dado sai do aparelho por iniciativa da aplicação. Não há contas, analítica nem servidor.
- A gravação da voz fica só em memória e não é guardada.
- A exceção é o "Diz ao Pipo": o reconhecimento de voz do Chrome processa o áudio nos servidores da Google.
- As letras são carregadas do Google Fonts.
- O relatório só é partilhado se o adulto o copiar e enviar.
- A página pede permissão de microfone só quando se toca em gravar ou em "Diz ao Pipo".

## Como foi feito

Desenhado pelo autor numa sessão de trabalho com o Claude, em duas versões feitas no mesmo dia: a segunda refez as atividades depois de o autor descrever melhor o que queria treinar.

## Licença

MIT.

---
André Carmo · andrecarmo.pt
