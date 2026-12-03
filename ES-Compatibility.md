[🌐 Idiomas](Home) · [🇪🇸 Inicio](ES-Home) · [🇬🇧 English](EN-Compatibility) · [🇫🇷 Français](FR-Compatibility)

# Better Control — Compatibilidad y solución de problemas

*Conservar el espíritu de Los Sims 4 mientras ampliamos sus posibilidades.*

Better Control está diseñado para funcionar, siempre que sea posible, con los sistemas originales de EA/Maxis.

Sin embargo, ningún mod de script puede garantizar su compatibilidad con todas las actualizaciones del juego, expansiones o modificaciones de terceros.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Compatibilidad con el juego

Consulta siempre la información de compatibilidad que acompaña a tu versión de Better Control.

Después de una actualización importante del juego:

1. Haz una copia de seguridad de tus partidas y archivos de configuración.
2. Comprueba si Better Control ha sido declarado compatible.
3. Comprueba si tus módulos opcionales necesitan actualizarse.
4. Verifica que el contenido personalizado y los mods de script sigan activados.
5. Prueba el mod en una partida de prueba independiente antes de volver a una unidad doméstica importante.

Las expansiones pueden ofrecer posibilidades de juego adicionales, pero Better Control no desbloquea contenido que no poseas.

## Compatibilidad con otros mods

Better Control modifica determinados aspectos de la selección de Sims, la autonomía, los permisos de visita y los comportamientos opcionales.

Los mods que afectan a los mismos sistemas pueden interactuar con Better Control.

| Categoría de mods | Interacción potencial |
| --- | --- |
| Selección y control de Sims | Gestión simultánea de los Sims seleccionables. |
| Gestión de unidades domésticas | Diferencias en la gestión de la pertenencia o la selección. |
| Modificaciones de autonomía | Ajustes de autonomía o prioridades de interacción en conflicto. |
| Permisos de visita y puertas | Reglas de acceso residencial contradictorias. |
| Modificaciones de población de PNJ | Límites de población o reglas de aparición en conflicto. |
| Modificaciones de transeúntes | Posibles conflictos con Passersby. |
| Modificaciones de baile | Modificadores o prioridades de baile en conflicto. |
| Integraciones de WickedWhims | Cambios simultáneos en los ajustes originales de WickedWhims. |

Estas son categorías de conflictos potenciales, no una lista de mods cuya incompatibilidad haya sido confirmada.

## Control Any Sim y Control Any Sim — Reborn

Better Control y Control Any Sim ofrecen funciones de juego relacionadas.

Recomiendo utilizar Better Control o Control Any Sim / Control Any Sim — Reborn, en lugar de instalarlos juntos.

Elimina el mod de control anterior siguiendo sus propias instrucciones de desinstalación antes de cambiar.

## Módulos opcionales

Cada módulo opcional tiene sus propios requisitos y limitaciones.

- [Comportamiento de baile](ES-Dance)
- [Comportamiento de transeúntes](ES-Passersby)
- [Integración de WickedWhims](ES-WickedWhims)

No combines la extensión independiente de Passersby con una versión antigua de Better Control que ya incluya el sistema Passersby integrado.

Utiliza archivos de módulos compatibles con la versión elegida.

## Limitaciones de jugabilidad conocidas

Un Sim externo controlado temporalmente sigue perteneciendo a su unidad doméstica original.

Por lo tanto, algunas interacciones originales pueden seguir dependiendo de la pertenencia real a la unidad doméstica.

Las posibles limitaciones incluyen:

- Determinadas interacciones de cocina, fabricación o uso de objetos.
- Restricciones de acceso residencial.
- Situaciones especiales y responsabilidades de los PNJ.
- Viajes y cambios de zona.
- Elementos de interfaz que dependen de la pertenencia original a la unidad doméstica.

Better Control incluye ajustes específicos para determinadas interacciones, pero no pretende sustituir todos los sistemas del juego relacionados con las unidades domésticas.

La autonomía completa también está sujeta a las comprobaciones de interacción y restricciones de jugabilidad de EA.

✛ [Comprender el control y la autonomía de los Sims](ES-Core)

