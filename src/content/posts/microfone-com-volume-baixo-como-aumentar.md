---
title: "Microfone com volume baixo: como aumentar sem gerar ruído"
description: "Microfone com volume baixo quase sempre é ganho insuficiente, distância ou configuração do sistema. Veja como aumentar o sinal na fonte sem subir o chiado."
pubDate: 2026-11-28
tags: ["microfones", "podcasting"]
---

Microfone com volume baixo quase sempre tem uma de quatro causas: ganho de pré-amplificador insuficiente para o modelo de microfone, boca longe demais da cápsula, configuração errada no Windows/macOS (ou controle automático de ganho do app) e uma conexão no lugar errado (entrada de instrumento, pad ligado, falta de phantom power). A correção certa é aumentar o sinal na origem — distância e ganho de entrada — até a fala ficar com picos entre -12 e -6 dBFS, e não subir o volume depois na edição, porque normalizar uma gravação fraca aumenta o ruído de fundo na mesma proporção.

## Por que meu microfone está com volume baixo?

O volume baixo do microfone tem causa física ou de configuração, e vale descartar na ordem da mais provável para a menos provável. Microfones dinâmicos de transmissão são os campeões de reclamação: o Shure SM7B tem sensibilidade de cerca de -59 dBV/Pa e o Rode PodMic fica em torno de -57 dBV/Pa, o que significa que eles pedem de 55 a 60 dB de ganho limpo para uma voz falada em nível saudável. Muita interface de entrada barata entrega 50-56 dB.

Outras causas comuns:

- **Distância:** em microfone dinâmico, cada vez que você dobra a distância da boca, o nível cai cerca de 6 dB. Falar a 25 cm em vez de 8 cm custa quase 10 dB.
- **Lado errado:** microfones *side-address* (a maioria dos condensadores de diafragma largo) captam pela lateral; falar no topo derruba o volume e deixa a voz fina.
- **Pad ativado:** a chave de -10 ou -20 dB na interface ou no próprio microfone fica ligada por engano.
- **Entrada errada:** cabo P10 numa entrada configurada como INST (Hi-Z), ou XLR condensador sem 48 V.

## Como aumentar o volume do microfone no Windows e no Mac?

Para aumentar o volume do microfone no sistema, ajuste o nível de entrada do dispositivo e desligue qualquer processamento automático. Esse ajuste importa principalmente para microfones USB, em que o ganho mora no software.

**Windows 11:** Configurações > Sistema > Som > selecione o microfone em Entrada > Volume de entrada em 80-100. No Painel de Controle de Som (aba Gravação > Propriedades > Níveis) existe o "Aumento do microfone" de +10, +20 ou +30 dB: use no máximo +10 dB, porque é um ganho digital barato que sobe o chiado junto.

**macOS:** Ajustes do Sistema > Som > Entrada > Volume de entrada. Desligue o "Isolamento de voz" do Centro de Controle enquanto grava, porque ele comprime e muda o nível.

**Apps de chamada e gravação:** Discord, Zoom, Google Meet e OBS podem ter AGC (controle automático de ganho). Em gravação de podcast, desative o AGC e fixe o ganho manualmente; senão o app sobe o ruído nas pausas e esmaga a voz nos picos.

## Qual o nível certo de gravação para voz?

O nível certo para gravar voz falada é média em torno de -18 dBFS e picos entre -12 e -6 dBFS em 48 kHz/24 bit. Esse alvo deixa folga para uma risada ou ênfase não estourar.

| Situação no medidor | Diagnóstico | O que fazer |
|---|---|---|
| Picos abaixo de -24 dBFS | Sinal fraco | Aproxime o microfone e suba o ganho |
| Picos entre -12 e -6 dBFS | Ponto certo | Não mexa |
| Picos acima de -3 dBFS | Risco de clipping | Baixe o ganho 3-6 dB |
| Ganho no talo e ainda baixo | Pré insuficiente | Use um ativador de sinal (veja abaixo) |

## Quando usar Cloudlifter, FetHead ou interface com mais ganho?

Um ativador de sinal in-line resolve quando o ganho da interface está acima de 75-80% do curso e a voz ainda não chega a -12 dBFS. O Cloudlifter CL-1 adiciona cerca de +25 dB e o Triton FetHead em torno de +27 dB, ambos alimentados pelo phantom power de 48 V da interface. No Brasil, essa classe de ativador custa entre R$ 500 e R$ 1.200, dependendo do modelo e da importação.

A alternativa é trocar a interface por uma com pré mais forte: a Focusrite Scarlett 2i2 de 4ª geração chega a 69 dB de ganho, contra 56 dB da 3ª geração. Atenção: ativador de sinal só funciona com microfone **dinâmico ou de fita passivo**. Em condensador ele não ajuda e, em alguns modelos, nem liga.

## Passo a passo para corrigir microfone com volume baixo

1. Confirme a face de captação do microfone e aponte para a boca.
2. Aproxime: 5-10 cm para dinâmico, 15-20 cm para condensador, com pop filter.
3. Desligue pad, confira a entrada em MIC/LINE (não INST) e ligue 48 V se for condensador.
4. Zere o processamento do sistema: AGC, "melhorias de áudio", isolamento de voz.
5. Fale na intensidade do episódio, de preferência a parte mais forte do roteiro, e suba o ganho até os picos baterem -12 a -6 dBFS.
6. Se o ganho passar de 80% e o nível não chegar, entre com ativador de sinal ou interface com mais ganho.

## Perguntas frequentes

**Dá para aumentar o volume do microfone depois, na edição?**
Dá, mas o ganho na edição sobe voz e ruído juntos. Uma gravação com picos em -30 dBFS normalizada para -16 LUFS costuma deixar o chiado do pré e o ar-condicionado claramente audíveis.

**Microfone USB com volume baixo tem solução?**
Na maioria dos casos, sim: ajuste o ganho no software do fabricante (Shure MOTIV, Rode Central, Elgato Wave Link) além do nível do sistema, e aproxime a boca. Se o microfone USB tiver botão de ganho físico, ele vale mais que o controle do Windows.

**O SM7B precisa obrigatoriamente de Cloudlifter?**
Não obrigatoriamente. Com uma interface que entregue 60 dB ou mais de ganho limpo e a boca a 5 cm, o SM7B funciona bem sem ativador. O Cloudlifter vira necessário em interfaces com 50-56 dB de ganho.

Volume resolvido, o episódio está pronto para sair do HD. Na [Speake](https://speake.com.br) você publica numa estação própria e sua audiência assina por mês para ouvir o que você grava.
