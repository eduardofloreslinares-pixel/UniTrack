# UniTrack 2.0 para iOS

Proyecto nativo para Xcode 26 y iOS 26. Conserva el ícono, el identificador com.eduardoflores.unitrack, el archivo UniTrack.json, la sincronización de Mi Central y la compatibilidad con iPhone y iPad. No incluye datos de usuario ni cursos ficticios. Los datos se conservan al actualizar la instalación existente con la misma identidad de firma y contenedor. Antes de cambiar de firma o desinstalar, exporta un respaldo en Ajustes.

## Compilar y exportar desde GitHub

[Descargar el proyecto SwiftUI](UniTrack-iOS.zip). GitHub Actions verifica los cálculos, el calendario y la compatibilidad de respaldos, y compila un IPA sin firmar. Está disponible como artefacto **UniTrack-iOS** en [Actions](../../actions). También puedes ejecutar el flujo manualmente desde allí.

Para actualizar sin perder tus datos, conserva la instalación anterior y vuelve a firmar con el mismo equipo y el mismo identificador.

## Recorrido

- **Cursos**. La tarjeta azul muestra el promedio de los cursos con nota calculable y el avance del ciclo. Al tocarla se abre el resumen. Busca por código, nombre o docente. Los filtros permiten separar cursos aprobando, desaprobando y sin promedio. Los aros representan la nota sobre 20. El texto Asegurado usa las notas obtenidas y trata las pendientes como cero.
- **Calendario**. Cambia de mes con las flechas. Los puntos distinguen las evaluaciones calificadas de las pendientes. Toca un día para filtrar la lista y vuelve a tocarlo para quitar la selección. Sin selección, la lista abarca todas las fechas futuras y las evaluaciones continuas. El título del mes pliega la cuadrícula.
- **Simular**. La meta es la menor nota común, en pasos de 0,01, que bastaría en todas las entradas pendientes con peso. Parte de las notas reales y la mínima configurada. Usa la misma función de promedio, los mismos descartes y el truncado original. Toca Probar para aplicar la meta temporalmente. Puedes deshacer el cambio o editar cada nota. La simulación solo vive en memoria.
- **Histórico**. Consulta el avance en créditos y entra al mapa de carrera. Los cursos archivados siguen siendo de solo lectura.
- **Ajustes**. Gestiona ciclos, mínima, respaldos y conexión con Mi Central.

## Diseño y movimiento

El movimiento se implementó en SwiftUI con figuras vectoriales, SF Symbols, Liquid Glass y respuestas hápticas. La sección #Preview en Studio.swift permite inspeccionar la portada, las notas y el simulador en Xcode. Reducir movimiento limita los desplazamientos, los resortes y las serpentinas.

| Referencias de diseño | Aplicación en UniTrack |
| --- | --- |
| [React Bits](https://reactbits.dev) y [Motion Primitives](https://motion-primitives.com) | Transiciones numéricas y crecimiento de los aros de notas |
| [Aceternity UI](https://ui.aceternity.com) y [Libraries.dev](https://libraries.dev) | Luces radiales, órbitas y profundidad de la tarjeta del ciclo |
| [Cult UI](https://cult-ui.com) y [Animate UI](https://animate-ui.com) | Botones con relieve e indicadores de notas registradas |
| [Emil Kowalski](https://github.com/emilkowalski/skills) | Pulsaciones breves, transiciones interrumpibles y movimiento reducido |

Los enlaces abreviados se interpretaron como referencias. Se revisaron [affectUI](https://github.com/flohoeller/affectui), [Motion](https://github.com/motiondivision/motion), [Anime.js](https://github.com/juliangarnier/anime), [Remotion](https://github.com/remotion-dev/skills), [Lottie iOS](https://github.com/airbnb/lottie-ios), [Manim](https://github.com/ManimCommunity/manim), [Motion Canvas](https://github.com/motion-canvas/motion-canvas), [Konva](https://github.com/konvajs/konva), [Two.js](https://github.com/jonobr1/two.js), [gifenc](https://github.com/mattdesl/gifenc), [Shifty](https://github.com/jeremyckahn/shifty), [Lume](https://github.com/lume/lume), [TweenJS](https://github.com/CreateJS/TweenJS) y [Ola](https://github.com/franciscop/ola). Se tomaron ideas de secuenciación por capas e interpolación. No se añadieron motores externos ni archivos de animación.

## Verificación

Ejecuta `bash Checks/run.sh` con Swift instalado. Comprueba promedios, descartes, notas mínimas, calendario y compatibilidad de datos. GitHub Actions ejecuta estas pruebas antes de compilar. La validación visual y de la sincronización requiere un simulador o dispositivo con acceso al servicio configurado.

## Mapa de carrera

En **Histórico**, el botón del mapa (arriba a la derecha) abre el **Mapa de carrera**: todos los cursos de la carrera en bloques Liquid Glass, agrupados por ciclo. Agrega cada curso con su nombre, sus créditos y su ciclo. Un curso de 5 o más créditos ocupa una fila entera; los demás se reparten la fila en proporción a sus créditos (por ejemplo 4 + 3) en un mosaico compacto sin huecos. Toca un bloque para marcarlo como aprobado: su Liquid Glass se vuelve verde, caen serpentinas y aparece "¡Felicitaciones!"; tócalo de nuevo para desmarcarlo. Mantén presionado un bloque para editarlo o eliminarlo. Los cursos del mapa se guardan junto con el resto de tus datos y se sincronizan con Mi Central.

## Traer tus datos de Android

Exporta el respaldo JSON desde UniTrack en Android. Guárdalo en Archivos en el iPhone y elígelo en **Ajustes → Importar JSON** dentro de UniTrack. La app confirma antes de reemplazar sus datos locales. El proyecto abre vacío y el ZIP se puede compartir sin incluir tus datos académicos.

## Abrir en Xcode

Abre `UniTrack.xcodeproj` con Xcode 26 o posterior. Para instalar desde Xcode, selecciona tu equipo en **Signing & Capabilities**. El identificador inicial es `com.eduardoflores.unitrack`.

## Vincular con Mi Central

Primero ejecuta `supabase/005_unitrack.sql` en el proyecto de Mi Central y despliega el portal actualizado. En el iPhone, abre **Ajustes → Mi Central** y vincula tu cuenta administradora con la URL, clave publicable y código TOTP del mismo proyecto. La sincronización usa los cursos y notas del iPhone en el primer envío si la copia remota todavía está vacía. Con la app abierta, los cambios remotos llegan por Realtime y los cambios hechos sin internet se envían al recuperar conexión. Si llegan cambios incompatibles sobre el mismo dato, la app conserva el respaldo local y te deja elegir qué copia usar.

El ciclo se archiva solo al pulsar **Cerrar ciclo** en Ajustes o en el portal. Pasada la fecha de fin de Lima, la tarjeta muestra **Esperando notas…** o **Listo para cerrar** según las notas obtenidas de los cursos activos.
