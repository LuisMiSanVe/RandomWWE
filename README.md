> Languages: [🇺🇸 English](https://github.com/LuisMiSanVe/RandomWWE/blob/main/README.md) | [🇪🇸 Spanish](https://github.com/LuisMiSanVe/RandomWWE/blob/main/README.es.md) | [🇯🇵 Japanese](https://github.com/LuisMiSanVe/RandomWWE/blob/main/README.jp.md)
# 🖼️ Random Wayland Wallpaper Engine
[![Shell](https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)]()
[![Arch](https://img.shields.io/badge/Arch-%231793d1.svg?style=for-the-badge&logo=Arch%20Linux&logoColor=ffffff)](https://archlinux.org/)
[![Gnome](https://img.shields.io/badge/Gnome-%23ffffff.svg?style=for-the-badge&logo=GNOME&logoColor=000000)](https://www.gnome.org/)

Service that places a random wallpaper each X minutes for Wayland Wallpaper Engine.

## 📝 Technology Explanation
A timer starts a service on the background each X minutes (user picked) that changes to a random wallpaper of your Wallpaper Engine account.

## 📋 Prerequisites
You need to have installed the `WWE` command, you can get it installing [Wayland Wallpaper Engine](https://github.com/BhuwanJoshi-01/wayland-wallpaperengine).\
You must also fulfill some of the `WEE` prerequisites, like having Wallpaper Engine installed on Steam.

Your desktop enviroment **must** use a Wayland session, *GNOME* is compatible.

## 🛠️ Setup
Create or clone the `random-wallpaper.sh` script to a folder you choose and give it execution permissions.
```
chmod +x ~/route/to/random-wallpaper.sh
```

Then, inside the `systemd` folder, where all services are stored, create or clone `random-wallpaper.service`.

> [!NOTE]
> Make sure to change the `/route/to/...` to your actual route.

Inside that same folder now create or clone the `random-wallpaper.timer`.

Now, start the timer:
```
systemctl --user daemon-reload
systemctl --user enable --now random-wallpaper.timer
```

## 🎨 Customization Options
You can change the minutes interval in `random-wallpaper.timer`.

After you change it, run this commands to apply it:
```
systemctl --user daemon-reload
systemctl --user restart random-wallpaper.timer
```

## 💻 Technologies Used
- Programming Language: Shell Bash
- Tested OS: [Manjaro](https://manjaro.org/)
- Other: [Wayland Wallpaper Engine](https://github.com/BhuwanJoshi-01/wayland-wallpaperengine)
- Recommended IDE: [Gedit](https://help.gnome.org/users/gedit/stable/gedit-quickstart.html.en)
