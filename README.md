# Konoha Arena

Jogue *Naruto Shippuden: Narutimate Accel 2* online com os amigos. Não precisa de conta no GitHub.

## [Baixar o Konoha Arena 0.13.0](https://raw.githubusercontent.com/henriqsalesl-cloud/konoha-arena-regras/main/app/Instalar-SalaNaruto-0.13.0.exe)

1. Clique no link acima e abra o arquivo baixado. Se aparecer "O Windows protegeu o computador", clique em *Mais informações*
   e em *Executar assim mesmo* (o instalador não tem assinatura digital).
2. Em *Configurações*, escolha o nick, a ISO do jogo e a BIOS, e clique em *Preparar o jogo*. A ISO e a BIOS não vêm no
   instalador: cada jogador usa as suas.
3. Crie uma sala e mande o código ao seu amigo, ou entre com o código dele. A regra mais nova do balanceamento é baixada
   sozinha ao começar uma partida "Lab (experimental)", e o aplicativo avisa quando sai versão nova.

## O que há aqui

Cópia pública da regra geral do Narutimate Lab (`SLPS-25837_C0659AD1.pnach`), usada pela Sala Naruto nas partidas com
regras "Lab (experimental)". Assim qualquer jogador pode criar uma sala sem login no GitHub.

- `SLPS-25837_C0659AD1.pnach`: a regra geral, igual ao arquivo do `main` do Lab.
- `regra_geral.json`: de onde ela veio (commit e data no Lab) e o SHA-256 que a Sala Naruto confere.

- `app/`: a versão mais nova da Sala Naruto. O aplicativo lê `app/versao.json` ao abrir, avisa quando há versão nova,
  baixa o instalador e confere o SHA-256 antes de instalar.

Não edite à mão a regra: uma automação do Lab atualiza o `.pnach` e o `regra_geral.json` a cada mudança da regra geral.
Os patches são para *Naruto Shippuden: Narutimate Accel 2* (SLPS-25837, CRC C0659AD1). Não há ISO, BIOS nem save aqui.
