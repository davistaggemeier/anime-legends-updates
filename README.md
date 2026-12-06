# Anime Legends — Atualizações Android

Este repositório é o canal público planejado para distribuir APKs Android do **Anime Legends Card Game**. O Application ID foi confirmado no projeto Android como `com.animelegends.cardgame`.

## Endpoints

- Manifesto estável: [version.json](https://raw.githubusercontent.com/davistaggemeier/anime-legends-updates/main/version.json)
- Releases e APKs: [GitHub Releases](https://github.com/davistaggemeier/anime-legends-updates/releases)

## Estado atual

O canal está configurado, mas **nenhuma atualização Android foi publicada ainda**. O manifesto permanece em estado `not_published`, sem URL de APK e sem atualização disponível. Isso evita que o aplicativo ofereça um download inexistente.

## Como publicar uma atualização

1. Gere e teste o APK assinado de release (não use APK debug).
2. Crie uma nova GitHub Release com uma tag de versão, por exemplo `v1.0.1`.
3. Anexe o APK à Release com o nome `Anime-Legends.apk`.
4. Atualize `version.json` no branch `main`:
   - `latest_version`: versão exibida ao usuário (ex.: `1.0.1`).
   - `version_code`: inteiro crescente do Android.
   - `minimum_supported_version`: menor versão ainda aceita.
   - `update_available`: `true` quando houver APK publicado.
   - `mandatory`: `true` somente para atualização obrigatória.
   - `release_notes`: URL das notas da Release.
   - `download_url`: URL direta do APK anexado à Release.
   - `published_at`: data/hora ISO 8601 em UTC.
   - `status`: mudar para `published`.
5. Confirme que o APK instala e que o manifesto está acessível pelo endereço raw acima.

## Integração no aplicativo

Este manifesto ainda não está ligado ao aplicativo: o app precisa consultar periodicamente a URL raw de `version.json`, comparar `version_code` com o código instalado e implementar o fluxo de download, validação e instalação Android. A consulta ao manifesto, sozinha, **não instala** o APK.

**Importante:** o projeto `anime-legends-android` já documenta outro mecanismo para atualizações do conteúdo web (HTML/CSS/JS e recursos) via Capgo OTA. Esse mecanismo é separado deste canal de APKs. Alterações nativas do Android exigem um novo APK.

## Segurança e publicação

- Nunca coloque tokens, senhas, keystores ou chaves privadas neste repositório.
- Não publique APK debug como versão oficial.
- Mantenha o mesmo identificador de pacote e assine cada atualização com a mesma chave de assinatura do aplicativo instalado.
- Incremente `version_code` a cada publicação.
- Use GitHub Releases para os APKs; não versione binários grandes diretamente no Git.
