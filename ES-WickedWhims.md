[🌐 Idiomas](Home) · [🇪🇸 Inicio](ES-Home) · [🇬🇧 English](EN-WickedWhims) · [🇫🇷 Français](FR-WickedWhims)

# Better Control — Integración de WickedWhims

> **Integración opcional destinada a jugadores adultos**
>
> Requiere Better Control y una versión compatible de WickedWhims.
>
> Esta integración no sustituye a WickedWhims.

Better Control facilita el acceso a determinados ajustes de autonomía de WickedWhims directamente desde el modo Vivir.

La integración utiliza el sistema de configuración existente de WickedWhims en lugar de introducir sus propias animaciones o un motor de autonomía independiente.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Instalación

Se necesita el siguiente archivo opcional:

`BetterControl_Behaviour_WickedWhims.package`

Instálalo junto a los archivos principales de Better Control.

WickedWhims debe instalarse por separado.

✛ [Guía de instalación completa](ES-Installation)

## Compatibilidad

Esta integración es experimental y depende de funciones internas de WickedWhims.

Una implementación anterior se desarrolló y probó con WickedWhims v185k. Se trata de una referencia histórica de compatibilidad, no de una garantía para versiones más recientes.

Consulta siempre las notas de publicación de tu versión de Better Control.

## Acceder al menú de configuración

1. Entra en el modo Vivir.
2. Haz clic en un sofá o sofá de dos plazas compatible.
3. Busca las interacciones de configuración de WickedWhims proporcionadas por Better Control.

El sofá solo sirve como punto de acceso a los ajustes globales.

Utilizar estas interacciones de configuración no requiere que el Sim activo se siente en el sofá.

Las acciones disponibles dependen de los ajustes actuales y de las versiones instaladas.

Algunos nombres de las interacciones pueden aparecer en inglés o carecer de traducción, dependiendo de la versión instalada.

## Autonomía global

Las siguientes interacciones controlan el interruptor de autonomía global de WickedWhims.

| Interacción en inglés | Función |
| --- | --- |
| WickedWhims: Enable global sex autonomy | Activa la autonomía global de WickedWhims. |
| WickedWhims: Disable global sex autonomy | Desactiva la autonomía global de WickedWhims. |

Estos ajustes afectan a WickedWhims globalmente, no únicamente al sofá, al Sim o al solar seleccionado.

No modifican el sistema general de autonomía de EA gestionado por Better Control.

## Ajustes de frecuencia global

Better Control ofrece cuatro configuraciones predefinidas.

| Interacción en inglés | Configuración |
| --- | --- |
| WickedWhims: Low overall sex autonomy frequency | Baja |
| WickedWhims: Normal overall sex autonomy frequency | Normal |
| WickedWhims: High overall sex autonomy frequency | Alta |
| WickedWhims: Extreme overall sex autonomy frequency | Extrema |

Cada configuración modifica simultáneamente varios parámetros originales de WickedWhims.

Estas configuraciones son específicas de Better Control y no deben confundirse con las configuraciones predeterminadas de WickedWhims.

En particular, el nivel Normal no restablece necesariamente los ajustes originales de WickedWhims.

Puedes seleccionar una frecuencia mientras la autonomía global está desactivada. Seleccionar una frecuencia no activa automáticamente el interruptor de autonomía global.

El comportamiento resultante sigue dependiendo de los ajustes de WickedWhims, sus criterios de admisión y las condiciones de juego disponibles.

## Autonomía exclusiva de PNJ

Un modo adicional permite que Better Control filtre las solicitudes autónomas de WickedWhims según su clasificación de los PNJ.

| Nombre de referencia en inglés | Función |
| --- | --- |
| WickedWhims: Enable NPC-only autonomy | Activa el filtro exclusivo de PNJ. |
| WickedWhims: Disable NPC-only autonomy | Desactiva el filtro exclusivo de PNJ. |

El filtro requiere que ambos participantes de una solicitud autónoma pertinente estén clasificados como PNJ por WickedWhims.

Los controles exclusivos de PNJ están disponibles cuando la autonomía global de WickedWhims está activada.

Esta clasificación no debe confundirse con el estado de Sim autónomo de los miembros de la unidad doméstica que ofrece Better Control.

Un Sim autónomo de la unidad doméstica no se convierte necesariamente en un PNJ para WickedWhims.

✛ [Comprender el control y la autonomía de los Sims](ES-Core)

## Conservación de los ajustes

La autonomía global y los ajustes de frecuencia se guardan mediante el gestor de configuración original de WickedWhims.

La preferencia del modo exclusivo de PNJ se almacena por separado en:

`better_control_settings.json`

Este modo está desactivado de forma predeterminada cuando no existe un ajuste anterior.

Modificar directamente los parámetros desde WickedWhims puede hacer que la configuración actual sea diferente de las configuraciones predefinidas de Better Control.

## Limitaciones importantes

- El menú de los sofás modifica ajustes globales, no los de un mueble individual.
- La integración no proporciona animaciones.
- La compatibilidad depende de la implementación interna de WickedWhims.
- Desactivar el modo exclusivo de PNJ no restaura los ajustes de frecuencia anteriores.
- Eliminar el paquete opcional no restaura automáticamente los parámetros guardados previamente por WickedWhims.

Conserva una copia de seguridad de tu configuración original antes de experimentar con otros ajustes.

## Solución de problemas

| Problema | Comprobación o solución |
| --- | --- |
| No aparece el menú de configuración | Comprueba los archivos principales de Better Control, el paquete opcional, la instalación de WickedWhims y los mods de script. |
| El menú no aparece en un sofá concreto | Prueba otro sofá compatible. |
| Algunas acciones no están disponibles | Comprueba el estado actual de la autonomía global y los ajustes ya aplicados. |
| No aparecen los controles exclusivos de PNJ | Comprueba que la autonomía global esté activada y que las versiones instaladas admitan esta función. |
| El comportamiento es diferente del esperado | Revisa los ajustes originales de WickedWhims y los criterios de admisión de los Sims correspondientes. |
| Aparecen problemas tras actualizar WickedWhims | Consulta las notas de publicación y elimina temporalmente la integración opcional si es necesario. |

Para informar de un problema, indica la versión del juego, la versión de Better Control, la versión de WickedWhims y la información de diagnóstico pertinente.

## Eliminar la integración

1. Desactiva el modo exclusivo de PNJ si está activo.
2. Restaura tus ajustes preferidos directamente desde WickedWhims.
3. Guarda la partida y cierra completamente el juego.
4. Elimina `BetterControl_Behaviour_WickedWhims.package`.
5. Conserva los archivos principales de Better Control si deseas seguir utilizando sus otras funciones.

Eliminar esta integración no desinstala WickedWhims.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Más libertad. Más inmersión. Tu mundo, a tu manera.*
