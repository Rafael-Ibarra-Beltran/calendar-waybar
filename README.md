# Calendario para Waybar

Módulo para Waybar (Hyprland) que muestra la fecha y la hora en español y abre un calendario al hacer clic.

![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-blue)
![Hyprland](https://img.shields.io/badge/Hyprland-Wayland-58e1ff?logo=hyprland&logoColor=white)
![Waybar](https://img.shields.io/badge/Waybar-m%C3%B3dulo%20custom-5e81ac)
![Python 3](https://img.shields.io/badge/Python-3-3776ab?logo=python&logoColor=white)
![GTK 4](https://img.shields.io/badge/GTK-4-7fe719?logo=gtk&logoColor=white)
![Linux](https://img.shields.io/badge/plataforma-Linux-fcc624?logo=linux&logoColor=black)

![Módulo en la barra de Waybar](docs/images/panel.png)

> **Proyecto personal.** Lo hice para mí mismo y solo lo he probado en mi equipo (CachyOS con Hyprland). Sigue el mismo esquema que mis otros módulos, como [g733-battery-waybar](https://github.com/Rafael-Ibarra-Beltran/g733-battery-waybar) y [aj159-battery-waybar](https://github.com/Rafael-Ibarra-Beltran/aj159-battery-waybar).

![Panel del calendario](docs/images/popup.png)

## Características

- **Fecha y hora en español**, aunque el sistema solo tenga el locale en inglés.
- **Calendario al hacer clic**, con la semana en lunes, números de semana ISO y el día de hoy resaltado.
- **Detalle del día elegido**: fecha completa, cuántos días faltan o pasaron, semana y día del año.
- **El mes actual al pasar el cursor**, sin abrir nada.
- **Sin conexión ni cuentas.** Todo se calcula en el equipo.

## Stack tecnológico

- **Python 3**: todo el código. El módulo de la barra solo usa la biblioteca estándar.
- **GTK 4 (PyGObject) y gtk4-layer-shell**: el panel del calendario.
- **Waybar**: módulo `custom` con salida JSON.
- **Hyprland**: `hyprctl` indica el monitor y la posición del cursor para colocar el panel.

## Requisitos

- Hyprland y Waybar.
- Python 3.
- Para el panel: `sudo pacman -S python-gobject gtk4 gtk4-layer-shell`.
- La fuente JetBrainsMono Nerd Font (las flechas son glifos de Nerd Fonts).

## Instalación

1. Desde la carpeta del proyecto, ejecuta `./install.sh`. Copia el módulo a `~/.local/share/calendar-waybar`.
2. En `~/.config/waybar/config.jsonc`, sustituye `"clock"` por `"custom/calendar"` en `modules-right` y pega el bloque de [`waybar/config.jsonc`](waybar/config.jsonc). Los estilos opcionales están en [`waybar/style.css`](waybar/style.css).
3. Recarga Waybar: `pkill -x -SIGUSR2 waybar`.

Para actualizar, repite los pasos 1 y 3.

## Uso

Haz clic en el módulo para abrir el panel. Se cierra con Esc o con un clic fuera.

| Acción | Ratón | Teclado |
|--------|-------|---------|
| Elegir un día | Clic en el día | Flechas |
| Cambiar de mes | Rueda o botones ‹ › | RePág / AvPág |
| Volver a hoy | Botón **Hoy** | Inicio |

## Cómo funciona

| Archivo | Función |
|---------|---------|
| `src/calendar-waybar` | Módulo continuo de Waybar: escribe una línea JSON cada vez que cambia el minuto |
| `src/calendar-popup` | Panel del calendario (GTK 4 + gtk4-layer-shell) |

## Solución de problemas

| Síntoma | Solución |
|---------|----------|
| El módulo no aparece | Ejecuta `~/.local/share/calendar-waybar/calendar-waybar --once` para ver su salida. |
| El clic no abre el panel | Ejecuta `~/.local/share/calendar-waybar/calendar-popup` en una terminal para ver el error. |

## Desinstalación

Vuelve a poner `"clock"` en la config de Waybar, recárgala y borra los archivos:

```sh
rm -r ~/.local/share/calendar-waybar
```

## Licencia

MIT. Consulta [LICENSE](LICENSE).
