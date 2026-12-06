# Aviator AI Pro — projeto Android

Esta é a versão inicial do projeto Android (Kotlin + Jetpack Compose).

## O que faz
- Permite introduzir multiplicadores manualmente.
- Calcula quantidade de rondas, média, mediana e contagens abaixo de 2x / a partir de 5x.
- Faz os cálculos localmente no telemóvel.

## Limitações
- Não é um preditor e não consegue saber o resultado futuro.
- Não se liga à Elephant Bet nem recebe rondas em tempo real.
- Esta versão não faz OCR de capturas de ecrã.
- Não contém qualquer mecanismo para contornar a segurança ou os termos de uma plataforma.

## Como gerar o APK
1. Instale o Android Studio num computador.
2. Abra a pasta `AviatorAIPro_Android`.
3. Aguarde a sincronização do Gradle.
4. Escolha **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de depuração ficará em `app/build/outputs/apk/debug/app-debug.apk`.

Requer ligação à internet na primeira sincronização para descarregar dependências do Gradle.
