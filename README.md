# konoha-arena-regras

Cópia pública da regra geral do Narutimate Lab (`SLPS-25837_C0659AD1.pnach`), usada pela Sala Naruto nas partidas com
regras "Lab (experimental)". Assim qualquer jogador pode criar uma sala sem login no GitHub.

- `SLPS-25837_C0659AD1.pnach`: a regra geral, igual ao arquivo do `main` do Lab.
- `regra_geral.json`: de onde ela veio (commit e data no Lab) e o SHA-256 que a Sala Naruto confere.

- `app/`: a versão mais nova da Sala Naruto. O aplicativo lê `app/versao.json` ao abrir, avisa quando há versão nova,
  baixa o instalador e confere o SHA-256 antes de instalar.

Não edite à mão a regra: uma automação do Lab atualiza o `.pnach` e o `regra_geral.json` a cada mudança da regra geral.
Os patches são para *Naruto Shippuden: Narutimate Accel 2* (SLPS-25837, CRC C0659AD1). Não há ISO, BIOS nem save aqui.
