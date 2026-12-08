> Idiomas: [🇺🇸 Inglés](https://github.com/LuisMiSanVe/RandomWWE/blob/main/README.md) | [🇪🇸 Español](https://github.com/LuisMiSanVe/RandomWWE/blob/main/README.es.md) | [🇯🇵 Japonés](https://github.com/LuisMiSanVe/RandomWWE/blob/main/README.jp.md)
# 🖼️ Wayland Wallpaper Engine Aleatorio
[![Shell](https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)]()
[![Arch](https://img.shields.io/badge/Arch-%231793d1.svg?style=for-the-badge&logo=Arch%20Linux&logoColor=ffffff)](https://archlinux.org/)
[![Gnome](https://img.shields.io/badge/Gnome-%23ffffff.svg?style=for-the-badge&logo=GNOME&logoColor=000000)](https://www.gnome.org/)

Selecciona un fondo de pantalla aleatorio cada X minutos para Wayland Wallpaper Engine.

## 📝 Explicación de Tecnología
Un contador ejecuta un servicio en segundo plano que cada X minutos (elegidos por el usuario) cambia a un fondo de pantalla aleatorio de tu cuenta de Wallpaper Engine.

## 📋 Prerequisitos
Necesitas tener instalado el comando `WWE`, puedes conseguirlo instalando [Wayland Wallpaper Engine](https://github.com/BhuwanJoshi-01/wayland-wallpaperengine).\
Tambien debes cumplir los requisitos de `WWE`, como tener Wallpaper Engine instalado en Steam.

Tu entorno de escritorio **debe** usar una sesión de Wayland, *GNOME* es compatible.

## 🛠️ Instalación
Crea o clona el script `random-wallpaper.sh` en la carpeta que elijas y dale permisos de ejecución:
```
chmod +x ~/route/to/random-wallpaper.sh
```

Ahora, dentro de la carpeta de `systemd`, donde todos los servicios están guardados, crea o clona `random-wallpaper.service`.

> [!NOTE]
> Asegurate de cambiar `/route/to/...` a tu ruta actual.

Dentro de esa misma carpeta crea o clona `random-wallpaper.timer`.

Ahora, inicia el contador:
```
systemctl --user daemon-reload
systemctl --user enable --now random-wallpaper.timer
```

## 🎨 Opciones de Personalización
Puedes cambiar el intervalo en minutos en `random-wallpaper.timer`.

Despues de cambiarlo, ejecuta estos comandos para aplicarlo:
```
systemctl --user daemon-reload
systemctl --user restart random-wallpaper.timer
```

## 💻 Tecnologías usadas
- Lenguaje de programación: Shell Bash
- Probado en: [Manjaro](https://manjaro.org/)
- Otros: [Wayland Wallpaper Engine](https://github.com/BhuwanJoshi-01/wayland-wallpaperengine)
- IDE Recomendado: [Gedit](https://help.gnome.org/users/gedit/stable/gedit-quickstart.html.en)
