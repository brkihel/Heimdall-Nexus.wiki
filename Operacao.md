# Operação do servidor

O menu do Jarl reúne as abas do servidor (**Console**, **Arquivos**,
**Mundo**, **Server Config**, **Mod Config**, **Mod Manager**), o site em
**Aparência** (veja o [Layout Editor](Editor-Visual)) e **Logs**, **Sagas**,
**Tarefas**, **Backups**, **Auditoria** e **Sobre e atualizações**. Ações que
desligam o jogo, apagam ou restauram pedem confirmação numa janela dentro do
próprio painel, então um navegador que bloqueia pop-ups não pula essa etapa.

## Server Config

Abra **Server Config** no painel para alterar nome, mundo, porta, visibilidade, crossplay, descrição e senha do jogo. A senha atual nunca é mostrada. Deixe o campo vazio para conservá-la. A senha é obrigatória: só dá para removê-la com um mod de servidor sem senha instalado (por exemplo `serverblankpassword`), e aí aparece a opção **Servidor sem senha**. O Valheim também não aceita a senha dentro do nome do servidor. A descrição é publicada no feed de status do site; o Valheim não oferece uma opção de descrição no comando de partida.
**Opções de inicialização** mostra os argumentos resultantes, um por linha e
só para leitura, com a senha oculta.

Mudanças dos argumentos entram em vigor após reiniciar o jogo. Quando ele estiver ligado, o painel mostra **Reiniciar para aplicar**. Trocar o nome do mundo pode criar um mundo novo no próximo início; confira o campo antes de salvar. **Reinstalar servidor** exige a senha do administrador do painel, desliga o jogo se estiver ligado e executa a verificação dos arquivos oficiais com SteamCMD. Salvos, configurações e mods permanecem separados. Faça um backup antes. O jogo permanece desligado após a reinstalação.

## Mundo e wipe

**Mundo** troca o mundo. **Wipe** zera o mundo, os personagens ou os dois:
escolha o nome do mundo novo, uma seed (**Sortear** gera uma) e os
modificadores (combate, morte, recursos, invasões, portais), digite o nome do
mundo atual para confirmar e clique em **Fazer wipe**. Antes, o painel faz o
backup completo de sempre. **Usar um mundo gerado no jogo** instala um mundo
enviado como `.zip` da pasta dele. **Wipes anteriores** lista os wipes já
feitos. Nos dois casos o servidor fica desligado: ligue-o pelo **Console**
quando estiver pronto. O mapa do site acompanha o mundo novo depois do
primeiro save.

## Mod Config

**Mod Config** é o editor de configurações dos mods. Os arquivos continuam sob `BepInEx/config`. Muitos mods só leem as opções na partida do jogo; use **Reiniciar servidor** após gravar quando necessário.

## Mod Manager

**Mod Manager** instala, atualiza e remove mods do Hexium ou da Thunderstore;
um pacote que existe nas duas lojas aparece uma vez, pela loja com a versão
mais nova. Toda mudança desliga o jogo se estiver ligado, guarda uma cópia do
que substitui e deixa o jogo desligado, para você terminar várias mudanças
antes de ligá-lo de novo pelo **Console**.

## Logs

**Logs** mostra o chat de dentro do jogo e as ações de administração gravadas
pelo servidor, uma sessão por reinício, com filtro para tudo ou só chat.
Spawn, god e fly rodam no cliente e nunca chegam ao servidor, por isso não
aparecem aqui.

## Tarefas

Na aba **Tarefas**, crie uma rotina com nome e cinco campos cron. Depois use **Adicionar tarefa** para incluir, em ordem, o que ela executa; cada tarefa pode esperar alguns segundos antes de rodar. As ações disponíveis são iniciar, desligar, reiniciar e criar backup. Não há execução de comandos arbitrários. O horário segue o fuso configurado no sistema operacional. `0 4 * * *` significa todos os dias às 04:00. **Apenas quando o servidor estiver online** ignora a ocorrência se o jogo estiver desligado; **Rotina ativada** permite pausar sem apagar. O timer `heimdall-schedule.timer` verifica as rotinas uma vez por minuto.

## Backups

