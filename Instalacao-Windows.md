# Instalação no Windows

O Heimdall Nexus roda de forma nativa no Windows: o servidor de Valheim, o
painel e o site viram serviços do Windows, que ligam sozinhos com a máquina.
Você não precisa de WSL, Docker nem de uma máquina Linux.

> [!NOTE]
> O suporte ao Windows está no branch **`dev/windows`** enquanto é testado em
> mais máquinas. Os comandos abaixo já usam esse branch. Quando ele entrar numa
> versão estável, esta página passa a usar o `main`.

**Novo por aqui?** Siga as seções na ordem, de 1 a 6.
**Já conhece servidores de Valheim?** Pule para a [referência rápida](#referência-rápida-para-veteranos).

## O que você precisa

| | Mínimo |
|---|---|
| Sistema | Windows 10 (1809 ou mais novo), Windows 11 ou Windows Server 2019/2022, **64 bits** |
| Memória | 8 GB. O servidor de Valheim sozinho usa de 2 a 4 GB |
| Disco | 10 GB livres no disco do Windows, para o jogo, os mundos e os backups |
| Rede | Internet para baixar o jogo; a porta **80** livre para o site |
| Conta | Uma conta de **administrador** do Windows |
| Git | O [Git para Windows](https://git-scm.com/download/win), instalado para todos os usuários |

O Git serve para baixar o Heimdall agora e para o painel se atualizar depois.
Se você não usa Git, pode baixar o `.zip` do branch pelo GitHub, mas aí as
atualizações pelo painel não funcionam.

## 1. Abra o PowerShell como administrador

Clique no menu Iniciar, digite **PowerShell**, clique com o botão direito em
**Windows PowerShell** e escolha **Executar como administrador**. Confirme a
pergunta do Windows.

Todos os comandos desta página rodam nessa janela.

## 2. Baixe o Heimdall Nexus

```powershell
git clone --branch dev/windows https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
```

A pasta `C:\HeimdallNexus-src` é só a fonte da instalação. Pode ser outra, só
não use `Program Files`: o instalador copia o código para lá sozinho.
**Guarde essa pasta**, porque é dela que você atualiza e desinstala depois.

Quer conferir se o PC atende antes de instalar? Rode:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1 -Check
```

## 3. Abra o instalador

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1
```

O que acontece:

1. O script confere o Windows e o espaço livre.
2. Instala um **Python privado do Heimdall** em
   `C:\Program Files\HeimdallNexus\python`. Ele fica fora do PATH, então não
   substitui nem atrapalha outro Python que você tenha. Antes de rodar o
   instalador do Python, o script confere se ele é mesmo assinado pela Python
   Software Foundation.
3. Abre o assistente visual no seu navegador.

Se o navegador não abrir sozinho, copie o link
`http://127.0.0.1:8765/claim?token=...` que aparece no PowerShell. **Deixe a
janela do PowerShell aberta até o fim da instalação.**

> [!TIP]
> Vai instalar num Windows Server pelo seu computador, sem abrir o navegador
> lá? Use `install.ps1 -Direct`. O assistente escuta na rede e mostra um link
> com o IP do servidor. É HTTP sem criptografia, então use só em rede de
> confiança e libere a porta TCP 8765 no firewall.

## 4. Preencha as cinco telas

1. **Site.**
   - Em **Domínio ou IP**, coloque o endereço do site:
     - `localhost` para um teste só nesse PC;
     - o IP da máquina na sua rede (veja com `ipconfig`) para abrir de outros aparelhos;
     - um domínio, se o site vai ser público.
   - Só ligue o **HTTPS** com um domínio público apontando para a máquina e
     as portas 80 e 443 liberadas no roteador. Nesse caso, o certificado é
     emitido e renovado sozinho.
2. **Servidor.**
   - O nome do servidor, o nome do mundo e a porta UDP (padrão `2456`).
   - A senha do jogo: pelo menos 5 caracteres, e ela não pode estar dentro do nome do servidor.
   - Os **modificadores de mundo** são os mesmos da tela "Hospedar servidor" do Valheim.
3. **Recursos.**
   - Marque o **BepInEx** se o servidor vai ter mods; deixe desmarcado para vanilla.
   - O modpack é opcional: cole o link do Hexium ou da Thunderstore, ou o
     caminho completo de um `.zip` na máquina (por exemplo `C:\Mods\MeuPack.zip`).
4. **Administrador.**
   - O login e a senha do painel, com pelo menos 10 caracteres.
   - No Windows não há conta de sistema para escolher: cada serviço ganha uma
     conta própria, criada sozinha.
5. **Revisão.** Decida se o Valheim liga no fim da instalação e a cada
   inicialização do Windows. Se deixar desmarcado, você liga pelo painel.

Clique em instalar e acompanhe. Baixar o Valheim (cerca de 2 GB) leva de 5 a
20 minutos, dependendo da internet. Se uma etapa falhar, a mensagem aparece na
tela; corrija a causa e tente de novo no mesmo assistente, sem recomeçar.

## 5. Primeiros passos no painel

No fim aparecem dois links: o do site e o do painel,
`http://SEU-ENDEREÇO/jarl/entrar`. Entre com o login que você criou e:

1. Em **Console**, clique em **Ligar**. O log ao vivo aparece e, depois de um
   ou dois minutos, mostra `Game server connected`.
2. No Valheim, use **Entrar pelo IP**:
   - `127.0.0.1:2456` se o jogo está no mesmo PC;
   - `IP-DA-MÁQUINA:2456` se está em outro computador da rede.
3. Com BepInEx, o log mostra `Chainloader startup complete` e o número de mods carregados.
4. Explore o resto: veja o guia de [Operação](Operacao) e o do [Layout Editor](Editor-Visual).

Para desligar, use **Desligar** no Console. O servidor salva o mundo antes de
parar, e o log mostra isso.

## 6. Deixe o servidor acessível de fora (opcional)

Para amigos entrarem pela internet, encaminhe no roteador as portas **UDP 2456
e 2457** para o IP da máquina. Para o site público, encaminhe **TCP 80 e 443**.
No próprio Windows, o instalador já liberou essas portas no firewall.

Sem acesso ao roteador? Ligue o **Crossplay** em Server Config. Com ele, o
Valheim conecta os jogadores por um serviço de retransmissão, sem precisar
abrir portas, e mostra no log um código para entrar no servidor.

## Atualizar

**Pelo painel (o normal):** Jarl → **Sobre e atualizações** → **Procurar
atualizações** → revise as mudanças → **Atualizar**. O painel pausa por alguns
segundos e volta sozinho. O Valheim **não** é reiniciado.

**Pelo PowerShell como administrador:**

```powershell
cd C:\HeimdallNexus-src
git pull --ff-only
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\update.py
```

## Desinstalar

```powershell
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\uninstall.ps1
```

Sem opções, ele remove os serviços, as regras de firewall e o código, mas
**guarda os mundos, os backups, o site e as configurações** em
`C:\ProgramData\HeimdallNexus`. Ele pede para você digitar `REMOVE` antes.

| Opção | O que faz a mais |
|---|---|
| `-RemoveData` | Apaga também mundos, backups, site e configurações. É o "reset total". |
| `-RemovePython` | Desinstala também o Python privado do Heimdall. |
| `-Yes` | Não pergunta nada (para scripts). |

Para instalar do zero de novo: `uninstall.ps1 -RemoveData`, depois `git pull`
e `install.ps1`.

## Extensão Sagas (opcional)

Com o BepInEx instalado e o **Valheim desligado**:

```powershell
cd C:\HeimdallNexus-src
& "$env:ProgramFiles\HeimdallNexus\venv\Scripts\python.exe" deploy\windows\install-sagas.py dist\sagas\HeimdallSagas.Bridge.dll
```

Depois ligue o Valheim pelo Console e siga o [guia das Sagas](Sagas-PT) a
partir do passo 4 da seção Instalação (o cliente dos jogadores). O cliente dos jogadores é o mesmo nos dois sistemas.

## Problemas comuns

- **"Open PowerShell as administrator".** A janela não foi aberta como
  administrador. Feche e abra de novo pelo botão direito → Executar como administrador.
- **"a execução de scripts foi desabilitada neste sistema".** Rode os scripts
  exatamente como mostrado, com `powershell -ExecutionPolicy Bypass -File`.
  Isso libera só aquele script, sem mudar a política do Windows.
- **O site não abre, ou a instalação para em "Checking the site and panel
  through Caddy".** Outro programa está usando a porta 80 (IIS, Apache,
  XAMPP, Skype antigo). Descubra qual com
  `Get-NetTCPConnection -LocalPort 80 -State Listen | Select OwningProcess`,
  desligue esse programa e tente de novo no assistente.
- **O servidor não aparece para os amigos.** Confira o encaminhamento das
  portas UDP no roteador. O firewall do Windows já foi liberado pelo instalador.
- **O antivírus bloqueou algo.** O Heimdall roda o `valheim_server.exe` (Valve),
  o Caddy e o WinSW (o gerenciador dos serviços). Todos são baixados das fontes
  oficiais e conferidos por assinatura ou por hash. Libere a pasta
  `C:\Program Files\HeimdallNexus` no antivírus, se preciso.
- **Algo falhou e você quer ver o motivo.** Os logs estão em
  `C:\ProgramData\HeimdallNexus\logs`, numa pasta por serviço, e o log do jogo
  em `C:\ProgramData\HeimdallNexus\valheim\logs`.

## Referência rápida para veteranos

Instalação inteira, em PowerShell como administrador:

```powershell
git clone --branch dev/windows https://github.com/brkihel/Heimdall-Nexus.git C:\HeimdallNexus-src
cd C:\HeimdallNexus-src
powershell -ExecutionPolicy Bypass -File .\deploy\windows\install.ps1   # -Direct para instalar pela rede
```

**Onde fica cada coisa**

| Caminho | Conteúdo |
|---|---|
| `C:\Program Files\HeimdallNexus\app` | Código dos serviços (só administradores escrevem) |
| `C:\Program Files\HeimdallNexus\python`, `\venv` | Python privado e as bibliotecas |
| `C:\Program Files\HeimdallNexus\services` | WinSW e a definição de cada serviço (`.xml`) |
| `C:\ProgramData\HeimdallNexus\valheim\current` | O jogo (SteamCMD), BepInEx e mods |
| `C:\ProgramData\HeimdallNexus\valheim\saves` | Os mundos |
| `C:\ProgramData\HeimdallNexus\valheim\server.env` | Opções de partida (Jarl → Server Config) |
| `C:\ProgramData\HeimdallNexus\valheim\backups` | Backups |
| `C:\ProgramData\HeimdallNexus\etc\heimdall.env` | Configuração da instalação (o `/etc/heimdall-nexus/heimdall.env` do Linux) |
| `C:\ProgramData\HeimdallNexus\state\site` | Páginas editáveis do site |
| `C:\ProgramData\HeimdallNexus\web` | O site publicado, servido pelo Caddy |
| `C:\ProgramData\HeimdallNexus\logs\<serviço>` | Logs de cada serviço |

A pasta `C:\ProgramData\HeimdallNexus` não herda permissões do Windows: por
padrão, só SYSTEM e administradores entram, e cada serviço recebe só as pastas
de que precisa.

**Serviços**

| Serviço | Conta | Função |
|---|---|---|
| `heimdall-executor` | LocalSystem | A única parte com privilégio; atende uma lista fixa de ações |
| `heimdall-panel` | `NT SERVICE\heimdall-panel` | O painel (Jarl) em 127.0.0.1:8791 |
| `heimdall-valheim` | `NT SERVICE\heimdall-valheim` | O servidor de Valheim |
| `heimdall-web` | `NT SERVICE\heimdall-web` | O Caddy: site, proxy do painel e HTTPS |
| `heimdall-jobs` | LocalSystem | Status público, feed da saga e tarefas agendadas |
| `heimdall-sagas-jobs` | `NT SERVICE\heimdall-sagas-jobs` | Importação, histórias e mapa das Sagas |

As contas `NT SERVICE\...` são contas virtuais: não têm senha, não fazem logon
e só alcançam o que o instalador liberou.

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
| journald | Arquivos de log por serviço; o do jogo recomeça a cada início, com as 3 execuções anteriores guardadas |
| Nginx e Certbot | Caddy, com HTTPS automático |
| Usuários `valheim` e do painel | Contas virtuais `NT SERVICE\...` |
| Socket unix do executor | 127.0.0.1:8792 com autenticação mútua por segredo compartilhado |
| `deploy/update.sh` | `deploy\windows\update.py` |
| `deploy/reset-vm.sh` | `deploy\windows\uninstall.ps1 -RemoveData` |
| `deploy/install-sagas-extension.sh` | `deploy\windows\install-sagas.py` |

Ao desligar, o Windows manda Ctrl+C ao Valheim, que salva o mundo e sai; o
serviço espera até 150 segundos antes de encerrar à força. No Windows, o
BepInEx é carregado pelo `winhttp.dll` (Doorstop). Com o BepInEx desmarcado,
o lançador o desativa mesmo que o arquivo esteja na pasta.
