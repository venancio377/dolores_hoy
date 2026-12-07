# Dolores Hoy: cinco APIs y seguridad de claves

Cliente HTTP seguro, cinco servicios de APIs públicas y un tablero, con manejo correcto de las claves.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé "Dolores Hoy", un tablero que junta cinco APIs públicas. Primero se arma un cliente HTTP seguro (`cliente_seguro.dart`) y encima cinco servicios, todos probados sin internet con `MockClient`, ya que probar contra las APIs reales sería lento, inestable y se gastaría el cupo.

La parte de seguridad es lo central: la clave de la API no se escribe en el código, entra al compilar con `--dart-define`. Eso evita que la clave quede en el repositorio, pero hay que tener claro que lo que va dentro de la app instalada no es realmente secreto; para claves que cuestan dinero se usa un servidor intermedio.

## Estructura del proyecto

```text
dolores_hoy/
  lib/
    main.dart
  lib/datos/
    cliente_seguro.dart  config_claves.dart  servicios.dart  servicios.dart  servicios.dart  servicios.dart  servicios.dart
  lib/dominio/
    excepciones.dart  modelos.dart  modelos.dart  modelos.dart  modelos.dart  modelos.dart
  lib/presentacion/
    pantalla_tablero.dart  tablero_viewmodel.dart
  test/
    ayudas.dart  cliente_seguro_test.dart  seguridad_test.dart  servicios_test.dart  servicios_test.dart  servicios_test.dart  servicios_test.dart  servicios_test.dart  tablero_viewmodel_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run --dart-define-from-file=secrets.json
# o, sin archivo: flutter run --dart-define=NASA_API_KEY=tu_clave
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

En `android/app/src/main/AndroidManifest.xml`, dentro de `<manifest>` y fuera de `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Las claves van en un archivo `secrets.json` que **no** se sube a GitHub (ya está en el `.gitignore`). El repo trae `secrets.json.example` como molde; lo copias, lo renombras a `secrets.json` y le pones tu clave de NASA:

```json
{
  "NASA_API_KEY": "tu_clave"
}
```

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Clima, tipo de cambio, festivos y Wikipedia" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 2. Cimientos seguros: el cliente HTTP

**Código:** `lib/dominio/excepciones.dart`, `lib/datos/cliente_seguro.dart`

**Pruebas:** `test/ayudas.dart`, `test/cliente_seguro_test.dart`

```bash
flutter test test/ayudas.dart
```

```bash
flutter test test/cliente_seguro_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 2 en rojo](capturas/fases/fase_02_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 2 en verde](capturas/fases/fase_02_verde.png)

### Ronda 3. API 1: Clima (Open-Meteo)

**Código:** `lib/dominio/modelos.dart`, `lib/datos/servicios.dart`

**Pruebas:** `test/servicios_test.dart`

```bash
flutter test test/servicios_test.dart
```

### Ronda 4. API 2: Tipo de cambio (Frankfurter)

**Código:** `lib/dominio/modelos.dart`, `lib/datos/servicios.dart`

**Pruebas:** `test/servicios_test.dart`

```bash
flutter test test/servicios_test.dart
```

### Ronda 5. API 3: Días festivos (Nager.Date)

**Código:** `lib/dominio/modelos.dart`, `lib/datos/servicios.dart`

**Pruebas:** `test/servicios_test.dart`

```bash
flutter test test/servicios_test.dart
```

### Ronda 6. API 4: Wikipedia y la entrada del usuario

**Código:** `lib/dominio/modelos.dart`, `lib/datos/servicios.dart`

**Pruebas:** `test/servicios_test.dart`

```bash
flutter test test/servicios_test.dart
```

### Ronda 7. API 5: NASA y el manejo seguro de claves

**Código:** `lib/datos/config_claves.dart`, `lib/dominio/modelos.dart`, `lib/datos/servicios.dart`

**Pruebas:** `test/seguridad_test.dart`, `test/servicios_test.dart`

```bash
flutter test test/seguridad_test.dart
```

```bash
flutter test test/servicios_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 7 en rojo](capturas/fases/fase_07_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 7 en verde](capturas/fases/fase_07_verde.png)

### Ronda 8. El tablero: 5 APIs, cero dependencias entre ellas

**Código:** `lib/presentacion/tablero_viewmodel.dart`

**Pruebas:** `test/tablero_viewmodel_test.dart`

```bash
flutter test test/tablero_viewmodel_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 8 en rojo](capturas/fases/fase_08_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 8 en verde](capturas/fases/fase_08_verde.png)

### Ronda 9. La pantalla y la prueba final

**Código:** `lib/presentacion/pantalla_tablero.dart`, `lib/main.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

![Todas las pruebas en verde, corridas con --concurrency=1](capturas/fases/fase_final_verde.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
