# Instalação

Linux e Windows têm **suporte completo**. O Heimdall Nexus instala a mesma coisa nos dois: o servidor dedicado
de Valheim, o painel (Jarl) e o site, com o mesmo assistente visual de cinco
telas. O que muda é como a máquina é preparada e como os serviços rodam por
baixo.

## Qual escolher?

| | [**Linux**](Instalacao-Linux) | [**Windows**](Instalacao-Windows) |
|---|---|---|
| Sistema | Ubuntu ou Debian, x86-64 | Windows 10 (1809+), 11 ou Server 2019/2022, 64 bits |
| Melhor para | Uma VPS ou máquina dedicada ao servidor | Um PC que já é Windows, ou uma VPS Windows |
| Como começa | `sudo ./deploy/install.sh` no terminal | Baixar e abrir o aplicativo `HeimdallNexus-Windows-1.0.exe`, sem comandos |
| Como abre o assistente | Link temporário pela Cloudflare, link direto na rede ou túnel SSH | No navegador do próprio PC, ou link direto na rede |
| Serviços | systemd | Serviços do Windows |
| Site | Nginx + Certbot | Caddy, com HTTPS automático |

Não sabe qual? Se o servidor vai ficar numa VPS alugada, prefira o **Linux**:
é mais leve e mais barato. Se você quer rodar no seu próprio computador com
Windows, use o **Windows**.

O dia a dia é igual nos dois: o painel, o [Layout Editor](Editor-Visual), a
[Operação](Operacao) e as [Sagas](Sagas-PT) funcionam da mesma forma. Onde
algum comando muda, as páginas mostram as duas versões.

## Os guias

- **[Instalação no Linux](Instalacao-Linux)**: preparar a máquina, abrir o assistente, problemas comuns.
- **[Instalação no Windows](Instalacao-Windows)**: passo a passo detalhado, com as telas do assistente, para quem nunca montou um servidor, e uma referência rápida para veteranos.
