# Fortuna

**Jogue aqui / Play here:** https://christianmarshall.github.io/fortuna/

## Português

Loteria só por diversão para jogar com amigos. Nenhum dinheiro real é apostado ou pago; os prêmios são fictícios e aparecem em reais e em euros.

- **Online:** toque em *Criar sala* e mande o link (ou o QR code) para os amigos. Cada pessoa marca 6 números de 1 a 30 no próprio celular e o anfitrião sorteia. Até 8 jogadores.
- **No mesmo aparelho:** até 6 jogadores passam o celular de mão em mão.
- **Justo e conferível:** o sorteio é lacrado com SHA-256 antes de os bilhetes serem travados e mistura um número aleatório de cada jogador. Cada aparelho recalcula todas as regras e mostra o resultado em *Conferir sorteio*.

Prêmios por bilhete de R$ 5,00: 2 acertos R$ 5 · 3 acertos R$ 30 · 4 acertos R$ 500 · 5 acertos R$ 25.000 · 6 acertos: prêmio principal (começa em R$ 1.000.000, acumula R$ 250.000 por rodada sem ganhador e é dividido igualmente entre os ganhadores).

## English

A just-for-fun lottery to play with friends. No real money is bet or paid; prizes are pretend and shown in Brazilian reais and euros.

- **Online:** tap *Create room* and send the link (or QR code) to friends. Everyone marks 6 numbers from 1 to 30 on their own phone, and the host draws. Up to 8 players.
- **Same device:** up to 6 players pass one phone around.
- **Fair and checkable:** the draw is sealed with SHA-256 before tickets lock and mixes in a random number from every player. Every device recomputes all the rules and shows the result under *Check the draw*.

Online play connects the phones directly with [PeerJS](https://peerjs.com/), using its free public server to introduce them. The whole game is the single file `index.html`.
