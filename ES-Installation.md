[🌐 Idiomas](Home) · [🇪🇸 Inicio](ES-Home) · [🇬🇧 English](EN-Installation) · [🇫🇷 Français](FR-Installation)

# Better Control — Guía de instalación

*Elige tus funciones. Juega a tu manera.*

Better Control es un mod de jugabilidad modular para Los Sims 4. Sus funciones principales funcionan independientemente de los módulos de comportamiento opcionales.

No necesitas instalar todos los módulos para disfrutar de Better Control.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Requisitos

- Los Sims 4.
- Una versión de Better Control compatible con tu versión del juego.
- Contenido personalizado y mods de script activados.
- WickedWhims, únicamente si deseas utilizar su integración opcional.

Consulta siempre los requisitos y la información de compatibilidad de cada versión.

## Descargas oficiales

✛ [Better Control en Patreon](https://www.patreon.com/Apocrate/posts/better-control-156465489)

✛ [Better Control en CurseForge](https://www.curseforge.com/sims4/mods/better-control)

La disponibilidad y los requisitos de compatibilidad pueden variar entre las versiones públicas, los módulos de acceso anticipado y las versiones especiales.

## Instalar el mod principal

El mod principal consta de dos archivos obligatorios:

```text
BetterControl.package
BetterControl.ts4script
```

1. Cierra completamente Los Sims 4.
2. Descarga una versión compatible de Better Control.
3. Descomprime el archivo ZIP descargado, si corresponde.
4. Coloca ambos archivos en la carpeta Mods del juego.
5. Activa el contenido personalizado y los mods de script en las opciones.
6. Reinicia completamente el juego.

No descomprimas el contenido del propio archivo `.ts4script`.

## Localizar la carpeta Mods

### Windows

```text
Documents/Electronic Arts/The Sims 4/Mods/
```

Si OneDrive gestiona tu carpeta Documentos, su ubicación real puede ser diferente.

### macOS

```text
~/Documents/Electronic Arts/The Sims 4/Mods/
```

### Linux — Steam Proton

Cuando el juego se ejecuta mediante Steam Proton, la carpeta Mods se encuentra dentro del prefijo de compatibilidad del juego.

El identificador de Steam de Los Sims 4 es `1222670`.

Ejemplo de ruta de instalación:

```text
~/.steam/debian-installation/steamapps/compatdata/1222670/pfx/drive_c/users/steamuser/Documents/Electronic Arts/The Sims 4/Mods/
```

La ruta exacta depende de tu biblioteca de Steam y de la instalación de Proton.

## Organización recomendada de los archivos

Coloca Better Control dentro de una única subcarpeta específica:

```text
Mods/
├── Resource.cfg
└── BetterControl/
    ├── BetterControl.package
    └── BetterControl.ts4script
```

Los mods de script no deben colocarse a más de un nivel de subcarpetas dentro de Mods.

Evita las subcarpetas anidadas innecesariamente.

## Módulos de comportamiento opcionales

Todos los módulos opcionales requieren una versión compatible del mod principal Better Control.

Instala únicamente los módulos que desees y que estén disponibles para la versión elegida.

| Módulo | Archivos necesarios | Dependencia adicional |
| --- | --- | --- |
| Dance Behaviour | `BetterControl_Behaviour_Dance.package` | Ninguna |
| Passersby Behaviour | `BetterControl_Behaviour_Passersby.package` y `BetterControl_Behaviour_Passersby.ts4script` | Ninguna |
| Integración de WickedWhims | `BetterControl_Behaviour_WickedWhims.package` | WickedWhims |

### Dance Behaviour — Comportamiento de baile

✛ [Comportamiento de baile — Guía completa](ES-Dance)

Coloca el paquete opcional junto a los archivos principales.

Su configuración está disponible desde las puertas y verjas compatibles en el modo Vivir.

### Passersby Behaviour — Comportamiento de transeúntes

Instala juntos los dos archivos de Passersby.

No instales el paquete sin su script correspondiente.

No combines el módulo independiente de Passersby con una versión antigua de Better Control que ya incluya el sistema integrado.

✛ [Transeúntes — Guía completa](ES-Passersby)

### Integración de WickedWhims

✛ [Integración de WickedWhims — Guía completa](ES-WickedWhims)

Instala el paquete opcional únicamente si tienes WickedWhims instalado.

Esta integración es experimental en las versiones identificadas como tales. Consulta siempre la versión compatible de WickedWhims en las notas de publicación correspondientes.

## Ejemplo de instalación completa

Si existen versiones compatibles de todos los módulos opcionales y deseas utilizarlos juntos:

```text
Mods/
├── Resource.cfg
└── BetterControl/
    ├── BetterControl.package
    ├── BetterControl.ts4script
    ├── BetterControl_Behaviour_Dance.package
    ├── BetterControl_Behaviour_Passersby.package
    ├── BetterControl_Behaviour_Passersby.ts4script
    └── BetterControl_Behaviour_WickedWhims.package
```

WickedWhims también debe instalarse por separado para utilizar su integración.

Este ejemplo describe la organización modular de los archivos. No garantiza que todos los módulos estén disponibles públicamente ni que sean compatibles con todas las versiones.

## Actualizar Better Control

1. Haz una copia de seguridad de tus partidas.
2. Cierra completamente el juego.
3. Identifica los archivos de Better Control presentes en tu carpeta Mods.
4. Elimina las versiones antiguas de los archivos que vas a sustituir.
5. Instala los nuevos archivos compatibles.
6. Comprueba si los módulos opcionales también necesitan actualizarse.
7. Elimina `localthumbcache.package` de la carpeta de usuario del juego.
8. Reinicia el juego y prueba las funciones principales.

No conserves varias versiones del mismo script o paquete.

Nunca sustituyas los archivos de un mod mientras el juego esté en ejecución.

## Versiones estándar y Debug

Algunas publicaciones pueden proporcionar una versión Debug destinada al diagnóstico.

La versión Debug puede generar información adicional en:

```text
Mods/better_control.log
```

Utiliza únicamente la versión indicada en las instrucciones de publicación.

No instales simultáneamente versiones estándar y Debug duplicadas del mod principal.

## Verificar la instalación

En las opciones del juego, comprueba que el contenido personalizado y los mods de script estén activados.

Después de reiniciar, entra en el modo Vivir y realiza las siguientes comprobaciones:

| Función | Dónde comprobarla |
| --- | --- |
| Control temporal | Menú Acciones de un Sim apto ajeno a la unidad doméstica |
| Autonomía de la unidad doméstica | Menú Acciones de un miembro apto de la unidad doméstica |
| Comportamiento de baile | Puerta o verja |
| Comportamiento de transeúntes | Objeto de iluminación del solar activo |
| Integración de WickedWhims | Sofá, con la integración y WickedWhims instalados |

Las interacciones opcionales no deberían aparecer cuando falten los archivos necesarios.

Algunas interacciones también dependen del estado actual del juego y del objetivo seleccionado.

## Eliminar módulos opcionales

Antes de eliminar un módulo, restaura sus ajustes normales dentro del juego cuando corresponda.

Para Passersby, selecciona el modo 1 y desactiva la reunión de PNJ.

Cierra completamente el juego antes de eliminar los archivos correspondientes.

Elimina siempre los dos archivos de Passersby juntos.

Los archivos principales de Better Control pueden permanecer instalados.

## Desinstalar Better Control

Para realizar una desinstalación limpia:

1. Libera a los Sims externos controlados temporalmente.
2. Desactiva el estado de Sim autónomo de los miembros correspondientes de la unidad doméstica.
3. Restaura los ajustes predeterminados de los módulos opcionales instalados.
4. Guarda la partida y cierra completamente el juego.
5. Elimina los archivos de Better Control y sus módulos opcionales.
6. Elimina `localthumbcache.package`.
7. Reinicia el juego.

Conserva una copia de seguridad de tus partidas antes de desinstalar un mod de script.

## Solución de problemas

Si Better Control parece no funcionar:

- Comprueba que estén presentes los dos archivos principales obligatorios.
- Comprueba que los mods de script estén activados.
- Comprueba que los scripts no estén dentro de varias subcarpetas anidadas.
- Elimina las versiones duplicadas u obsoletas.
- Comprueba la compatibilidad de los módulos instalados.
- Comprueba que el juego utiliza la carpeta Mods que has modificado.
- Prueba Better Control sin sus módulos opcionales para aislar el problema.

Para informar de un problema, indica la versión del juego, la versión de Better Control, los módulos instalados y los pasos para reproducirlo.

✢–✢–✢–✢–✢–✢–✢–✢–✢

[← Volver a Better Control](ES-Home) · [🌐 Elegir idioma](Home)
