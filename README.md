# Mis Gastos

Aplicación personal para registrar gastos e ingresos, controlar tu presupuesto mensual y visualizar en qué se va tu dinero — **100% local, sin servidor y sin dependencias externas**.

Toda la aplicación vive en un único archivo [`index.html`](./index.html). Tus datos se guardan exclusivamente en el navegador de tu dispositivo (`localStorage`) y puedes exportarlos o restaurarlos en cualquier momento con un archivo `.json` o exportarlos a Excel (`.csv`).

## Cómo abrirla sin necesidad de un servidor

### Opción 1: Abrir directamente desde tu computadora (doble clic)
1. Descarga el archivo `index.html` (o descarga el repositorio como ZIP desde **Code → Download ZIP**).
2. Haz **doble clic en `index.html`**.
3. Se abrirá directamente en tu navegador (Chrome, Edge, Safari, Firefox) usando `file://`, incluso **sin conexión a internet**.

> **Consejo:** Guárdala en los marcadores de tu navegador para abrirla en un segundo cada día.

### Opción 2: Usar GitHub Pages (gratis, sin servidor que administrar y lista para el teléfono)
GitHub sirve archivos estáticos directamente desde este repositorio en:
`https://lpirelapaz.github.io/mis-gastos/`

- Funciona en computadora y teléfono sin instalar nada ni correr ningún servidor.
- **Instalar como app en el teléfono (PWA):** abre el enlace en Safari (iPhone → Compartir → *Agregar a pantalla de inicio*) o Chrome (Android → Menú → *Instalar aplicación*). Quedará con su propio ícono y funcionará incluso sin internet gracias al Service Worker incluido.
- **Privacidad:** Aunque el código sea público para usar GitHub Pages gratis, **ningún gasto tuyo se sube a GitHub**; todo se guarda solo en tu navegador.

### Opción 3: Carpeta sincronizada personal (Google Drive, iCloud, OneDrive o USB)
Como es un solo archivo `index.html`, puedes copiarlo a cualquier carpeta sincronizada o memoria USB y abrirlo localmente desde tu computadora. Para mover tu historial de gastos entre dispositivos, usa **Ajustes y respaldo → Exportar respaldo (.json)** e **Importar respaldo (.json)**.

## Funciones incluidas

- **Tasas BCV y USDT Binance en tiempo real:** consulta automática (sin API key ni servidor propio) con cálculo de **brecha cambiaria**, caché local para uso sin conexión y edición manual opcional.
- **Conversor rápido y entrada en Bs. o USD:** convierte al instante entre `$` y `Bs.` usando tasa BCV o USDT Binance, o escribe directamente un gasto en bolívares (`Bs · BCV` / `Bs · USDT`) para guardarlo convertido en dólares con su referencia histórica.
- **Registro rápido de gastos e ingresos** con botones de suma rápida (`+5`, `+10`, `+20`, `+50`, `+100`) y atajo de teclado `N`.
- **Presupuesto mensual** con barra de progreso, cálculo de disponible diario y alertas visuales al superar el 80% y 100%.
- **Gráficos integrados:** distribución por categoría (dona interactiva que filtra al hacer clic) y ritmo de gasto diario del mes.
- **Búsqueda, filtros y edición:** filtra por texto, tipo o categoría, edita cualquier registro y deshaz eliminaciones accidentales.
- **Categorías personalizadas y selector de moneda** (`$`, `Bs.`, `€`, `COP $`, `MX$`, `S/`, `ARS $`).
- **Modo claro y modo oscuro.**
- **Respaldo total sin servidor:** exportar/importar copias completas en `.json` y exportar historial a Excel (`.csv`).
