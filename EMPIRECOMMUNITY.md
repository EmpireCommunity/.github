# EmpireCommunity

Contexto para o Regente de cada espaço de trabalho. Cada projeto tem o próprio espaço, com Regente e equipe próprios, e
todos dividem a mesma VPS, os mesmos domínios e o mesmo dono. Aqui fica só o que é comum aos projetos.

Não coloque aqui segredos, documentos pessoais nem detalhe explorável de falha de segurança.

**Manter este arquivo em dia é obrigação de cada espaço** (dono, 2026-12-04). O que um projeto decide ou muda e que
afete outro (endereço, porta, acesso, serviço, integração, regra, limite, etapa do desenvolvimento) entra aqui na mesma
tarefa: a falta de uma informação atrapalha o desenvolvimento dos outros. Entra só o que for útil aos outros projetos;
detalhe interno, histórico e passo a passo ficam no repositório do projeto, porque texto irrelevante também atrapalha a
leitura dos agentes. Ao mudar algo aqui, atualize a data no fim.

## O que é

- Comunidade de jogadores e aficionados por tecnologia, sediada no Brasil. Fundador e dono de tudo (marcas e assets):
  Leonne Martins. Controladora dos dados dos serviços: a equipe administrativa da EmpireCommunity.
- Oferece servidores de jogos (o painel tem servidores de Minecraft, Counter-Strike 1.6, Factorio, RimWorld Together,
  Project Zomboid, The Forest e Sons of the Forest, ligados conforme a demanda: desde 2026-12-14 o
  Sons of the Forest substitui o The Forest e, quando ligado, atende em `play.empirecommunity.cloud:27016` (consulta), com senha e mods
  (RedLoader), com o mundo escolhido na enquete; só entra quem tem o jogo na Steam (desde 2026-12-16), com um instalador de mods para os jogadores; o Minecraft roda Forge 1.20.1 (47.4.0, java 17, modpack de membro) desde 2026-12, não mais NeoForge 1.21.1; o painel tem eggs para 49 jogos), bots para Discord e um ambiente amigável no
  Discord e no WhatsApp. Os membros podem pedir novos jogos no Discord ou no WhatsApp.
- Tudo é gratuito e se mantém com contribuições voluntárias feitas pelo site (Pix, cartão e, em breve, contribuição
  mensal); nada é vendido, exceto no EmpireHub (abaixo). Dados de usuários não são vendidos nem divulgados.
- Recursos só para apoiadores podem existir na instância hospedada, por custo de VPS, e nunca são retirados das versões
  self-hosted.
- **Situação jurídica** (dono, 2026-12-03): a EmpireCommunity não tem CNPJ nem é uma ONG formal, mas não visa lucro.
  Quem recebe os valores é o dono, pessoa física. Os pagamentos são feitos em empirecommunity.org, e o site publica com
  transparência tudo o que entra e sai e o saldo calculado. Termos, privacidade, recebimento e estorno são do site.
- **Pagamentos:** só o site recebe e estorna pagamentos, pelo Mercado Pago e pelo Stripe (a Stripe ainda não está em uso). Cada forma de pagamento usa
  o gateway mais vantajoso, e o outro fica de reserva. O dinheiro recebido pelo Stripe é transferido para a conta do
  dono no Mercado Pago. Nenhum outro projeto integra gateway de pagamento, exceto o EmpireHub (abaixo).
- **EmpireHub, exceção** (dono, 2026-12-23): é um produto à parte, com domínio próprio (empirehub.com.br), fora do modelo
  de contribuições. Vende coins, com meio de pagamento próprio, separado do EmpireCommunity. Ainda não implementado.
- **Contribuições e benefícios** (dono, 2026-12-03): não é venda. Termos (Termos de Uso 3.2 do site, item 3,
  "Patrocínio Comunitário"): **contribuição / contribution**, contribuir, voluntária; **cargo de apoiador / supporter
  role**; página **Contribuir / Contribute**. Evitar: doação, doador, donation, donor, compra, venda, purchase, sale, pacote,
  plano, recompensa, reward, perk como benefício garantido e qualquer texto que ligue benefício a valor pago.
  Modelo confirmado pelo dono (2026-12-03): qualquer valor garante 30 dias de cargo de apoiador; um novo pagamento
  reinicia os 30 dias, sem somar; R$ 50 ou mais num único pagamento dá o cargo VIP. Um pagamento menor depois não
  tira o VIP: ele vai até 30 dias depois do último pagamento de R$ 50 ou mais. Se esse pagamento for estornado, o
  cargo é recalculado. Os Termos 3.2 (item 3) dizem que o cargo é dado à mão pela staff, sem relação com o valor nem
  com o pagamento; o dono decidiu manter o modelo e publicar novos Termos e Política com a fase d, numa versão
  depois da 3.3, feitos pelo time do site. A 3.3 sai com a contribuição mensal e mantém o cargo dado à mão.
  Até a versão da fase d, nenhum cargo é concedido automaticamente por pagamento. Só o cargo é garantido. A staff
  pode tirar o cargo automático, antes do prazo, de quem for punido pelas regras do Discord da comunidade; o estorno
  continua possível a pedido. O acesso do EmpireMuse não vem com o cargo automático: continua só por ticket no Discord
  (dono, 2026-12-04). Benefícios (cosméticos, itens, permissões como mais homes e `/tpa` no Minecraft) são por
  temporada e ocasião, decididos pela staff, e podem não existir num mês. Impulsos (boosts) no Discord também rendem
  benefícios, perdidos ao remover ou não renovar o impulso. Assim como a whitelist mantém os membros no Discord, o
  impulso amplia o que o Discord oferece.
- **Site e EmpireBot** (contrato do Donations 2.0, seção d, 2026-12-04): na página de pagamento, "Entrar com Discord" é
  opcional, com duas caixas desmarcadas (cargo no Discord; benefícios nos jogos). Para cada ID do Discord, o site manda
  ao bot o estado já calculado: "apoiador até" e "VIP até" e as duas caixas, recalculado a cada pagamento, estorno,
  chargeback ou exclusão. Nunca nome, CPF, valor nem e-mail. O bot busca os eventos numa rede interna do Docker, sem
  passar pela internet; cada evento vem assinado pelo site (Ed25519, contrato 2.1); o site guarda os eventos no máximo
  90 dias.
