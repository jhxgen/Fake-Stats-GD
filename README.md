
# Fake-Stats-GD# Fake Stats

**Fake Stats** es un mod para **Geometry Dash** creado con **Geode**. Permite añadir incrementos aleatorios a las estadísticas de **Attempts** y **Jumps** cada vez que el jugador muere o completa un nivel. Los valores se acumulan sobre las estadísticas existentes y se controlan desde los ajustes del mod.

El mod también incluye opciones para activar o desactivar su funcionamiento, mostrar u ocultar sus botones en la ventana de estadísticas y borrar las estadísticas de un nivel individual.

---

## Contenido

- [Características](#características)
- [Cómo funciona](#cómo-funciona)
- [Configuración](#configuración)
- [Botones de la ventana Level Stats](#botones-de-la-ventana-level-stats)
- [Instalación](#instalación)
- [Compilación desde el código fuente](#compilación-desde-el-código-fuente)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Compatibilidad y dependencias](#compatibilidad-y-dependencias)
- [Solución de problemas](#solución-de-problemas)
- [Notas](#notas)

---

## Características

- **Incrementos aleatorios de Attempts:** cada evento contabilizado añade una cantidad aleatoria comprendida entre `Minimum Attempts` y `Maximum Attempts`.
- **Incrementos aleatorios de Jumps:** cada evento contabilizado añade una cantidad aleatoria comprendida entre `Minimum Jumps` y `Maximum Jumps`.
- **Acumulación:** los nuevos incrementos se suman a los valores existentes; no reemplazan las estadísticas anteriores.
- **Registro al morir:** los incrementos se aplican cuando el juego registra una nueva muerte del jugador principal.
- **Registro al completar:** completar el nivel también aplica los incrementos configurados.
- **Detección de reinicios manuales:** reiniciar el nivel sin morir no debe generar un incremento.
- **Guardado de niveles:** el código actualiza la copia guardada del nivel cuando está disponible y solicita guardar los datos del administrador del juego.
- **Registro del tiempo de finalización:** cuando Fake Stats está activado, conserva el tiempo del intento completado.
- **Activar o desactivar Fake Stats:** permite detener o reanudar la modificación de estadísticas sin desinstalar el mod.
- **Mostrar u ocultar los botones:** permite esconder los controles de Fake Stats en la ventana de estadísticas sin desactivar el funcionamiento del mod.
- **Clear Stats:** reinicia las estadísticas del nivel seleccionado.

## Cómo funciona

Fake Stats obtiene los límites configurados por el usuario y genera un incremento aleatorio independiente para Attempts y Jumps. La selección incluye ambos extremos del rango.

Por ejemplo, con estos ajustes:

| Ajuste | Valor |
|---|---:|
| Minimum Attempts | 34,203 |
| Maximum Attempts | 34,423 |
| Minimum Jumps | 668,812 |
| Maximum Jumps | 668,812 |

Un evento contabilizado podría producir lo siguiente:

| Evento | Incremento de Attempts | Incremento de Jumps |
|---|---:|---:|
| Primera muerte | +34,310 | +668,812 |
| Segunda muerte | +34,275 | +668,812 |
| Completar el nivel | +34,399 | +668,812 |

Los valores son ilustrativos: los incrementos de Attempts cambian aleatoriamente dentro del rango configurado. Cuando el mínimo y el máximo de una estadística son iguales, siempre se añade esa cantidad exacta.

### Eventos que modifican las estadísticas

| Acción | ¿Añade incrementos? |
|---|---|
| Iniciar un nivel | No |
| Reiniciar manualmente el nivel | No |
| Morir durante el nivel | Sí |
| Completar el nivel | Sí |
| Desactivar Fake Stats | No |
| Usar Clear Stats | Reinicia las estadísticas a cero |

La detección de muerte comprueba el cambio del estado de muerte del jugador para evitar registrar llamadas que no correspondan a una nueva muerte. El código también limita los cálculos para evitar desbordamientos del tipo entero utilizado por las estadísticas.

## Configuración

Fake Stats se configura desde los ajustes de Geode. Los usuarios pueden cambiar estos valores sin modificar el código fuente.

| Nombre en Geode | ID de ajuste | Tipo | Valor predeterminado | Rango |
|---|---|---|---:|---:|
| Enable Fake Stats | `fake_stats_enabled` | Booleano | `true` | Activado / Desactivado |
| Show Stats Buttons | `show_stats_buttons` | Booleano | `true` | Mostrar / Ocultar |
| Minimum Attempts | `min_attempts` | Entero | `100` | 0–10,000,000 |
| Maximum Attempts | `max_attempts` | Entero | `500` | 0–10,000,000 |
| Minimum Jumps | `min_jumps` | Entero | `200` | 0–10,000,000 |
| Maximum Jumps | `max_jumps` | Entero | `800` | 0–10,000,000 |

### `Enable Fake Stats`

Controla si el mod modifica las estadísticas.

- `true`: aplica los incrementos al morir o completar un nivel.
- `false`: deja de aplicar incrementos. El nivel sigue funcionando normalmente.

### `Show Stats Buttons`

Controla únicamente la visibilidad de los botones dentro de la ventana **Level Stats**.

- `true`: muestra `Toggle Fake Stats` y `Clear Stats`.
- `false`: oculta ambos botones.

Este ajuste no desactiva Fake Stats. Para detener los incrementos se debe utilizar `Enable Fake Stats`.

### `Minimum Attempts` y `Maximum Attempts`

Definen el rango del que se obtiene el incremento de Attempts en cada evento contabilizado. El valor generado se suma al total guardado.

### `Minimum Jumps` y `Maximum Jumps`

Definen el rango del que se obtiene el incremento de Jumps en cada evento contabilizado. El valor generado se suma al total guardado.

Si el usuario introduce el mínimo por encima del máximo, el mod normaliza el rango para utilizar el menor valor como límite inferior y el mayor como límite superior.

### Ejemplo de configuración en `mod.json`

```json
"settings": {
    "fake_stats_enabled": {
        "name": "Enable Fake Stats",
        "description": "Enables or disables Fake Stats functionality.",
        "type": "bool",
        "default": true
    },
    "show_stats_buttons": {
        "name": "Show Stats Buttons",
        "description": "Show or hide the buttons in the Level Stats popup.",
        "type": "bool",
        "default": true
    },
    "min_attempts": {
        "name": "Minimum Attempts",
        "description": "Minimum randomized attempts.",
        "type": "int",
        "default": 100,
        "min": 0,
        "max": 10000000
    },
    "max_attempts": {
        "name": "Maximum Attempts",
        "description": "Maximum randomized attempts.",
        "type": "int",
        "default": 500,
        "min": 0,
        "max": 10000000
    },
    "min_jumps": {
        "name": "Minimum Jumps",
        "description": "Minimum randomized jumps.",
        "type": "int",
        "default": 200,
        "min": 0,
        "max": 10000000
    },
    "max_jumps": {
        "name": "Maximum Jumps",
        "description": "Maximum randomized jumps.",
        "type": "int",
        "default": 800,
        "min": 0,
        "max": 10000000
    }
}
```

## Botones de la ventana Level Stats

Los botones se añaden a la ventana de estadísticas del nivel y se colocan en los extremos inferiores del panel para dejar libre el contenido central.

### Toggle Fake Stats

Cambia el ajuste `fake_stats_enabled` entre activado y desactivado. El cambio se aplica a los siguientes eventos contabilizados.

### Clear Stats

Muestra una confirmación antes de borrar las estadísticas del nivel seleccionado. Al confirmar, reinicia:

- Attempts
- Jumps
- Clicks
- Tiempo de intento (`Attempt Time`)

El borrado afecta al nivel seleccionado; no es una opción para borrar de una vez las estadísticas de todos los niveles.

## Instalación

Cuando haya una versión publicada del mod:

1. Instala Geode en una versión compatible de Geometry Dash.
2. Descarga el archivo `.geode` correspondiente a la versión publicada de Fake Stats.
3. Instala el archivo mediante el sistema de mods de Geode o colócalo en la carpeta de mods de Geode correspondiente a tu sistema.
4. Inicia Geometry Dash y comprueba que Fake Stats aparezca en la lista de mods.
5. Abre los ajustes de Fake Stats para configurar los incrementos y las opciones de visualización.

La ubicación de la carpeta de mods depende del sistema operativo y de la instalación de Geode.

## Compilación desde el código fuente

### Requisitos

- Geometry Dash **2.2091** para el entorno de desarrollo.
- **Geode SDK 6.1.0**.
- Geode CLI instalado y configurado.
- Un entorno de compilación de C++ compatible con la plataforma objetivo. En Windows, se puede utilizar Visual Studio con las herramientas de C++.
- La dependencia `geode.node-ids` en una versión igual o superior a `v1.23.3`.

### Pasos en Windows

1. Clona el repositorio:

   ```powershell
   git clone https://github.com/jhxgen/Fake-Stats-GD
   ```

2. Entra en la carpeta del proyecto:

   ```powershell
   cd Fake-Stats
   ```

3. Comprueba que Geode CLI y el SDK estén configurados para la versión objetivo de Geometry Dash.
4. Compila el mod:

   ```powershell
   geode build
   ```

5. Revisa el resultado que indique Geode CLI. Si la compilación termina correctamente, utiliza el paquete `.geode` generado por el proceso de compilación.

Si cambias el SDK, las bindings o la configuración de compilación y aparecen errores relacionados con archivos generados antiguos, revisa primero la salida de Geode CLI antes de limpiar la carpeta de compilación.

## Estructura del proyecto

La estructura puede variar según los archivos auxiliares que se añadan al repositorio. La organización principal es:

```text
Fake-Stats/
├── mod.json
├── README.md
└── src/
    └── main.cpp
```

- `mod.json`: metadatos del mod, versiones objetivo, dependencias y ajustes configurables.
- `src/main.cpp`: lógica de incrementos, guardado de estadísticas, detección de muerte, finalización del nivel y controles de la ventana Level Stats.
- `README.md`: documentación del proyecto.

## Compatibilidad y dependencias

| Componente | Versión declarada |
|---|---|
| Geode SDK | `6.1.0` |
| Geometry Dash para Windows | `2.2091` |
| Geometry Dash para Android | `2.2091` |
| Geometry Dash para macOS | `2.2091` |
| Geometry Dash para iOS | `2.2091` |
| `geode.node-ids` | `>= v1.23.3` |

Estos son los objetivos declarados en los metadatos del mod. La disponibilidad de una compilación funcional para cada plataforma debe comprobarse con sus respectivos entornos de compilación y pruebas; no debe interpretarse la declaración del manifiesto como una certificación de pruebas en todas ellas.

## Solución de problemas

### Los botones no aparecen en Level Stats

- Comprueba que `Show Stats Buttons` esté activado.
- Verifica que el ajuste `show_stats_buttons` exista dentro de `settings` en `mod.json`.
- Cierra y vuelve a abrir la ventana Level Stats después de cambiar la configuración.

### Fake Stats no modifica las estadísticas

- Comprueba que `Enable Fake Stats` esté activado.
- Verifica que los valores mínimos y máximos estén configurados correctamente.
- Recuerda que reiniciar manualmente el nivel no genera un incremento. Los eventos contemplados son la muerte del jugador principal y la finalización del nivel.

### Los incrementos no coinciden con lo esperado

- Attempts y Jumps utilizan rangos independientes.
- Cada evento genera un incremento aleatorio nuevo dentro del rango correspondiente.
- Si el mínimo y el máximo son iguales, el incremento será siempre ese valor.
- Los incrementos se suman a las estadísticas existentes.

### La compilación falla

- Comprueba que Geode CLI esté utilizando el SDK esperado.
- Revisa el primer error del compilador; los errores posteriores pueden ser consecuencia del primero.
- Verifica que los IDs de los ajustes en `mod.json` coincidan exactamente con los que lee `main.cpp`.
- Comprueba que `geode.node-ids` esté disponible en la versión requerida.

## Notas

- Fake Stats modifica los valores de estadísticas que Geometry Dash guarda localmente mediante sus estructuras de nivel y su sistema de guardado.
- El uso de `GameManager::save(true)` guarda los datos locales del juego; no equivale a enviar una actualización a los servidores de Geometry Dash ni garantiza cambios en estadísticas globales, clasificaciones o datos remotos de una cuenta.
- El código está diseñado para acumular incrementos, no para reemplazar el total con el valor aleatorio generado.
- El comportamiento debe probarse en el juego después de cada actualización, especialmente en niveles descargados, para confirmar que Geometry Dash conserva los cambios en su copia guardada.
- No se incluye una licencia en este README porque no se ha especificado una para el repositorio. Añade un archivo `LICENSE` si deseas distribuir el código bajo términos concretos.

---

## Créditos

- **Nombre:** Fake Stats

OJO; El uso de este mod es Considerado Ilegal dentro de la comunidad de GD
- **ID:** `tolentino.fake-stats`
- **Desarrollador indicado en `mod.json`:** NfasisRD
- **Framework:** Geode
- **Versión del SDK:** `6.1.0`

Las contribuciones, sugerencias y reportes de errores pueden realizarse mediante la sección **Issues** del repositorio.
