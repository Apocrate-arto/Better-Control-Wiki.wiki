[🌐 Idiomas](Home) · [🇪🇸 Inicio](ES-Home) · [🇬🇧 English](EN-Core) · [🇫🇷 Français](FR-Core)

# Better Control — Funciones principales

*Controla a quien quieras, cuando quieras, sin perder el espíritu de Los Sims 4.*

Better Control ofrece mayor libertad en la selección y la autonomía de los Sims sin modificar permanentemente su pertenencia a una unidad doméstica.

Las funciones presentadas aquí forman parte del mod principal y no requieren módulos de comportamiento opcionales.

✛ [Guía de instalación](ES-Installation)

✢–✢–✢–✢–✢–✢–✢–✢–✢

## Comprender el control de los Sims

Better Control distingue tres conceptos:

- La pertenencia a una unidad doméstica.
- El control por parte del jugador.
- El comportamiento autónomo.

Estos conceptos están relacionados, pero no tienen por qué compartir el mismo estado.

| Estado del Sim | Miembro de la unidad doméstica activa | Controlable | Autonomía general |
| --- | --- | --- | --- |
| Sim habitual de la unidad doméstica | Sí | Sí | Ajustes de EA |
| Sim externo habitual | No | No | Sistemas de EA |
| Sim controlado temporalmente | No | Sí | Desactivada |
| Sim autónomo de la unidad doméstica | Sí | Sí | Completa |

## Controlar temporalmente Sims externos

Better Control permite tomar temporalmente el control de Sims aptos que no pertenecen a tu unidad doméstica activa.

### Tomar el control

1. Entra en el modo Vivir.
2. Haz clic en un Sim apto ajeno a la unidad doméstica.
3. Abre el menú **Acciones**.
4. Selecciona **Hacer jugable**.

El Sim se añade a la barra de selección sin incorporarse permanentemente a tu unidad doméstica.

Better Control intenta seleccionar automáticamente al Sim recién controlado.

También puedes alternar entre los miembros de tu unidad doméstica y los Sims controlados temporalmente mediante la barra de selección.

### ¿Qué cambia?

Mientras un Sim externo está controlado temporalmente:

- El Sim pasa a ser seleccionable.
- Su autonomía general se desactiva.
- Better Control intenta impedir determinadas salidas automáticas.
- La información de necesidades, relaciones e inventario se actualiza al seleccionar al Sim.
- Los comportamientos opcionales aplicables de Better Control se suspenden para ese Sim.

El Sim sigue perteneciendo a su unidad doméstica original.

### Visitas residenciales

Better Control utiliza los permisos de visita residencial originales de EA para facilitar el acceso de los Sims controlados temporalmente a la vivienda de la unidad doméstica activa.

Esto no concede acceso ilimitado a todas las puertas cerradas, habitaciones privadas o zonas restringidas.

Las restricciones de desplazamiento y acceso de EA pueden seguir aplicándose.

### Liberar a un Sim

Haz clic en el Sim controlado temporalmente y selecciona:

**Acciones → Quitar control**

El Sim se elimina de la barra de selección y recupera su estado habitual.

Better Control retira el permiso residencial asociado al control temporal y vuelve a aplicar los comportamientos opcionales para los que el Sim sea apto.

Si es necesario, intenta transferir el control a otro Sim válido.

## Sims autónomos de la unidad doméstica

¿Prefieres concentrarte en un Sim mientras los demás miembros de tu unidad doméstica viven sus propias vidas?

Better Control permite asignar autonomía completa a determinados miembros de la unidad doméstica sin expulsarlos ni impedir permanentemente su control por parte del jugador.

### Activar el estado autónomo

1. Haz clic en un miembro apto de tu unidad doméstica activa.
2. Abre el menú **Acciones**.
3. Selecciona **Activar estado de Sim autónomo**.

El Sim sigue perteneciendo a la unidad doméstica y continúa siendo seleccionable y controlable.

