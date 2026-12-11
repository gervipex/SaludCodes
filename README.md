# SIGCS — Sistema Integral de Gestión de Códigos en Salud

Menú lateral vertical: **Consulta · Homologación · Tablero · Prestadores** y, tras un separador, **Configuración: Cargar archivos · Datos y respaldo · Usuario · Parámetros**.

**Acceso:** al abrir por primera vez se crea el administrador (usuario y contraseña). Desde Usuario → *Usuarios y accesos* se crean usuarios de solo vista con secciones y tipos de código permitidos. Las contraseñas se guardan cifradas (PBKDF2-SHA256).

---

# SaludCodes · Matriz HAM

Aplicación web de una sola página para **buscar, cruzar y homologar códigos de salud** (CUPS, CUMS, SUBCODIGO, INSUMO, PAQUETES y APOYO LOGISTICO) a partir de archivos Excel.

No necesita servidor ni instalación: todo corre en el navegador. Los datos se guardan en el propio navegador (IndexedDB) y no se envían a ningún servicio externo.

## Qué hace

- **Buscar:** dos campos a la vez (código y descripción), filtros por tipo, edición y eliminación de registros, cambio de tipo en bloque y resultados de 10 en 10.
- **Cargar y actualizar:** carga masiva desde la carpeta de prestadores. Lee los anexos `17. ANEX_<NIT>_<RAZÓN SOCIAL>` y toma solo `TIPO`, `CODIGO_HAM` y `DESCRIPCION_HAM`. Evita repetidos y avisa cuando un mismo código llega con descripciones distintas.
- **Cruzar archivos:** compara un archivo con descripciones contra la matriz o contra otros archivos repositorio. Reconoce títulos combinados, compara código y descripción, y detecta diferencias de concentración, medida, lado, contraste, edad, talla, calibre y forma farmacéutica. Un mismo código nunca se asigna a líneas con medida distinta sin avisar.
- **Revisión:** niveles de confianza, revisión paso a paso, opciones alternativas en un panel lateral y descarga de todo o solo de lo confirmado.
- **Mi matriz:** resumen por tipo, copia de seguridad y restauración en Excel, limpieza de duplicados.
- **Personalización:** color, tema claro u oscuro, densidad, tamaño de letra, esquinas, tipografía, logo y nombre de la organización.

## Tipos válidos

`CUPS`, `CUMS`, `SUBCODIGO`, `INSUMO`, `PAQUETES`, `APOYO LOGISTICO`.

## Cómo usarla

1. Abre `index.html` en Chrome o Edge (o publícala con GitHub Pages, ver abajo).
2. En **Cargar y actualizar**, elige la carpeta *prestadores*.
3. Usa **Buscar** y **Cruzar archivos**.

## Publicar con GitHub Pages

1. En el repositorio: **Settings → Pages**.
2. En *Build and deployment*, elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. Guarda. En unos minutos quedará disponible en `https://<tu-usuario>.github.io/SaludCodes/`.

## Qué cambia fuera de Claude

La página nació como un artefacto de Claude. Funciona por sí sola, con estas diferencias:

| Función | En Claude | Alojada en GitHub Pages / local |
| --- | --- | --- |
| Buscar, cruzar, revisar, editar | Sí | Sí |
| Datos guardados en el navegador | Sí | Sí |
| Descargas en Excel | Sí | Sí |
| Sincronización entre dispositivos (nube) | Sí | No |
| Revisión de pendientes con IA | Sí | No |

## Dependencias

- [SheetJS](https://sheetjs.com/) 0.18.5 para leer y escribir Excel, cargada desde cdnjs.
- Tipografía *Public Sans* desde Google Fonts (con alternativa del sistema si no carga).

## Privacidad

Los archivos se leen en el navegador. Nada se sube a servidores. No guardes en el repositorio archivos con datos reales de pacientes o contratos.

## Usuarios en cualquier equipo
La lista de usuarios (con contraseñas cifradas) vive en `usuarios.json` en la raíz del repositorio. La app lo lee al abrir el login, así que cualquier equipo puede iniciar sesión. Para agregar usuarios nuevos: en la app, **Usuario → Exportar usuarios**, y sube el archivo `usuarios.json` descargado al repositorio (Add file → Upload files), reemplazando el anterior.

## Datos visibles en cualquier equipo
La matriz cargada se publica en `datos.json`. La app lo lee al abrir (después del inicio de sesión), así los usuarios de solo vista ven la información sin cargar nada. Para actualizarlo: en la app, **Datos y respaldo → Exportar para GitHub**, y sube el `datos.json` descargado al repositorio reemplazando el anterior.
