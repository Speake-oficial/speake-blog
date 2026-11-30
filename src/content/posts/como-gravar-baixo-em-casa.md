---
title: "Como gravar baixo em casa: DI, nível e amp sim"
description: "Como gravar baixo em casa: ligue na entrada Hi-Z da interface, grave o DI limpo com picos em -12 dBFS e escolha o timbre depois, no simulador de amplificador."
pubDate: 2026-11-30
tags: ["producao-musical", "home-studio"]
---

Para gravar baixo em casa, ligue o instrumento direto na entrada de instrumento (Hi-Z) da interface de áudio com um cabo P10 mono, grave o sinal limpo — o DI — em 48 kHz/24 bit com picos entre -12 e -10 dBFS, e só depois escolha o timbre com um simulador de amplificador na DAW. Esse caminho não exige amplificador, microfone nem tratamento acústico, porque nada é captado pelo ar. É assim que a maior parte do baixo que você ouve em disco é registrada, inclusive em produções grandes.

## Como gravar baixo em casa sem amplificador?

Gravar baixo em casa sem amplificador funciona porque o baixo é um dos poucos instrumentos elétricos que soa bem sem recriar um alto-falante. A cadeia tem três elementos: baixo, entrada Hi-Z da interface e DAW. A entrada Hi-Z (marcada como "Inst" ou "Hi-Z" na interface) tem impedância alta, na faixa de 1 MΩ, e é isso que preserva os graves e os agudos do captador. Na entrada de linha, o mesmo baixo soa fino e sem corpo.

Passo a passo:

1. **Cabo e entrada.** Cabo P10 mono (TS) do baixo até a entrada 1 da interface, com o botão **Inst/Hi-Z acionado**. Nunca use cabo de microfone com adaptador.
2. **Taxa e resolução.** Configure a DAW em 48 kHz/24 bit. O baixo não pede mais que isso, e 24 bit já dá margem de sobra para errar o ganho.
3. **Buffer baixo para gravar.** 64 ou 128 amostras. Acima de 256, o atraso entre o dedo e o som no fone atrapalha o tempo.
4. **Ganho.** Toque a parte mais forte da música e ajuste até os picos ficarem entre **-12 e -10 dBFS**, com média perto de -18 dBFS. Baixo tem transiente de ataque bem acima da sensação de volume.
5. **Ajuste ouvindo o sinal limpo.** Simulador ligado esconde clipping da entrada.
6. **Grave o DI sempre.** Mesmo gostando do timbre do plugin, mantenha a faixa DI limpa: é ela que permite trocar tudo depois.

## Preciso de caixa DI para gravar baixo em casa?

Não, se a interface tem entrada Hi-Z — ela já cumpre a função da caixa DI. Uma DI externa resolve três casos: interface sem entrada de instrumento, cabo longo (acima de 6 metros), e dividir o sinal para gravar DI e amplificador ao mesmo tempo pela saída thru. No Brasil, uma DI passiva de entrada custa de R$ 250 a R$ 600; modelos de referência passam de R$ 1.000.

Baixo com eletrônica **ativa** (bateria de 9 V) já entrega sinal forte e de baixa impedância, então DI passiva basta. Baixo **passivo** se beneficia de DI ativa, que não carrega o captador.

## Qual simulador de amplificador de baixo usar de graça?

A opção gratuita mais usada em 2026 é o Neural Amp Modeler (NAM), plugin aberto que carrega capturas de amplificadores reais feitas pela comunidade. O TONE3000 mantém um plugin gratuito de NAM para guitarra e baixo, além de uma biblioteca aberta de capturas e IRs.

| Opção | Custo | Bom para |
|---|---|---|
| Neural Amp Modeler + captura de baixo | Gratuito | Timbre mais próximo de amplificador real; exige baixar captura + IR |
| TONE3000 Plugin | Gratuito | Tocar capturas NAM sem configurar nada |
| Amplitube CS / Blue Cat's Free Amp | Gratuito | Resultado rápido, sem gerenciar arquivos |
| Só compressor + EQ, sem amp sim | Gratuito | Pop, MPB, gospel e qualquer linha que precise ser limpa |

A última linha é mais comum do que parece: muito baixo gravado em casa fica melhor com DI limpo, compressor em 3:1 com ataque de 10 a 30 ms e uma cópia saturada em paralelo para aparecer em caixa de som pequena.

## Onde cortar e onde o baixo mora no espectro?

O corte útil fica abaixo da nota mais grave do instrumento. Um baixo de 4 cordas em afinação padrão tem fundamental de **41 Hz** na corda E; um de 5 cordas chega a **31 Hz** no B. Por isso o passa-altas vai em 30 a 40 Hz: tira ruído de manuseio sem apagar a fundamental. O corpo da nota vive entre 80 e 200 Hz, o "nasal" costuma estar em 300 a 500 Hz, e a definição do ataque aparece entre 700 Hz e 2,5 kHz — é nessa faixa que se resolve o baixo que "desaparece" no celular.

## Perguntas frequentes

**Posso gravar baixo pela entrada de microfone da interface?**
Pode, com adaptador, mas o timbre perde graves e brilho porque a impedância está errada. Sem Hi-Z na interface, use uma caixa DI antes da entrada de microfone.

**Preciso de palheta ou dedo para gravar melhor?**
Os dois gravam bem, mas mudam o ajuste. Palheta gera transiente mais forte: baixe o ganho em 2 a 3 dB em relação ao que você usaria tocando com os dedos, para manter o mesmo pico.

**Vale usar pedaleira com saída USB em vez de interface?**
Vale, se ela enviar também o canal limpo pelo USB. Sem o DI separado, o timbre fica congelado no que foi gravado.

Linha de baixo gravada e timbre escolhido, o arquivo não precisa envelhecer na pasta do projeto. Na [Speake](https://speake.com.br) você publica takes, bastidores e versões exclusivas numa estação própria, com receita recorrente de quem assina para acompanhar o que você toca.
