[🌐 Idiomas](Home) · [🇪🇸 Inicio](ES-Home) · [🇬🇧 English](EN-Dance) · [🇫🇷 Français](FR-Dance)

# Better Control — Comportamiento de baile

*Aporta ritmo y espontaneidad al mundo de tus Sims.*

> **Módulo de comportamiento opcional para Los Sims 4**
>
> Requiere el mod principal Better Control.

Dance Behaviour anima a los Sims aptos a bailar espontáneamente, aportando más actividad a las fiestas, las discotecas, los espacios públicos y la vida cotidiana del barrio.

El módulo utiliza las interacciones de baile existentes de EA/Maxis en lugar de introducir animaciones de baile personalizadas.

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Instalación

Instala una versión compatible de Better Control y el siguiente archivo opcional:

`BetterControl_Behaviour_Dance.package`

Coloca el paquete junto a los archivos principales de Better Control.

✛ [Guía de instalación completa](ES-Installation)

## ¿Qué Sims están incluidos?

| Estado del Sim | Comportamiento de baile |
| --- | --- |
| Sim externo habitual | Apto |
| Sim autónomo de la unidad doméstica | Apto |
| Sim externo controlado temporalmente | Excluido |
| Sim habitual de la unidad doméstica | Excluido |

El módulo respeta la distinción entre los miembros habituales de la unidad doméstica, los Sims autónomos y los Sims controlados temporalmente.

✛ [Comprender el control y la autonomía de los Sims](ES-Core)

## Activar el comportamiento de baile

1. Entra en el modo Vivir.
2. Haz clic en una puerta, verja o arco compatible.
3. Selecciona **Activar comportamiento de baile**.
4. Elige la intensidad deseada.

El ajuste se aplica globalmente a los Sims aptos, no solo a los que están cerca del objeto seleccionado.

El comportamiento está desactivado de forma predeterminada cuando no existe un ajuste anterior.

## Ajustes de intensidad

Hay cuatro niveles de intensidad disponibles.

| Interacción en el juego | Filtro de probabilidad interno | Intervalo mínimo tras una solicitud exitosa | Tamaño máximo de la cola antes de una solicitud |
| --- | ---: | ---: | ---: |
| Configuración de baile: Baja | 25% | 45 segundos | 0 |
| Configuración de baile: Normal | 45% | 30 segundos | 1 |
| Configuración de baile: Alta | 75% | 20 segundos | 1 |
| Configuración de baile: Extrema | 100% | 12 segundos | 2 |

Normal es la intensidad inicial cuando no existe un ajuste anterior.

Las probabilidades corresponden a un filtro aleatorio interno, no al porcentaje de Sims que bailarán.

Los intervalos se calculan en segundos reales, no en minutos Sim.

Una solicitud de interacción exitosa no garantiza que el Sim empiece a bailar inmediatamente.

### Elegir una intensidad

- **Baja:** bailes ocasionales con menos solicitudes de interacciones mediante scripts.
- **Normal:** un punto de partida equilibrado para las partidas habituales.
- **Alta:** solicitudes más frecuentes, adecuadas para fiestas y lugares animados.
- **Extrema:** el ajuste más insistente, destinado a escenas especialmente dinámicas y experimentos.

## Cómo funciona

El módulo combina un modificador de jugabilidad oculto con solicitudes adicionales de interacciones de baile existentes.

Busca interacciones compatibles ofrecidas por los objetos de la zona actual y comprueba su disponibilidad.

Las posibilidades dependen de los objetos, el contenido del juego y las interacciones disponibles.

El sistema intenta evitar a los Sims que ya están bailando, tienen demasiadas interacciones en cola o presentan determinadas necesidades críticas.

Las comprobaciones de interacción, la autonomía, los desplazamientos y las demás restricciones de EA siguen aplicándose.

Estas precauciones pretenden limitar las interrupciones, pero no garantizan que el baile nunca interfiera con otra actividad.

## Posibilidades de baile compatibles

Según el contenido del juego instalado, las posibilidades pueden incluir:

- Equipos de música.
- Pistas de baile.
- Cabinas de DJ.
- Otros objetos que ofrecen interacciones de baile originales compatibles.

El módulo no crea fuentes musicales ni desbloquea interacciones que no estén disponibles.

## Conservación de los ajustes

El estado de activación y la intensidad del comportamiento de baile se almacenan en:

`better_control_settings.json`

Estos ajustes están diseñados para conservarse entre sesiones de juego y cambios de zona.

Conserva este archivo al actualizar Better Control si deseas mantener tus preferencias.

Los ajustes son externos a las partidas guardadas y no son específicos de cada puerta, solar o unidad doméstica.

## Desactivar el comportamiento de baile

Haz clic en una puerta, verja o arco compatible y selecciona:

**Desactivar comportamiento de baile**

Better Control retira el modificador asociado de los Sims instanciados y detiene su servicio periódico de solicitudes de baile.

Las interacciones de baile que ya están en curso o en cola pueden no detenerse inmediatamente.

## Ideas de jugabilidad

### Vida cotidiana del barrio

Elige Baja o Normal para introducir bailes espontáneos ocasionales sin fomentar deliberadamente una actividad constante.

### Fiestas y discotecas

Elige Alta para favorecer un ambiente más dinámico alrededor de los objetos de baile compatibles.

### Capturas de pantalla y narración

Experimenta con Extrema para crear escenas sociales animadas. Después, vuelve a una intensidad inferior si es necesario.

## Solución de problemas

| Problema | Comprobación o solución |
| --- | --- |
| No aparecen los ajustes de baile | Comprueba el paquete opcional, los archivos principales y la activación de los mods de script. Prueba una puerta o verja compatible. |
| Un miembro de la unidad doméstica no baila espontáneamente | Comprueba que su estado de Sim autónomo esté activado. |
| Un Sim controlado temporalmente está excluido | Es intencionado. Libera al Sim para recuperar su elegibilidad habitual. |
| Los Sims no bailan | Comprueba los objetos disponibles, las restricciones de interacción, las actividades actuales y las necesidades. |
| Los Sims bailan demasiado | Reduce la intensidad o desactiva el comportamiento. |
| Los Sims siguen bailando después de desactivar el módulo | Es posible que deban terminar las interacciones existentes. La desactivación no las cancela necesariamente. |

## Desinstalación

1. Desactiva el comportamiento de baile dentro del juego.
2. Guarda la partida y cierra completamente el juego.
3. Elimina `BetterControl_Behaviour_Dance.package`.
4. Conserva los archivos principales si deseas seguir utilizando las funciones de Better Control.

Consulta siempre la información de compatibilidad de tu versión.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Más libertad. Más inmersión. Tu mundo, a tu manera.*