- Nomes: **EmpireCommunity** é a organização e a comunidade; o servidor da comunidade no Discord e o grupo no WhatsApp
  compartilham desse mesmo nome; **EmpireHub** é o produto de jogos de mesa dentro do Discord.
- Nomes do dono: em texto jurídico, **Leone S Martins**; nome público e de usuário, **Leonne Martins**; apelido na
  comunidade e nos jogos, **Or4cu1o**.
- O dono não é advogado: em assunto jurídico, explique em linguagem simples e traga uma recomendação.

## Projetos

GitHub: `EmpireCommunity`. Links com `Oraculo-sh` em READMEs estão desatualizados. Na VPS, os
repositórios ficam em `/root/projects/EmpireCommunity/`.

| Projeto | O que é |
|---|---|
| EmpireMuse (+ Panel, RPC-app, LL-binaries, jishaku) | Bot de música para Discord, com painel web e player como Activity do Discord |
| EmpireHub (+ HubEngine, HubGames, HubGamesDevelopment, HubSite) | Jogos de mesa e cartas no Discord (Discord Activity) |
| EmpireBot | Bot all-in-one da comunidade, privado: o Discord como identidade do jogador nos jogos (whitelist, vínculo, auditoria, bonificações), gestão dos servidores de jogos e da comunidade, painel só para a staff. Desenvolvimento novo desde 2026-12-04 (o código antigo está arquivado em `EmpireBot-legacy`, privado, só leitura) |
| EmpireBot-Open | Versão pública do EmpireBot, GPL-3.0: bot genérico de moderação, automod e comunidade, para qualquer um hospedar. O EmpireBot privado inclui tudo dele e mais as funções exclusivas da comunidade |
| EmpireCraft | Mod, plugin e proxy de Minecraft num só código, público e GPL-3.0, que liga os servidores ao EmpireBot pelo EmpireLink. Um arquivo `.jar` por versão do Java (17, 21 e 25; Java 8 por último), cada um para Forge, NeoForge, Fabric, Quilt, Spigot, Paper, Folia, Velocity, BungeeCord e híbridos. Aceita contas originais e piratas, e Bedrock por Geyser e Floodgate. O mod no cliente é opcional. O add-on do Bedrock fica para depois, à parte |
| EmpireCommunitySite (+ Worker, Donations) | Site da comunidade, no ar (público, GPL-3.0); o Worker conta os membros do Discord (público, GPL-3.0); Donations é o serviço de contribuições (página Contribuir / Contribute), privado |
| EmpireAssets | Biblioteca única de assets, privada: fonte única de imagens, sons, fontes e 3D, com a marca e o design de cada projeto em `projects/`; alguns kits não podem ser redistribuídos |
| github-worker-relay | Cloudflare Worker: anuncia no Discord as releases de toda a organização e avisa a staff das issues, PRs e discussões de outras pessoas |
| EmpireDownloads | Catálogo privado e oculto de ferramentas, mods e arquivos de desenvolvimento dos jogos (não são cópias dos jogos), para quem tem o cargo Membros no Discord; login pelo app OAuth2 compartilhado EmpireCommunity; arquivos no bucket R2 `empire-downloads` (única cópia, com bloqueio contra exclusão) |
| EmpirePanel-Extension-MCP | Extensão MCP do painel Pterodactyl, pública |
| discord-development-plugin-cc | Plugin `discord-dev` do Claude Code, público, da comunidade: skills, regras, revisor e consulta à documentação oficial do Discord para bots, interações, Activities e OAuth2. Instalado na VPS; use-o em todo desenvolvimento para o Discord (EmpireMuse, EmpireBot, EmpireHub). Problema ou falta no plugin: abra uma issue no repositório dele e avise o dono |
| .github | Perfil da organização e guias de colaboração |

- **EmpireBot e EmpireCraft, divisão planejada** (dono, 2027-01-02, em estudo, não implementar ainda): o EmpireBot é o bot de gestão da
  comunidade e cuida do que vale para todos os jogos (whitelist para quem está no Discord, vínculo com o ID do jogo, aviso de servidor
  ligando ou desligando). O que é só do Minecraft, como a ponte de chat com o Discord, fica em um bot do EmpireCraft, hospedado junto com
  o EmpireBot. O repositório do EmpireCraft fica só com os mods.
- **Jogos do EmpireHub são módulos** (dono, 2027-01-02): adicionar um jogo não deve exigir mudar o código do Hub nem da engine. Em
  construção: hoje o Hub lê o `game.ini`, mas um jogo novo ainda pede edição à mão.
- **Bots separados, mas integrados** (objetivo do dono, 2026-12-03): os bots (EmpireBot, EmpireMuse, EmpireHub) se
  comunicam entre si e podem compartilhar o mesmo banco para alguns dados, para formar um conjunto homogêneo. Ao
  projetar dados ou APIs de um bot, considere os outros.

## Assets e identidade visual (EmpireAssets)

- **Fonte única** de imagens, sons, fontes, modelos 3D (só GLB) e logos de todos os projetos. Não copie assets soltos
  de outro lugar: use `tools/export.py <destino> --profile web|game2d|game3d` (gera `CREDITS.md` e
  `assets.lock.json`) ou clone parcial/submódulo (`docs/CONSUMING.md`). Para escolher: `AGENTS.md` e `RECIPES.md`.
- **Licenças:** o repositório é privado e precisa continuar assim. Vários kits (licença própria de autores do itch.io,
  `restricted`) **não podem ser redistribuídos**: use-os dentro do produto, nunca como download. **Repositório público
  (GPL) só recebe kits de status `ok` (CC0/OFL)**; `attribution` só com o crédito publicado; os demais, nunca.
- **Marca, design e imagens de cada projeto:** `projects/<Projeto>/` no EmpireAssets, fora de `assets/` (dono, 2027-01-02): logos,
  avatares, banners, ícones, capas e imagens das atividades, com o `DESIGN.md` e um README de origem e licença. Hoje: EmpireCommunity,
  EmpireMuse, EmpireHub, EmpireDownloads, EmpireBot e EmpireCraft. Arte nova de um projeto vai para lá,
  para não se perder. Todos os direitos reservados; em repositório público, só com OK do dono. O `export.py` não alcança essa pasta:
  copie só o arquivo que for usar.
- **Identidade geral:** `projects/BRAND.md`. `projects/references/` são estilos de outras marcas, só para consulta. A enquete de
  vote.empirehub.com.br (`projects/EmpireHub/brand/vote-empirehub/`) é sugestão da comunidade para o EmpireHub, não a definição do design.
