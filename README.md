# Gestor de Horarios — Pizza Hut (Android 9+ APK)

Aplicación Android nativa (WebView offline, compatible desde **Android 9.0 Pie / API 28** en adelante) para generar, rotar y reajustar los horarios del personal de Pizza Hut.

## Funciones principales
- **Variantes aleatorias en tiempo real**: cada clic en *Generar Horario Automático* crea una nueva variante válida distinta, resalta los cambios y permite volver con *Variante Anterior*.
- **Rotación de fines de semana**: el botón *Siguiente Semana* rota automáticamente los días libres de fin de semana.
- **Restricciones por persona**: matriz de clases (Mañana / Tarde / Noche), hora mínima de inicio (ej. `17:30`) y permisos anticipados.
- **Pedidos y cierres**: cubre Martes (~11:00 AM) y Viernes (~09:00 AM), cierres L–J y cierres reforzados V–D / Días Especiales.
- **Gestión de personal**: agrega personal nuevo o apoyo externo de otro Pizza Hut y elimina personal en caso de renuncia.
- **Reajuste de urgencia**: congela los días ya trabajados y recalcula desde el día del imprevisto mostrando un resumen de cambios.
- **Exportación CSV e Impresión/PDF nativos en Android 9+** y guardado automático offline.

## Compilación automática en GitHub Actions
Al hacer `push` a `main`, GitHub Actions ejecuta `.github/workflows/build-apk.yml` y genera el artefacto descargable `PizzaHut-Horarios-Android9-APK` con el archivo `PizzaHut-Horarios-Android9+.apk`.
