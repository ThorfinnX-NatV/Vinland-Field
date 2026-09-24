###### 4 de Septiembre del 2026
> ## Estructura Base del Proyecto - Vinland Field
	Rice - Configuracion Arch Linux

El dia de hoy inicie la creacion de este primer gran proyecto.
Decidi empezar por lo cual a mi concepto es lo mas importante, tratandose esto de la estructura y jerarquia de carpetas que va a contener este rice.

>### Estructura de Carpetas

La estructura y jerarquia fue la siguiente:

```
Vinland-Field/
├── README.md
├── .gitignore
│
├── assets/
│   ├── wallpapers/
│   └── icons/
├── config/
├── docs/
│   ├── architecture.md
│   ├── design.md
│   └── develoment.md
├── packages/
│
└── scripts/
```

Supongo que sera lo unico que realizare por hoy, es poco pero es el comienzo.

###### 5 de Septiembre del 2026
>## Plan de desarrollo e implementacion de la Configuracion.
Vinland Field

He decidido tomar como plan de desarrollo el siguiente esquema:
```
FASE 1
Config Actual funcionando
        ↓
Experimentacion con Hyprctl
        ↓
Descubrimos estética Vinland

FASE 2
config/hypr/
        ↓
Guardamos los valores buenos
        ↓
Construimos Hyprland Vinland

FASE 3
Scripts Apply / Restore
        ↓
Vinland puede activarse y desactivarse con ellos

FASE 4
Quickshell
        ↓
Barra + dashboard Vinland Field

FASE 5
Alacritty / Mako / Yazi / Colors / Cinematics / Apps Config

FASE 6
Vinland Field Final Version
```

Esta claro aclarar que mi config esta basado en otos rices o en algunas de sus cunfiguraciones, rices que han sido de impacto y de gusto personal, ademas de algunas otras funciones.
Mas adelante dare credito a los autores y el enlace de su respectivo repositorio.

###### 5 de Septiembre del 2026
>## Estado de la configuracion actual.
Script y Estado

Se realizo y ejecuto un Script que contiene la informacion actual de la configuracion del entorno.

### Script - Arch Actual 

```
REPORT="$HOME/Rices/Vinland Field/docs/current-rumda-state.md"

mkdir -p "$(dirname "$REPORT")"

{
    echo "# Current Rumda State"
    echo
    echo "Generated: $(date)"
    echo

    echo "## Hyprland Version"
    echo '```text'
    hyprctl version
    echo '```'
    echo

    echo "## Active Config Links"
    echo '```text'
    for file in \
        "$HOME/.config/hypr/hyprland.conf" \
        "$HOME/.config/hypr/hyprlock.conf" \
        "$HOME/.config/alacritty/alacritty.toml" \
        "$HOME/.config/mako/config" \
        "$HOME/.config/yazi/theme.toml" \
        "$HOME/.config/zathura/zathurarc"
    do
        if [ -e "$file" ]; then
            printf '%s -> %s\n' "$file" "$(readlink -f "$file")"
        fi
    done
    echo '```'
    echo

    echo "## Active Hyprland Configuration"
    echo '```ini'
    cat "$HOME/.config/hypr/hyprland.conf"
    echo '```'
    echo

    echo "## Rumda Keybinds"
    echo '```ini'
    cat "$HOME/.config/rumda/common/hypr/keybinds.conf"
    echo '```'
    echo

    echo "## Rumda Environment"
    echo '```ini'
    cat "$HOME/.config/rumda/common/hypr/environment.conf"
    echo '```'
    echo

    echo "## Quickshell Structure"
    echo '```text'
    find "$HOME/.config/rumda/common/quickshell" \
        -maxdepth 4 \
        -type f \
        -printf '%P\n' | sort
    echo '```'
    echo

    echo "## Rumda Scripts"
    echo '```text'
    find "$HOME/.config/rumda/scripts" \
        -maxdepth 2 \
        -type f \
        -printf '%P\n' | sort
    echo '```'

} > "$REPORT"
```

###### 13 de Septiembre del 2026
># Configuracion de Rumda y estado Actual

LLevo tiempo sin revisar el estado y sin hacer nada en el proyecto, pero el dia de hoy traigo la configuracion actual del programa.

```
# This is an example Hyprland config file.
# Refer to the wiki for more information.
# https://wiki.hyprland.org/Configuring/

# Please note not all available settings / options are set here.
# For a full list, see the wiki

# You can split this configuration into multiple files
# Create your files separately and then link them to this file like this:
# source = ~/.config/hypr/myColors.conf

