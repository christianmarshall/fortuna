# Fortuna

**Jogue aqui / Play here:** https://christianmarshall.github.io/fortuna/

## Português

Loteria só por diversão para jogar com amigos, no formato da Mega-Sena: 6 números de 1 a 60. Nenhum dinheiro real é apostado ou pago; os prêmios são fictícios e aparecem em reais e em euros.

- **Online:** toque em *Criar sala* e mande o link (ou o QR code) para os amigos. Cada pessoa marca 6 números de 1 a 60 no próprio celular e o anfitrião sorteia. Até 8 jogadores.
- **No mesmo aparelho:** até 6 jogadores passam o celular de mão em mão.
- **Surpresinha com os números que mais saíram:** a escolha automática sorteia entre os 21 números que mais saíram na Mega-Sena (concursos 1 a 3.099, até 15/12/2026), com mais peso para os mais sorteados. Isso é só um estilo de escolha: num sorteio justo todo número tem a mesma chance, e o passado não aumenta a chance de ganhar.
- **Justo e conferível:** o sorteio do jogo é uniforme de 1 a 60, lacrado com SHA-256 antes de os bilhetes serem travados, e mistura um número aleatório de cada jogador. Cada aparelho recalcula todas as regras e mostra o resultado em *Conferir sorteio*.

Prêmios por bilhete de R$ 5,00:

| Acertos | Prêmio | Chance |
|---|---|---|
| 2 | R$ 5 | 1 em 10,6 |
| 3 | R$ 100 | 1 em 101 |
| 4 | R$ 2.000 | 1 em 2.332 |
| 5 | R$ 50.000 | 1 em 154.518 |
| 6 | Prêmio principal: começa em R$ 3.000.000, acumula R$ 500.000 por rodada sem ganhador e é dividido igualmente entre os ganhadores | 1 em 50.063.860 |

## English

A just-for-fun lottery to play with friends, in the Mega-Sena format: 6 numbers from 1 to 60. No real money is bet or paid; prizes are pretend and shown in Brazilian reais and euros.

- **Online:** tap *Create room* and send the link (or QR code) to friends. Everyone marks 6 numbers from 1 to 60 on their own phone, and the host draws. Up to 8 players.
- **Same device:** up to 6 players pass one phone around.
- **Quick pick from the most-drawn numbers:** quick pick chooses among the 21 numbers drawn most often in the Mega-Sena (draws 1 to 3,099, up to 15 Dec 2026), weighted toward the ones drawn most. This is only a way of choosing: in a fair draw every number has the same chance, and the past does not raise the odds of winning.
- **Fair and checkable:** the game's own draw is uniform over 1 to 60, sealed with SHA-256 before tickets lock, and mixes in a random number from every player. Every device recomputes all the rules and shows the result under *Check the draw*.

Prizes per R$ 5.00 ticket:

| Hits | Prize | Odds |
|---|---|---|
| 2 | R$ 5 | 1 in 10.6 |
| 3 | R$ 100 | 1 in 101 |
| 4 | R$ 2,000 | 1 in 2,332 |
| 5 | R$ 50,000 | 1 in 154,518 |
| 6 | Jackpot: starts at R$ 3,000,000, grows R$ 500,000 each round nobody wins, and is split equally between winners | 1 in 50,063,860 |

The Mega-Sena counts come from the community results API at https://loteriascaixa-api.herokuapp.com/api/megasena. Official results: https://loterias.caixa.gov.br/Paginas/Mega-Sena.aspx

Online play connects the phones directly with [PeerJS](https://peerjs.com/), using its free public server to introduce them. The whole game is the single file `index.html`.
