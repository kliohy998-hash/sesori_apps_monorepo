# Nexora (do Sesori real)

Build pessoal e sem fins comerciais, feito a partir do projeto real
`sesori-ai/sesori_apps_monorepo` (main `bd3425dafa6a`), renomeado no visível
para **Nexora** para Play, no Galaxy A32 dele, com um adulto.

## O que mudou (visível)

- Nome no launcher e no app: `Sesori`/`Sesori DEBUG`/`Sesori PROFILE` ->
  `Nexora`/`Nexora DEBUG`/`Nexora PROFILE`
  (`client/app/android/app/build.gradle.kts`).
- Pacote de instalação separado: `ai.nexora.sesori`
  (debug: `ai.nexora.sesori.debug`), para instalar ao lado do Sesori oficial.
- Textos ao usuário em inglês trocados de Sesori para Nexora nos valores do
  ARB (`client/module_app_ui/lib/src/l10n/app_en.arb`) e no arquivo gerado
  (`app_localizations_en.dart`): título "Nexora Mobile", tela inicial
  ("Welcome to Nexora"), nome do agente principal, página de retorno do
  login no navegador ("Return to Nexora...") e o prompt de continuar turno
  interrompido.
- `google-services.json`: entradas clonadas do projeto Firebase existente
  para os pacotes novos (`ai.nexora.sesori` e `ai.nexora.sesori.debug`),
  só para o plugin compilar.

## O que ficou igual de propósito (interno/protocolo)

- Namespace Kotlin `com.sesori.app`, pacotes Dart `sesori_*`, canais
  MethodChannel `com.sesori.app/...`, esquemas de link `com.sesori.app` e
  `com.sesori.auth`, hosts `sesori.com` (links, Termos/Privacidade, App
  Links) e todo o protocolo/criptografia do relay. Trocar isso quebraria
  login, links e a conversa com o computador.
- Ícone do app: o do upstream, mantido.
- Chaves/marcadores de analytics: a build debug não recebe os
  `--dart-define` de Singular/Firebase do build de loja; no código, builds
  debug/profile já nascem sem medir analytics.
- Nenhuma chave de provedor/modelo/conta embutida.

## Licença

O upstream é source-available sob **FSL-1.1-ALv2** (Functional Source
License 1.1, Apache 2.0 Future License): permite uso interno e
não-comercial, modificações e redistribuição nesses termos, mantendo o
texto da licença e os avisos de copyright. As marcas Sesori continuam
sendo da Sesori.com — aqui o nome só identifica a origem, conforme a
cláusula de marcas. Não é produto oficial da Sesori.

## Limites honestos

- É cliente de celular: os agentes rodam no computador do adulto, com o
  Sesori Desktop/Bridge real instalado lá e a mesma conta. Sem esse
  computador/conta, o celular sozinho não cria nem responde agentes.
  Textos que mandam abrir o app do computador referem-se a esse programa
  Sesori real no PC, que não foi renomeado.
- Interface só em inglês (o upstream só traz o ARB `en`); sem PT-BR.
- Login do Google/Firebase: o pacote novo não tem cliente OAuth próprio
  no projeto Firebase; login Google, push (FCM) e analytics da loja podem
  falhar ou vir desligados nesta build. O login que o app usa é o fluxo
  dele com a conta Sesori pela bridge.
- Assinatura debug da equipe do upstream (keystore já commitada no repo),
  build pessoal: não publicar em loja. Próxima build com outra assinatura
  pode pedir desinstalar antes, com um adulto por perto.
- Validado fora do aparelho (build no GitHub Actions). Instalar, abrir e
  testar no Galaxy A32 com adulto ainda é o passo pendente.
