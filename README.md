# VDVOX MOTION STUDIO iOS

Aplicação iOS/iPadOS da família VDVOX MOTION STUDIO para criar Reels desportivos a partir de fotografias e vídeos locais.

Este projecto é separado do Android e do Windows:

- Android: `vdvox-motion-studio-android`
- Windows: `C:\VDVOX-MOTION-STUDIO`
- iOS/iPadOS: `vdvox-motion-studio-ios`

## Estado actual

A base Expo/React Native foi preparada para iPhone e iPad a partir da implementação editorial existente. Inclui a interface de editor, importação de media, formatos, duração, templates, introdução, transições, edição básica, reordenação e selecção persistente de trilha.

Ainda falta validar em dispositivo Apple:

- reprodução sincronizada de trilha;
- mistura de trilha e áudio original;
- compositor/exportador MP4;
- exportação real e partilha;
- assinatura Apple e distribuição TestFlight.

Nenhuma `.ipa` foi gerada neste ambiente.

## Instalação e verificações

Requisitos: Node.js, pnpm, Xcode/macOS ou um serviço Expo/EAS autorizado para o build iOS.

```bash
pnpm install
pnpm check
npx expo-doctor
npx expo config --type public
```

## Build iOS

O build iOS requer uma conta Apple Developer e credenciais de assinatura. O proprietário deve iniciar o build no ambiente autorizado, escolher iOS e configurar a distribuição pretendida, normalmente TestFlight ou desenvolvimento.

Não guardar certificados, passwords, tokens ou ficheiros `.env` no GitHub.

## Continuidade

Leia primeiro `PROSSEGUIMENTO.md`, depois `CONTINUIDADE.md`, `requirements.md` e `architecture.md`. O ficheiro `PROSSEGUIMENTO.md` é a referência operacional actualizada em cada lote para outra conta Manus, outra IA ou outro programador continuar sem depender desta conversa.
