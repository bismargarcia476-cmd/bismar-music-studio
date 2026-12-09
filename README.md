
name: Crear APK Android

on:
  workflow_dispatch:
  push:
    paths:
      - '**.zip'
      - '.github/workflows/main.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Descargar repositorio
        uses: actions/checkout@v4

      - name: Preparar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Preparar Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extraer proyecto
        run: |
          ZIP_FILE=$(find . -maxdepth 1 -type f -iname '*.zip' | head -n 1)
          if [ -z "$ZIP_FILE" ]; then
            echo "No se encontró el archivo ZIP"
            exit 1
          fi
          mkdir proyecto
          unzip -q "$ZIP_FILE" -d proyecto

      - name: Corregir version de Java
        run: |
          BUILD_FILE=$(find proyecto -path '*/app/build.gradle.kts' -print -quit)
          if [ -z "$BUILD_FILE" ]; then
            echo "No se encontró app/build.gradle.kts"
            exit 1
          fi
          sed -i '/android[[:space:]]*{/a\
              compileOptions {\
                  sourceCompatibility = JavaVersion.VERSION_17\
                  targetCompatibility = JavaVersion.VERSION_17\
              }' "$BUILD_FILE"

      - name: Compilar APK
        run: |
          SETTINGS=$(find proyecto -name settings.gradle.kts -print -quit)
          cd "$(dirname "$SETTINGS")"
          gradle assembleDebug

      - name: Guardar APK
        uses: actions/upload-artifact@v4
        with:
          name: Bismar-Music-Studio-APK
          path: proyecto/**/app/build/outputs/apk/debug/*.apk
