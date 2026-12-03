[🌐 Idiomas](Home) · [🇪🇸 Inicio](ES-Home) · [🇬🇧 English](Passersby-Module-Guide) · [🇫🇷 Français](FR-Passersby)

# Better Control — Transeúntes

> **Módulo de comportamiento opcional para Los Sims 4**
>
> Guía de usuario del sistema **Passersby**, incluida la función de reunión de PNJ.
>
> Este módulo requiere **Better Control** y no sustituye al mod principal.

Better Control — Passersby permite ajustar la actividad de los PNJ en los espacios públicos del barrio (Open Streets), utilizar perfiles de transeúntes de otros barrios y, de forma opcional, pedir a los PNJ que ya están presentes que se reúnan en un lugar elegido.

El sistema se basa en los horarios de transeúntes, las situaciones, las reglas de aparición y los mecanismos de desplazamiento originales de EA/Maxis, en lugar de teletransportar multitudes.

**Importante:** los archivos utilizan el nombre **Passersby**, mientras que el menú inglés del juego se llama **Better Control — Walkbys** y el menú francés se llama **Better Control — Passants**. Todos estos nombres se refieren al mismo módulo.

Los nombres de las opciones se traducen en esta guía con fines explicativos. Algunas opciones pueden aparecer en inglés dentro del juego.

## Índice

