---
title: "Compressor no mix bus: como configurar a cola da mix"
description: "Compressor no mix bus: ratio 2:1, attack 10-30 ms, release auto ou 0,1-0,3 s e só 1 a 3 dB de redução. Entre cedo na mix e use filtro no sidechain."
pubDate: 2026-11-29
tags: ["mixagem", "producao-musical"]
image:
  src: "../../assets/posts/mixagem.svg"
  alt: "Ilustração estilizada de faders de uma mesa de mixagem"
---

Para configurar um compressor no mix bus, comece com ratio de 2:1, attack entre 10 e 30 ms, release automático (ou entre 0,1 e 0,3 s) e baixe o threshold até o medidor marcar só 1 a 3 dB de redução de ganho nos trechos mais altos. Ligue o filtro de sidechain em 60 a 100 Hz para o kick e o baixo não fazerem a mix inteira "bombear". O objetivo do compressor no mix bus é colar os instrumentos, não deixar a música mais alta — volume é trabalho do limitador na masterização.

## O que é glue compressor e o que ele faz na mix?

Glue compressor é o nome informal do compressor colocado no barramento principal (mix bus, master bus ou 2-bus) para fazer os elementos soarem como uma gravação única, e não como faixas empilhadas. Ele funciona porque reage à soma de tudo: quando o refrão entra, todos os instrumentos são comprimidos juntos e de leve, e essa redução compartilhada cria a sensação de coesão.

O modelo de referência é o compressor de barramento VCA dos consoles SSL série G. Boa parte dos plugins "glue" imita esse circuito: o Glue Compressor do Ableton Live, o The Glue da Cytomic, o SSL Native Bus Compressor 2 e o Waves SSL G-Master Buss Compressor.

## Quais são as configurações ideais do compressor no mix bus?

As configurações ideais do compressor no mix bus partem de ratio baixo, attack médio e pouca redução de ganho. A tabela abaixo é um ponto de partida para música; ajuste pelo ouvido depois.

| Parâmetro | Valor inicial | O que acontece se exagerar |
|---|---|---|
| Ratio | 2:1 (1,5:1 em estilos acústicos) | 4:1 ou mais achata o refrão e tira energia |
| Attack | 10-30 ms | Abaixo de 3 ms o compressor come o transiente do kick e da caixa |
| Release | Auto, ou 0,1-0,3 s | Muito curto distorce o grave; muito longo deixa a mix "abafada" depois de cada pico |
| Threshold | Até marcar 1-3 dB de redução | Acima de 4 dB a compressão vira efeito audível |
| Sidechain HPF | 60-100 Hz | Sem filtro, o kick dispara a compressão e a mix pulsa |
| Make-up gain | Igual à redução média | Sem compensar, você compara volumes diferentes e se engana |

Nos compressores estilo SSL, os valores são escalonados: attack em 0,1, 0,3, 1, 3, 10 e 30 ms, release em 0,1, 0,3, 0,6, 1,2 s e Auto, ratio em 2, 4 e 10. A combinação clássica para colar uma mix de pop ou rock é ratio 2, attack 10 ou 30 ms e release Auto.

## Quando colocar o compressor no mix bus: no começo ou no fim?

O compressor no mix bus funciona melhor quando entra cedo, depois do equilíbrio inicial de volumes e antes do EQ e da compressão fina de cada faixa. Essa abordagem é chamada de "mixar no compressor": como o barramento já está reagindo, cada decisão de volume e de EQ é tomada ouvindo o resultado final.

Inserir o compressor no mix bus só no último minuto costuma dar errado, porque ele muda o equilíbrio que você passou horas ajustando — a caixa recua, a voz avança, o grave pulsa. Se você já terminou a mix sem ele, prefira deixar o barramento limpo a forçar 3 dB de redução no fim.

## Como saber se o compressor no mix bus está funcionando?

O compressor no mix bus está funcionando quando, ligado e desligado com o mesmo volume percebido, a versão comprimida soa mais coesa e não mais achatada. Para testar sem se enganar (o gratuito TDR Kotelnikov é uma boa opção limpa para começar):

1. Ajuste o make-up gain até o volume com e sem compressor ficar igual (confira no medidor de LUFS integrado, diferença máxima de 0,5 LU).
2. Faça o bypass em trechos diferentes: verso calmo, refrão cheio, virada de bateria.
3. Observe o medidor de redução: ele deve se mover no ritmo da música e voltar perto de zero nas partes calmas.
4. Ouça o kick e a caixa: se o ataque deles perdeu força, aumente o attack um passo.
5. Ouça o grave em sustentação: se o baixo "respira" de forma estranha, suba o filtro do sidechain ou alongue o release.

## Compressor no mix bus serve para podcast e narração?

Serve, com uma diferença: em podcast o compressor de barramento atua no bus de vozes, não sobre a mix com trilha. Com dois ou três apresentadores, um compressor no bus das vozes com ratio 2:1, attack de 5 a 10 ms, release de 100 a 200 ms e 2 a 3 dB de redução deixa as falas com a mesma presença, mesmo quando alguém se empolga.

A trilha deve ficar fora desse barramento, controlada por sidechain ducking, e o loudness final (-16 LUFS para podcast, por exemplo) continua sendo definido pela normalização e pelo limitador na saída, não pelo compressor de barramento.

## Perguntas frequentes

**Posso usar mais de um compressor no mix bus?**
Pode. Dois compressores em série, cada um reduzindo 1 a 1,5 dB, costumam soar mais transparentes que um único compressor reduzindo 3 dB.

**Compressor no mix bus atrapalha a masterização?**
Não, se a redução ficar em até 3 dB e a mix sair com headroom de -6 a -3 dBFS de pico. O que atrapalha é entregar a mix já esmagada por um limitador no barramento.

**Glue compressor substitui o limitador?**
Não. O glue compressor controla a dinâmica de forma lenta e musical; o limitador segura picos instantâneos e define o teto, como -1 dBTP para streaming. Os dois têm funções diferentes na cadeia.

Mix colada e master aprovado, falta alguém ouvir com atenção. Na [Speake](https://speake.com.br) você publica suas faixas e episódios numa estação própria, e a audiência que assina por mês é quem sustenta o próximo lançamento.