- **Originais e alternativas:** o arquivo sem marca é o que está em uso; a alternativa tem o mesmo nome com `-alt` e serve só para avaliação.
- **Asset novo:** deixe o arquivo em `EmpireAssets/downloads/` e peça ao espaço do EmpireAssets: a importação confere
  hash, nomes e licença.
- **EmpireHub:** a fonte dos assets é o EmpireAssets (dono, 2026-12-04); a cópia do Hub fica em
  `EmpireEngine/engineassets/`. O `EmpireHubEngine-legacy` tem kits que não podem ser redistribuídos e nunca fica público; o EmpireHubEngine
  novo nasceu sem eles e será aberto (dono, 2027-01-02).

## Status de desenvolvimento

Para que todos os espaços saibam como andam os projetos dos outros. Cada espaço mantém a própria linha atualizada
sempre que a etapa ou a versão mudar: estado em poucas palavras, a versão atual (release mais recente no GitHub), o que
está sendo feito agora, a porcentagem estimada do projeto inteiro (não da etapa) e a data da atualização. Linha curta;
detalhes ficam no repositório. "—" = o espaço ainda não preencheu; versão "—" = sem release.

| Repositório | Estado | Versão atual | Etapa atual | Progresso | Atualizado em |
|---|---|---|---|---|---|
| .github | No ar: perfil da organização e guias de colaboração | — | Página da organização em atualização | contínuo | 2027-01-02 (Batuta) |
| EmpireAssets | Em uso, privado: 363 kits (Kenney All-in-1 3.9, terceiros e addons do Godot em `assets/godot`), catálogo e exportação (também em WAV) | v1.0.0 (2026-11-06); a main já tem o Kenney 3.9, a categoria `godot` e o `--wav` (PRs #8 a #10) | Marca, design e imagens de cada projeto em `projects/` desde 2027-01-02; manutenção; addons do Godot ainda não testados no export web | 90% | 2027-01-02 (Batuta) |
| EmpireBot | No ar no servidor da comunidade desde 2027-01-01, em versão mínima de teste: moderação, vínculo da conta do Minecraft Java e página de verificação da staff; ligado com os módulos desligados | — (sem release; imagem `8d22407dd5a2`) | Teste da versão mínima com o dono (30 a 40 min); funções novas esperam esse teste. Prioridade atual: a integração com o EmpireCraft (plano em `docs/plan.md`) | 25% | 2027-01-02 (EmpireBot) |
| EmpireBot-Open | Em desenvolvimento, sem release. Na main: moderação, automod (canal-isca, flood e repetição), cargos e verificação, painéis de cargos, boas-vindas, "meus dados" e permissões; falta o painel web | — (pacotes ainda fora do npm) | Pausado enquanto o EmpireCraft tem prioridade; registro de mensagens no PR #20, aberto | 30% | 2027-01-02 (EmpireBot) |
| EmpireCommunitySite | No ar em empirecommunity.org, com Termos e Política 3.2 | v1.6.0 (2026-12-24) | Sem trabalho em andamento. Contribuição mensal pronta, fechada e com a abertura pausada; quando abrir, sai com Termos e Política 3.3, depois da v0.1.10 do Donations e da configuração da Stripe | 90% | 2027-01-02 |
| EmpireCommunitySite-Donations | No ar na v0.1.9, aberto ao público desde 2026-12-11 (Pix, crédito e débito, pelo Mercado Pago) | v0.1.10 (2026-12-12), ainda fora de produção | Publicar a v0.1.10: autorizada pelo dono, espera a confirmação do teste da cópia de segurança. Depois: (b) mensal pela página da Stripe, pronta e fechada na main; (c) formulário embutido; (d) Discord e EmpireBot | 55% | 2027-01-02 |
| EmpireCommunitySite-Worker | No ar: contagem de membros do Discord para o site, a cada 12 h | — | Manutenção, sem trabalho em andamento | 100% | 2027-01-02 |
| EmpireCraft | Em desenvolvimento por um desenvolvedor da comunidade, por PR; nós revisamos. Os arquivos já ligam e desligam em servidores reais no CI, da 1.20.1 à 26.4.1, ainda sem função para o jogador | — (em preparo: v1.0.0-beta.1) | Etapa A, 4 de 9 (A1 a A4 prontas); próxima: A5, configuração, idiomas e log. A beta.1 será para Fabric 1.20.1, lado do servidor | 10% | 2027-01-02 (EmpireBot) |
| EmpireHub | Em beta, no servidor EmpireCommunity do Discord: oito jogos (dominó, damas, xadrez, ludo, sinuca, truco, capote e Duno), login do Discord, perfil, cosméticos grátis e botão Sugerir; sem venda de coins | v1.0.0-beta.1; no ar o código `16bc90ed` | Passar os oito jogos para a engine nova (Truco, Capote e Duno no ar, em teste) e transformar os jogos em módulos | 80% | 2027-01-02 (EmpireHub) |
| EmpireHubEngine | Privado, será aberto ao público; engine dos jogos em Godot 4.8, com contrato, peças prontas, simulador e ferramentas para criadores. A antiga está arquivada em `EmpireHubEngine-legacy` | 0.3.0 no ar, sem release no GitHub | 0.4.0 pronta na máquina de desenvolvimento, à espera das revisões de 2027-01-03 | 80% | 2027-01-02 (EmpireHub) |
| EmpireHubGames | Público; oito jogos no ar, com mesa em Godot, regras em TypeScript e um `game.ini` por jogo | v1.0.0-beta.1 | Módulos: um jogo novo deve entrar mexendo só neste repositório. As versões para a engine estão em branches locais | 75% | 2027-01-02 (EmpireHub) |
| EmpireHubGamesDevelopment | Público; guia, modelos e ideias. Os modelos publicados ainda são os antigos | — | Guia da engine pronto em branch local; muda de novo com os módulos | 70% | 2027-01-02 (EmpireHub) |
| EmpireHubSite | Sem site publicado; Termos e Política de Privacidade escritos | 0.1.0, sem release | Espera o OK e a data do dono | 30% | 2027-01-02 (EmpireHub) |
| EmpireMuse | No ar, em teste pelo dono: player estilo Spotify no painel e como Activity do Discord, fila aberta a todos (5 músicas por pessoa, pular por voto, cargo DJ), rádios ao vivo e mixes 24 h, playlists do servidor no player; bot no host com usuário próprio, no código `e0ee59a5` da main | v2.2.0 (2026-11-01); prévia v2.3.0-rc.7 (2026-12-22) | Em rascunho, revisados e fora do ar (PRs #355 a #359): aviso de servidor sem o bot, botão de reportar problema, retenção de 90 dias (só conta), bloqueio de música, cifra das filas e sessões em disco e roteiro de incidente. Faltam o OK do dono para juntar, atualizar o PR da v2.3.0 (#351, em conflito com a main), o teste do dono, a publicação e a volta do bot ao Docker | 95% | 2027-01-02 (EmpireMuse) |
| EmpireMuse-LL-binaries | Dependência do bot (binários do Lavalink) | 0.0.5 (2026-10-27) | Manutenção, sem trabalho em andamento | contínuo | 2027-01-02 (EmpireMuse) |
| EmpireMuse-Panel | No ar em `muse.empirecommunity.org/panel` e, como Activity do Discord, em `play-muse.empirecommunity.org` (mesmo contêiner `empiremuse-panel`) | só tag v1.0.0-rc.2, sem release | Em rascunho, fora do ar: tela de servidor sem o bot e link de reportar problema (PR #76) e frase de música indisponível (PR #77). O PR da v1.0.0 (#73) está em conflito com a main; a versão sai logo depois da v2.3.0 do bot | 93% | 2027-01-02 (EmpireMuse) |
| EmpireMuse-RPC-app | App de presença no Discord do EmpireMuse | 2.6.2 (2026-10-15) | Manutenção, sem trabalho em andamento | contínuo | 2027-01-02 (EmpireMuse) |
| EmpireMuse-jishaku | Dependência do bot (fork do jishaku) | v2.6.6.post3 (2026-10-27) | Manutenção, sem trabalho em andamento | contínuo | 2027-01-02 (EmpireMuse) |
| EmpirePanel-Extension-MCP | Publicada e instalada no painel; teste ao vivo OK | v0.1.3 (2026-12-02) | Manutenção, sem trabalho em andamento | 90% | 2026-12-04 (infra) |
| discord-development-plugin-cc | Público; instalado nas sessões da VPS, em uso no desenvolvimento para o Discord | — (sem release; plugin 0.4.2) | Manutenção, sem trabalho em andamento | contínuo | 2027-01-02 (Batuta) |
| github-worker-relay | No ar: anuncia no Discord as releases e, em um canal da staff, as issues, os PRs e as discussões de outras pessoas | 2.3.0, sem release no GitHub | Manutenção; falta confirmar a primeira mensagem da equipe no Discord | contínuo | 2027-01-02 (Batuta) |
| EmpireDownloads | No ar e aberto aos membros (cargos Membros, Admin e Moderadores) desde 2026-12-15; Worker de entrega no ar desde 2026-12-13; atualização automática ligada (tag `latest`, 08:00 UTC, só o portal) | 0.3.2 (2026-12-16) | Publicações com categorias, endereços mascarados, editor de descrição com prévia e imagens (0.2.0 a 0.3.1, PRs #9 a #13); envios longos sem pausas do Discord (0.3.2, PR #17); ensaio de rollback feito; sem tarefa em andamento; faltam testes do dono com contas reais (lista em `docs/plan.md`) | 100% | 2026-12-23 (EmpireDownloads) |

Frentes sem repositório próprio (cuidadas pelo espaço de infraestrutura do dono):

| Frente | Estado | Versão atual | Etapa atual | Progresso | Atualizado em |
|---|---|---|---|---|---|
| VPS compartilhada (Traefik, Cloudflare, Uptime Kuma) | Em produção | Traefik v3.8.2, Uptime Kuma 2.5.13, Arcane 3.3.0, Docker 29.10.2 | Manutenção; VPS reiniciada em 2026-12-29 (kernel 6.12.122): o bot do EmpireMuse (unit transitória `empiremuse-host`) não volta sozinho em reboot, então avise o EmpireMuse; falta monitoramento de métricas. O PostgreSQL central tem backup diário e teste semanal de restauração | contínuo | 2027-01-02 (Batuta) |
| Painel Pterodactyl e extensões | Em produção, 14 extensões | Painel v2.0.0 (estável, Extension SDK 2.0.0), Wings 1.13.6 | Subdomínios aguardando o nic.eu.org; busca do CurseForge aguardando a Overwolf | 85% | 2026-12-11 (infra) |
| Servidor próprio e servidores de jogos | 7 jogos instalados, ligados conforme a demanda (em uso: Sons of the Forest com mods, mundo novo desde 2026-12-18, ligado só nas sessões do grupo; os jogadores usam o instalador 1.6 do EmpireDownloads); RCON pela VPS e fail2ban prontos | — | Troca de RAM em 2026-12-05; depois, backups dos jogos | 80% | 2026-12-21 (infra) |
| CS 1.6 Empire Edition (cliente, launcher e servidor) | Publicada no atualizador | 1.4.1 (launcher 1.2.1) | Testes no jogo com o dono; depois, novos instaladores com o launcher 1.2.1 | 85% | 2026-12-04 (infra) |
| Instalador do RimWorld Together | Pronto | 1.0.1 | O servidor ainda não tem mundo; falta o teste no jogo | 70% | 2026-12-04 (infra) |

## Repositórios: licença, proteção e revisão

Regra do dono (2026-11-12). Não pergunte de novo; aplique.

- **Privado:** todos os direitos reservados à organização EmpireCommunity e ao dono. Sem licença aberta; o arquivo
  LICENSE traz só o aviso de direitos reservados.
- **Público:** GNU GPL. MIT só quando for cabível e necessário, com o motivo registrado nas decisões do projeto.
- **Imagens Docker:** projeto público publica no Docker Hub; projeto privado, no GHCR.
- **CodeRabbit:** só em repositório público (o plano gratuito não cobre privados). Em privado, a revisão é a da equipe.
- **Proteção de repositório público** (padrão do EmpireCommunitySite):
  - `main` só recebe mudança por PR, com os checks obrigatórios verdes e as conversas resolvidas; vale também para
    administradores; sem force-push e sem apagar a branch.
  - Tags `v*` imutáveis (não se movem nem se apagam) e criadas só por administradores; releases imutáveis.
  - Actions com versões fixadas por SHA e lista de ações permitidas; alertas e correções de segurança do Dependabot.
  - Segredos de publicação do Docker Hub (`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`) são da organização, visíveis a
    todos os repositórios, porque todo projeto público publica no Docker Hub; sem environment `release`. Exceção: o
    EmpireCraft não publica no Docker Hub e usa o environment `release`, com aprovação do dono.
- **Repositório privado no plano Free:** o GitHub não oferece proteção de branch, rulesets nem checks obrigatórios.
  Isso é aceito; a disciplina continua a mesma (branch, PR, CI verde, revisão da equipe), só que sem trava automática.

## Endereços

Registro de domínios e VPS na Hostinger; DNS e proxy na Cloudflare. A tabela traz todos os nomes que existem na
Cloudflare (conferido em 2026-12-04, zonas empirecommunity.org, empirecommunity.cloud e empirehub.com.br; a zona
playempire.eu.org está pendente). Nome novo: pedir ao dono e acrescentar aqui.

Cada site tem identidade própria, para deixar claro do que se trata.

Tudo o que é da nuvem de jogos fica em `empirecommunity.cloud`; o institucional e a comunidade, em
`empirecommunity.org` (dono, 2026-12-03).

| Endereço | Função | Situação (data da checagem) |
|---|---|---|
| muse.empirecommunity.org | Site público do EmpireMuse (apresentação, funcionalidades, comandos, páginas legais); o painel, com login, fica em `/panel` | No ar (2027-01-02) |
| play-muse.empirecommunity.org | Host da Activity do EmpireMuse, aberto pelo Discord (URL Mapping de `<id>.discordsays.com`); fora do Discord só mostra como abrir. O app não é verificado: a Activity só funciona em servidores com menos de 25 membros, para a equipe e para até 50 testadores | No ar (2027-01-02) |
| empirecommunity.org | Site institucional da organização | No ar (2027-01-02) |
| empirehub.com.br | Site do EmpireHub | Sem site publicado (404, 2026-12-04), apesar de READMEs o citarem |
| empirecommunity.cloud | Servidores de jogos: acesso aos jogos | Sem serviço (404, 2026-12-04) |
| panel.empirecommunity.cloud | Painel Pterodactyl (v2.0.0) que gerencia os servidores de jogos | No ar (2026-12-03) |
| status.empirecommunity.cloud | Página pública de status (Uptime Kuma) | No ar (2026-12-03) |
| kuma.empirecommunity.cloud | Administração do Uptime Kuma | No ar, com login (2026-12-03) |
| play.empirecommunity.cloud | Endereço de conexão dos jogos e do SFTP (`:2022`); sem proxy da Cloudflare (DNS only) | No ar (2026-12-04) |
| fastdl.empirecommunity.cloud | FastDL do CS 1.6, atualizador da CS 1.6 Empire Edition, fotos do `/perfil` e a enquete do Sons of the Forest em `/enquete/` (encerrada em 2026-12-14, temporária) | No ar (2026-12-14) |
| node1.empirecommunity.cloud | API do nó Wings; usada só pelo painel | No ar, com autenticação (2026-12-04) |
| docker.empirecommunity.cloud | Arcane (administração dos contêineres da VPS), atrás do Cloudflare Access | No ar, só o dono (2026-12-04) |
| pay.empirecommunity.org | Página de pagamento do Donations (formulários embutidos do Stripe e do Mercado Pago), separada do site | Planejado para a fase (c); ainda não responde (2027-01-02) |
| bot.empirecommunity.org | Página do EmpireBot (verificação da staff, login pelo app EmpireCommunity); contêiner na VPS, `/docker/empirebot-teste`; ainda sem Cloudflare Access na frente (decisão do dono pendente) | No ar (2027-01-01) |
| downloads.empirecommunity.org | Portal privado e oculto do EmpireDownloads (login com Discord; contêiner na VPS); sem indexação | No ar desde 2026-12-14, aberto aos membros desde 2026-12-15 |
| dl.empirecommunity.cloud | Entrega dos arquivos do EmpireDownloads: Worker da Cloudflare na frente do R2, só com token do portal | No ar desde 2026-12-13 |
| playempire.eu.org | Domínio grátis para os subdomínios dos servidores dos membros (extensão Subdomains do painel) | Aguardando aprovação do nic.eu.org (pedido de 2026-12-02) |
| www.empirecommunity.org, www.empirecommunity.cloud, www.empirehub.com.br | Redirecionam (301) para o domínio sem `www` | No ar (2026-12-04) |
| github-relay.empirecommunity.org (e `*.github-relay`) | Cloudflare Worker do github-worker-relay: recebe os webhooks do GitHub (só POST) | No ar (2026-12-04) |
| play.empirehub.com.br | Reservado ao EmpireHub | Sem serviço (404, 2026-12-04) |
| play-teste.empirehub.com.br | Ambiente de teste do EmpireHub, aberto pelo Discord (Discord Activity) | No ar (2026-12-23) |
| vote.empirehub.com.br | Túnel antigo `vote-empirehub` | Fora do ar (530, 2026-12-04) |
| home, proxmox, omada, npm `.empirecommunity.cloud` | Administração da casa e do servidor próprio, por túnel da Cloudflare; uso só do dono | No ar, só o dono (2026-12-04) |
| `send.*` e `rsend.*` (nos três domínios) | Registros de envio de e-mail do Resend (ver abaixo); não mexer | Ativos (2026-12-04) |

- **Discord:** use sempre `https://empirecommunity.org/discord` em qualquer projeto. Já está aplicado: abre uma página
  do site que leva ao convite vigente `discord.gg/7Pxg3gyr8n` (checado em 2026-12-04). O convite `discord.gg/KgtyNg9U6H`
  segue ativo, mas tem outra finalidade: não deve ser usado pela EmpireCommunity nem por seus projetos.
- **Login com Discord (OAuth2)** (dono, 2026-12-11): um único app do Discord, **EmpireCommunity**, só para login, sem
  bot no servidor, serve todos os projetos, exceto o EmpireMuse. Cada serviço registra o próprio redirect nesse app e
  guarda o Client ID e o Client Secret no próprio `.env`. Para conferir se a pessoa está no servidor e quais cargos tem,
  use o escopo `guilds.members.read` com o token do próprio usuário: não precisa de bot. O token do bot do EmpireBot
  continua separado e só serve ao bot. O EmpireBot já usa esse app (2027-01-01); o painel Pterodactyl migra
  quando o próprio espaço decidir: o ID do usuário no Discord é o mesmo em qualquer app, então os vínculos continuam.
  **Nenhum serviço chama o revoke do Discord** (`/oauth2/token/revoke`) nesse app: revogar derruba o login do
  usuário em todos os outros serviços; ao sair, apague só a cópia local do token.
  Risco aceito pelo dono: o segredo é compartilhado; um vazamento em qualquer serviço obriga a trocar o segredo em
  todos ao mesmo tempo, e todos os logins caem até a troca.
- **WhatsApp:** `https://chat.whatsapp.com/GfCtl35a7MwKfDvI1MzK8n`. Só aparece em conteúdo em português: o grupo é de
  brasileiros e não é recomendado a estrangeiros.
- **Público:** cerca de 99% brasileiro. O Discord também é o canal de contato, suporte e colaboração com estrangeiros,
  por causa dos projetos open source; por isso conteúdo público voltado a eles sai em inglês.
- **Outras redes:** a comunidade não tem Facebook nem outras mídias sociais por enquanto.
- **E-mail legal e de contato:** `legal@empirecommunity.org` e `contact@empirecommunity.org`. O recebimento nos três
  domínios é pelo Cloudflare Email Routing.
- **E-mail automático: Resend** (conta do dono), disponível para todos os projetos. Domínios validados para envio:
  empirecommunity.org, empirecommunity.cloud e empirehub.com.br. Use para confirmação, aviso, recuperação de conta e
  afins, com remetente `noreply@<domínio do projeto>`. Cada projeto pede ao dono uma API key própria, só com permissão
  de envio e só no domínio dele; a chave fica no `.env` do projeto, nunca no repositório. Pela API ou por SMTP
  (`smtp.resend.com:587`, usuário `resend`, a API key como senha). Já usa: o painel Pterodactyl. Envio em massa
  (newsletter, aviso a todos os membros) só depois de falar com o dono.
- **Caminhos das páginas sempre em inglês** (decisão do dono, 2026-11-11), em todo site da organização, mesmo com o
  conteúdo em português: `/panel`, `/features`, `/commands`, `/terms-of-service`, `/privacy-policy`. Nunca `/painel`
  ou `/comandos`.

## VPS compartilhada

- Hostinger, Brasil (Campinas), Debian 13, 2 vCPU, 7,8 GiB de RAM. É produção e também a máquina de desenvolvimento de
  todos os espaços: um trabalho pesado de cada vez (build, scan, contêiner de teste) e remova o que criou.
- **Trava do trabalho pesado** (2026-12-23): build, suíte completa de testes, navegador, exportação do Godot, scan e
  contêiner de teste rodam com `flock -o -w 1800 /var/tmp/empire-heavy.lock systemd-run --scope -q -p MemoryMax=2500M
  -p MemorySwapMax=512M <comando>`: só um por vez na máquina toda, e um processo que estoure a memória cai sozinho. O
  `docker build` não respeita o limite de memória, só a fila. Não use a trava em servidor que fica ligado.
- **Vagas de agentes** (2026-12-23): a Batuta (`MAESTRO @ MAESTRO`) define o teto de cada Regente. Recrute só quando a tarefa
  estiver pronta e dispense ao acabar. Antes de recrutar, confira `free -m` (coluna available) e `df /tmp`: abaixo de 2 GiB
  livres ou com o `/tmp` acima de 85%, não recrute e avise a Batuta.
- **RAM é o limite:** mantenha cerca de 2 GiB livres. Em 2026-11-23 a memória acabou e o sistema derrubou todos os
  agentes de uma vez.
- `/tmp` fica em memória: arquivos de trabalho vão para `/var/tmp/agentes/<projeto>/<nome>`, apagados depois. A equipe tem
  os mesmos nomes em todos os espaços, então a pasta do projeto é obrigatória: diga o caminho em cada tarefa.
- Arquivos que não são temporários, como entregas para o dono copiar, ficam em `~/files` (`/root/files`).
- Serviços no Docker Manager da Hostinger, em `/docker/<projeto>/`. Cada espaço mexe só no seu projeto, e com o OK do
  dono. `/docker/traefik` é de todos: uma falha derruba tudo o que está publicado.
- **Exceção temporária do EmpireMuse:** desde 2026-11-24, para desenvolvimento e testes, o bot e o Lavalink rodam
  direto no host, pela unit systemd `empiremuse-host`; a produção será pelo Docker. Por isso o contêiner `empiremuse`
  está parado de propósito (o painel e o `empiremuse-updater-proxy` seguem no Docker): não remova nem ligue esse
  contêiner.
- **Usuário e filtro de rede do EmpireMuse** (2026-12-23): o bot roda como o usuário de sistema `empiremuse-bot`
  (uid e gid 10101, reservados: não reutilize). As conexões de saída desse usuário passam pela tabela nftables
  `inet empiremuse_egress`, que só casa esse uid e recusa destinos internos e locais do host (bloqueio ligado); os outros processos não são
  tocados. Por isso o `nftables.service` está mascarado: não o desmascare nem rode `nft flush ruleset`, que apagariam
  esse filtro e as regras do Docker. Quem precisar de nftables próprio cria uma tabela separada.
- A Hostinger faz uma imagem semanal automática da VPS inteira e guarda no máximo 2 (confirmado pelo dono em
  2026-11-16): um dado apagado pode continuar nelas por até 2 semanas. É esse o prazo a usar nas políticas de
  privacidade. Bancos em serviços externos, como o MongoDB Atlas do
  EmpireMuse, ficam fora dessas imagens e não têm backup.
- **Banco central:** PostgreSQL 18 em `/docker/empire-data`, criado em 2026-12-08 pelo EmpireBot. Um database, usuários próprios
  e uma rede interna por aplicação; sem porta publicada; backup diário guardado 7 dias na VPS. Antes de criar um banco
  novo, considere usá-lo: peça à equipe do EmpireBot para adicionar a aplicação.
- Monitoramento de disponibilidade: Uptime Kuma em `/docker/uptime-kuma`, com página pública em
  status.empirecommunity.cloud. Não há monitoramento de métricas (CPU, RAM, logs).
- Painel Pterodactyl em `/docker/pterodactyl`, nesta VPS; os servidores de jogos rodam no Wings do servidor próprio
  (abaixo), ligado a este mesmo painel.
- **fail2ban em todos os ambientes** (regra do dono, 2026-12-04: segurança básica): VPS (SSH), servidor de jogos (SSH e
  SFTP) e servidor próprio (SSH e interfaces web de administração). Serviço novo que receba login direto da internet,
  sem passar pela Cloudflare, precisa de uma jail no fail2ban; atrás da Cloudflare o IP que chega é o dela, então a
  proteção é a da Cloudflare (Access, regras de limite) e a do próprio serviço.
- **Disco:** o cache de build do Go (`go-build`) cresce com os agentes e já encheu o disco duas vezes; disco cheio
  derruba o painel do Pterodactyl. Quem fizer build pesado roda `go clean -cache` ao terminar.

## Máquina de desenvolvimento (empire-dev)

- Desde 2026-12-24: máquina virtual no servidor próprio (Debian 13, 8 vCPU, 16 GB de RAM, 128 GB de disco), acessada da VPS por
  `ssh empire-dev`. O desenvolvimento do EmpireHub e os testes pesados ficam nela; a VPS fica com a produção e o trabalho leve.
- O servidor próprio às vezes desliga: o que está só nela precisa de commit, e nada de produção pode depender dela.
- Não abra portas dela para a internet nem mexa no Proxmox, nas outras máquinas, na rede ou no firewall: é com o dono.

## Painel Pterodactyl

- `https://panel.empirecommunity.cloud`, v2.0.0 (estável, Extension SDK 2.0.0), com Wings 1.13.6 (as duas versões mais novas em 2026-12-11;
  regra do dono: painel e Wings sempre atualizados). A administração fica em `/panel` (`/admin` não existe no v2).
- **Server Creator** (extensão): o membro cria, redimensiona, troca de jogo e apaga os próprios servidores, dentro da cota
  que a staff der a ele (servidores, RAM, disco, CPU, bancos, backups e portas). A cota padrão é zero: só cria quem
  recebeu cota. Os jogos são todos os eggs do painel (49), sempre na versão mais recente (`pterodactyl/game-eggs` e os de fábrica do painel) e
  separados por categoria (Minecraft, Tiro (FPS), Sobrevivência, Sandbox, Automação, Estratégia, Corrida, Simulação,
  Casual, Voz; marcadores extras Source Engine, Com mods, Proxy). A staff ajusta as cotas em `/panel/server-creator`; as rotas
  de administração (por exemplo `/api/admin/extensions/server-creator/users/{id}/quota`) exigem um administrador do
  painel. Automatizar cotas pelo EmpireBot: combinar com o dono.
- **Quem recebe cota** (dono, 2026-12-04):
  - membros responsáveis por um servidor da comunidade: o servidor continua sendo da comunidade e é atendido pelo
    EmpireBot;
  - quem ajuda a manter a infraestrutura (por exemplo, contribuindo para uma peça do servidor) pode pedir cota por
    ticket ou e-mail, para uso particular de jogos ou aplicações do painel. A staff avalia cada pedido e concede só
    depois de aprovar, a seu critério, sem valor mínimo e sem garantia; a pessoa precisa declarar o uso, para não
    quebrar nenhuma regra que afete a comunidade. Esses servidores particulares não são atendidos pelo EmpireBot.
- **Login pelo Discord** (extensão SSO): as contas continuam criadas pela staff; o membro liga o Discord em Conta →
  Connections e passa a entrar com ele. O vínculo fica no banco do painel (tabela `sso_identities`: ID do Discord ↔
  usuário do painel), a ponte natural entre o Discord e o painel. Não há API para consultar esse vínculo de fora: ler o
  banco ou criar uma rota, só combinando com o dono.
- **Server Groups** (extensão): a staff agrupa servidores e dá a um usuário acesso a um grupo inteiro de uma vez, por
  exemplo a equipe que cuida de vários servidores da comunidade.
- **SFTP** (`play.empirecommunity.cloud:2022`): incentivar chave SSH (Conta → SSH Keys) no lugar de senha, sobretudo na
  staff; subusuários só com as permissões necessárias. O gerenciador de arquivos do painel faz o mesmo sem SFTP (até
  100 MB por arquivo, porque passa pela Cloudflare). O login por senha não pode ser desligado (SSO 1.2.0). Membro
  bloqueado pelo fail2ban por errar a senha: pedir o desbloqueio ao dono.
- **Avisos** (extensão Announcements): faixas de aviso no painel, por período e por área, com envio opcional por e-mail.
- **Mods e plugins de Minecraft** (extensões Minecraft Toolkit e Minecraft Content): pelo painel, o membro instala mods,
  plugins, datapacks e modpacks do Modrinth, Hangar, Spigot, FTB e CurseForge (a busca do CurseForge ainda não funciona:
  aguarda liberação da Overwolf) e edita o `server.properties` e a lista de jogadores. O EmpireCraft sai no GitHub; publicar no
  Modrinth, o que o deixaria instalável pelo painel, ainda é decisão do dono.
- **Integração por API:** a API do cliente (chave `ptlc_` de um usuário, só os servidores dele) cobre energia, console
  (WebSocket), arquivos, backups e bancos. Rotas de extensão: `/api/client/servers/{id}/extensions/<id>` e, para
  administradores, `/api/admin/extensions/<id>`.
- **Subdomínios:** cada servidor de membro poderá ter um subdomínio em `playempire.eu.org` (aguardando o nic.eu.org).
  `empirecommunity` fica só para os servidores da própria comunidade.
- **MCP** em `https://panel.empirecommunity.cloud/mcp` (login OAuth pelo navegador), só para administradores.
- E-mail do painel pelo Resend, remetente `noreply@empirecommunity.cloud`.

## Servidores de jogos a partir da VPS

Para o EmpireBot, o EmpireCraft e o que mais precisar falar com os jogos:

- A VPS e o servidor próprio se ligam por WireGuard: VPS `10.250.0.1`, servidor `10.250.0.2`. Os servidores de jogos
  ficam em `10.0.0.101`, que a VPS alcança por esse túnel (inclusive de dentro dos contêineres).
- Banco MariaDB dos servidores de jogos: `10.250.0.2:3306` (criado pelo painel, por servidor).
- **O que é privado entre a VPS e o servidor próprio fica só entre os dois** (dono, 2026-12-04): passa pelo túnel e só
  aceita o outro lado. Hoje o MariaDB aceita só a VPS e os servidores de jogo; o RCON, só a VPS. Os servidores de jogo
  (contêineres, inclusive os criados pelos membros) **não** abrem conexão para a VPS pelo túnel: plugin ou mod que
  precise chamar um serviço na VPS precisa de exceção por porta, pedida ao dono. A VPS chamar o servidor de jogo
  funciona sem exceção. Serviço novo na VPS feito para o servidor próprio: escutar em `10.250.0.1` e aceitar só
  `10.250.0.2`.
- **RCON:** só a VPS alcança (do host ou de dentro dos contêineres); da internet e da rede local é bloqueado.
  Endereços, portas e senhas em `/etc/empire-rcon.env` (só root; nunca copiar para repositório nem mostrar em log).
  Testado em 2026-12-04.
  - Minecraft `29000`, Factorio `29001`, Project Zomboid `29002`: RCON padrão Source (TCP: autentica, depois o comando).
  - CS 1.6: **sem RCON** desde 2026-12-04 (pedido do EmpireBot): a integração com o CS será por um plugin AMXX no servidor (planejado),
    pelo túnel, no EmpireLink (porta 29100, abaixo). O console do painel
    continua funcionando (testado).
  - Minecraft (com mods): nos primeiros minutos depois de ligar, a senha é aceita mas a resposta atrasa (passa de 30 s).
    O Minecraft tem um único buffer de resposta para o RCON, então mandar um comando por vez, com uma conexão só;
    comandos simultâneos misturam as respostas.
  - Só responde com o servidor ligado (eles ficam desligados quando ninguém joga). Cliente de exemplo, sem
    dependências: `/var/tmp/agentes/pterodactyl/rcon-teste.py <minecraft|factorio|zomboid> "<comando>"`.
  - RimWorld Together não tem RCON. Servidor novo com RCON: pedir ao dono (porta na faixa 29000–29099).
- **Rede, firewall, roteador e servidor próprio** são cuidados pelo dono, fora deste ambiente: pedidos de porta, regra de
  firewall ou mudança no servidor vão ao dono.
- **EmpireLink** (canal do EmpireBot com o plugin ou mod de cada servidor; o RCON fica só para o que o plugin ou mod
  não fizer). **Porta liberada em 2026-12-04, a pedido do EmpireBot: `10.250.0.1:29100/TCP`**, e o plugin abre a conexão
  até o bot. Em 2027-01-02, o contrato v1 está em `EmpireCraft/docs/contracts/`, mas o lado do bot ainda não existe e nada escuta
  nessa porta. Testado: os servidores de jogo e o servidor próprio alcançam; da internet e da LAN não chega. As outras
  portas da VPS continuam fechadas para os servidores de jogo.
  - Todo servidor de jogo chega com o mesmo IP, `10.250.0.2`, inclusive os criados pelos membros: a rede não distingue
    servidor da comunidade de servidor de membro. Quem barra é a **credencial própria de cada servidor** da comunidade,
    obrigatória no EmpireLink (ligada ao ID do servidor no painel); o bot também deve limitar as tentativas com
    credencial errada. A credencial fica num arquivo do servidor: em servidor da comunidade, só a staff tem acesso aos
    arquivos.
  - O tráfego vai cifrado pelo WireGuard. O bot pode escutar em `10.250.0.1:29100` ou ser publicado pelo Docker nessa
    porta: o firewall da VPS só aceita a 29100 vinda do túnel (servidor próprio), da própria VPS e dos contêineres dela.
  - Outra porta ou um serviço novo para os jogos: pedir ao dono.
- Feito em 2026-12-04, a pedido do EmpireBot: RCON do CS 1.6 desligado; SFTP mantido na porta 2022 com o Wings 1.13.6
  e fail2ban (5 falhas em 10 minutos bloqueiam o IP por 1 hora, e o tempo cresce para quem repete, até 1 semana).
- Jogadores conectam em `play.empirecommunity.cloud`; SFTP dos arquivos em `play.empirecommunity.cloud:2022`.

## Servidor próprio

Servidor local em Goiânia, Xeon E5-2667 v4, com 96 GB de RAM desde 2026-12-24 (até 56 GB somados para os servidores de
jogos; a placa aceita até 128 GB): é o nó Wings do painel Pterodactyl e hospeda os servidores de jogos. A comunidade também aceita contribuições em
peças para ele.

## Publicar um serviço (Traefik + Cloudflare)

O Traefik só aceita conexões vindas da Cloudflare, na porta 443, com certificado de origem por domínio, sem ACME. Na
prática:

- O registro DNS precisa estar com proxy ligado (nuvem laranja); em "DNS only" o site não abre.
- O subdomínio precisa estar coberto pelo certificado de origem. Domínio novo exige certificado novo e mudança no
  Traefik.
- O compose do serviço entra na rede externa `proxy`, com estas labels:

```yaml
    networks: [proxy]
    labels:
      - traefik.enable=true
      - traefik.docker.network=proxy
      - traefik.http.routers.meu-servico.rule=Host(`sub.empirecommunity.org`)
      - traefik.http.services.meu-servico.loadbalancer.server.port=8080
```

- Serviço interno (banco, API entre contêineres) fica fora da rede `proxy`, em rede própria.
- Mudar a configuração do Traefik recria o contêiner e derruba todos os sites por um instante. Redirecionamento simples
  é melhor como regra na Cloudflare.
- Esta VPS não tem `cloudflared` rodando: não use Cloudflare Tunnel.

## Regras legais comuns

- Foro: Goiânia-GO. Leis de referência: LGPD e Marco Civil da Internet.
- Cada serviço hospedado publica Termos e Política em `/pt-br` e `/en-us`, com o mesmo conteúdo nos dois idiomas.
  Versões self-hosted não trazem páginas legais: quem hospeda escreve as próprias.
- O EmpireBot não tem site próprio: ficará coberto pela Política de Privacidade da EmpireCommunity em
  empirecommunity.org, numa seção própria (dono, 2026-12-04). Em 2027-01-02 essa seção ainda não foi escrita.
- Logs de acesso e segurança ficam 6 meses e depois são apagados, exceto o registro de acesso do proxy da VPS, que fica até
  90 dias; ele guarda o caminho completo: não ponha dado pessoal nem token na URL. Os demais dados ficam enquanto em uso e são apagados a
  pedido, exceto o que a lei obrigar a guardar.

Atualizado em 2027-01-02.