- [Instalación](#instalacion)
- [Acceder al menú del juego](#menu)
- [Comprender los tres modos](#modos)
- [Densidad, límite de población y límite de EA](#poblacion)
- [Configuraciones recomendadas](#configuraciones)
- [Reunir PNJ en un lugar elegido](#reunion)
- [Comandos de consola](#comandos)
- [Diagnósticos e interpretación de los datos](#diagnosticos)
- [Solución de problemas](#problemas)
- [Precauciones, compatibilidad y desinstalación](#compatibilidad)

---

<a name="instalacion"></a>

## Instalación

**Archivos necesarios:**

```text
Mods/
├── BetterControl.package
├── BetterControl.ts4script
├── BetterControl_Behaviour_Passersby.package
└── BetterControl_Behaviour_Passersby.ts4script
```

1. Instala primero una versión compatible del mod principal **Better Control**.
2. Coloca los dos archivos de Passersby en la carpeta `Mods` de Los Sims 4, directamente o dentro de una única subcarpeta. No descomprimas el archivo `.ts4script`.
3. En las opciones del juego, dentro de **Otros**, activa el contenido personalizado, los mods y los mods de script si es necesario.
4. Reinicia completamente el juego.

Para realizar una actualización limpia, puedes eliminar el archivo `localthumbcache.package` de la carpeta de usuario de Los Sims 4 mientras el juego esté cerrado.

El módulo es opcional. Sin sus dos archivos, el mod principal Better Control está diseñado para seguir funcionando, mientras que los menús y comandos de Passersby no estarán disponibles.

---

<a name="menu"></a>

## Acceder al menú del juego

En el **modo Vivir**, haz clic en una lámpara u otro objeto de iluminación situado en el solar activo.

Busca el menú **Better Control — Walkbys**.

Estos controles no encienden ni apagan la lámpara, ni hacen que tu Sim se desplace hasta ella.

El menú ofrece los siguientes ajustes:

| Submenú | Función |
| --- | --- |
| Modo 1 — Horario de EA | Activar el modo 1. |
| Modo 2 — Barrios aleatorios | Activar el modo 2. |
| Modo 3 — Multitudes forzadas | Activar el modo 3. |
| Densidad | ×1, ×2, ×3, ×5, ×8 o ×10, según el modo activo. |
| Límite de población y límite de EA | Objetivos de 25, 35, 50, 70 o 90 Sims; aumentar o restaurar el límite de EA. |
| Herramientas y diagnósticos | Solicitar un ciclo, registrar diagnósticos y activar o desactivar la reunión de PNJ. |

La versión descrita en esta guía incluye **20 acciones disponibles en los objetos de iluminación**.

Cuando se activa la reunión de PNJ, aparece una acción adicional al hacer clic en el suelo: **BC Walkbys: Gather NPCs here**.

Algunas opciones pueden no estar disponibles dependiendo del modo activo o de su estado actual.

Por ejemplo, el aumento del límite de EA solo está disponible en los modos 2 y 3.

---

<a name="modos"></a>

## Comprender los tres modos

### Modo 1 — Horario de EA

Es el modo predeterminado y el más conservador.

El perfil original de transeúntes del barrio y las actividades programadas por EA siguen teniendo prioridad.

La densidad puede ajustarse entre ×1 y ×3. El módulo únicamente aplica una pequeña bonificación temporal a las franjas horarias aptas del calendario de EA.

No puede crear una multitud cuando el calendario no contempla ninguna actividad.

El multiplicador predeterminado es ×1.

Seleccionar el modo 1 también permite:

- Restaurar el perfil original de transeúntes.
- Restaurar el límite de PNJ modificado por Better Control.
- Restablecer la densidad a ×1.
- Restablecer el objetivo de Better Control a 25 Sims.

Los PNJ y las situaciones existentes no desaparecen necesariamente de inmediato.

**Recomendado para:** las partidas habituales, las comprobaciones de compatibilidad y el regreso a un comportamiento similar al juego original.

### Modo 2 — Barrios aleatorios

Este modo selecciona perfiles de transeúntes procedentes de otros barrios, excluyendo el barrio actual.

Conserva el calendario programado por EA y utiliza las evaluaciones ambientales normales del juego para solicitar situaciones de transeúntes con un factor de densidad de ×1 a ×10.

El modo 2 no es un modo de aparición forzada.

Si el perfil seleccionado o la franja horaria no contempla transeúntes, las calles pueden permanecer tranquilas incluso con una densidad ×10.

La variedad y la cantidad de perfiles disponibles dependen del mundo actual y del contenido instalado.

**Recomendado para:** aumentar la variedad de Sims que aparecen en el barrio sin provocar deliberadamente oleadas de nuevos PNJ.

### Modo 3 — Multitudes forzadas

El modo 3 utiliza el mismo sistema de barrios aleatorios que el modo 2, pero añade solicitudes de situaciones de transeúntes compatibles con los sistemas de EA.

Se solicita un primer ciclo inmediatamente y, a continuación, se intentan nuevos ciclos aproximadamente cada **10 minutos Sim**.

La cantidad máxima de nuevas solicitudes de situaciones depende de la densidad.

| Densidad | Máximo de nuevas situaciones por ciclo |
| --- | ---: |
| ×1 | 1 |
| ×2 | 2 |
| ×3 | 3 |
| ×5 | 5 |
| ×8 o ×10 | 6 |

Estos valores representan límites de solicitudes, no una cantidad garantizada de Sims que aparecerán en el barrio.

EA puede retrasar o rechazar el reclutamiento de Sims.

El sistema también suspende las solicitudes cuando su cola de espera es demasiado grande o cuando se aproxima a su objetivo seguro de población.

Los criterios de admisión, las restricciones de desplazamiento y los límites de población de EA siguen aplicándose.

Los límites internos de seguridad de cada zona también restringen los intentos excesivos de creación.

**Recomendado para:** espacios públicos animados, experimentos con multitudes y capturas de pantalla.

---

<a name="poblacion"></a>

## Densidad, límite de población y límite de EA

Es importante distinguir los siguientes cuatro ajustes.

| Ajuste | Función |
| --- | --- |
| Modo | Determina el sistema utilizado para gestionar los transeúntes. |
| Densidad (×1 a ×10) | Determina la intensidad de las solicitudes, no una cantidad fija de Sims visibles. El modo 1 está limitado a ×3. |
| Límite de Better Control (25/35/50/70/90) | Objetivo flexible de población total instanciada que se tiene en cuenta al realizar nuevas solicitudes de Better Control. Incluye los Sims creados por EA. No es un límite estricto del motor y no elimina Sims automáticamente. |
| Aumento del límite de EA | Solicita por separado al Sim Spawner de EA que aumente su límite global flexible de PNJ. Está desactivado de forma predeterminada y solo está disponible en los modos 2 y 3. |

**Importante:** seleccionar un límite de Better Control de 90 Sims no aumenta automáticamente el límite de aparición de PNJ de EA.

Para permitir una población considerablemente mayor:

1. Selecciona el modo 2 o 3.
2. Elige el límite de Better Control deseado.
3. Activa explícitamente la opción **Raise EA NPC cap (all NPCs)**.

Esta opción afecta al límite global de PNJ, no únicamente a los transeúntes.

El límite efectivo puede ser inferior al valor solicitado, ya que EA aplica sus propios ajustes.

Por ejemplo, en una prueba con una unidad doméstica de cuatro Sims, un límite solicitado de 90 produjo un límite efectivo de 86 PNJ.

Se trata de un ejemplo observado, no de una garantía universal.

Aumentar el límite de PNJ puede incrementar la carga del procesador, los problemas de desplazamiento y los retrasos de simulación.

No garantiza que la población deseada aparezca inmediatamente ni que todos los Sims instanciados estén visibles en la calle.

---

<a name="configuraciones"></a>

## Configuraciones recomendadas

### Configuración A — Comportamiento original de EA

Selecciona el modo 1 desde el menú de una lámpara o utiliza los siguientes comandos:

```text
better_control.passants.mode 1
better_control.passants.densite.etat
```

El modo 1 restablece la densidad a ×1 y restaura el límite de EA modificado por Better Control.

### Configuración B — Barrio variado

```text
better_control.passants.mode 2
better_control.passants.densite 2
better_control.passants.plafond 35
better_control.passants.limite_ea 1
better_control.passants.densite.etat
```

EA sigue determinando cuándo es adecuado que aparezcan transeúntes.

Esta configuración no garantiza que las calles se llenen de Sims.

### Configuración C — Una calle más animada

Punto de partida recomendado para el modo 3.

```text
better_control.passants.mode 3
better_control.passants.densite 3
better_control.passants.plafond 35
better_control.passants.limite_ea 1
better_control.passants.population
```

Deja que el juego funcione durante un tiempo y observa la población y el rendimiento antes de aumentar la densidad o el límite.

### Configuración D — Prueba de alta densidad

Configuración experimental.

```text
better_control.passants.mode 3
better_control.passants.densite 10
better_control.passants.plafond 90
better_control.passants.limite_ea 1
better_control.passants.population
```

**Esta configuración no se recomienda para las partidas habituales.**

Incluso con una densidad ×10, el sistema solicita como máximo seis nuevas situaciones por ciclo.

Un límite de 90 representa un objetivo superior, no un comando de aparición instantánea.

---

<a name="reunion"></a>

## Reunir PNJ en un lugar elegido

La reunión de PNJ es una función independiente que debe activarse voluntariamente.

No requiere ningún modo específico de gestión de población.

### Utilización

1. En el modo Vivir, haz clic en una lámpara situada en el solar activo.
2. Abre **Better Control — Walkbys → Tools and diagnostics**.
3. Selecciona **Enable NPC gathering** para activar la reunión de PNJ.
4. Haz clic en una zona del suelo suficientemente amplia y accesible.
5. Selecciona **BC Walkbys: Gather NPCs here**.
6. Observa cómo los PNJ cercanos intentan desplazarse hacia diferentes posiciones alrededor del punto elegido.
7. Cuando hayas terminado, utiliza **Disable NPC gathering** desde el menú de la lámpara.

### Funcionamiento

El sistema envía interacciones nativas de EA **Ir aquí (Go Here)** a los PNJ aptos que ya están instanciados.

No crea nuevos Sims ni teletransporta a nadie.

Quedan excluidos, entre otros:

- Los Sims de la unidad doméstica activa.
- Los Sims controlados temporalmente mediante Better Control.
- Otros Sims que no cumplan los criterios de admisión.

El máximo previsto es de 90 PNJ por orden de reunión.

### Limitaciones

Una solicitud aceptada en la cola de interacciones no significa que el Sim haya llegado realmente a su destino.

Un Sim puede estar ocupado, no encontrar una ruta o estar bloqueado por el terreno.

Reunir numerosos Sims en un espacio estrecho o repetir las órdenes demasiado rápido puede aumentar la cantidad de solicitudes rechazadas.

La reunión está desactivada de forma predeterminada y se restablece al cambiar de zona activa.

Su activación no se guarda de manera permanente en la partida.

---

<a name="comandos"></a>

## Comandos de consola

En PC, abre la consola con **Ctrl + Mayús + C**.

Los comandos son idénticos en todos los idiomas y también permiten realizar pruebas sin utilizar una lámpara.

| Comando | Función |
| --- | --- |
| `better_control.passants.mode 1` | Horario de EA y restauración de los ajustes originales modificados por Better Control. |
| `better_control.passants.mode 2` | Perfiles aleatorios y evaluaciones ambientales normales de EA. |
| `better_control.passants.mode 3` | Perfiles aleatorios y ciclos de situaciones forzadas. |
| `better_control.passants.densite 3` | Cambiar la densidad: de 1 a 3 en el modo 1 y de 1 a 10 en los modos 2 y 3. |
| `better_control.passants.plafond 35` | Cambiar el objetivo flexible de población de Better Control (de 10 a 90, modos 2 y 3). |
| `better_control.passants.limite_ea 1` | Activar el aumento del límite global de PNJ de EA (modos 2 y 3). |
| `better_control.passants.limite_ea 0` | Restaurar el límite de EA modificado anteriormente por Better Control. |
| `better_control.passants.profils` | Mostrar los perfiles de transeúntes disponibles procedentes de otros barrios. |
| `better_control.passants.densite.etat` | Mostrar los ajustes actuales y los contadores detallados de situaciones. |
| `better_control.passants.densite.rafraichir` | Solicitar una evaluación o un ciclo adicional; máximo de tres actualizaciones manuales por zona. |
| `better_control.passants.population` | Generar una auditoría no invasiva de población y del sistema EA Bouncer. |
| `better_control.passants.rassemblement.etat` | Mostrar el estado de la reunión, los PNJ aptos, la disponibilidad de Ir aquí, los resultados de la última orden y la inyección de la interacción en el suelo. |

La activación y desactivación de la reunión se realizan desde el menú de los objetos de iluminación.

El comando `better_control.passants.rassemblement.etat` sirve únicamente para el diagnóstico.

---

<a name="diagnosticos"></a>

## Diagnósticos e interpretación de los datos

Utiliza estos dos comandos después de modificar los ajustes:

```text
better_control.passants.densite.etat
better_control.passants.population
```

### Versión Debug y registros de diagnóstico

La versión Debug de Better Control proporciona información adicional para investigar:

- Problemas de jugabilidad.
- Comportamiento de los PNJ.
- Gestión de población.
- Posibles conflictos con otros mods.

Esta versión genera un archivo de registro en la carpeta de usuario de Los Sims 4:

`Mods/better_control.log`

La versión estándar no genera este registro de diagnóstico.

Consulta las publicaciones oficiales de Better Control para conocer la disponibilidad de la versión Debug.

La acción **Log current diagnostics**, disponible en el menú de las lámparas, escribe los ajustes actuales de Passersby en este registro.

El comando `better_control.passants.population` proporciona una auditoría más detallada de la población y del sistema de reclutamiento EA Bouncer.

Al informar de un problema, es posible que se te solicite instalar la versión Debug y proporcionar las líneas pertinentes del registro.

### Interpretación del registro

| Campo del registro | Significado |
| --- | --- |
| `Sims instancies` | Sims instanciados en la zona activa, no únicamente transeúntes. |
| `hors lot actif` | Sims instanciados fuera del solar activo; esto no demuestra que estén visibles en la calle. |
| `plafond NPC effectif` | Límite flexible actual de PNJ aplicado por EA. |
| `override None / override 90` | Ninguna modificación activa / valor de sustitución solicitado. |
| `hausse BC active` | El aumento del límite de EA mediante Better Control está activo. |
| `SPAWN_REQUESTED` | Solicitudes de situaciones forzadas pertinentes que esperan la aparición de un Sim. |
| `FULFILLED` | Solicitudes pertinentes satisfechas por el Bouncer; no representa la población total ni un contador acumulativo desde el inicio de la partida. |
| `Situations ... sans Sim` | Situaciones activas sin un Sim asignado en el momento de la auditoría. |
| `demandes acceptees / refusees` | Órdenes de reunión aceptadas o rechazadas, no llegadas confirmadas. |

### Linux / Steam Proton — Localizar y seguir el registro

```bash
BASE="$HOME/.steam/debian-installation/steamapps/compatdata/1222670/pfx/drive_c/users/steamuser/Documents/Electronic Arts"

LOG=$(find "$BASE" -type f -path '*/Mods/better_control.log' -printf '%T@ %p\n' | sort -nr | head -n 1 | cut -d' ' -f2-)

if [ -f "$LOG" ]; then
    echo "$LOG"
    tail -n 50 -F "$LOG"
else
    echo 'No se ha encontrado el registro de Better Control.'
fi
```

Este método basado en `find` admite variaciones en el nombre de la carpeta de usuario de Los Sims 4, incluidos los espacios de no separación.

Si tu instalación de Steam utiliza otra ubicación, adapta la variable `BASE`.

En otros sistemas operativos, localiza la carpeta de usuario `Mods` del juego y abre el archivo `better_control.log`.

---

<a name="problemas"></a>

## Solución de problemas

| Problema | Comprobación o solución |
| --- | --- |
| No aparece el menú de Passersby. | Comprueba que están instalados el mod principal y los dos archivos opcionales, que los mods de script están activados, que el juego se ha reiniciado y que utilizas una lámpara del solar activo. |
| Los botones o submenús están vacíos. | El archivo `.package` debe incluir las cadenas de traducción. Sustituye el paquete incompleto u obsoleto por la versión correspondiente, elimina duplicados y borra `localthumbcache.package` mientras el juego esté cerrado. |
| El límite está configurado en 90, pero solo aparecen unos 16 PNJ. | Comprueba `limite_ea 1` y los campos `override` y `plafond NPC effectif`. El límite de Better Control por sí solo no modifica el límite de EA. |
| El modo 2 sigue siendo tranquilo. | Este modo respeta las evaluaciones ambientales de EA y puede permanecer inactivo durante determinadas franjas horarias. Prueba el modo 3 si deseas más actividad. |
| El modo 3 crea situaciones, pero los Sims no aparecen inmediatamente. | El Bouncer de EA puede seguir reclutando Sims. Comprueba `SPAWN_REQUESTED`, `FULFILLED`, el límite efectivo y el límite de solicitudes pendientes. |
| No aparece la acción para reunir PNJ en el suelo. | Activa primero la reunión desde una lámpara. Comprueba después `better_control.passants.rassemblement.etat`. |
| Algunos PNJ se niegan a reunirse. | Elige un espacio más amplio, deja que terminen las órdenes anteriores y reduce el tamaño de la multitud. Una solicitud rechazada no implica necesariamente un error del mod. |
| Aparece al inicio un mensaje que indica que el tuning del terreno no está cargado. | El gestor puede no estar disponible durante las primeras fases de carga. Comprueba si la interacción se inyecta posteriormente y puede utilizarse. Si no es así, comprueba el paquete y proporciona el registro completo. |
| El rendimiento empeora. | Reduce la densidad y el límite, desactiva el aumento del límite de EA si es necesario y vuelve al modo 1. |

Para informar de un problema, indica:

- La versión del juego.
- La versión de Better Control.
- La versión del módulo Passersby.
- El modo, la densidad y el límite utilizados.
- El resultado de la auditoría de población.
- Las líneas pertinentes de `better_control.log`.
- Cualquier archivo nuevo `lastException.txt` generado durante la misma sesión.

---

<a name="compatibilidad"></a>

## Precauciones, compatibilidad y desinstalación

- **Módulo opcional:** Passersby requiere el mod principal Better Control.
- **Sistemas de EA conservados:** las reglas de aparición, los criterios de las situaciones, los desplazamientos, los horarios y la disponibilidad de Sims influyen en los resultados.
- **Objetivos flexibles:** los valores elevados solicitan más actividad, pero no garantizan la presencia de exactamente 35, 50 o 90 Sims.
- **Aumento global voluntario:** aumentar el límite de EA puede afectar a otras actividades de PNJ y entrar en conflicto con mods que modifican los mismos límites o los sistemas de transeúntes.
- **Ajustes propios de la sesión y de la zona:** al inicializar una nueva zona, el módulo vuelve al modo 1, a una densidad ×1, a un objetivo de 25 Sims y al estado sin aumento del límite de EA por Better Control. La reunión también se restablece.

### Desinstalación limpia

1. Dentro del juego, selecciona el modo 1.
2. Desactiva la reunión de PNJ.
3. Cierra completamente Los Sims 4.
4. Elimina los dos archivos del módulo:

```text
BetterControl_Behaviour_Passersby.package
BetterControl_Behaviour_Passersby.ts4script
```

Conserva los archivos principales de Better Control si deseas seguir utilizando sus funciones.

---

> **Consejo:** para las partidas habituales, empieza con el modo 2 ×2 o el modo 3 ×2 a ×3 y un límite de 35 Sims. Aumenta los valores gradualmente mientras observas la población real y el rendimiento de la simulación.

---

[← Volver a Better Control](ES-Home) · [🌐 Elegir idioma](Home)