source=~/.config/rumda/common/hypr/keybinds.conf
source=~/.config/rumda/common/hypr/environment.conf


# default browser
env = BROWSER,firefox

################
### MONITORS ###
################

# See https://wiki.hyprland.org/Configuring/Monitors/
monitor=,preferred,auto,1


###################
### MY PROGRAMS ###
###################

# See https://wiki.hyprland.org/Configuring/Keywords/



#################
### AUTOSTART ###
#################

# Autostart necessary processes (like notifications daemons, status bars, etc.)
# Or execute your favorite apps at launch like this:

exec-once = quickshell -p .config/rumda/common/quickshell/shell.qml &disown
exec-once = /home/$USER/.config/rumda/scripts/wall.sh dark
exec-once = /home/$USER/.config/rumda/scripts/hyprtheme.sh dark
exec-once = mako
exec-once = waypaper --restore



#####################
### LOOK AND FEEL ###
#####################

# Refer to https://wiki.hyprland.org/Configuring/Variables/

# https://wiki.hyprland.org/Configuring/Variables/#general
general {
    gaps_in = 9
    # gaps_out = 40              # < this is the original gap
    gaps_out = 45, 40, 45, 40    # < modified top gap in preparation for an incoming feature in my quickshell conf.
    border_size = 3

    # https://wiki.hyprland.org/configuring/variables/#variable-types for info about colors
    #### col.active_border = rgba(367AEDFF) rgba(BC83E3FF) 15deg
    # col.active_border = rgba(f2bc88FF)
    col.active_border = rgba(784d37FF)


    #### col.active_border = rgba(313C41BB) #rgba(BC83E3ff) 15deg
    col.inactive_border = rgba(784d37FF)

    # Set to true enable resizing windows by clicking and dragging on borders and gaps
    # Please see https://wiki.hyprland.org/Configuring/Tearing/ before you turn this on
    allow_tearing = true

    layout = dwindle
}

# https://wiki.hyprland.org/Configuring/Variables/#decoration
decoration {
    rounding = 7
    active_opacity = 1.0
    inactive_opacity = 1.00

    shadow {
        enabled = false
        range = 5
        render_power = 3
        offset = 3 4
        color = 0xCC7B5541
        color_inactive = 0xCB7B5541
        scale = 6.0
    }

    blur {
        enabled = true
        size = 1
        passes = 2
        vibrancy = 0.1696
    }
}


# https://wiki.hyprland.org/Configuring/Variables/#animations
animations {
    enabled = yes, Please :)
    #  enabled = false
    # Default animations, see https://wiki.hyprland.org/Configuring/Animations/ for more

    bezier = easeOutQuint,0.23,1,0.32,1
    bezier = easeInOutCubic,0.65,0.05,0.36,1
    bezier = linear,0,0,1,1
    bezier = almostLinear,0.5,0.5,0.75,1.0
    bezier = quick,0.15,0,0.1,1
    bezier = overshoot, 0.05, 0.9, 0.1, 1.1
    bezier = fakeElastic, 0.68, -0.1, 0.265, 1
    bezier = xfcBezier, 0.1, 0.9, 0.1, 1.03

    animation = global, 1, 10, default
    animation = border, 1, 1.39, easeOutQuint
    animation = borderangle, 1.39
    # animation = windows, 1, 8, default, slide left
    # animation = windowsIn, 1, 4.1, easeOutQuint, popin 87%
    # animation = windowsOut, 1, 1.49, linear, popin 87%
    animation = windows, 1, 4.79, easeOutQuint
    animation = windowsIn, 1, 4, default, slide bottom
    animation = windowsOut, 1, 8, default, slide top
    animation = windowsMove, 1, 3, fakeElastic, slide
    animation = fadeIn, 1, 1.73, almostLinear
    animation = fadeOut, 1, 1.46, almostLinear
    animation = fade, 1, 3.03, quick
    animation = layers, 1, 3.81, easeOutQuint
    animation = layersIn, 1, 4, easeOutQuint, fade
    animation = layersOut, 1, 1.5, linear, fade
    animation = fadeLayersIn, 1, 1.79, almostLinear
    animation = fadeLayersOut, 1, 1.39, almostLinear
    # animation = workspaces, 1, 2.1, fakeElastic, slide
    # animation = workspacesIn, 1, 2.1, fakeElastic, slide
    # animation = workspacesOut, 1, 2.1, fakeElastic, slide
    animation = workspaces, 1, 4, xfcBezier
    # animation = workspacesIn, 1, 2.4, default, slide
    # animation = workspacesOut, 1, 2.4, default, slide
}

