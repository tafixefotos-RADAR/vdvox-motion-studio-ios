# PROSSEGUIMENTO — VDVOX MOTION STUDIO iOS

> Este ficheiro é a âncora de continuidade do projecto. Deve ser actualizado em cada lote relevante, antes do commit e do push. Outra conta Manus, outra IA ou um programador deve começar por este documento.

## Identidade

- Produto: **VDVOX MOTION STUDIO**
- Plataforma: iPhone e iPad — iOS/iPadOS
- Directório Cloud/Sandbox actual: `/home/ubuntu/vdvoxmotion-ios`
- Repositório: https://github.com/tafixefotos-RADAR/vdvox-motion-studio-ios
- Bundle ID iOS: `com.vdvox.motionstudio.ios`
- Slug Expo: `vdvoxmotion-ios`
- Projectos que não podem ser misturados:
  - Android: `https://github.com/tafixefotos-RADAR/vdvox-motion-studio-android`
  - Windows: `C:\VDVOX-MOTION-STUDIO`
  - `tafixe-video-generator`

## Estado actual

A base iOS foi criada a partir da implementação Expo/React Native do editor e recebeu identidade independente para iPhone/iPad. A interface actual inclui importação de fotografias e vídeos, formatos, duração, templates, receita editorial variável, introdução, transições, edição básica da foto, troca da ordem dos momentos, selecção/importação de trilha e volumes persistentes.

Validações executadas neste lote:

- `pnpm install --prefer-offline` — concluído.
- `pnpm check` — passou.
- `npx expo config --type public` — passou.
- Bundle iOS confirmado: `com.vdvox.motionstudio.ios`.
- Nenhum certificado, password, token, `.env` ou credencial foi guardado.
- Nenhuma `.ipa` foi gerada.

## O que ainda não está concluído

Não declarar a aplicação pronta antes de validar num iPhone/iPad real:

1. Leitura/reprodução sincronizada da trilha importada.
2. Preservação do áudio original do vídeo.
3. Mistura da trilha com o áudio original e volumes independentes.
4. Compositor/exportador MP4 nativo.
5. Aplicação real das transições, introdução, texto, logos e metadados no vídeo exportado.
6. Partilha e preservação dos ficheiros quando uma exportação falhar.
7. Assinatura Apple e instalação por TestFlight.
8. Testes em iPhone 13/14 e iPad.

## Próximo lote recomendado

- Implementar `core/editor-model.ts`/serviço de áudio com abstração iOS segura.
- Ligar `expo-audio` à trilha seleccionada e apresentar duração/estado real.
- Definir o compositor compatível com Expo SDK 58 ou separar a camada nativa.
- Criar um teste temporário fora do Git com um vídeo e uma trilha existentes autorizados.
- Testar a exportação real antes de afirmar que o áudio está incorporado.
- Actualizar este ficheiro com o resultado real, o commit e os bloqueios.

## Como outra IA deve continuar

```bash
git clone https://github.com/tafixefotos-RADAR/vdvox-motion-studio-ios.git
cd vdvox-motion-studio-ios
pnpm install
pnpm check
npx expo-doctor
npx expo config --type public
```

Depois de qualquer alteração:

```bash
pnpm check
git diff --check
git status --short
```

Não iniciar `eas build`, `eas credentials` ou uma distribuição Apple sem pedido explícito do proprietário e sem ambiente Apple/Expo configurado. Não copiar alterações directamente para Android ou Windows.

## Regra de actualização

Em cada continuação, actualizar as secções **Estado actual**, **Validações executadas**, **O que ainda não está concluído** e **Próximo lote recomendado**. Registar o commit publicado no final do lote. Se um teste não foi executado, escrever claramente `não testado` em vez de o inferir.

## Último checkpoint

- Commit inicial iOS: `887572c`
- Estado: base publicada no GitHub e pronta para continuação técnica; `.ipa` ainda não gerada.
