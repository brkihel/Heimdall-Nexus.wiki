# Instalação no Windows

Este guia leva você do zero até um servidor de Valheim no ar, com painel de
administração e site, num computador com Windows. Ele foi escrito para quem
**nunca montou um servidor**: cada passo diz o que fazer, o que vai aparecer
na tela e o que fazer se algo sair diferente.

> [!TIP]
> **Já conhece servidores de Valheim e PowerShell?** Pule direto para a
> [referência rápida para veteranos](#referência-rápida-para-veteranos), no fim da página.

**No fim você terá:**

- o **servidor dedicado de Valheim** rodando no seu PC, ligando e desligando por um botão;
- o **painel (Jarl)**, uma página no navegador para cuidar do servidor: ligar, desligar, mods, backups, configurações;
- o **site do servidor**, com status ao vivo e a lista de mods, para mostrar aos seus amigos.

**Quanto tempo leva:** de 20 a 40 minutos, quase tudo esperando o download do
Valheim (cerca de 2 GB).

**Precisa saber programar?** Não. Você vai copiar e colar alguns comandos. O
resto é clicando.

**O caminho, em resumo:**

1. [Instale o Git](#passo-1-instale-o-git)
2. [Abra o PowerShell como administrador](#passo-2-abra-o-powershell-como-administrador)
3. [Baixe o Heimdall Nexus](#passo-3-baixe-o-heimdall-nexus)
4. [Abra o instalador](#passo-4-abra-o-instalador)
5. [Preencha o assistente](#passo-5-preencha-o-assistente)
6. [Entre no painel e ligue o servidor](#passo-6-entre-no-painel-e-ligue-o-servidor)
7. [Entre no servidor pelo Valheim](#passo-7-entre-no-servidor-pelo-valheim)
8. [Deixe os amigos entrarem pela internet](#passo-8-deixe-os-amigos-entrarem-pela-internet)
9. [Prepare o PC para ser servidor](#passo-9-prepare-o-pc-para-ser-servidor)

---

## Antes de começar

### O que você precisa

| | Mínimo | Como conferir |
|---|---|---|
| Windows | Windows 10 (versão 1809 ou mais nova), Windows 11 ou Windows Server 2019/2022, **64 bits** | Tecla Windows + R → digite `winver` → Enter |
| Memória | 8 GB. O servidor sozinho usa de 2 a 4 GB | Ctrl + Shift + Esc → aba **Desempenho** → **Memória** |
| Espaço | 10 GB livres no disco C: | Explorador de Arquivos → **Este Computador** |
| Conta | Uma conta de **administrador** do Windows | Se você instala programas sozinho, provavelmente é |
| Internet | Para baixar o jogo; depois, para os amigos se conectarem | |

Se for jogar no mesmo computador que roda o servidor, conte com **16 GB** de
memória: o jogo e o servidor juntos passam de 8 GB.

### Palavras que aparecem neste guia

- **Servidor dedicado:** um programa oficial da Iron Gate que mantém o mundo de
  Valheim ligado sem ninguém precisar estar jogando nele. Os jogadores entram
  como se fosse o mundo de um amigo.
- **PowerShell:** a janela de comandos do Windows. É onde você cola os comandos
  deste guia.
- **Administrador:** o modo que dá ao PowerShell permissão para instalar coisas
  no Windows. Sem ele, a instalação não consegue criar os serviços.
- **Git:** um programa que baixa o Heimdall Nexus do GitHub e, depois, busca as
  atualizações.
- **Serviço do Windows:** um programa que roda em segundo plano, sem janela, e
  liga sozinho com o computador. O servidor, o painel e o site viram serviços.
- **IP:** o "endereço" de um computador na rede. Dentro de casa, parece com
  `192.168.0.25`. Na internet, o seu roteador tem outro número, o **IP público**.
- **Porta:** uma "porta de entrada" numerada no computador. O Valheim usa as
  portas **2456** e **2457**; o site usa a **80**.
- **Roteador:** o aparelho da internet da sua casa. Para amigos de fora
  entrarem, às vezes é preciso configurá-lo (o [passo 8](#passo-8-deixe-os-amigos-entrarem-pela-internet) explica).
- **Painel (Jarl):** a página de administração do Heimdall, aberta no navegador.

---

## Passo 1: instale o Git

O Git baixa o Heimdall Nexus e, depois, deixa o painel se atualizar sozinho.
Se você já tem o Git, pule para o passo 2.

**Jeito mais fácil (Windows 10 e 11):** abra o menu Iniciar, digite
**PowerShell**, abra o **Windows PowerShell** e cole:

```powershell
winget install --id Git.Git -e
```

Aceite os termos se ele perguntar (digite `S` e Enter) e confirme a janela do
Windows. Quando aparecer **"Instalado com êxito"**, feche essa janela.

**Se o `winget` não existir** (Windows Server ou um Windows antigo):

1. Abra [git-scm.com/download/win](https://git-scm.com/download/win) no navegador.
2. Baixe o instalador de 64 bits (**Click here to download**).
3. Abra o arquivo baixado e clique em **Sim** quando o Windows perguntar.
4. Clique em **Next** em todas as telas, **sem mudar nada**, e depois em **Install**.
5. No fim, desmarque **View Release Notes** e clique em **Finish**.

> [!IMPORTANT]
> Depois de instalar o Git, **feche todas as janelas do PowerShell** que
> estiverem abertas. Elas só enxergam o Git quando são abertas de novo.

---

## Passo 2: abra o PowerShell como administrador

1. Clique no menu **Iniciar** (ou aperte a tecla Windows).
2. Digite **PowerShell**.
3. No resultado **Windows PowerShell**, clique com o **botão direito** e escolha
   **Executar como administrador**.
4. O Windows pergunta se você permite que o app faça alterações: clique em **Sim**.

**Como saber se deu certo:** o título da janela começa com
**Administrador: Windows PowerShell**, e a linha de comando mostra algo como
`PS C:\WINDOWS\system32>`.

**Como colar comandos:** copie o comando desta página, clique dentro da janela
do PowerShell e aperte **Ctrl + V** (ou clique com o botão direito). Depois,
aperte **Enter**.

Para conferir o Git, cole:

```powershell
git --version
```

Deve aparecer algo como `git version 2.51.0.windows.1`. Se aparecer
**"O termo 'git' não é reconhecido"**, feche o PowerShell e abra de novo como
administrador. Se continuar, refaça o passo 1.

---

## Passo 3: baixe o Heimdall Nexus

Na mesma janela de administrador, cole os dois comandos, um de cada vez:

```powershell
git clone https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
```

**O que eles fazem:** o primeiro baixa o Heimdall Nexus para a pasta
`C:\HeimdallNexus-src`; o segundo entra nessa pasta. Aparece
`Cloning into 'C:\HeimdallNexus-src'...` e, alguns segundos depois, a linha de
comando volta como `PS C:\HeimdallNexus-src>`.

> [!IMPORTANT]
> **Não apague a pasta `C:\HeimdallNexus-src`.** É dela que você atualiza e
> desinstala o Heimdall depois. O programa em si é instalado em outro lugar.

Agora confira se o computador atende aos requisitos:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1 -Check
```

O resultado esperado é parecido com:

```
Windows build 26200, 350 GB free on the data drive.
This machine can run the Heimdall Nexus installer.
```

Se aparecer uma mensagem em vermelho, veja [Problemas comuns](#problemas-comuns).

---

## Passo 4: abra o instalador

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1
```

**O que acontece, na ordem:**

1. **O script confere o Windows** e o espaço livre de novo.
2. **Instala um Python só do Heimdall** na pasta
   `C:\Program Files\HeimdallNexus\python`. Leva um ou dois minutos e não mostra
   janela. Esse Python fica escondido: não substitui nem atrapalha outro Python
   que você tenha. Antes de instalar, o script confere se o instalador é mesmo
   assinado pela Python Software Foundation.
3. **Abre o assistente de instalação no seu navegador.** O PowerShell mostra:

```
Heimdall Nexus setup is listening on 127.0.0.1, port 8765.
Open this link on this computer: http://127.0.0.1:8765/claim?token=...
Keep this terminal open until the installation finishes.
```

Se o navegador não abrir sozinho, copie o link inteiro que começa com
`http://127.0.0.1:8765/claim?token=` e cole na barra de endereço do navegador.

> [!WARNING]
> **Não feche a janela do PowerShell** até a instalação terminar. É ela que faz
> o trabalho; o navegador só mostra. Se fechar sem querer, rode o mesmo comando
> de novo e continue de onde parou.

---

## Passo 5: preencha o assistente

O assistente tem cinco telas. Os campos já vêm com um exemplo, e você pode
voltar para corrigir antes de instalar. Tudo o que você escolher aqui pode ser
mudado depois pelo painel.

### Tela 1: Site

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-1-site.webp" alt="Tela Site do assistente de instalação" width="100%">

| Campo | O que colocar |
|---|---|
| **Domínio ou IP do site** | Onde o site e o painel vão abrir. Veja abaixo qual escolher. |
| **Endereço de conexão do jogo** | O endereço que os jogadores usam no Valheim. Deixe em branco para usar o mesmo de cima. |
| **Configurar HTTPS automaticamente** | Deixe **desligado**, a não ser que você tenha um domínio (explicado abaixo). |

**Qual endereço usar?**

- **Só para testar neste PC:** `localhost`.
- **Para abrir de outros aparelhos da sua casa** (celular, outro PC): o IP do
  computador na rede. Para descobrir, abra outra janela do PowerShell, digite
  `ipconfig` e procure a linha **Endereço IPv4**, algo como `192.168.0.25`. Use
  esse número.
- **Para um site público na internet:** um domínio seu (por exemplo
  `meuservidor.com.br`) já apontando para o IP público da sua internet.

**HTTPS** é o cadeado do navegador. Ele só funciona com um domínio de verdade e
com as portas 80 e 443 liberadas no roteador. Nesse caso, ligue a opção e
informe seu e-mail: o certificado é pedido e renovado sozinho. Com um IP ou
`localhost`, deixe desligado; o site funciona normalmente, só sem o cadeado.

### Tela 2: Servidor

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-2-servidor.webp" alt="Tela Servidor do assistente de instalação" width="100%">

| Campo | O que colocar |
|---|---|
| **Nome do servidor** | O nome que aparece para os jogadores. Ex.: `Servidor dos Amigos`. |
| **Nome do mundo** | O nome do mundo salvo. Só letras, números, espaço, `-` e `_`. Ex.: `Midgard`. |
| **Porta UDP** | Deixe `2456`, a padrão do Valheim. Ele usa essa e a seguinte (2457). |
| **Senha do jogo** | A senha que os jogadores digitam para entrar. **Pelo menos 5 caracteres**, e ela não pode estar dentro do nome do servidor. |
| **Aparecer na lista de servidores** | Ligado: o servidor aparece na lista pública do Valheim. Desligado: só entra quem souber o endereço. Para começar, pode deixar desligado. |
| **Ativar crossplay** | Deixa jogadores do Xbox e do PC Game Pass entrarem e permite entrar **sem abrir portas no roteador** (veja o [passo 8](#passo-8-deixe-os-amigos-entrarem-pela-internet)). |
| **Modificadores de mundo** | Os mesmos da tela "Hospedar servidor" do Valheim: dificuldade de combate, penalidade de morte, recursos, invasões, portais. Não mexa para jogar no padrão. |

### Tela 3: Recursos

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-3-recursos.webp" alt="Tela Recursos do assistente de instalação" width="100%">

| Campo | O que colocar |
|---|---|
| **BepInEx** | O "carregador de mods" do Valheim. **Ligue** se o servidor vai ter mods. **Desligue** para jogar o Valheim original (vanilla). |
| **Modpack** | Opcional. O link de um pacote de mods no [Thunderstore](https://thunderstore.io/c/valheim/) ou no Hexium, ou o caminho de um `.zip` no computador, como `C:\Mods\MeuPack.zip`. Na dúvida, deixe em branco: dá para instalar mods depois pelo painel. |
| **Instalar o modpack no servidor** | Ligado: baixa e instala os mods do pacote no servidor. Desligado: o pacote só aparece na lista de mods do site. |
| **Dados ao vivo no editor** | Informações que o site mostra sozinho: se o servidor está ligado, quantos jogadores, o dia no mundo. As três primeiras funcionam em qualquer servidor; deixe como estão. |

> [!NOTE]
> Num servidor com mods, cada jogador também precisa dos mesmos mods no
> computador dele. O Heimdall cuida do servidor; os jogadores costumam instalar
> os mods pelo r2modman ou pelo aplicativo do Thunderstore.

### Tela 4: Administrador

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-4-administrador.webp" alt="Tela Administrador do assistente de instalação" width="100%">

| Campo | O que colocar |
|---|---|
| **Usuário administrador** | O login do painel. Pode deixar `jarl`. |
| **Senha do painel** | A senha para entrar no painel. **Pelo menos 10 caracteres.** Não é a senha do jogo: esta é só sua. |
| **Repita a senha** | A mesma senha de novo. |

> [!TIP]
> Guarde essa senha num gerenciador de senhas ou anote num lugar seguro. Se
> esquecer, dá para trocar pelo PowerShell (veja [Problemas comuns](#problemas-comuns)).

### Tela 5: Revisão

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-5-revisao.webp" alt="Tela Revisão do assistente de instalação" width="100%">

Confira o resumo. Se algo estiver errado, clique em **Voltar**.

A opção **Iniciar Valheim ao terminar e em cada boot** decide se o servidor
liga sozinho:

- **Ligada:** o Valheim liga no fim da instalação e sempre que o Windows iniciar.
  Boa para um PC que fica ligado só para ser servidor.
- **Desligada:** você liga pelo painel quando quiser. Boa para o PC que você
  também usa no dia a dia.

Clique em **Instalar tudo**.

### Durante a instalação

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-6-progresso.webp" alt="Tela de progresso da instalação" width="100%">

A tela mostra cada etapa enquanto acontece:

| Etapa | O que está acontecendo | Tempo |
|---|---|---|
| `folders`, `runtime`, `python` | Cria as pastas, copia o Heimdall e prepara as bibliotecas | 1 a 3 min |
| `steamcmd` | Baixa o SteamCMD, a ferramenta oficial da Valve para baixar servidores | segundos |
| `valheim` | Baixa o servidor de Valheim (cerca de 2 GB) | **5 a 20 min** |
| `bepinex`, `modpack` | Instala o carregador de mods e o modpack, se você escolheu | 1 a 5 min |
| `website` | Prepara e publica o site | segundos |
| `services`, `permissions`, `firewall` | Cria os serviços do Windows, dá a cada um só as pastas de que precisa e libera as portas no firewall | segundos |

Durante o download do Valheim, a linha `Update state ... progress: 43.18`
mostra a porcentagem. É normal ela ficar parada por um tempo.

> [!NOTE]
> Se uma etapa falhar, a mensagem aparece em vermelho, com um botão para tentar
> de novo. Corrija a causa (geralmente internet ou espaço em disco) e clique
> nele: o que já estava pronto não é refeito.

### Instalação concluída

<img src="https://raw.githubusercontent.com/wiki/brkihel/Heimdall-Nexus/images/windows-assistente-7-pronto.webp" alt="Tela de instalação concluída" width="100%">

Quando aparecer **Heimdall Nexus está pronto**, a instalação acabou. Agora você
já pode fechar a janela do PowerShell.

---

## Passo 6: entre no painel e ligue o servidor

1. Clique em **Abrir painel**, ou digite no navegador `http://SEU-ENDEREÇO/jarl/entrar`
   (por exemplo `http://localhost/jarl/entrar`).
2. Digite a **senha do painel** da tela 4 e entre.
3. Você cai no **Console**. Clique em **Ligar**.
4. Acompanhe o **log ao vivo** logo abaixo. Na primeira vez, o Valheim gera o
   mundo, e isso leva de 1 a 3 minutos. O servidor está pronto quando aparecer a
   linha **`Game server connected`**.
5. Com BepInEx, aparece também **`Chainloader startup complete`**, com o número
   de mods carregados.

Para desligar, clique em **Desligar**. O servidor **salva o mundo antes de
parar**, e o log mostra isso. Nunca encerre o servidor pelo Gerenciador de
Tarefas: aí ele não salva.

---

## Passo 7: entre no servidor pelo Valheim

1. Abra o Valheim e clique em **Start Game** (Iniciar jogo).
2. Escolha o seu personagem e clique em **Start**.
3. Vá para a aba **Join Game**, a de entrar no jogo de outras pessoas.
4. Use o botão de entrar por endereço (**Join IP** ou **Add server**, conforme a
   versão do jogo) e digite:
   - **no mesmo PC do servidor:** `127.0.0.1:2456`;
   - **em outro computador da sua casa:** `IP-DO-SERVIDOR:2456`, por exemplo `192.168.0.25:2456`.
5. Digite a **senha do jogo** da tela 2.

Pronto, você está no seu servidor. Para amigos de fora da sua casa, siga o passo 8.

---

## Passo 8: deixe os amigos entrarem pela internet

Dentro da sua casa, tudo já funciona. Para quem está fora, a internet precisa
chegar até o seu PC. Há dois caminhos. **Comece pelo A**, que é o mais simples.

### Caminho A: crossplay (sem mexer no roteador)

1. No painel, abra **Server Config**.
2. Ligue **Crossplay** e clique em **Salvar**.
3. O painel oferece **Reiniciar para aplicar**. Clique.
4. No **Console**, espere o servidor ficar pronto e procure no log uma linha com
   **`join code`**. Ela traz um código de seis números.
5. Mande o código aos amigos. No Valheim, eles vão em **Join Game** e usam a
   opção de entrar por código.

O crossplay passa a conexão por um serviço de retransmissão, então não precisa
abrir portas. Ele também libera a entrada de quem joga pelo Xbox ou pelo PC Game Pass.

### Caminho B: abrir as portas no roteador

Esse caminho dá a conexão mais direta, mas cada roteador tem um menu diferente.
O roteiro geral é este:

1. **Descubra o endereço do roteador.** No PowerShell, digite `ipconfig` e anote
   o **Gateway Padrão**, geralmente `192.168.0.1` ou `192.168.1.1`.
2. **Entre no roteador.** Digite esse número no navegador. O usuário e a senha
   costumam estar numa etiqueta embaixo do aparelho.
3. **Procure a área de portas.** O nome muda de marca para marca:
   **Encaminhamento de portas**, **Port Forwarding**, **Servidor virtual**,
   **Virtual Server** ou **NAT**.
4. **Crie uma regra** com:
   - protocolo **UDP**;
   - portas **2456 a 2457**;
   - IP de destino: o **IP do seu PC** (o `192.168.0.25` do passo 5).
5. **Salve.**
6. **Descubra o seu IP público:** pesquise "qual é meu ip" no navegador.
7. Os amigos entram com **`IP-PÚBLICO:2456`**, pelo mesmo botão do passo 7.

> [!TIP]
> **O IP do PC pode mudar** quando o roteador reinicia, e aí a regra aponta para
> o lugar errado. Para evitar isso, procure no roteador a opção **Reserva de
> DHCP** (ou **IP fixo**, **Address Reservation**) e fixe o IP do seu PC.

> [!NOTE]
> **Se nada funcionar mesmo com a regra certa**, sua operadora pode usar
> **CGNAT**: o IP que o roteador recebe não é público. Para conferir, compare o
> seu IP público com o "IP WAN" mostrado no roteador. Se forem diferentes, é
> CGNAT; nesse caso, use o **Caminho A (crossplay)**.

**Para o site abrir pela internet**, faça o mesmo com as portas **TCP 80 e
443**. O firewall do Windows já foi liberado pelo instalador: só falta o roteador.

---

## Passo 9: prepare o PC para ser servidor

### Não deixe o PC entrar em suspensão

Se o computador entrar em suspensão, o servidor para junto. No **PowerShell
como administrador**:

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change hibernate-timeout-ac 0
```

Isso impede a suspensão **quando o PC está ligado na tomada**. A tela ainda
pode apagar normalmente, e isso não afeta o servidor.

### Reinícios do Windows Update

Depois de um reinício, o **painel e o site ligam sozinhos**. O **Valheim** só
liga sozinho se você marcou **Iniciar Valheim ao terminar e em cada boot** na
tela 5. Para mudar isso depois, no PowerShell como administrador:

```powershell
Set-Service heimdall-valheim -StartupType Automatic   # liga sozinho com o Windows
Set-Service heimdall-valheim -StartupType Manual      # só liga pelo painel
```

Para o Windows Update não reiniciar no meio de uma partida, ajuste o **Horário
ativo** em Configurações → Windows Update → Opções avançadas.

---

## No dia a dia

- **Ligar e desligar:** painel → **Console**.
- **Instalar e atualizar mods:** painel → **Mod Manager**.
- **Backups:** painel → **Backups** → **Criar backup agora**. Também dá para
  agendar em **Tarefas**.
- **Mudar nome, senha ou porta:** painel → **Server Config**.
- **Editar o site:** painel → **Aparência** → **Layout Editor**.

Cada tela está explicada em [Operação](Operacao). Onde ficam os arquivos, se
você precisar deles:

| O quê | Onde |
|---|---|
| Mundos | `C:\ProgramData\HeimdallNexus\valheim\saves` |
| Backups | `C:\ProgramData\HeimdallNexus\valheim\backups` |
| Log do servidor | `C:\ProgramData\HeimdallNexus\valheim\logs` |
| Mods do servidor | `C:\ProgramData\HeimdallNexus\valheim\current\BepInEx\plugins` |

A pasta `C:\ProgramData` fica escondida no Explorador de Arquivos. Para abrir,
cole o caminho na barra de endereço do Explorador e aperte Enter.

---

## Atualizar o Heimdall Nexus

**Pelo painel (o jeito normal):**

1. Painel → **Sobre e atualizações**.
2. Clique em **Procurar atualizações**.
3. Leia a lista de mudanças e clique em **Atualizar**.

O painel some por alguns segundos e volta sozinho. O Valheim **não** é
reiniciado: quem estiver jogando nem percebe.

**Pelo PowerShell como administrador**, se o painel não abrir:

```powershell
cd C:\HeimdallNexus-src
git pull --ff-only
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\update.py
```

---

## Desinstalar ou reinstalar do zero

No **PowerShell como administrador**:

```powershell
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\uninstall.ps1
```

Ele pede para você digitar `REMOVE`. Sem opções, remove os serviços, as regras
do firewall e o programa, mas **guarda seus mundos, backups, o site e as
configurações** em `C:\ProgramData\HeimdallNexus`, para uma reinstalação
continuar de onde parou.

| Opção | O que faz a mais |
|---|---|
| `-RemoveData` | Apaga também mundos, backups, site e configurações. É o **reset total**. |
| `-RemovePython` | Desinstala também o Python do Heimdall. |
| `-Yes` | Não pergunta nada. |

> [!CAUTION]
> Com `-RemoveData`, seus mundos somem de vez. Antes, baixe um backup pelo
> painel ou copie a pasta `C:\ProgramData\HeimdallNexus\valheim\saves`.

**Para reinstalar do zero:**

```powershell
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\uninstall.ps1 -RemoveData
git pull --ff-only
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1
```

---

## Extensão Sagas (opcional)

As Sagas acrescentam ao site o mapa, as histórias, a Armaria e os rankings (veja
o [guia das Sagas](Sagas-PT)). Elas precisam do BepInEx. Com o **Valheim
desligado** pelo painel, no PowerShell como administrador:

```powershell
cd C:\HeimdallNexus-src
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\install-sagas.py dist\sagas\HeimdallSagas.Bridge.dll
```

Depois ligue o Valheim pelo painel e siga o [guia das Sagas](Sagas-PT) a partir
do passo 4 da seção Instalação (o programa que cada jogador instala).

---

## Problemas comuns

#### "O termo 'git' não é reconhecido"

O PowerShell foi aberto antes de o Git ser instalado. Feche todas as janelas e
abra de novo como administrador. Se continuar, reinstale o Git (passo 1).

#### "Open PowerShell as administrator and run this script again."

A janela não está em modo administrador. Feche e abra de novo pelo botão
direito → **Executar como administrador** (passo 2).

#### "...a execução de scripts foi desabilitada neste sistema..."

Rode os comandos exatamente como estão aqui, começando com
`powershell -ExecutionPolicy Bypass -File`. Isso libera só aquele script, sem
mudar nada no Windows.

#### O navegador não abriu o assistente

Copie o link `http://127.0.0.1:8765/claim?token=...` do PowerShell e cole no
navegador. Ele só funciona nesse computador e enquanto o PowerShell estiver aberto.

#### A instalação parou em "Checking the site and panel through Caddy"

Outro programa está usando a porta 80: IIS, Apache, XAMPP, WAMP ou algum
programa antigo. Para descobrir qual, rode no PowerShell:

```powershell
Get-Process -Id (Get-NetTCPConnection -LocalPort 80 -State Listen).OwningProcess
```

Feche ou desinstale esse programa e clique para tentar de novo no assistente.

#### Uma etapa falhou e eu não sei por quê

A mensagem na tela diz o motivo. Para os detalhes, os logs ficam em
`C:\ProgramData\HeimdallNexus\logs`, uma pasta por serviço. Se precisar de
ajuda, abra uma [issue](https://github.com/brkihel/Heimdall-Nexus/issues) com a
mensagem, sem senhas e sem links com `token=`.

#### O servidor não fica pronto (não aparece "Game server connected")

Na primeira vez, espere até 3 minutos. Se não vier, olhe as últimas linhas do
log no Console: erros de mod aparecem ali. Para testar sem mods, desligue o
BepInEx em Server Config e ligue o servidor de novo.

#### Meus amigos não conseguem entrar

Use o crossplay (passo 8, caminho A). Se preferir abrir as portas, confira a
regra do roteador: protocolo **UDP**, portas **2456-2457** e o IP certo do PC.

#### Esqueci a senha do painel

No PowerShell como administrador:

```powershell
$app = "$env:ProgramFiles\HeimdallNexus\app"
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" -X utf8 "$app\deploy\windows\run.py" "$app\servicos\painel\definir-senha.py"
```

Digite a senha nova duas vezes. Ela não aparece enquanto você digita, e isso é normal.

#### O antivírus bloqueou alguma coisa

O Heimdall usa o servidor oficial da Valve, o Caddy (o servidor do site) e o
WinSW (que transforma programas em serviços). Todos são baixados das fontes
oficiais e conferidos antes de rodar. Se o antivírus reclamar, libere a pasta
`C:\Program Files\HeimdallNexus`.

---

## Perguntas frequentes

#### Posso jogar no mesmo computador que roda o servidor?

Pode. Entre com `127.0.0.1:2456`. Só confira a memória: 16 GB é o confortável
para os dois juntos.

#### Preciso deixar o PowerShell aberto depois de instalar?

Não. Ele só é necessário durante a instalação. O servidor, o painel e o site
são serviços e rodam sozinhos.

#### Já tenho um mundo criado no meu Valheim. Dá para usar?

Dá. Os mundos do jogo ficam em
`%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\worlds_local`. No painel, abra
**Mundo** → **Usar um mundo gerado no jogo** e siga as instruções da tela.

#### Dá para mudar o nome do servidor ou a senha depois?

Dá, em **Server Config**. A mudança vale no próximo reinício do servidor.

#### O Heimdall deixa meu PC mais vulnerável?

Cada parte roda com uma conta própria do Windows, sem senha e sem poder de
administrador, e só enxerga as próprias pastas. A única parte com privilégio
atende uma lista fechada de ações, e o painel pede senha. Ainda assim, só abra
portas no roteador se quiser que amigos de fora entrem.

---

## Referência rápida para veteranos

Instalação inteira, em PowerShell como administrador:

```powershell
git clone https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1   # -Direct: assistente pela rede (HTTP)
```

`install.ps1 -Direct` serve para instalar num Windows Server a partir de outro
computador: o assistente escuta na rede e mostra um link com o IP do servidor.
É HTTP puro; use só em rede de confiança e libere a porta TCP 8765.

**Onde fica cada coisa**

| Caminho | Conteúdo |
|---|---|
| `C:\Program Files\HeimdallNexus\app` | Código dos serviços (só administradores escrevem) |
| `C:\Program Files\HeimdallNexus\python`, `\venv` | Python privado e as bibliotecas |
| `C:\Program Files\HeimdallNexus\services` | WinSW e a definição de cada serviço (`.xml`) |
| `C:\Program Files\HeimdallNexus\tools` | Caddy |
| `C:\ProgramData\HeimdallNexus\valheim\current` | O jogo (SteamCMD), BepInEx e mods |
| `C:\ProgramData\HeimdallNexus\valheim\saves` | Os mundos |
| `C:\ProgramData\HeimdallNexus\valheim\server.env` | Opções de partida (Jarl → Server Config) |
| `C:\ProgramData\HeimdallNexus\etc\heimdall.env` | Configuração da instalação (o `/etc/heimdall-nexus/heimdall.env` do Linux) |
| `C:\ProgramData\HeimdallNexus\state\site` | Páginas editáveis do site |
| `C:\ProgramData\HeimdallNexus\web` | O site publicado, servido pelo Caddy |
| `C:\ProgramData\HeimdallNexus\logs\<serviço>` | Logs de cada serviço |

`C:\ProgramData\HeimdallNexus` não herda as permissões do Windows: por padrão,
só SYSTEM e administradores entram, e cada serviço recebe só as pastas de que
precisa.

**Serviços**

| Serviço | Conta | Função |
|---|---|---|
| `heimdall-executor` | LocalSystem | A única parte com privilégio; atende uma lista fixa de ações |
| `heimdall-panel` | `NT SERVICE\heimdall-panel` | O painel (Jarl) em 127.0.0.1:8791 |
| `heimdall-valheim` | `NT SERVICE\heimdall-valheim` | O servidor de Valheim |
| `heimdall-web` | `NT SERVICE\heimdall-web` | O Caddy: site, proxy do painel e HTTPS |
| `heimdall-jobs` | LocalSystem | Status público, feed da saga e tarefas agendadas |
| `heimdall-sagas-jobs` | `NT SERVICE\heimdall-sagas-jobs` | Importação, histórias e mapa das Sagas |

```powershell
Get-Service heimdall-*                  # estado de todos
Restart-Service heimdall-panel          # reinicia o painel sem tocar no jogo
Stop-Service heimdall-valheim           # desliga o jogo (ele salva o mundo antes)
Get-Content C:\ProgramData\HeimdallNexus\valheim\logs\heimdall-valheim.log -Tail 50 -Wait
```

**Diferenças para o Linux**

| No Linux | No Windows |
|---|---|
| systemd e timers | Serviços do Windows (WinSW) e dois serviços de jobs |
| journald | Arquivos de log por serviço; o do jogo recomeça a cada início e guarda as 3 execuções anteriores |
| Nginx e Certbot | Caddy, com HTTPS automático |
| Usuários `valheim` e do painel | Contas virtuais `NT SERVICE\...` |
| Socket unix do executor | 127.0.0.1:8792 com autenticação mútua por segredo compartilhado |
| `deploy/update.sh` | `deploy\windows\update.py` |
| `deploy/reset-vm.sh` | `deploy\windows\uninstall.ps1 -RemoveData` |
| `deploy/install-sagas-extension.sh` | `deploy\windows\install-sagas.py` |

Ao desligar, o Windows manda Ctrl+C ao Valheim, que salva o mundo e sai; o
serviço espera até 150 segundos antes de encerrar à força. O BepInEx é
carregado pelo `winhttp.dll` (Doorstop); com ele desmarcado, o lançador o
desativa mesmo que o arquivo esteja na pasta. O desenho completo está em
[`docs/WINDOWS.md`](https://github.com/brkihel/Heimdall-Nexus/blob/main/docs/WINDOWS.md).
