# Sagas

Sagas é uma extensão **opcional**. Ela acrescenta páginas de mapa
(`/mapa/`), histórias (`/historias/`), armaria (`/armaria/`) e rankings
(`/rankings/`) ao site da instalação. A página inicial mostra os momentos e feitos
recentes. Os links dessas páginas ficam no menu do site
(**Layout Editor → Menu**).

<img src="https://raw.githubusercontent.com/brkihel/Heimdall-Nexus/main/.github/assets/stories.webp?v=1.0.0" alt="História ilustrativa de um Viking, com a fogueira e a arte de um chefe" width="100%">

A captura usa dados ilustrativos.

## Para funcionar

1. Instale primeiro o Heimdall Nexus e o **BepInEx** no servidor Valheim.
2. No checkout do Nexus, instale a ponte que acompanha esta versão:

   ~~~bash
   cd ~/Heimdall-Nexus
   git switch main
   git pull --ff-only origin main
   sudo ./deploy/update.sh
   sudo ./deploy/install-sagas-extension.sh "$PWD/dist/sagas/HeimdallSagas.Bridge.dll"
   ~~~

3. Reinicie o Valheim em **Jarl → Console** para carregar a ponte. O instalador
   da ponte não reinicia o jogo por conta própria.
4. Em cada computador que participará, baixe o
   [ZIP do cliente 0.2.1](https://github.com/brkihel/Heimdall-Nexus/raw/v1.0.0/dist/sagas/HeimdallSagas.Client-0.2.1.zip)
   e extraia seu conteúdo na pasta do jogo. O resultado deve ser
   `BepInEx/plugins/HeimdallSagas/HeimdallSagas.Client.dll`. A DLL da ponte
   fica só no servidor; a DLL cliente fica só no jogo do jogador.
5. Em **Jarl → Sagas**, siga os cartões **Para funcionar**. Ligue apenas os
   recursos desejados. A coleta e as histórias usam opções separadas.
6. Cada jogador escolhe o que compartilhar no arquivo de configuração do
   cliente, seção `Privacy`. Todas começam desligadas:

   | Opção | O que autoriza |
   |---|---|
   | `ShareProfile` | Nome, presença e equipamento públicos. |
   | `ShareMap` | Bioma e locais dos momentos; exige `ShareProfile` para exibição pública. |
   | `SharePosition` | Posição atual, se o mapa público do próprio Valheim também estiver ligado. |
   | `ShareStories` | Fatos compartilhados para gerar capítulos; exige `ShareProfile`. |

Retirar `ShareProfile` apaga os eventos retidos desse Viking. Retirar
`ShareMap` apaga coordenadas e biomas armazenados. Retirar `ShareStories`
apaga capítulos que citam esse Viking. A página pública também confere o
consentimento atual em cada leitura.

## Mapa e páginas

O mapa Birds Eye usa camadas calculadas pela ponte e tiles locais. **Terras
conhecidas** revela o terreno num raio de 700 m dos locais compartilhados;
**Mundo inteiro** mostra o terreno todo e pode estragar a exploração. A névoa
individual do mapa do jogo ainda não é capturada. Sem dados compartilhados,
uma página pode mostrar um estado vazio explicado, mesmo depois da instalação.

## Armaria

A Armaria é o perfil de cada viking, como uma ficha de personagem: retrato 3D,
o equipamento vestido com os ícones do próprio jogo (itens de mods
incluídos), qualidade, durabilidade, atributos, efeitos e engastes de gemas,
a barra de atalhos e os atributos vitais. O cliente tira o retrato quando o viking
está de pé no mundo, de novo quando a aparência ou o equipamento mudam, e
sempre que você aperta **F9**; exige `ShareProfile`. A seção
`[Portrait]` da configuração do cliente ajusta o retrato:

| Opção | Padrão | Efeito |
|---|---|---|
| `Enabled` | ligado | Enviar retrato. |
| `RefreshKey` | F9 | Tirar o retrato de novo agora. |
| `Ambient`, `KeyLight`, `FillLight` | .62, .8, .35 | Luz suave, principal e de preenchimento. |
| `Reflection` | .65 | Brilho nas armaduras de metal. |
| `FieldOfView` | 12 | Lente da câmera; menor fica mais achatado. |
| `CameraAngle` | .2 | Giro da câmera em volta do viking; 0 é de frente. |

As imagens são conferidas e limpas no servidor e só aparecem enquanto o
jogador compartilha o perfil; o administrador pode esconder o equipamento em
**Jarl → Sagas**. O fundo da página é `/assets/armaria-bg.webp`. Acrescente
`/assets/armaria-<bioma>.webp` (`prados`, `floresta-negra`, `pantano`,
`montanha`, `planicies`, `terras-nebulosas`, `terras-de-cinzas`,
`extremo-norte`, `oceano`) para trocá-lo pelo bioma do último momento
compartilhado do viking; isso exige `ShareMap`.

## Rankings

Rankings mostra um recorte dos últimos 100 momentos
públicos, com regras explícitas na página; rankings completos por período e
troféus ainda estão planejados.

## Histórias

Em **Jarl → Sagas → Histórias**, ligue o recurso, escolha **OpenRouter**,
**OpenAI**, **Anthropic** ou **Gemini**, guarde a chave da API correspondente e
defina o limite diário. O botão **Gerar história** testa a geração com fatos
disponíveis. A opção de escrever automaticamente usa novos grandes feitos
(chefes e descobertas) após ser ligada. Uma assinatura do site ou aplicativo
do provedor não equivale necessariamente a crédito de API; confira custos e
limites na conta do provedor. O Nexus envia apenas os fatos selecionados e
consentidos. A chave fica no servidor, fora do navegador e dos logs.

Cada capítulo público é identificado como ficção criada por IA e mostra os
registros reais que o inspiraram. Se não houver fatos ou consentimento, o
painel mostra o próximo passo no cartão **Para funcionar**.

## Atualizações e limites

Use **Jarl → Sobre e atualizações** para procurar e instalar a versão
revisada do canal estável. A atualização troca sozinha uma ponte já
instalada; reinicie o Valheim depois para carregá-la. O cliente não é atualizado
automaticamente no computador dos jogadores.

Login individual, névoa real de exploração, replay da jornada, troféus e
integrações avançadas com mods ainda fazem parte da
[devroad](https://github.com/brkihel/Heimdall-Nexus/blob/main/docs/SAGAS-EXTENSION.md).
O 1.0.0 é a versão do **Nexus**; as DLLs Sagas têm versões independentes (ponte e cliente 0.2.1).
