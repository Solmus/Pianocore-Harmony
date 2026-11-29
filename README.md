==========================================================
 PIANOCORE HARMONY — PACOTE DE INSTALACAO v1.0.0
==========================================================

Este pacote contem o aplicativo completo (o mesmo HTML do estudo
interativo de harmonia) pronto para Linux e Android.

NOVIDADE: o seletor "1. Tom (Tonalidade)" agora segue o ciclo das
quintas de C a C# (C G D A E B F# C#) e o ciclo das quartas de F
a Cb (F Bb Eb Ab Db Gb Cb). As 15 tonalidades continuam iguais,
apenas a ordem mudou; a transposicao de acordes permanece a mesma.

Tambem nesta versao: a janela nao exibe mais a barra de menu nativa
(File/Edit/etc.) nem a barra de rolagem vertical. O icone usado e o
novo arquivo build/icon.png (512px, na raiz do instalador), copiado para
a interface, os atalhos e todos os instaladores.
As funcoes de salvar PNG e ZIP foram removidas; continuam disponiveis
MIDI, MusicXML e JSON.

----------------------------------------------------------
 1) LINUX — INSTALAR EM UM CLIQUE (RECOMENDADO)
----------------------------------------------------------
Dê um clique duplo em:  INSTALAR.desktop  (ou em instalar.sh)
Se o sistema nao abrir, abra um terminal na pasta e execute:

    chmod +x instalar.sh
    ./instalar.sh

Se o gerenciador de arquivos pedir, marque o atalho como
"Permitir inicializacao" / "Trust and Launch".

Opcoes do menu:
  1 -> instala o .deb (pede senha de administrador)
  2 -> instala so para seu usuario (AppImage, sem senha)
  3 -> apenas roda sem instalar
  4 -> instala o Flatpak (bundle pronto, sem senha)
  5 -> instala o APK no celular com adb (ou envie o APK ao celular)

Depois de instalar, procure "Pianocore Harmony" no menu de
aplicativos. Tambem pode rodar pelo terminal: pianocore-harmony

----------------------------------------------------------
 2) LINUX — RODAR SEM INSTALAR
----------------------------------------------------------
Clique duplo em:  RODAR.desktop  (ou em rodar.sh)
Ou no terminal:

    ./rodar.sh

----------------------------------------------------------
 3) ANDROID 12 A 16 (APK)
----------------------------------------------------------
O arquivo pronto esta em:  dist/Pianocore-Harmony.apk
Envie para o celular, toque no arquivo e permita instalar
fontes desconhecidas quando o sistema pedir.
minSdkVersion = 31 (Android 12), targetSdkVersion = 36 (Android 16).

Para recompilar o APK (precisa de Node.js, JDK 21 e Android SDK):

    cd android
    ./build-apk.sh

----------------------------------------------------------
 4) FLATPAK
----------------------------------------------------------
O arquivo pronto esta em:  dist/Pianocore-Harmony.flatpak
Instale com duplo clique ou no terminal:

    flatpak install --user -y dist/Pianocore-Harmony.flatpak

Usa o runtime Freedesktop e o Electron BaseApp 25.08 (versao
suportada pelo Flathub).

O arquivo com.solmus.PianocoreHarmony.json e o manifesto usado
para compilar. Para recompilar do zero (precisa de flatpak-builder):

    ./scripts/build-flatpak.sh

O script instala o builder, baixa o runtime Electron e instala
o aplicativo no seu usuario, sem precisar de sudo.

----------------------------------------------------------
 5) RECRIAR O ZIP DE DISTRIBUICAO
----------------------------------------------------------
Dentro da pasta do instalador:

    ./scripts/gerar-zip.sh

Gera: Pianocore-Harmony-v1.0.0.zip na pasta com o instalador.

----------------------------------------------------------
 6) CONTEUDO DA PASTA
----------------------------------------------------------
  build/icon.png  icone novo (512px) usado em todas as copias
  icon.png        copia do icone novo na raiz
  app/            codigo Electron (index.html, main.js)
  app/build/      copia do icone novo (janela e favicon)
  dist/           instaladores (.deb, .AppImage, .apk, .flatpak, icone)
  scripts/        utilitarios (Flatpak e gerador do ZIP)
  android/        projeto Capacitor para gerar o APK
  instalar.sh     instalador com menu
  rodar.sh        executa sem instalar
  LEIA-ME.txt     estas instrucoes

----------------------------------------------------------
 Solmus — Pianocore Harmony v1.0.0
==========================================================
