# Operación Colditz V5

Proyecto Android (WebView local) con juego HTML/CSS/JavaScript autónomo y sin conexión. La V5 amplía el prototipo V4 con inventario individual, búsqueda de suministros, requisitos de fuga, cartas de oportunidad, patrullas y una IA táctica mejorada.

## Compilar desde GitHub en el móvil
1. Descarga y descomprime este ZIP.
2. Sube a tu repositorio los contenidos conservando `.github/workflows/` y `OperacionColditz/` en la raíz.
3. En GitHub abre **Actions** y ejecuta **Compilar APK de Operación Colditz V5** (o espera a que termine el flujo tras subir cambios).
4. Abre la ejecución más reciente y comprueba que aparece en verde **Success**.
5. En **Artifacts**, descarga `OperacionColditz-V5-APK`.
6. Descomprime el ZIP e instala `app-debug.apk`.

## Novedades V5
- Tablero táctico original de 15 × 11 con patios, pabellones, corredor central, puertas exteriores, puntos de suministro y túneles.
- Dados de dos d6, puntos de acción, selección táctil y movimiento por rutas alcanzables.
- Inventario individual: cuerda, disfraz, documentos, herramientas y llave.
- Búsqueda de suministros y dos combinaciones de equipo para poder escapar.
- Cartas de oportunidad con efectos positivos y negativos.
- Alerta, ocultación, detección, capturas y túneles.
- IA para el bando no seleccionado: los guardias persiguen a los prisioneros y los prisioneros buscan equipo y salidas.
- Modo contra la máquina o dos jugadores en el mismo dispositivo.
- Guardado local de partidas y funcionamiento sin conexión.

## Requisitos
JDK 17, Android SDK Platform 35, Build Tools 35.0.0 y Gradle 8.9.

**Nota:** el plano es un diseño táctico original inspirado en una fortaleza-prisión; no es una reproducción exacta del tablero comercial original ni incluye sus ilustraciones o componentes protegidos. La compilación de la APK se realiza en GitHub Actions; este paquete contiene el proyecto fuente.
