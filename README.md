[Read in English](README.en.md)

> **Este é um fork com a tradução do app para português brasileiro**, na branch
> `traducao-pt-br`. O projeto original é o
> [udhaykumarbala/cleanyourtv-app](https://github.com/udhaykumarbala/cleanyourtv-app).
> Os links de download e do Obtainium abaixo apontam para as releases oficiais do
> projeto original, em inglês, e não para um APK traduzido. Para usar o app em
> português, compile o APK a partir desta branch, como explicado em
> [Para desenvolvedores](#para-desenvolvedores).

<p align="center">
  <img src="docs/images/banner-3-steps.png" width="800" alt="App da comunidade para o Clean Your TV. Limpe sua TV pelo celular. Sem notebook. Sem agente de código. Abra o app no seu celular Android, toque em Começar, e os anúncios e a bagunça somem em cerca de cinco minutos. Três passos: conectar, analisar, limpar.">
</p>

<p align="center">
  <a href="https://github.com/udhaykumarbala/cleanyourtv-app/releases/latest"><img src="https://img.shields.io/github/v/release/udhaykumarbala/cleanyourtv-app?style=flat&color=E8A84C&labelColor=15181e&label=download%20APK" alt="Baixar o APK mais recente (oficial, em inglês)"></a>
  <img src="https://img.shields.io/badge/TVs-173%20lists%20%C2%B7%2047%20brands-E8A84C?style=flat&labelColor=15181e" alt="173 listas de TVs de 47 marcas">
  <img src="https://img.shields.io/badge/phone-Android%209%2B-E8A84C?style=flat&labelColor=15181e" alt="Android 9 ou mais novo">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-E8A84C?style=flat&labelColor=15181e" alt="Licença MIT"></a>
</p>

<h3 align="center">Um app de celular feito pela comunidade para o <a href="https://github.com/Gathin23/cleanyourtv">Clean Your TV</a>.<br>Qualquer pessoa pode limpar a própria TV: sem notebook, sem agente de código, sem cabos.</h3>

<p align="center">
  <a href="https://github.com/udhaykumarbala/cleanyourtv-app/releases/latest"><b>Download (oficial, em inglês)</b></a> ·
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/udhaykumarbala/cleanyourtv-app"><b>Pegar com o Obtainium</b></a> ·
  <a href="#como-funciona"><b>Como funciona</b></a> ·
  <a href="#seguro-por-design"><b>É seguro?</b></a> ·
  <a href="#tvs-suportadas"><b>TVs suportadas</b></a>
  <br><sub>O Obtainium acompanha as releases do app no GitHub e atualiza sozinho.</sub>
</p>

<p align="center">
  <img src="docs/images/connect-analyse-clean-hd.gif" width="800" alt="Três passos, celular e TV lado a lado. 1 Conectar: o app encontra a TV e a TV pede para permitir o celular. 2 Analisar: o celular lê a TV e mostra 22 coisas para desativar, sem mexer na TV. 3 Limpar: o celular mostra Fazendo a limpeza enquanto a TV mostra uma lanterna varrendo os cartões antigos e puxando eles para um buraco negro suave, e a TV termina na nova tela inicial.">
</p>

## Como funciona

| 1. Conectar | 2. Analisar | 3. Limpar |
| :-: | :-: | :-: |
| <img src="docs/images/phone-connect.png" width="220" alt="Olhe para a TV: a TV pergunta se confia neste celular; marque Sempre permitir e escolha OK"> | <img src="docs/images/phone-what-we-found.png" width="220" alt="Encontramos 22 coisas para desativar, agrupadas em anúncios, rastreamento, apps que ninguém pediu e extras da marca, com tudo o que fica listado abaixo"> | <img src="docs/images/phone-done.png" width="220" alt="Sua TV está pronta: 23 coisas desativadas, nova tela inicial ativa, tudo pode ser reativado"> |
| O app encontra sua TV no Wi-Fi e mostra como deixar o celular entrar usando o controle remoto. | Ele lê o que tem na TV e mostra o plano: o que sai e o que fica. Nada muda ainda. | Toque em "Fazer a limpeza". Primeiro um ponto de restauração, depois a bagunça sai e a nova tela inicial entra. |

**Você precisa** de um celular Android (Android 9 ou mais novo, com bloqueio de tela) no mesmo Wi-Fi da TV.
[Baixe o APK oficial](https://github.com/udhaykumarbala/cleanyourtv-app/releases/latest) e abra para
instalar. Conectar leva cerca de um minuto (você liga a depuração pela rede com o controle remoto; o app
mostra como), e a limpeza toda leva cerca de cinco minutos.

Volte quando quiser para reativar um app, verificar o que voltou depois de uma atualização da TV, mudar a
dock ou o visual, ou desfazer tudo.

## O que sua TV recebe

Nem toda TV recebe a nova tela inicial ainda. O app diz o que a sua TV recebe antes de
mudar qualquer coisa, na tela "O que encontramos", e explica o motivo.

| | Quais TVs | O que o app faz |
| :- | :- | :- |
| **Nova tela inicial e limpeza** | TVs em que testadores confirmaram que a troca se mantém depois de reiniciar: a maioria das Xiaomi e Redmi com Android 9 a 11 e as Xiaomi MiTV-MZTU1 e MiTV-MOEU1 com Android 14; OnePlus com Android 11, Sony com Android 8, Hisense com Android 9, Homatics, MECOOL e Strong LEAP-S1 com Android 14, a Toshiba Smart TV (hamamatsucho) com Android 11, o projetor MI MiProjM05 com Android 9 (com a tela inicial Android TV do Google); e os modelos TCL, Sony, Hisense, Philips e outros cuja lista diz isso | Desativa a bagunça e coloca a tela inicial do Clean Your TV no comando, com um ponto de restauração antes |
| **Só limpeza, por enquanto** | A maioria das TVs Google TV (o assistente de configuração delas segura o Wi-Fi, ou a TV ainda não tem lista), TVs que o app nunca viu, e o Chromecast e o TV Streamer do próprio Google (a troca custaria a transmissão de tela) | Desativa anúncios, rastreamento e apps em segundo plano. A TV mantém a própria tela inicial, então continua igual; os anúncios desenhados por essa tela inicial ficam com ela |
| **Não é possível** | Fire TV, versões chinesas da TCL, Android 7 e mais antigos | Só limpeza, e o app avisa logo no início |

A [lista de TVs](https://udhaykumarbala.github.io/cleanyourtv-app/tvs/) diz o que cada modelo recebe hoje,
quais estão na versão de teste e quais estão chegando. Uma TV sem lista própria sobe de nível
quando os donos enviam o relatório pelo app ("Ajudar a adicionar esta TV").

## Dois jeitos de limpar sua TV

O [Clean Your TV](https://github.com/Gathin23/cleanyourtv) dá a qualquer Android TV uma tela inicial
tranquila, sem anúncios, e desativa a bagunça, usando listas testadas pela comunidade. Sozinho, ele precisa
de um computador: você roda os scripts dele, ou entrega o prompt dele para um agente de código. Este app faz
o trabalho todo pelo seu celular.

| | Repositório Clean Your TV | **App Clean Your TV** (este repositório) |
| :- | :- | :- |
| **Você precisa** | Um computador com ADB, ou um agente de código como o Claude Code | **Só um celular Android** no mesmo Wi-Fi da TV |
| **Você faz** | Roda os scripts, ou entrega o prompt para o agente | **Toca em Começar, confere o plano, toca em "Fazer a limpeza"** |
| **Feito para** | Quem gosta de mexer, temas e novas listas de TVs | **Todo mundo**: você, seus pais, seus amigos |

Os dois dão a mesma tela inicial do Clean Your TV e as mesmas listas de TVs da comunidade, desativam apps
sem desinstalar, e mantêm um caminho de volta para cada mudança.

## Seguro por design

- **Você vê cada passo.** Nada roda antes de você ver o plano, e o Personalizar mostra cada
  comando que o app enviaria, em ordem.
- **Nada é apagado.** Os apps são desativados para o usuário principal, então cada um pode voltar. Wi-Fi,
  Play Store, controle remoto, entradas da TV e as partes de que o Android precisa são protegidos e nunca
  são tocados; acessibilidade, transmissão de tela, voz e atualizações só saem se você escolher.
- **Desfaça qualquer coisa.** Reative um app ou tudo a partir do ponto de restauração. O "Salvar uma cópia"
  exporta scripts simples de restauração que funcionam de qualquer computador com adb, mesmo sem este app.
- **Um vigia na TV.** Se o celular não confirmar a nova tela inicial em 150 segundos
  (o Wi-Fi cai, o celular morre), a TV coloca a própria tela inicial de volta sozinha.
- **Cuidado onde importa.** Nas TVs em que trocar a tela inicial costuma dar problema,
  o app faz só a limpeza e diz o motivo.
- **Privado.** Sem contas, sem estatísticas, sem anúncios. O app fala com a sua TV e, só quando você pede,
  com o GitHub para buscar atualizações. A depuração pela rede é desligada de novo no fim, a não ser que você mantenha ligada.

## TVs suportadas

**173 listas de TVs de 47 marcas**, das listas da comunidade do Clean Your TV: TCL, Sony, Xiaomi,
Hisense, Philips, Amazon Fire TV, Panasonic, XGIMI, BenQ, NVIDIA Shield, onn, Google e muitas outras,
em Android TV, Google TV e Fire OS. Um modelo que ninguém listou ainda recebe uma limpeza cuidadosa
baseada na marca dele.

<details>
<summary>Os detalhes</summary>

- **Perfis:** TCL (26 listas), Sony (22), Xiaomi (29), Hisense, Philips, Amazon Fire TV,
  Panasonic, XGIMI, BenQ, NVIDIA Shield, Skyworth, Haier, CHiQ, onn, Google, aparelhos feitos pela Vestel (JVC,
  Toshiba, Cecotec), o Freebox Player e mais, em Android TV, Google TV, Fire OS e nas versões chinesas da TCL.
  Cada perfil diz quem testou.
- **Reserva por marca:** para modelos Amazon, Hisense, Panasonic, Philips, Sony, TCL, XGIMI e Xiaomi
  sem perfil, o app desativa só o que todos os perfis daquela marca concordam, e avisa que está sendo
  cuidadoso. Mais coisas podem ser desativadas na mão, no Personalizar.
- **Outras Android TVs** recebem a limpeza de que o app tem certeza, e mantêm a própria tela inicial até
  uma lista para elas dizer que a troca se mantém (veja "O que sua TV recebe" acima e a
  [lista de TVs](https://udhaykumarbala.github.io/cleanyourtv-app/tvs/)).
- **Só limpeza** (a TV mantém a própria tela inicial, e o app diz o motivo): Fire TV, versões chinesas da
  TCL, Android 7, telas iniciais de fabricante que o app não conhece, Chromecast com Google TV e o
  Google TV Streamer (a troca custaria a transmissão de tela), os aparelhos Kalley e PRISM+ cujo assistente de
  configuração volta a cada inicialização, e TVs cujo assistente de configuração precisa continuar ligado.
- **Depuração pela rede:** a TV precisa de ADB pela rede (porta 5555). Nas TVs que só oferecem
  depuração sem fio com código de pareamento, pareie uma vez a partir de um computador; o app mostra os três comandos.
</details>

**Sua TV não está na lista?** As listas de TVs vivem no Clean Your TV, então ajudam todo mundo, com ou sem
o app. Adicione a sua lá seguindo o
[guia de contribuição](https://github.com/Gathin23/cleanyourtv/blob/main/CONTRIBUTING.md), e o app
pega ela na próxima versão. Veja também o [CONTRIBUTING.md](CONTRIBUTING.md#propose-a-tv-profile) (em inglês).

## Feito sobre o Clean Your TV

- A tela inicial é o [launcher do Clean Your TV](https://github.com/Gathin23/cleanyourtv/tree/main/launcher),
  do [Gathin](https://github.com/Gathin23). O app carrega ele por dentro, compilado do código-fonte dele.
- Novas listas de TVs e versões do launcher do Clean Your TV chegam ao app nas atualizações dele. O app é um
  projeto da comunidade; as novidades do Clean Your TV em si vêm do [@gathint](https://x.com/gathint).
- O nome Clean Your TV e os IDs de pacote do app em `tv.cleanyour` (de `cleanyour.tv`) são
  usados com a permissão do Gathin.
- Algo errado no app em si? [Abra uma issue no projeto original](https://github.com/udhaykumarbala/cleanyourtv-app/issues).
  Problemas de segurança: veja o [SECURITY.md](SECURITY.md) (em inglês).

<details>
<summary><b>Privacidade em detalhes</b></summary>

- Sem contas, sem estatísticas, sem publicidade, sem serviço de relatório de falhas.
- Na sua rede de casa, o app fala só com a TV que você escolhe (ADB na porta 5555) e escuta as
  TVs que se anunciam (mDNS).
- Na internet, ele fala só com o GitHub, e só quando você pede: o "Verificar atualizações" faz um
  pedido pela release mais recente, e um complemento opcional baixa da release dele no GitHub. O
  launcher e a tela de progresso da TV estão dentro do APK, então uma configuração normal não faz nenhum
  pedido para a internet.
- A chave em que a TV confia vive no Android Keystore do celular e nunca sai do celular. Os pontos de
  restauração ficam no celular, a não ser que você salve uma cópia.
- O "Relatar um problema" e o "Ajudar a adicionar esta TV" mostram o relatório inteiro antes, removem
  endereços, números de série, chaves e códigos, e não enviam nada sozinhos: você compartilha ou posta no GitHub.
- Permissões: internet, estado da rede, multicast de Wi-Fi (para encontrar a TV), um serviço em primeiro
  plano enquanto ele trabalha na TV, notificações e o pedido de bloqueio de tela. Sem localização,
  armazenamento, câmera ou contatos.
- A política completa: [PRIVACY.md](PRIVACY.md) (em inglês), publicada em
  [cleanyour.tv/app/android/privacy](https://cleanyour.tv/app/android/privacy).
</details>

<details>
<summary><b>Confira o download</b></summary>

Cada release oficial é assinada com a mesma chave, cujo certificado SHA-256 é (também em
[docs/release-signer.sha256](docs/release-signer.sha256)):

```
eaf7af3867bb29ff4bb038854842c93f42ffe4198a087e611cb18f925201cd65
```

```bash
sha256sum cleanyourtv-0.2.0.apk                 # compare com as notas da release
apksigner verify --print-certs cleanyourtv-0.2.0.apk
```

O Android recusa uma atualização assinada com qualquer outra chave, então depois da primeira instalação
cada atualização é conferida para você. A compilação é reproduzível: para cada tag de release, o CI compila
o APK sem assinatura a partir do código público, e o `scripts/verify-release.sh` confere que o APK
publicado é exatamente essa compilação mais uma assinatura.
</details>

## Para desenvolvedores

Para compilar o APK traduzido deste fork, a partir da branch `traducao-pt-br`:

```bash
git clone --recurse-submodules -b traducao-pt-br https://github.com/FlypbDevelop/cleanyourtv-app.git
cd cleanyourtv-app
./gradlew :app:assembleFullDebug        # JDK 21 e o Android SDK
```

O APK sai em `app/build/outputs/apk/full/debug/`. Ele é assinado com a chave de teste (debug), então não
instala por cima do app oficial: se o Clean Your TV oficial estiver no celular, desinstale ele antes. Com o
celular em português (Brasil), o app abre já traduzido.

O projeto original compila assim:

```bash
git clone --recurse-submodules https://github.com/udhaykumarbala/cleanyourtv-app.git
cd cleanyourtv-app
./gradlew check assembleDebug        # JDK 21 e o Android SDK
```

Um app em Kotlin e Jetpack Compose que fala ADB com a própria TV, sem computador no meio.
O [CONTRIBUTING.md](CONTRIBUTING.md) (em inglês) cobre testes, imagens de referência das telas, as regras dos
módulos e como as releases são compiladas e assinadas. Como o app foi projetado e revisado está em
[docs/history](docs/history/README.md) (em inglês), e o que mudou em cada versão está no
[CHANGELOG.md](CHANGELOG.md) (em inglês).

O app é desenvolvido com agentes de código de IA sob revisão humana: o mantenedor definiu o projeto e
revisou e testou o app, e cada mudança passou por testes automáticos e revisão.

## Créditos

- [Clean Your TV](https://github.com/Gathin23/cleanyourtv), do [Gathin](https://github.com/Gathin23)
  e dos colaboradores da comunidade dele, sobre cujo launcher, listas de limpeza e relatórios de teste este app é feito.
- O código do protocolo ADB começou a partir do [dadb](https://github.com/mobile-dev-inc/dadb), da mobile.dev
  (Apache 2.0, veja [adb/wire/NOTICE](adb/wire/NOTICE)).
- A fonte [Outfit](https://github.com/Outfitio/Outfit-Fonts) (SIL Open Font License 1.1).
- As pessoas que testaram o app nas próprias TVs e contaram como foi: [Testadores](https://udhaykumarbala.github.io/cleanyourtv-app/testers/).

Lista completa: [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES). Licença: [MIT](LICENSE), como o Clean Your TV.

Se o app salvou uma noite sua, você pode [pagar um café para o autor do projeto original](https://buymeacoffee.com/udhaykumarbala).
