name: Build Android APK

on: push: branches: - main workflow_dispatch:

jobs: build-apk: runs-on: ubuntu-latest

```
steps:
  - name: Checkout do repositório
    uses: actions/checkout@v4

  - name: Configurar Node.js
    uses: actions/setup-node@v4
    with:
      node-version: 20

  - name: Configurar Java (JDK 17)
    uses: actions/setup-java@v4
    with:
      distribution: temurin
      java-version: 17

  - name: Instalar dependências do Capacitor
    run: npm install

  - name: Preparar pasta www com os arquivos do app
    run: |
      rm -rf www
      mkdir -p www
      cp index.html www/
      [ -f manifest.json ] && cp manifest.json www/ || true
      [ -f sw.js ] && cp sw.js www/ || true
      [ -f icon-192.png ] && cp icon-192.png www/ || true
      [ -f icon-512.png ] && cp icon-512.png www/ || true
      [ -f icon.svg ] && cp icon.svg www/ || true
      if [ -d dados ]; then
        cp -r dados www/dados
        echo "Pasta dados/ copiada com sucesso."
      else
        echo "Aviso: pasta dados/ não encontrada; o app usará as fontes online."
      fi

  - name: Adicionar plataforma Android e sincronizar
    run: |
      if [ ! -d android ]; then
        npx cap add android
      fi
      npx cap sync android

  - name: Compilar APK de Debug
    run: |
      cd android
      chmod +x gradlew
      ./gradlew assembleDebug

  - name: Disponibilizar APK para download
    uses: actions/upload-artifact@v4
    with:
      name: Biblia-Sagrada-e-Harpa-Crista-APK
      path: android/app/build/outputs/apk/debug/app-debug.apk
      retention-days: 30
```