# Ref https://wiki.hyprland.org/Configuring/Workspace-Rules/
# "Smart gaps" / "No gaps when only"
# uncomment all if you wish to use that.
# workspace = w[tv1], gapsout:0, gapsin:0
# workspace = f[1], gapsout:0, gapsin:0
# windowrulev2 = bordersize 0, floating:0, onworkspace:w[tv1]
# windowrulev2 = rounding 0, floating:0, onworkspace:w[tv1]
# windowrulev2 = bordersize 0, floating:0, onworkspace:f[1]
# windowrulev2 = rounding 0, floating:0, onworkspace:f[1]

# See https://wiki.hyprland.org/Configuring/Dwindle-Layout/ for more
dwindle {
#    pseudotile = true # Master switch for pseudotiling. Enabling is bound to mainMod + P in the keybinds section below
    preserve_split = true # You probably want this
}

# See https://wiki.hyprland.org/Configuring/Master-Layout/ for more
master {
    new_status = master
}

# https://wiki.hyprland.org/Configuring/Variables/#misc
misc {
    force_default_wallpaper = 0 # Set to 0 or 1 to disable the anime mascot wallpapers
    disable_hyprland_logo = true # If true disables the random hyprland logo / anime girl background. :(
#   vfr = false
    vrr = 0
}



#############
### INPUT ###
#############

# https://wiki.hyprland.org/Configuring/Variables/#input
input {
    kb_layout = us
    kb_variant =
    kb_model =
    kb_options = grp:win_space_toggle
    kb_rules =

    follow_mouse = 1

    sensitivity = .20 # -1.0 - 1.0, 0 means no modification.

    touchpad {
        natural_scroll = false
    }
}

# https://wiki.hyprland.org/Configuring/Variables/#gestures


# Example per-device config
# See https://wiki.hyprland.org/Configuring/Keywords/#per-device-input-configs for more
device {
    name = epic-mouse-v1
    sensitivity = -0.5
}

# plugins =======================   // FOR DOUBLE BORDERS OR WINDOW-BARS:

# NOTE: if the double border didn't load for you on startup,
# do `hyprpm enable borders-plus-plus`

plugin {
    borders-plus-plus {
        add_borders = 1 # 0 - 9

        # you can add up to 9 borders
        # col.border_1 = rgb(F5DCC6)
        # col.border_2 = rgb(2222ff)
        # you can add up to 9 borders
        col.border_1 = rgb(1C1612)
        col.border_2 = rgb(F5DCC6)



        # -1 means "default" as in the one defined in general:border_size
        border_size_1 = 13
        border_size_2 = -1

        # makes outer edges match rounding of the parent. Turn on / off to better understand. Default = on.
        natural_rounding = yes
    }
    #     hyprbars {
    #     # example config
    #     bar_height = 20
    #     bar_color = rgb(f0c997)
    #     # example buttons (R -> L)
    #     # hyprbars-button = color, size, on-click
    #     hyprbars-button = rgb(ff4040), 10, 󰖭, hyprctl dispatch killactive
    #     hyprbars-button = rgb(eeee11), 10, , hyprctl dispatch fullscreen 1
    #
    #     # cmd to run on double click of the bar
    #     on_double_click = hyprctl dispatch fullscreen 1
    # }
}

# # testing out a plugin here
#
plugin:imgborders {
    enabled = false
    # image = /home/hexogen/d-velopment/copy-dir/rivendell-hyprdots/assets/darkborder.png
    image = /home/hexogen/Downloads/border1.png
    sizes = 5,5,5,5 # left, right, top, bottom
    insets = 2,2,2,2 # left, right, top, bottom
    scale = 3
    smooth = false
    blur = true
}



##############################
### WINDOWS AND WORKSPACES ###
##############################

# See https://wiki.hyprland.org/Configuring/Window-Rules/ for more
# See https://wiki.hyprland.org/Configuring/Workspace-Rules/ for workspace rules

# Example windowrule v1
# windowrule = float, ^(kitty)$

# Rule to float the special class
# windowrule = float, size 800 600, center, title:ghosttyFloat

# Example windowrule v2
# windowrulev2 = float,class:^(kitty)$,title:^(kitty)$
###


###
# Ignore maximize requests from apps. You'll probably like this.
#windowrulev2 = suppressevent maximize, class:.*

# Fix some dragging issues with XWayland
#windowrulev2 = nofocus,class:^$,title:^$,xwayland:1,floating:1,fullscreen:0,pinned:0
```