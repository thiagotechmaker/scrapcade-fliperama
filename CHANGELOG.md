# Changelog

Todas as mudanças importantes do ScrapCade no iChroma ficam aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [Versionamento Semântico](https://semver.org/lang/pt-BR/) (fase beta enquanto for `0.x`).

As versões 0.1.0-beta e 0.2.0-beta foram instaladas só no aparelho, sem Release no GitHub; as Releases começam na 0.3.0-beta.

## [Unreleased]

## [0.8.0-beta] - 2026-12-01

### Adicionado
- 13 consoles e jogos novos pelo RetroArch: PC Engine, SG-1000, Atari 2600, Atari 7800, Atari Lynx, Neo Geo Pocket, WonderSwan, ColecoVision, Intellivision, Odyssey 2, Vectrex, Quake e Cave Story. Mesmas pastas do ScrapCade OS (`pcengine`, `sg1000`, `atari2600`...); cada um só aparece no menu quando a pasta tem jogo. O organizador e o pen drive já mandam esses jogos para a pasta certa, e as capas vêm do mesmo acervo dos outros consoles.

### Corrigido
- Com dois controles, o segundo mexia o jogador 1. Agora cada controle é um jogador (até 4) nos jogos do RetroArch: o primeiro conectado é o jogador 1, e no controle de Xbox a luz mostra o número. O joypad/install_joyd.sh instala o layout de teclas dos 4 controles.

## [0.7.0-beta] - 2026-11-24

### Adicionado
- Bips no menu pelo buzzer da placa, do mesmo jeito que o app de fábrica: ao andar (carrossel, painel, perfis e arquivos), ao abrir um jogo e quando um jogo não abre. O volume fica em *Sistema > Aparência > Bips do menu* (Desligados, Baixos, Médios, Altos; padrão Baixos). Não usa o chip de som, que reinicia o aparelho.
- joypad/install_joyd.sh põe a serial do buzzer a 115200 no boot (o app não tem permissão para isso).

## [0.6.1-beta] - 2026-11-24

### Corrigido
- Jogo de Neo Geo com os nomes antigos do MAME dentro do zip (como o Samurai Shodown, com samsh_c1.rom) ia para o arcade, longe da BIOS, e não abria; agora vai para o Neo Geo.
- A compilação do app (launcher/build.ps1) funciona em pasta com espaço no caminho.

## [0.6.0-beta] - 2026-11-19

### Adicionado
- Central de downloads (*Sistema > Downloads e cópias*), como a do ScrapCade OS: mostra a cópia do pen drive e os jogos enviados pela página do PC (acima de 2 MB), com uma barra e a porcentagem de cada um, e o que terminou ou não terminou. Enquanto algo chega, a opção mostra "(chegando)".

## [0.5.0-beta] - 2026-11-18

### Adicionado
- Troca rápida: Start no carrossel abre "Continuar jogando" (os últimos jogos, voltando de onde parou); Start de novo volta ao filtro de antes.
- Coleções: nos detalhes do jogo (Y), LB/RB escolhem a coleção e A coloca ou tira o jogo; cada coleção vira um filtro.
- Fuso horário no painel (TELA E ENERGIA), Brasília de fábrica.
- Atualizar o app pela página do navegador: envie o `.apk` novo e confirme a instalação na tela (só aceita o app do próprio ScrapCade).

### Corrigido
- Depois de atualizar o app pela página, o aparelho voltava para o último jogo aberto em vez do menu: agora o menu volta sozinho.
- "Brasília" no fuso adiantava o relógio 1 hora (o Android 2.3 ainda tem o horário de verão, abolido em 2019): agora usa o mesmo UTC-3 sem horário de verão que vem de fábrica.
- "Restaurar padrão" apagava as coleções: agora elas ficam, como os favoritos.

## [0.4.0-beta] - 2026-11-15

### Adicionado
- Animação de boot nova: as letras da logo acendem uma a uma, um brilho atravessa a logo e uma barra de blocos corre embaixo até o sistema subir (`art_src/gera_animacoes.py` gera o `scrapcadeboot2.zip`).
- "CARREGANDO..." animado (anel de blocos e pontinhos, nas letras de pixel da logo): ao abrir um jogo, com o nome dele e o atalho para voltar; embaixo da logo na abertura do menu; e durante cópias e mudanças no gerenciador de arquivos.
- A página no navegador mostra a mesma animação durante os envios e as operações de arquivo.

### Corrigido
- A logo de abertura do menu sumia antes de aparecer (o menu leva uns 2,5 s para desenhar a primeira tela): agora o tempo conta a partir do primeiro desenho.
- Ao abrir um jogo, apertar A de novo não abre o jogo duas vezes; B cancela a espera.

## [0.3.2-beta] - 2026-11-15

### Alterado
- As pastas `roms`, `saves`, `bios`, `themes` e `Jogos novos` ficam fora da varredura de mídia do Android (`.nomedia`, criado pelo próprio menu): no boot e a cada cartão ou pen drive ele não lê mais milhares de ROMs e capas à toa.

### Adicionado
- `scripts/publicar.ps1`: publica uma versão conferindo o APK, o CHANGELOG e a tag antes.
- Verificação automática no GitHub (o menu compila, scripts de arte, versão e CHANGELOG) e modelo para relatar problemas.

## [0.3.1-beta] - 2026-11-15

### Corrigido
- Sistema > Informações não mostra mais o nome antigo (T-OS): agora diz "Android 2.3.3 com boot próprio" e a versão do ScrapCade, lida do app.

### Alterado
- `art_src/logo_scrapcade.py` gera a logo de pixel atual (a mesma do PC) com caminhos do repositório; o gerador da logo antiga, que dependia de uma arte que não está aqui, saiu. Com o zImage de fábrica do aparelho, também grava a logo no kernel.
- README com o gerenciador de arquivos e mais fotos do aparelho.

## [0.3.0-beta] - 2026-11-15

### Adicionado
- Perfis com a tela "Quem vai jogar?" (ao ligar, quando há mais de um): criar com nome e cor pelo teclado da tela, trocar e apagar; cada perfil com favoritos, preferências e saves próprios (`saves/perfil-N`).
- Imagem de fundo sua: as imagens da pasta `themes` do cartão aparecem em APARÊNCIA.
- Modo atração: a proteção de tela mostra as cenas dos jogos, com nome e console.
- Painel Sistema em seções (JOGOS, JOGANDO, APARÊNCIA, TELA E ENERGIA, REDE, SISTEMA), na mesma ordem do ScrapCade OS.
- Ordenar jogos, consoles vazios, capas de novo, filtro "Continuar jogando", filtro de imagem, FPS na tela, relógio 12/24 h, voltar tudo ao padrão.
- Temas 8 bits, Portátil e Oceano; tamanho do texto; BIOS dos consoles; cópia dos saves no pen drive; proteção de tela.

### Alterado
- Pastas iguais às do ScrapCade OS: `saves` e `bios` na raiz do cartão, arcade sem a subpasta `roms`.
- Logo de pixel do ScrapCade OS no menu, na página, no bootloader, no kernel e na animação de boot.
- README sem o nome antigo do sistema (T-OS), no formato de 6 blocos, com LICENSE (GPLv3) e CHANGELOG.

## [0.2.0-beta] - 2026-11-11

### Adicionado
- Ejetar pen drive pelo menu.

### Alterado
- Nintendo 64 em resolução 360 por padrão (mais quadros por segundo).
- Pen drive: as pastas de sistema (boot, efi, sources...) são ignoradas na busca de jogos.

## [0.1.0-beta] - 2026-11-10

### Adicionado
- Menu ScrapCade (carrossel de capas pela GPU, favoritos, mais jogados, fundo do jogo, gerenciador de arquivos, página no navegador) e o driver de controle `joyd` para o Android 2.3.
- Organizador da pasta "Jogos novos", capas e dados baixados sozinhos, tutorial de instalação, capturas e fotos.
