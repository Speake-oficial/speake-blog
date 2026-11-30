---
title: "Cadeia de masterização: a ordem certa dos plugins"
description: "Cadeia de masterização básica: medidor, EQ corretivo, compressor de cola, saturação, EQ tonal, limitador em -1 dBTP e dither por último. Valores de cada etapa."
pubDate: 2026-11-30
tags: ["masterizacao"]
image:
  src: "../../assets/posts/masterizacao.svg"
  alt: "Representação de medidores e processamento de masterização"
---

Uma cadeia de masterização funcional segue esta ordem: EQ corretivo, compressor de cola, saturação (opcional), EQ tonal, limitador e, se o arquivo final for 16 bits, dither — com um medidor de loudness no fim de tudo. A lógica é simples: primeiro você limpa o que atrapalha, depois controla a dinâmica, depois colore, e só no fim define o volume final. O limitador fica sempre no penúltimo ou último lugar porque qualquer plugin depois dele pode gerar picos acima do teto.

## Qual a ordem dos plugins na masterização?

A ordem dos plugins na masterização mais usada em home studio tem sete posições. Cada uma depende do sinal que a anterior entrega, então trocar a ordem muda o resultado, mesmo com os mesmos ajustes.

| Posição | Plugin | Função | Ajuste de partida |
|---|---|---|---|
| 1 | Ganho de entrada | Deixar headroom para a cadeia | Picos entre -6 e -3 dBFS |
| 2 | EQ corretivo | Tirar subgrave inútil e ressonâncias | Filtro passa-alta em 20-30 Hz, cortes estreitos de 1-3 dB |
| 3 | Compressor de cola | Unir a mix e segurar a dinâmica | Ratio 1,5:1 a 2:1, ataque 10-30 ms, 1-2 dB de redução |
| 4 | Saturação | Densidade e harmônicos | Mix em 10-30%, sem distorção audível |
| 5 | EQ tonal | Ajustar o equilíbrio geral | Prateleiras largas de 0,5-1,5 dB |
| 6 | Limitador | Volume final e teto de pico | Teto em -1 dBTP, 2-4 dB de redução nos picos |
| 7 | Dither + medidor | Conversão para 16 bits e conferência | Dither só se exportar em 16 bits |

## O que vai primeiro na masterização, EQ ou compressor?

Na masterização, o EQ corretivo vem antes do compressor e o EQ tonal vem depois. O motivo: se uma ressonância em 200 Hz ou um excesso de subgrave chega ao compressor, ele reage a essa energia e comprime a música inteira por causa de um problema localizado.

Por isso a cadeia de masterização costuma ter dois equalizadores:

- **EQ corretivo (antes):** cortes estreitos e passa-alta. Remove o que faz o compressor trabalhar errado.
- **EQ tonal (depois):** boosts largos e suaves, como +1 dB de prateleira em 10 kHz para dar ar. Depois do compressor, o realce não é "esmagado" pela redução de ganho.

Um EQ dinâmico, como o TDR Nova (gratuito), resolve bem a posição corretiva: ele só corta a ressonância quando ela aparece, sem afinar o som o tempo todo.

## O limitador sempre fica no final da cadeia de masterização?

Sim: o limitador fica no final da cadeia de masterização, seguido apenas do dither e de medidores. Qualquer EQ, saturador ou compressor colocado depois do limitador pode criar picos acima do teto definido e gerar clipping na conversão para MP3 ou AAC.

Configure o limitador assim:

1. Teto (ceiling) em -1 dBTP, com detecção de true peak ligada.
2. Suba o ganho de entrada até o loudness integrado chegar perto do alvo. Para streaming, -14 LUFS integrados é a referência de normalização do Spotify e do YouTube.
3. Observe a redução de ganho: acima de 4-5 dB nos picos, o transiente da bateria começa a amolecer.
4. Se precisar de mais volume sem perder impacto, coloque um clipper suave antes do limitador para dividir o trabalho.

Masterizar acima do alvo não faz a música tocar mais alto no Spotify: a plataforma abaixa o volume e sobra só menos dinâmica.

## Quantos plugins usar na masterização?

Use o mínimo que resolve o problema da mix — muitas masters boas têm só três plugins: EQ, compressor e limitador. Cada plugin a mais é mais uma chance de degradar o que a mixagem acertou.

Antes de adicionar algo à cadeia de masterização, faça o teste de bypass com volume igualado. Um plugin que aumenta 1 dB sempre "parece" melhorar o som; se ao igualar o nível a diferença some, ele não está fazendo nada útil.

## Como montar uma cadeia de masterização com plugins gratuitos?

Dá para montar uma cadeia de masterização completa sem gastar nada. Esta combinação cobre todas as posições:

- **EQ corretivo:** TDR Nova (EQ dinâmico)
- **Compressor de cola:** TDR Kotelnikov
- **Analisador de espectro:** Voxengo SPAN
- **Limitador:** LoudMax
- **Medidor de loudness:** Youlean Loudness Meter 2 (mostra LUFS integrado e true peak)

Salve a cadeia como template na DAW, mas trate o preset como ponto de partida: cada música pede ajustes próprios.

## Checklist antes de exportar a master

- [ ] Mix chegando com picos entre -6 e -3 dBFS, sem limitador no master da mixagem
- [ ] Nenhum plugin depois do limitador, exceto dither e medidores
- [ ] Teto do limitador em -1 dBTP com true peak ativo
- [ ] Loudness integrado conferido em toda a faixa, não só no refrão
- [ ] Export em WAV 24 bits; dither apenas se o arquivo final for 16 bits

## Perguntas frequentes

**Compressão multibanda é obrigatória na masterização?**
Não. A compressão multibanda serve para problemas localizados, como um grave que varia muito entre as partes da música. Se a mix está equilibrada, um compressor de banda única com 1-2 dB de redução basta.

**Masterizar no projeto da mixagem ou em projeto separado?**
Projeto separado, com a mix exportada em WAV. Isso impede que você volte a mexer na mixagem durante a master e deixa o limitador trabalhar sobre um arquivo fechado.

Com a cadeia salva como template, cada lançamento sai no mesmo padrão; o que muda é para onde ele vai. Na [Speake](https://speake.com.br) você publica conteúdo exclusivo numa estação própria e a audiência que gosta do seu som assina por mês para ouvir.
