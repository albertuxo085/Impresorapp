# Historial de versiones

## Versión 1.1: copias, pegatinas de 50 × 50 mm e imprimir aunque algo sobresalga

- Junto al botón **Imprimir** hay un selector **Copias** (1 a 999): Imprimir envía directamente ese número de etiquetas, sin abrir ninguna ventana. Funciona con impresoras con controlador de Windows y por red (ZPL).
- **Pegatinas de 50 × 50 mm** en el Catálogo de etiquetas: 31 plantillas nuevas (residuos peligrosos, reciclaje, seguridad, inventario con QR, ubicación, muestras, contenedor, calibrado, revisado, fuera de servicio y cuarentena). El catálogo se abre directamente en esta categoría.
- **Se puede imprimir aunque algo sobresalga de la etiqueta.** La app avisa una vez («¿Imprimir igualmente?») y lo que quede fuera se recorta al borde.
- **Impresorapp Sencilla ya no muestra la DYMO** (ni en la bienvenida, ni en los formatos, ni en la ayuda): imprime solo en impresoras instaladas en Windows y en papel.
- **Impresorapp Sencilla también se actualiza sola** desde *Ayuda › Buscar actualizaciones…*, igual que la completa. Cada variante descarga su propio paquete, así que la Sencilla sigue siendo Sencilla. Desde la 1.0 Sencilla hay que instalar la 1.1 una vez a mano; a partir de ahí ya se actualiza sola.

## Versión 1.0: versión definitiva

- **Imprimir directo**: el botón Imprimir envía la etiqueta a la impresora elegida (1 copia) sin ventanas intermedias. Al lado, **Vista previa y opciones** abre la vista previa, la impresora, las copias y las preferencias (también Ctrl+Mayús+P).
- **Catálogo de etiquetas para Azor Ambiental**: 48 plantillas en 9 categorías (residuos peligrosos, reciclaje, seguridad, almacén, muestras, inventario, mantenimiento, contenedores y oficina), con buscador. Se abre desde Archivo, la barra superior y la ventana Nueva etiqueta. Los códigos LER y pictogramas son orientativos: revísalos con el responsable de medio ambiente.
- **Aviso del elemento que queda fuera**: al imprimir se indica qué elemento se sale de la etiqueta y se selecciona.
- Programa e instalador **firmados digitalmente por Azor Ambiental Holdco S.L.U.** (certificado interno), en sus dos variantes: Impresorapp e Impresorapp Sencilla.

## Nuevo en 0.26: recorte físico del diseño

Las imágenes que sobresalen se recortan al contorno de la etiqueta. El recorte de cada elemento ahora se intersecta con el de la página, en lugar de sustituirlo. La vista previa y la impresión mediante controlador usan la misma imagen final a 203 ppp, adecuada para las Toshiba de 203 ppp probadas. El controlador recibe solo el área física de la etiqueta, sin el sobrante de la imagen original. No se cambian los desplazamientos privados del controlador ni la calibración de la impresora.

Se comprueban con pruebas imágenes que sobresalen por los cuatro lados, tamaño físico y compensación del origen imprimible. La vista previa permanece cuadrada para un formato cuadrado. El envío guarda marcas de tiempo y geometría (sin el contenido del diseño) en %LOCALAPPDATA%\EtiquetaLocal\ultima-impresion.log para localizar demoras del controlador/servidor. La verificación física sigue pendiente; la entrega a Windows no confirma que la etiqueta haya salido correctamente.

Distribución sin firma Authenticode. No instala certificados ni controladores.

## Nuevo en 0.25: vista previa local y espera sin bloquear

La vista previa de etiquetas con controlador se dibuja localmente, sin crear un contexto de impresión ni consultar al servidor. Seleccionar la cola no comprueba su disponibilidad en red. La lista de impresoras se carga en segundo plano y se conserva durante la sesión.

Las preferencias del fabricante se abren en su propia ventana de Windows. Guarda y cierra esa ventana antes de enviar el trabajo. La consulta de formatos y el envío GDI se ejecutan en segundo plano, con estado visible. Se puede cancelar antes de iniciar el envío; después se utiliza la cola de Windows para detener el trabajo. No hay reintentos automáticos. La entrega a Windows no confirma la impresión física.

La vista previa muestra el diseño, no los desplazamientos privados del controlador ni la calibración del rollo. Se mantienen la comprobación del tamaño y la impresión al 100 %. La latencia del servidor al enviar puede continuar: esta versión evita repetir la consulta para generar la vista previa y mantiene la interfaz disponible.

Pruebas: renderizado local con medidas y posiciones verificadas, cancelación antes del envío, protección del trabajo ya iniciado y pruebas existentes. Pendiente: prueba física en la Toshiba compartida. No se han modificado certificados, controladores, emulación ni parámetros de la impresora.

Esta distribución 0.25 no tiene firma Authenticode. El certificado Seagull usado para confiar en el controlador Toshiba es independiente de la firma del programa.

Distribución 0.25 preparada en este entorno sin firma Authenticode: el proveedor de la clave del certificado instalado no permite firmar aquí. El script sign.ps1 sigue disponible para firmar desde el equipo/entorno que tenga acceso a esa clave. No se han exportado certificados ni claves privadas.

## Ruta de controlador incorporada en 0.24

En **Impresoras → Usar controlador de Windows / servidor** selecciona una cola instalada en este equipo, incluida una impresora compartida del servidor. La selección se guarda por usuario y aparece en el indicador de impresora. **Imprimir** abre una vista previa con las medidas del diseño al 100 %, sin escalado. En Preferencias se abre la ventana del fabricante; guarda los cambios allí antes de imprimir.

La opción usa GDI y el controlador traduce al lenguaje nativo, por ejemplo TPCL. No envía ZPL por TCP ni cambia la emulación física. Si no existe un formato coincidente, se solicita al controlador el tamaño personalizado del diseño; si devuelve otro tamaño, se impide continuar y se pide configurar el formato en Windows. Los márgenes no imprimibles del dispositivo siguen aplicándose. Instala o conecta primero la cola compartida en cada equipo; el programa no instala controladores automáticamente.

Para volver al envío directo, entra en Impresoras → Usar envío directo ZPL y selecciona una impresora compatible. Papel A4/A3 y DYMO mantienen sus rutas propias. Las conexiones USB pueden imprimirse mediante una cola instalada; el transporte USB directo sin controlador sigue pendiente.

Comprobados: conversión mm/unidades Windows, correspondencia de tamaños, rechazo de A4 para una etiqueta de 50 × 50 mm, renderizado GDI a tamaño real y persistencia de nombres UNC con Unicode. La impresión física con el servidor queda pendiente.
