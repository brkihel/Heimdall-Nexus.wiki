# Configuração

## Modificadores de mundo e acesso

Na instalação, expanda **Modificadores de mundo** para escolher dificuldade de
combate, penalidade de morte, recursos, invasões e portais. Depois da instalação,
use **Jarl → Server Config**. Em um mundo já existente, o switch **Gerenciar
modificadores pelo Jarl** começa desligado para preservar os ajustes atuais.
Quando ligado, salve as opções e reinicie o Valheim para aplicá-las. Regras como
sem mapa e risco de incêndio usam switches separados.

No mesmo lugar, cadastre admins, whitelist e banidos com a **ID da plataforma**
(Steam ou Xbox), uma por linha. O nome é apenas um lembrete para você; o jogo
autoriza pela ID. Ativar a whitelist restringe a entrada às IDs permitidas;
admins entram nela automaticamente. As listas são relidas pelo Valheim após
alguns segundos, sem reinício. Confirme a ID antes de conceder poderes de admin.

## Jogo e painel

O instalador escreve as opções de partida em /srv/valheim/server.env e cria heimdall-valheim.service. O painel usa esse serviço para ligar e parar o Valheim. Os mundos ficam em /srv/valheim/saves, separados das atualizações do SteamCMD. As opções de site, painel e coletores ficam em /etc/heimdall-nexus/heimdall.env. A conta do painel fica em /etc/heimdall-panel/config.json.

Se o servidor aceitar jogadores, mas não responder à consulta local de status UDP (A2S), o painel usa a mensagem `Game server connected` da execução atual para indicar que está no ar. Nesse caso, o número de jogadores fica indisponível (`—`) e o horário do mundo mostra o último save, sem afirmar que não há ninguém jogando. A senha do jogo pode ser consultada localmente com `sudo grep '^VH_PASSWORD=' /srv/valheim/server.env`; não compartilhe essa saída.

Use o painel no dia a dia. Se alterar uma configuração de sistema manualmente, reinicie somente o serviço web ou coletor afetado. Atualizações futuras devem preservar as pastas de dados da instalação.

## Dados ao vivo

O Layout Editor oferece valores arrastáveis (**Adicionar → Dados ao vivo**). Estado do servidor, jogadores e mundo podem ser usados em servidor vanilla. Estações e saga exigem o mod ou a fonte correspondente. Quando falta uma fonte, aparece um marcador; escolha os grupos apropriados. Os grupos escolhidos são registrados em /api/features.json.

## Lista do modpack

A página inicial lê mods.json. Ao selecionar um pacote Hexium, o instalador importa sua lista para o site. A escolha separada de instalar no servidor baixa o pacote e suas dependências fixadas para o BepInEx, pulando pacotes explicitamente marcados só para cliente. O painel lê o mods.lock.json resultante. Alguns mods exigem configuração adicional.

Quando o pacote ganhar versão nova, abra **Jarl → Aparência → Modpack**. A
página consulta o Hexium sozinha e compara a lista publicada com a nova: mods
novos, que saíram e que mudaram de versão. Mods sem descrição revisada ganham
um campo para o texto em português; em branco, o site usa o texto original do
Hexium, e o que você escrever fica guardado para as próximas atualizações.
Nada muda no site até **Aplicar e publicar**. Isso atualiza só a lista do
site; os mods do servidor são geridos no **Mod Manager**.

## Conteúdo

Um site novo começa com textos de exemplo, o favicon do Heimdall e uma paleta neutra. Defina a identidade em **Aparência** e os textos no [Layout Editor](Editor-Visual). Publicar páginas não executa geradores.