**Criar backup agora** faz uma cópia dos salvos, configurações e opções de partida. Se o jogo estiver ligado, ele é desligado para uma cópia consistente e **permanece desligado**: ligue-o de novo pelo **Console**. A tela permite baixar, restaurar, travar e apagar. Um backup travado não pode ser excluído pelo painel. Antes de restaurar, o sistema cria outro backup do estado atual. Arquivos de manutenção de mods aparecem para download, mas só arquivos de mundo permitem restauração pela tela.

## Atualizar o Heimdall Nexus

Use **Jarl → Sobre e atualizações**: confira a versão instalada, escolha o
**canal de atualização** (o ramo estável `main`, ou um ramo `dev/…` para
experimentar mudanças antes do lançamento), clique em **Procurar
atualizações** e revise as mudanças antes de clicar em **Atualizar**. A barra mostra as etapas e
o tempo decorrido. O aviso de sucesso some sozinho; uma falha permanece com
um código `HN-…`, orientação e registro técnico para copiar. O Valheim não é
reiniciado automaticamente. Se a ponte Sagas mudou, reinicie o jogo depois.

<img src="https://raw.githubusercontent.com/brkihel/Heimdall-Nexus/main/.github/assets/updates.webp?v=1.0.0" alt="Jarl mostrando Heimdall Nexus 1.0.0 e o canal estável de atualização" width="100%">

A captura usa dados ilustrativos.

Se a aba ainda não estiver disponível, atualize uma vez pelo terminal:

```bash
cd ~/Heimdall-Nexus
git fetch origin
git switch main
git pull --ff-only origin main
sudo ./deploy/update.sh
```

O `update.sh` troca o código do painel e das ferramentas em `/opt/heimdall-nexus`, atualiza os scripts do site, republica o site e reinicia o painel. Mundos, mods, configurações do jogo, páginas e identidade do site ficam como estão, e o servidor de Valheim não é reiniciado.

## Repetir a instalação numa VM de teste

O comando abaixo **apaga mundos, backups, site e configurações dessa instalação**. Execute apenas na VM de teste. O repositório Git e os pacotes APT são preservados:

```bash
cd ~/Heimdall-Nexus
sudo ./deploy/reset-vm.sh --check
sudo ./deploy/reset-vm.sh --purge
sudo ./deploy/install.sh
```

O reset funciona numa instalação completa ou numa que parou no meio, e pede a frase `RESET HEIMDALL VM`. Ele remove a conta Linux exclusiva do painel para permitir escolher o mesmo nome novamente; mantém a conta `valheim`.

## Modpack próprio (.zip)

Um servidor com mods que não estão publicados pode usar um modpack em `.zip`, no mesmo formato de pacote do Hexium/Thunderstore:

```
manifest.json          author, name, version_number, description, dependencies
plugins/<Mod>/...      DLLs dos mods próprios ou modificados
patchers/<Mod>/...     patchers do BepInEx, se houver
config/...             configurações (opcional)
```

`dependencies` lista os mods públicos no formato `Autor-Nome-Versão`; eles são baixados do Hexium ou da Thunderstore na instalação. Cada mod incluso fica na própria pasta dentro de `BepInEx/plugins`.

Para gerar o pacote a partir de um servidor já montado:

```bash
sudo python3 ferramentas/criar-modpack.py /var/lib/heimdall-nexus/modpacks/MeuServidor-1.0.0.zip \
  --author MeuTime --name MeuServidor --version 1.0.0
```

O gerador compara cada mod instalado com o pacote oficial da mesma versão. Se todas as DLLs forem idênticas, o mod vira dependência; se não for publicado ou tiver sido modificado, ele vai dentro do `.zip`. Configurações só entram com `--with-config`, e mesmo assim a pasta do AzuAntiCheat e arquivos com nomes como webhook, token ou senha ficam de fora.

Para instalar, envie o `.zip` à VPS e informe o caminho completo (por exemplo `/root/MeuServidor-1.0.0.zip`) no campo Modpack do assistente. O progresso lista o SHA-256 de cada DLL inclusa. Um `.zip` executa código no servidor: use apenas pacotes de origem confiável. Mods que também precisam estar no cliente continuam precisando chegar aos jogadores por outro meio.
