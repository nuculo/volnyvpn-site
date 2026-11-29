---
title: "Настройка на macOS и Linux"
linkTitle: "macOS и Linux"
weight: 4
description: "Установка и тонкая настройка VolnyVPN на macOS (Apple Silicon и Intel) и Linux: графические клиенты, sing-box CLI и права TUN для systemd."
---

VolnyVPN стабильно работает на компьютерах **Mac (`M1–M4` и Intel)** и рабочих станциях или серверах **Linux (`x86_64` и `aarch64`)** как в графическом режиме, так и из командной строки.

## Настройка на macOS (Ventura, Sonoma и Sequoia)

{{% steps %}}

### Шаг 1: Установите универсальный клиент для macOS

Установите [**v2rayTun для macOS**](https://apps.apple.com/app/v2raytun/id6476628951) из Mac App Store либо скачайте **Hiddify / VolnyVPN macOS Beta** в разделе [**Скачать**](/ru/download/).

### Шаг 2: Разрешите сетевое расширение (Network Extension)

При первом подключении macOS запросит разрешение на установку сетевого расширения в **Системные настройки → Основные → Объекты входа и расширения → Сетевые расширения**. Нажмите **Разрешить** и подтвердите Touch ID.

### Шаг 3: Импортируйте `sub-url` и включите режим TUN

Вставьте вашу ссылку-подписку из [`@volnyvpn_bot`](https://t.me/volnyvpn_bot). Рекомендуем включить **TUN-режим**, чтобы через туннель автоматически работали не только браузеры, но и терминал (`git`, `curl`, Homebrew, Cursor/VS Code и Docker).

{{% /steps %}}

{{< callout type="info" >}}
**Запуск бета-сборок `.dmg` вне App Store:** если macOS Gatekeeper блокирует неподписанный тестовый архив, выполните в Терминале команду `xattr -cr /Applications/VolnyVPN.app` после копирования программы в `/Applications`.
{{< /callout >}}

---

## Настройка на Linux {#linux-setup}

В дистрибутивах Ubuntu, Debian, Fedora, Arch и NixOS вы можете использовать **графический клиент** (бета-сборка VolnyVPN `.tar.gz` / Hiddify AppImage) либо системную службу **`sing-box` в `systemd`**.

{{< tabs >}}
  {{< tab name="Графический интерфейс (GNOME / KDE)" selected=true >}}
1. Скачайте архив **VolnyVPN Linux `x86_64` Beta** (или `.AppImage` клиента Hiddify) на странице [**Скачать**](/ru/download/) и проверьте `SHA256SUMS`.
2. Установите системные зависимости трея и FUSE (для Ubuntu / Debian):
   ```bash
   sudo apt update && sudo apt install -y libayatana-appindicator3-1 libfuse2 iproute2
   ```
3. **Системный прокси против TUN в Linux:**
   - **Системный прокси** автоматически прописывает параметры в GNOME (`gsettings` / `org.gnome.system.proxy`) без прав `root`, что удобно для браузеров и мессенджеров.
   - **Режим TUN** поднимает виртуальный интерфейс `tun0` для всей системы. Чтобы ядро не запрашивало пароль `sudo` при каждом запуске, один раз выдайте бинарному файлу привилегию `CAP_NET_ADMIN`:
     ```bash
     sudo setcap cap_net_admin,cap_net_bind_service=+ep ./volnyvpn-core
     ```
  {{< /tab >}}
  {{< tab name="Консольный режим (sing-box + systemd)" >}}
Для серверов, роутеров на базе Linux и разработчиков без GUI используйте официальное ядро `sing-box` (`>= 1.10`):

1. Установите `sing-box` из официального репозитория:
   ```bash
   curl -fsSL https://sing-box.app/install.sh | sudo sh
   ```
2. Экспортируйте конфигурацию из вашей подписки в `/etc/sing-box/config.json` и ограничьте права чтения файла (`sudo chmod 600 /etc/sing-box/config.json`).
3. Запустите и добавьте службу в автозагрузку:
   ```bash
   sudo systemctl enable --now sing-box
   sudo journalctl -u sing-box -f
   ```
4. Проверьте внешний IP и локацию выходного узла:
   ```bash
   curl -4s https://cloudflare.com/cdn-cgi/trace | grep -E "ip=|loc="
   ```
  {{< /tab >}}
{{< /tabs >}}

## DNS и `systemd-resolved` в Linux

- Убедитесь, что устройство `/dev/net/tun` доступно (`ls -l /dev/net/tun`; в LXC/Proxmox контейнерах разрешите `c 10:200 rwm`).
- Профили VolnyVPN используют `auto_route` и перехват DNS внутри туннеля, исключая утечку открытых UDP-запросов `:53` к DNS-серверу вашего провайдера через `systemd-resolved`.
