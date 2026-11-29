---
title: "Título de episódio de podcast: como escrever para ser achado"
description: "Título de episódio de podcast funciona quando cabe em 40 caracteres úteis, usa o termo que a pessoa digita e dispensa número de episódio. Veja a fórmula."
pubDate: 2026-11-29
tags: ["podcasting"]
image:
  src: "../../assets/posts/podcast.svg"
  alt: "Ilustração estilizada de microfone e ondas sonoras de podcast"
---

Um título de episódio de podcast funciona quando as **40 primeiras letras já entregam o assunto**, escritas com as palavras que a pessoa digitaria na busca, sem gastar espaço com número de episódio ou nome do programa. Assunto específico primeiro, contexto depois: "Como registrar música no ECAD, com Ana Lima" rende mais que "EP 47 — Papo sobre direitos autorais". A razão é que, em 2026, a maior parte da descoberta de podcast vem de busca intencional — alguém digitando um tema, um nome ou uma dúvida — e não de recomendação algorítmica.

## Como escrever um título de episódio de podcast?

Escreva o título depois de editar o episódio, em quatro passos:

1. **Identifique a pergunta que o episódio responde.** Uma só: se forem três assuntos, o título fica com o mais buscável e os outros vão para o [show notes](/posts/show-notes-de-podcast-como-escrever/).
2. **Escreva a pergunta como a pessoa digitaria.** "Quanto custa montar um home studio", não "Os bastidores do investimento em áudio".
3. **Coloque o termo nos primeiros 40 caracteres.** É o que sobra visível na lista de episódios de um celular; o resto é truncado com "...".
4. **Acrescente o diferencial no fim**: nome do convidado, número concreto, recorte temporal — essa parte pode ser cortada na tela sem prejuízo.

Checklist antes de publicar o episódio:

- [ ] O termo principal aparece antes do caractere 40
- [ ] O título tem entre 40 e 70 caracteres no total
- [ ] Não repete o nome do programa nem começa com "EP 12 —" ou "#12"
- [ ] Faz sentido isolado, sem palavra genérica ("papo", "especial") no início

## Qual o tamanho ideal do título de episódio de podcast?

Entre **40 e 70 caracteres**, com o essencial nos primeiros 40. O campo `<title>` do [feed RSS](/posts/feed-rss-de-podcast-o-que-e/) aceita textos longos, mas nenhum aplicativo mostra tudo: na lista de episódios do celular cabem de 30 a 45 caracteres por linha, dependendo do aparelho e da fonte que o ouvinte configurou. No YouTube o limite técnico é de 100 caracteres e a busca no celular corta por volta de 50 a 60. Título longo não é proibido — ele só precisa ser legível pela metade, e o teste é olhar o programa no celular, não no painel da hospedagem.

## Devo colocar o número do episódio no título?

Não no campo de título. A especificação da Apple Podcasts pede que o título do episódio não traga número de episódio, número de temporada nem o nome do programa: esses dados têm campos próprios no feed (`<itunes:episode>` e `<itunes:season>`) e repeti-los só consome os caracteres visíveis.

A exceção é a ficção em série, em que o ouvinte precisa saber que o episódio 4 vem depois do 3. Nesse caso, o número vai no **fim**: "A fuga de Mariana (Parte 4)", não "Parte 4 — A fuga de Mariana".

## Vale a pena colocar o nome do convidado no título?

Vale quando o nome do convidado é, por si só, um termo de busca — alguém que as pessoas já procuram pelo nome. Nome e tema competem pelo início do título, e a decisão é simples: vem primeiro aquilo que tem mais gente procurando. Com convidado pouco conhecido do público amplo, o tema vai na frente e o nome entra depois de "com": a estrutura "Tema específico, com Nome Sobrenome" aproveita as duas buscas sem perder os 40 caracteres iniciais.

| Padrão de título | Exemplo | Quando usar |
|---|---|---|
| Pergunta direta | "Quanto rende um audiolivro no Brasil?" | Episódio informativo, dúvida comum |
| Tema + convidado | "Mixagem de voz para podcast, com Léo Dias" | Entrevista técnica |
| Convidado + tema | "Ana Lima: como viver de narração" | Convidado com nome conhecido |
| Número concreto | "7 erros que estouram o áudio da gravação" | Episódio em lista |
| Afirmação contrária | "Microfone caro não resolve sala ruim" | Episódio de opinião |

## O título precisa ser igual no Spotify, na Apple e no YouTube?

Nos aplicativos de podcast o título é necessariamente o mesmo, porque todos leem o mesmo feed RSS — não existe campo por plataforma. No YouTube, onde o upload é independente, dá para adaptar: use os 100 caracteres para um segundo termo de busca, mantendo as primeiras palavras idênticas às do áudio.

Manter o início igual nas duas frentes importa para quem procura o programa depois de ver um corte vertical: se a pessoa lembra de metade do título e digita essa metade, as duas versões precisam aparecer. É o mesmo princípio que faz [motores de IA citarem um episódio](/posts/como-fazer-podcast-aparecer-no-chatgpt/) — título e página dizendo a mesma coisa, com as mesmas palavras.

## Como saber se o título está funcionando?

Compare cliques por impressão entre episódios do mesmo formato e da mesma época, nas [métricas do Spotify](/posts/metricas-de-podcast-no-spotify/) e no painel da hospedagem. Impressão alta com clique baixo é problema de título: o episódio aparece e ninguém escolhe. Clique alto com abandono nos dois primeiros minutos é o contrário — o título prometeu algo que o áudio não entrega, e a conta chega na [retenção](/posts/retencao-de-podcast-primeiros-minutos/) do episódio seguinte.

## Perguntas frequentes

**Posso mudar o título de um episódio já publicado?**
Pode, e vale fazer quando um episódio antigo tem bom conteúdo e título ruim. A alteração se propaga para os aplicativos em algumas horas e o endereço do arquivo de áudio não muda, então nenhum download é perdido.

**Emoji no título ajuda?**
Em geral prejudica: parte dos aplicativos renderiza mal, leitores de tela leem o nome do emoji em voz alta e o caractere ocupa espaço que o termo de busca usaria melhor. Se usar, deixe no fim.

Um bom título ganha o clique; o que vem depois dele é que sustenta a audiência. Na [Speake](https://speake.com.br) você publica os episódios numa estação própria e quem voltou algumas vezes pode assinar por mês para ouvir o que é exclusivo.
