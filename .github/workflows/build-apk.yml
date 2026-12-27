name: Compilar APK Nativo (Barbearia Sousa)

on:
  push:
    branches:
      - main
      - master
  workflow_dispatch:

jobs:
  build-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Baixar código do repositório
        uses: actions/checkout@v4

      - name: Descompactar projeto ZIP
        run: |
          ZIP_FILE=$(find . -maxdepth 1 -name "*.zip" | head -n 1)
          if [ -z "$ZIP_FILE" ]; then
            echo "Nenhum arquivo ZIP encontrado na raiz do repositório!"
            exit 1
          fi
          echo "Descompactando: $ZIP_FILE"
          unzip -o "$ZIP_FILE" -d projeto

      - name: Configurar Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Configurar Java 17 (Temurin)
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Instalar dependências (Capacitor)
        working-directory: projeto
        run: npm install

      - name: Preparar projeto Android
        working-directory: projeto
        run: |
          npx cap add android
          npx cap sync android

      - name: Corrigir assinatura e injetar recursos nativos
        working-directory: projeto
        run: |
          node << 'EOF'
          const fs = require('fs');
          const p = 'scripts/inject-android-native.mjs';
          let s = fs.readFileSync(p, 'utf8');
          const a = "    gradle = gradle.replace('    buildTypes {', signingBlock);";
          const b = "    gradle = gradle.replace(\n      /release\\s*\\{/,\n      `release {\\n            signingConfig signingConfigs.release`\n    );";
          if (!s.includes(a + '\n' + b)) {
            console.error('Trecho esperado não encontrado em inject-android-native.mjs');
            process.exit(1);
          }
          s = s.replace(a + '\n' + b, b + '\n' + a);
          fs.writeFileSync(p, s, 'utf8');
          EOF
          node scripts/inject-android-native.mjs

      - name: Compilar APK Release Assinado
        working-directory: projeto/android
        run: |
          chmod +x gradlew
          ./gradlew assembleRelease --no-daemon

      - name: Preparar arquivo APK final
        run: |
          mkdir -p dist-apk
          cp projeto/android/app/build/outputs/apk/release/app-release.apk dist-apk/Barbearia-Sousa-v1.0.apk

      - name: Publicar APK para Download (Artifact)
        uses: actions/upload-artifact@v4
        with:
          name: Barbearia-Sousa-APK
          path: dist-apk/Barbearia-Sousa-v1.0.apk
          retention-days: 30
