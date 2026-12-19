# CONTINUIDADE — VDVOX MOTION STUDIO iOS

## Identidade

Este repositório contém exclusivamente a versão iOS/iPadOS do VDVOX MOTION STUDIO. Não alterar a pasta Windows `C:\VDVOX-MOTION-STUDIO`, o repositório Android ou `tafixe-video-generator`.

## Como retomar

```bash
pnpm install
pnpm check
npx expo-doctor
npx expo config --type public
```

Leia primeiro `PROSSEGUIMENTO.md` e depois `README.md`, `requirements.md` e `architecture.md`. O `PROSSEGUIMENTO.md` deve ser actualizado antes de cada commit relevante.

## Estado

A base do editor foi separada do Android e recebeu uma identidade iOS independente (`com.vdvox.motionstudio.ios`). A interface e a lógica local estão preparadas para iPhone/iPad, mas as capacidades nativas de áudio, composição MP4 e exportação ainda precisam de validação real num dispositivo Apple.

## Build e credenciais

A geração de `.ipa` não é feita neste ambiente Linux. É necessária uma conta Apple Developer, assinatura Apple e um ambiente autorizado de build. Nunca guardar certificados, passwords, tokens, chaves ou `.env` no repositório.

O primeiro build deve ser de teste, preferencialmente para TestFlight ou dispositivo de desenvolvimento. Não declarar a exportação final concluída sem instalar e testar a aplicação num iPhone/iPad real.

## Regras de plataformas

- Android permanece no repositório Android.
- Windows permanece na pasta Windows.
- iOS/iPadOS permanece neste repositório.
- Não copiar APKs, IPAs, vídeos ou caches pesados para o GitHub.
- Não criar músicas novas; usar apenas trilhas importadas autorizadas.

## Ficheiro obrigatório de prosseguimento

`PROSSEGUIMENTO.md` contém o estado operacional, os testes reais, os bloqueios, o último checkpoint e os próximos passos. Outra IA ou conta deve ler esse ficheiro antes de editar e actualizá-lo quando concluir um lote.