Better Control activa su autonomía completa y la aleatorización de sus comportamientos autónomos.

El mod puede cambiar el Sim activo al activar este estado.

### Jugar con un Sim autónomo

Puedes seleccionar un Sim autónomo de la unidad doméstica desde la barra de selección y darle instrucciones.

Seleccionar al Sim no desactiva automáticamente su estado autónomo.

Así puedes alternar entre el control directo y un comportamiento más independiente sin modificar su pertenencia a la unidad doméstica.

### Restaurar la autonomía habitual

Haz clic en el Sim autónomo y selecciona:

**Acciones → Desactivar estado de Sim autónomo**

El Sim recupera los ajustes habituales de autonomía de EA.

## Panel de relaciones

El mod principal también integra sus interacciones en el panel de relaciones.

Según el Sim y el contexto del juego, puedes acceder a las interacciones de Better Control desde la entrada de un Sim en este panel.

Su disponibilidad sigue dependiendo de los requisitos de cada interacción.

## Persistencia y viajes

Los dos estados de Better Control tienen reglas de persistencia diferentes.

### Control temporal

El control temporal no constituye un cambio permanente de pertenencia a la unidad doméstica ni a la partida guardada.

Se gestiona durante la sesión o zona activa y puede restablecerse al viajar o cambiar de zona.

Puede ser necesario volver a hacer jugable al Sim después de viajar o recargar la partida.

### Estado autónomo de la unidad doméstica

El estado autónomo de los miembros de la unidad doméstica está diseñado para conservarse entre sesiones de juego y cambios de zona.

La implementación descrita aquí almacena esta información en:

`better_control_pnj_foyer.json`

Conserva este archivo al actualizar Better Control si deseas mantener los estados autónomos registrados.

Es independiente de los archivos de guardado del juego. Haz una copia de seguridad junto con tus partidas cuando transfieras o restaures tus datos de juego.

## Ejemplos de jugabilidad

### Un amigo de visita

Controla temporalmente a un amigo que visita tu unidad doméstica para organizar una salida o dirigir sus actividades sin añadirlo permanentemente a ella.

Libéralo cuando hayas terminado.

### Una unidad doméstica independiente

Activa el estado autónomo de determinados miembros de la unidad doméstica mientras te concentras en el Sim cuya historia deseas seguir.

Puedes seguir seleccionando a esos Sims autónomos cuando quieras intervenir.

### Narración y creación de escenas

Alterna entre el control temporal de Sims externos y la autonomía de los miembros de la unidad doméstica para crear escenas e historias más flexibles.

## Compatibilidad y limitaciones

Better Control procura preservar las mecánicas originales de EA/Maxis.

El control temporal no convierte a un Sim externo en un miembro habitual de la unidad doméstica en todos los sistemas del juego.

Algunas interacciones, opciones de viaje, situaciones o funciones de la interfaz pueden seguir sujetas a las restricciones de EA.

La implementación incluye ajustes específicos para determinadas interacciones de cocina y consumo de alimentos. Esto no garantiza el funcionamiento de todas las recetas, actividades de fabricación o interacciones especiales.

Los mods que modifican la selección de Sims, la gestión de unidades domésticas, la autonomía o los permisos de visita pueden requerir comprobaciones adicionales de compatibilidad.

## Volver al funcionamiento habitual

Antes de desinstalar Better Control:

1. Libera a los Sims externos controlados temporalmente.
2. Desactiva el estado de Sim autónomo de los miembros correspondientes de la unidad doméstica.
3. Restaura los ajustes habituales de los módulos opcionales instalados.
4. Guarda la partida y cierra completamente el juego.

Conserva una copia de seguridad de tus partidas y sigue la guía de instalación para eliminar el mod.

✢–✢–✢–✢–✢–✢–✢–✢–✢

*Más libertad. Más inmersión. Tu mundo, a tu manera.*
