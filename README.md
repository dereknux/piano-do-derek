# Piano do Derek

<img src="capa.png" alt="Desenho do Derek tocando piano" width="480">

Piano acústico gravado tecla por tecla e tratado para uso em música e jogos. 88 teclas, 5 forças, estéreo.

Gravação e autoria: **Derek** ([@dereknux](https://github.com/dereknux)), dezembro de 2026.

Livre para usar, modificar e vender o que for feito com ele, com crédito. Ver [Licença](#licença).

[English below](#english)

## Ouvir

- [Exemplo 1](exemplos/exemplo_1.mp3)
- [Exemplo 2](exemplos/exemplo_2.mp3)

Nos exemplos, o piano toca junto com outros instrumentos sintetizados.

## Baixar

No botão **Code**, no alto da página, escolha **Download ZIP**.

| Pasta | Para quê |
|---|---|
| `flac/` | Programas de música que leem SFZ. Abra `piano-do-derek.sfz` |
| `qoa/` | Jogos e programas próprios que leem QOA. São as mesmas notas, em arquivo menor |

## Dados

| | |
|---|---|
| Teclas | 88, do Lá 0 ao Dó 8 |
| Forças por tecla | 5 |
| Sons de soltar a tecla | 69 |
| Som | Estéreo, 32000 Hz, 16 bits |
| Duração das notas | 7 segundos nos graves, 1 segundo nas últimas agudas |

Forças, de 1 a 127:

| Arquivo | Força |
|---|---|
| `v01` | 1 a 26 |
| `v04` | 27 a 42 |
| `v07` | 43 a 58 |
| `v10` | 59 a 79 |
| `v13` | 80 a 127 |

`060_C4v07` é a tecla 60, Dó 4, na força `v07`. Os arquivos `harm` são os sons de soltar a tecla.

## Como foi feito

O piano foi gravado com o microfone de um celular, em mono, 48000 Hz e 24 bits. São 183 batidas aproveitadas, em geral duas por tecla.

Depois, cada nota foi limpa, afinada e separada nos seus harmônicos. O volume e a duração de cada harmônico foram ajustados, e o som foi aberto em estéreo com uma sala curta, criada por cálculo.

## Limites

- Não é uma gravação pura. O piano soa mais cheio e mais longo aqui do que na sala onde foi gravado.
- O celular captou pouco grave. A parte mais grave do som foi recriada em 23 teclas: todas do Lá 0 ao Ré# 2, e também Fá 2, Fá# 2, Sol 2 e Dó# 3.
- As 5 forças saem de cerca de duas batidas por tecla, com ajuste de brilho.
- O arquivo SFZ ainda não foi testado em todos os programas. Se algo não abrir, avise em **Issues**.

## Licença

[Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](LICENSE).

Pode usar em música, jogo, vídeo ou outro instrumento, inclusive comercial. É preciso dar o crédito e dizer se houve mudança. Sugestão:

> Piano do Derek (github.com/dereknux/piano-do-derek), CC BY 4.0

## Referência

A divisão das forças e o mapa dos sons de soltar a tecla seguem os do Accurate-Salamander Grand Piano, de Chisato Yamauchi, baseado no Salamander Grand Piano, de Alexander Holm. Esse piano também serviu de medida para o equilíbrio do grave. Nenhum som dele foi usado.

## English

Acoustic piano recorded key by key by **Derek** ([@dereknux](https://github.com/dereknux)) in December 2026, then processed for music and games. 88 keys, 5 velocity layers, 69 release sounds, stereo, 32 kHz, 16 bit.

- `flac/piano-do-derek.sfz`: for SFZ players.
- `qoa/`: the same notes in QOA, for games and custom players.

It was recorded with a phone microphone in mono. The stereo image and the room are synthetic, the lowest part of the sound was rebuilt on 23 keys, and the 5 layers come from about two recorded strikes per key. The SFZ file has not been tested in every player.

Licence: [CC BY 4.0](LICENSE). Free for any use, including commercial, with credit:

> Piano do Derek (github.com/dereknux/piano-do-derek), CC BY 4.0

Velocity split and release mapping follow the Accurate-Salamander Grand Piano by Chisato Yamauchi, based on the Salamander Grand Piano by Alexander Holm, which was also the reference for the bass balance. None of its audio is used.

<p align="right"><sub><i>Para minha mãe, Dirce.<br>Que o som do piano dela ecoe para sempre, em algum lugar.</i></sub></p>
