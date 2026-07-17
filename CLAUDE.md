# medilfe — Banco de Referência de Imagens e Áudio Médico

Este repositório contém `banco-medico-thiago/`: uma biblioteca local de referência —
imagens (microbiologia, parasitologia, semiologia/propedêutica) e áudio (ausculta
cardíaca e pulmonar) — usando **apenas fontes de domínio público ou licença aberta
explícita para reuso**. A biblioteca alimenta as skills `masterclass-medica` e
`simulado` do Claude no chat.

## Regra de ouro

**Não baixar tudo de uma vez.** Um tema por vez (ex: "só as bactérias
Gram-positivas mais cobradas" ou "só os 5 sopros clássicos"), validar a qualidade
do resultado, e só depois expandir. Qualidade > quantidade.

## Estrutura

```
banco-medico-thiago/
├── imagens/
│   ├── microbiologia/
│   ├── parasitologia/
│   └── semiologia-propedeutica/
├── audio/
│   ├── ausculta-cardiaca/
│   └── ausculta-pulmonar/
└── FONTES-E-LICENCAS.md
```

## Fontes de imagem (nessa ordem de preferência)

1. **CDC PHIL** — https://phil.cdc.gov — microbiologia (bactérias, fungos, vírus em
   microscopia). Buscar por termo específico. Maioria domínio público, mas **cheque
   o "fair use statement" de cada imagem individualmente** antes de baixar. Guarde o
   PHIL ID e o crédito do fotógrafo.
2. **CDC DPDx** — https://www.cdc.gov/dpdx — parasitologia (Schistosoma, Ascaris,
   Taenia, Enterobius, Giardia, Entamoeba, Trichomonas). Maioria domínio público.
   **NÃO baixar**: ciclo de vida de *Blastocystis* e *Pneumocystis*, micrografias
   eletrônicas de *Gnathostoma* — copyright, precisam de permissão.
3. **MedPix** — https://medpix.nlm.nih.gov — casos clínicos/semiologia (ex:
   baqueteamento digital, icterícia, rash malar). Licença permite uso pessoal e
   material didático local — **não** permite redistribuição comercial.
4. **Open-i / NLM** — https://openi.nlm.nih.gov — busca agregada de artigos de
   acesso aberto. Filtrar por licença na busca. Tem API — prefira a API a raspar a
   interface web.
5. **Wikimedia Commons** — https://commons.wikimedia.org — licença varia **imagem
   por imagem**, sempre confira antes de baixar, não assuma que tudo é livre.

## Fontes de áudio (datasets de pesquisa com licença aberta)

Datasets crus — é necessário ouvir e selecionar poucos exemplos limpos e
representativos por achado, não baixar tudo.

1. **PhysioNet — CirCor DigiScope** — https://physionet.org/content/circor-heart-sound/
   — sopros cardíacos reais anotados. Licença ODC-BY. Prioridade #1 para sopros.
2. **PhysioNet/CinC Challenge 2016** — https://physionet.org/content/challenge-2016/
   — banco maior de sons cardíacos, ODC-BY, menos anotado, precisa mais curadoria.
3. **ICBHI 2017 Respiratory Sound Database** — sons pulmonares (estertores,
   sibilos). Checar a licença exata na página do challenge antes de baixar.
4. **SPRSound / HF_Lung_V1 / Lung Sound (JUST&KAUH) / RespiratoryDatabase@TR** —
   todos CC-BY-4.0, sons respiratórios/pulmonares.

Processo de curadoria: para cada achado (ex: "sopro sistólico de regurgitação
mitral"), ouça alguns candidatos, escolha 2-3 exemplos limpos e representativos, e
descarte o resto.

## Convenção de nomes de arquivo

```
achado-especifico_estrutura-ou-contexto_fonte.extensão
```

Exemplos:
- `sopro-sistolico-regurgitacao-mitral_foco-mitral_physionet-circor.wav`
- `staphylococcus-aureus_gram-positivo-cachos_cdc-phil-6260.jpg`
- `giardia-lamblia_trofozoita_cdc-dpdx.jpg`

## Registro obrigatório: FONTES-E-LICENCAS.md

Para cada arquivo baixado, adicione uma linha em `banco-medico-thiago/FONTES-E-LICENCAS.md`
com: nome do arquivo salvo, fonte, URL original, ID/nome original, licença, crédito
exigido, data. Obrigatório — sem isso não dá pra reusar com segurança depois.

## Boas práticas técnicas

- Não fazer scraping agressivo — 1 requisição por vez, com pausa entre elas,
  respeitando `robots.txt` de cada site.
- Preferir APIs oficiais quando existirem (Open-i tem API; PhysioNet tem download
  direto documentado) em vez de raspar a interface web.
- Antes de baixar, checar se o arquivo já existe na pasta (evitar duplicar).
- Se algum site pedir login ou bloquear automação, parar e avisar o usuário — não
  tentar contornar.

## Limitação de rede conhecida (sessões remotas)

Em sessões do Claude Code rodando em ambientes remotos/nuvem com política de rede
restrita, o acesso a `phil.cdc.gov`, `www.cdc.gov`, `physionet.org`,
`medpix.nlm.nih.gov`, `openi.nlm.nih.gov` e `commons.wikimedia.org` pode retornar
`403` (bloqueio de política do proxy de saída, confirmado numa sessão em
2026-07-17). Isso não é um bug e não deve ser contornado. Se a etapa de
download falhar por esse motivo, ela precisa rodar em um ambiente com rede
permissiva para esses domínios — por exemplo, uma sessão local do Claude Code
(desktop/CLI) na máquina do usuário, ou um ambiente remoto configurado com uma
política de rede mais aberta.

## Passo final — sincronizar com o Google Drive

Depois que `banco-medico-thiago/` estiver organizada e com o `FONTES-E-LICENCAS.md`
preenchido, sincronizar essa pasta com o Google Drive (app Google Drive para
Desktop, ou copiando manualmente). A partir daí, no chat do Claude é possível
buscar e usar esses arquivos automaticamente nas próximas masterclasses e
simulados. Se o trabalho for feito neste repositório git em vez de direto na
máquina local, sincronizar via `git pull` local seguido do passo acima.
