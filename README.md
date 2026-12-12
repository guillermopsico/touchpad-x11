# touchpad-x11

Alterna el modo de entrada táctil de **Termux:X11** entre **trackpad** (el dedo mueve
un cursor, como el touchpad de una notebook) y **toque directo** (el clic cae donde
tocás). Pensado para usar el escritorio XFCE sobre Termux:X11 **sin mouse**.

Cambia la preferencia `touchMode` de `com.termux.x11` por el bridge **adb-local** y
reconecta el frontend (la sesión X/XFCE del proot sobrevive, porque el server X es un
proceso aparte).

| modo | `touchMode` | comportamiento |
|------|-------------|----------------|
| `on`  | `1` (Trackpad)        | arrastrás el dedo = movés el cursor; tap = clic; 2 dedos tap = clic derecho; 2 dedos arrastrar = scroll |
| `off` | `2` (toque directo)   | el clic cae exactamente donde tocás (default) |

## Uso

```sh
touchpad on       # trackpad (para cuando NO tenés mouse)
touchpad off      # toque directo
touchpad status   # ver en cuál estás
```

El cambio **se aplica al traer Termux:X11 al frente** (el script ya lo hace con `am start`).

## Instalación

Requisitos: `adb` (paquete `android-tools`) y el bridge **adb-local** activo
(depuración inalámbrica conectada a `127.0.0.1`). `termux-toast` (de `termux-api`) es
opcional, solo para el aviso en pantalla. La app `com.termux.x11` tiene que ser
*debuggable* para que `run-as` pueda editar sus preferencias.

Copiá el script a un directorio del `PATH` y hacelo ejecutable:

```sh
install -m755 touchpad ~/bin/touchpad        # en Termux
# o, en el proot Debian:
install -m755 touchpad /usr/local/bin/touchpad
```

### Botones en Termux:Widget

Con **Termux:Widget** instalado, copiá los dos accesos a `~/.shortcuts/` y agregá el
widget a la pantalla de inicio: quedan los botones **Touchpad ON** y **Touchpad OFF**.

```sh
mkdir -p ~/.shortcuts
cp "shortcuts/Touchpad ON" "shortcuts/Touchpad OFF" ~/.shortcuts/
chmod +x "~/.shortcuts/Touchpad ON" "~/.shortcuts/Touchpad OFF"
```

## Notas

- No necesita root; usa `run-as` (app debuggable) + `am` vía adb-local.
- El serial del device se autodetecta (`127.0.0.1:PORT` o `emulator-5554`).
- Si el cursor en trackpad se mueve muy lento en una pantalla grande, activá
  `scaleTouchpad=true` en las preferencias de Termux:X11.
