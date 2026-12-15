# Abdome Agudo — app Android

App de apoio ao diagnóstico diferencial de abdome agudo. Você marca os achados passo a passo, o app ordena os cinco tipos (inflamatório, obstrutivo, perfurativo, hemorrágico e vascular) com as hipóteses de cada um, e monta o pedido de exames para copiar ou compartilhar.

- Funciona **offline**. O app não pede permissão de internet e não envia dados do paciente para lugar nenhum.
- Android 8.0 ou mais novo.
- Tema claro e escuro, acompanhando o celular.

## Opção 1 — Android Studio (no seu computador)

1. Instale o [Android Studio](https://developer.android.com/studio).
2. Descompacte esta pasta e abra no Android Studio: **File › Open** › pasta `AbdomeAgudo`.
3. Espere o *Gradle sync* terminar. Na primeira vez ele baixa o Gradle e o SDK 35. Se aparecer um aviso pedindo para instalar o SDK, aceite.
4. Menu **Build › Build App Bundle(s) / APK(s) › Build APK(s)**.
5. Quando terminar, clique em **locate** no aviso. O arquivo é `app/build/outputs/apk/debug/app-debug.apk`.

Com o celular ligado no cabo e a depuração USB ativada, você também pode só clicar em ▶ **Run** para instalar direto.

## Opção 2 — GitHub (sem instalar nada)

1. Crie um repositório no GitHub e envie esta pasta inteira (pode ser pelo botão **Add file › Upload files**).
2. O GitHub compila sozinho: aba **Actions** › *Gerar APK*. Leva uns 5 minutos.
3. Ao terminar, abra a execução e baixe o artefato **abdome-agudo-apk** (vem um .zip com o APK dentro).

## Instalar no celular

1. Passe o `app-debug.apk` para o celular (WhatsApp para você mesmo, Drive, cabo).
2. Toque no arquivo. O Android vai pedir para **permitir instalação de fontes desconhecidas** para o app que abriu o arquivo: permita.
3. Instale. O ícone verde **Abdome Agudo** aparece na gaveta de apps.

O Play Protect pode avisar que o app é de desenvolvedor desconhecido. É esperado para APK fora da loja: toque em *Instalar mesmo assim*.

## Como mudar o conteúdo

Toda a lógica clínica (hipóteses, pesos, exames, notas) está em `app/src/main/assets/index.html`, nas listas `TYPES`, `D` e `EX` do script. Edite, compile de novo e reinstale. Para a nova versão substituir a antiga sem desinstalar, aumente `versionCode` em `app/build.gradle`.

## Aviso

Ferramenta de apoio ao raciocínio clínico, não regra de decisão validada. Os pesos são heurísticos e a pontuação ordena hipóteses, não é probabilidade.