## Problemas de instalación

| Problema | Comprobación o solución |
| --- | --- |
| No aparecen las interacciones de Better Control | Comprueba los dos archivos principales y activa los mods de script. |
| El mod aparece en la lista, pero no funciona | Comprueba la profundidad de las carpetas, los duplicados y la compatibilidad con el juego. |
| No aparece un menú opcional | Comprueba los archivos necesarios y el objeto seleccionado. |
| Los nombres de las interacciones están vacíos | Comprueba el paquete correspondiente y sus recursos de traducción. |
| Algunas interacciones aparecen en inglés | La cobertura de las traducciones puede variar según el módulo y la versión. |
| Aparecen problemas tras una actualización | Comprueba si hay archivos obsoletos o módulos incompatibles. |

✛ [Guía de instalación completa](ES-Installation)

## Aislar un conflicto entre mods

Utiliza una partida de prueba independiente siempre que sea posible.

1. Haz una copia de seguridad de tus partidas, carpeta Mods y archivos de configuración.
2. Cierra el juego.
3. Mueve temporalmente los demás mods a una carpeta situada fuera de Mods.
4. Conserva los dos archivos principales de Better Control.
5. Elimina localthumbcache.package de la carpeta de usuario del juego.
6. Inicia el juego y reproduce el problema.
7. Prueba individualmente los módulos opcionales de Better Control.
8. Restaura progresivamente los demás mods y repite las pruebas.

Para colecciones grandes de mods, el método de prueba 50/50 puede facilitar la identificación de archivos en conflicto.

No sobrescribas una partida importante mientras realizas pruebas sin determinados contenidos personalizados o mods de jugabilidad.

## Archivos de configuración

Better Control puede generar los siguientes archivos:

| Archivo | Función |
| --- | --- |
| better_control_settings.json | Guarda las preferencias del mod. |
| better_control_pnj_foyer.json | Guarda los estados autónomos de los Sims de la unidad doméstica. |
| better_control.log | Información de diagnóstico cuando el registro está activado. |

Estos archivos son independientes de las partidas guardadas originales del juego.

Conserva copias de seguridad de los archivos JSON si deseas mantener tus preferencias de Better Control y los estados autónomos de tus Sims.

No los elimines durante una limpieza habitual de la caché.

## Versiones Debug y registros de diagnóstico

Algunas publicaciones pueden proporcionar una versión Debug con información adicional de diagnóstico.

Cuando el registro esté activado, busca:

`better_control.log`

El registro normalmente se encuentra en la carpeta Mods o en la ubicación correspondiente al mod.

La disponibilidad y el nivel de detalle de los registros dependen de la versión instalada y de su configuración de registro.

No instales simultáneamente versiones estándar y Debug del mod principal.

Consulta las instrucciones de publicación si se solicita una versión Debug para solucionar un problema.

## Informar de un error

Un informe de error útil debe incluir:

- La versión exacta del juego.
- La versión de Better Control.
- Los módulos de Better Control instalados y sus versiones.
- La versión de WickedWhims, si corresponde.
- El sistema operativo.
- Una descripción del problema.
- Los pasos necesarios para reproducirlo.
- El resultado esperado y el resultado obtenido.
- Si el problema persiste sin los demás mods.
- Las líneas pertinentes de better_control.log, si están disponibles.
- Un archivo nuevo lastException.txt generado durante la sesión afectada, si está disponible.

Las capturas de pantalla también pueden ayudar a identificar problemas de interfaz.

Elimina la información personal de los archivos de diagnóstico antes de compartirlos públicamente.

## Dónde informar de un problema

✛ [Better Control en Patreon](https://www.patreon.com/Apocrate/posts/better-control-156465489)

✛ [Better Control en CurseForge](https://www.curseforge.com/sims4/mods/better-control)

Los comentarios de la comunidad ayudan a mejorar Better Control y a identificar problemas que no aparecen en todos los entornos de juego.

¡Gracias por dedicar tiempo a informar de problemas reproducibles!

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Más libertad. Más inmersión. Tu mundo, a tu manera.*
