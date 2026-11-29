---
title: "Скачать клиент и бета-центр"
description: "Скачайте нативный клиент VolnyVPN (Beta) или подключитесь прямо сейчас с импортом подписки в 1 клик на Windows, iOS, Android, macOS и Linux."
toc: true
---

Подключитесь к сети VolnyVPN на любом компьютере, смартфоне или планшете уже сегодня. Ваша персональная ссылка-подписка (`sub-url`) из бота [`@volnyvpn_bot`](https://t.me/volnyvpn_bot) одинаково работает как в **официальном клиенте VolnyVPN (Beta)**, так и в проверенных совместимых приложениях (**v2rayTun**, **Hiddify**, **Streisand** и **sing-box**).

{{< callout type="info" >}}
**Сначала получите ключ:** откройте [**@volnyvpn_bot**](https://t.me/volnyvpn_bot) в Telegram, скопируйте вашу ссылку `https://...` (или нажмите кнопку **Подключить в 1 клик**), затем выберите вашу платформу ниже.
{{< /callout >}}

## Загрузки по операционным системам

<div class="volny-os-grid not-prose">
  <div class="volny-os-card">
    <div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.65rem;">
        <strong style="font-size:1.15rem;">Windows</strong>
        <span class="volny-pill">x64 / ARM64</span>
      </div>
      <p style="font-size:0.9rem;opacity:0.85;margin-bottom:1rem;">
        Windows 10 и Windows 11 (22H2+). Поддержка виртуального адаптера Wintun (режим TUN), системного прокси и раздельного туннелирования для банков РФ.
      </p>
    </div>
    <div style="display:flex;flex-direction:column;gap:0.5rem;font-size:0.88rem;">
      <a href="https://t.me/volnyvpn_bot" target="_blank" rel="noreferrer" class="volny-btn-secondary" style="justify-content:center;padding:0.55rem 1rem;">VolnyVPN Native Beta (в боте)</a>
      <a href="/ru/docs/windows/" style="text-align:center;opacity:0.85;padding-top:0.25rem;">Инструкция Hiddify / v2rayTun для Windows →</a>
    </div>
  </div>

  <div class="volny-os-card">
    <div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.65rem;">
        <strong style="font-size:1.15rem;">iOS (iPhone и iPad)</strong>
        <span class="volny-pill">iOS 15+ / iPadOS</span>
      </div>
      <p style="font-size:0.9rem;opacity:0.85;margin-bottom:1rem;">
        Нативный системный туннель Apple Network Extension с бесшовным переходом Wi-Fi ↔ LTE/5G, маскировкой VLESS-Reality и ускорением Hysteria 2.
      </p>
    </div>
    <div style="display:flex;flex-direction:column;gap:0.5rem;font-size:0.88rem;">
      <a href="https://apps.apple.com/app/v2raytun/id6476628951" target="_blank" rel="noreferrer" class="volny-btn-secondary" style="justify-content:center;padding:0.55rem 1rem;">Установить v2rayTun (App Store)</a>
      <a href="https://apps.apple.com/app/streisand/id6450534064" target="_blank" rel="noreferrer" style="text-align:center;opacity:0.85;padding-top:0.25rem;">Альтернатива: Streisand в App Store →</a>
    </div>
  </div>

  <div class="volny-os-card">
    <div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.65rem;">
        <strong style="font-size:1.15rem;">Android</strong>
        <span class="volny-pill">APK и Google Play</span>
      </div>
      <p style="font-size:0.9rem;opacity:0.85;margin-bottom:1rem;">
        Android 9+ (ARM64 и armeabi-v7a), а также Android TV. Исключение российских банковских приложений и Госуслуг из VPN в пару касаний.
      </p>
    </div>
    <div style="display:flex;flex-direction:column;gap:0.5rem;font-size:0.88rem;">
      <a href="https://t.me/volnyvpn_bot" target="_blank" rel="noreferrer" class="volny-btn-secondary" style="justify-content:center;padding:0.55rem 1rem;">Скачать VolnyVPN ARM64 APK</a>
      <a href="https://play.google.com/store/apps/details?id=com.v2raytun.android" target="_blank" rel="noreferrer" style="text-align:center;opacity:0.85;padding-top:0.25rem;">Совместимые: v2rayTun / Hiddify в Play →</a>
    </div>
  </div>

  <div class="volny-os-card">
    <div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.65rem;">
        <strong style="font-size:1.15rem;">macOS</strong>
        <span class="volny-pill">Apple Silicon и Intel</span>
      </div>
      <p style="font-size:0.9rem;opacity:0.85;margin-bottom:1rem;">
        macOS 13 Ventura, Sonoma и Sequoia (`M1–M4` Universal2 и `x86_64`). Управление из строки меню, полноценный TUN-интерфейс и защита от утечек DNS.
      </p>
    </div>
    <div style="display:flex;flex-direction:column;gap:0.5rem;font-size:0.88rem;">
      <a href="https://apps.apple.com/app/v2raytun/id6476628951" target="_blank" rel="noreferrer" class="volny-btn-secondary" style="justify-content:center;padding:0.55rem 1rem;">v2rayTun / Hiddify для macOS</a>
      <a href="/ru/docs/macos-linux/" style="text-align:center;opacity:0.85;padding-top:0.25rem;">Настройка macOS и TUN-режима →</a>
    </div>
  </div>

  <div class="volny-os-card">
    <div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:0.65rem;">
        <strong style="font-size:1.15rem;">Linux</strong>
        <span class="volny-pill">x86_64 / ARM64</span>
      </div>
      <p style="font-size:0.9rem;opacity:0.85;margin-bottom:1rem;">
        Ubuntu, Debian, Fedora, Arch и NixOS. Доступны десктопная сборка VolnyVPN `.tar.gz`, графический AppImage и фоновый демон `sing-box` для `systemd`.
      </p>
    </div>
    <div style="display:flex;flex-direction:column;gap:0.5rem;font-size:0.88rem;">
      <a href="https://t.me/volnyvpn_bot" target="_blank" rel="noreferrer" class="volny-btn-secondary" style="justify-content:center;padding:0.55rem 1rem;">VolnyVPN Linux x86_64 Beta</a>
      <a href="/ru/docs/macos-linux/#linux-setup" style="text-align:center;opacity:0.85;padding-top:0.25rem;">Инструкция CLI, AppImage и systemd →</a>
    </div>
  </div>
</div>

---

## Мгновенный импорт подписки в 1 клик (работает уже сегодня)

Пока нативный клиент VolnyVPN проходит поэтапный релиз в магазинах приложений, `@volnyvpn_bot` выдаёт кнопки **глубоких ссылок (deep-link)** для автоматического добавления подписки без ручного редактирования файлов:

| Платформа | Нативный клиент VolnyVPN | Рекомендуемые клиенты (1 клик) | Схема автоимпорта |
| :--- | :--- | :--- | :--- |
| **Windows 10 / 11** | Открытая бета (`x64` / `ARM64`) | **Hiddify** · **v2rayTun** · **Throne / Nekoray** | `hiddify://import/<sub-url>` |
| **iOS / iPadOS** | Поэтапный доступ в TestFlight | **v2rayTun** · **Streisand** · **Sing-Box VT** | `v2raytun://import/<sub-url>` |
| **Android / Android TV** | Подписанный `arm64-v8a` APK Beta | **v2rayTun** · **Hiddify** | `v2raytun://import/<sub-url>` |
| **macOS (`arm64` / `x64`)** | macOS Universal Beta | **v2rayTun** · **Hiddify** · **Streisand (M1–M4)** | `v2raytun://import/<sub-url>` |
| **Linux (`x86_64` / `arm64`)** | Портативный архив `.tar.gz` Beta | **Hiddify AppImage** · **sing-box CLI** | `hiddify://import/<sub-url>` |

## Проверка контрольных сумм SHA-256

Все официальные установочные пакеты VolnyVPN сопровождаются файлом `SHA256SUMS` и архивом лицензионных уведомлений открытого кода.

{{< tabs >}}
  {{< tab name="Windows PowerShell" selected=true >}}
```powershell
Get-FileHash .\VolnyVPN-Setup-x64.exe -Algorithm SHA256
```
Сверьте полученный `Hash` со значением из `SHA256SUMS` в описании релиза в `@volnyvpn_bot`.
  {{< /tab >}}
  {{< tab name="Терминал Linux / macOS" >}}
```bash
sha256sum -c SHA256SUMS --ignore-missing
```
Убедитесь, что напротив скачанного архива выводится статус `OK`.
  {{< /tab >}}
{{< /tabs >}}

## Следующие шаги

{{< cards cols="3" >}}
  {{< card link="/ru/docs/" title="Быстрый старт за 60 секунд" subtitle="Пошаговое подключение от Telegram-бота до защищённого туннеля." icon="lightning-bolt" >}}
  {{< card link="/ru/docs/windows/" title="Настройка Windows" subtitle="Режимы TUN и системного прокси, обход для сайтов РФ и Защитник Windows." icon="desktop-computer" >}}
  {{< card link="/ru/docs/mobile/" title="Настройка iOS и Android" subtitle="Импорт в 1 клик, работа в фоне без обрывов и советы для LTE/5G." icon="device-mobile" >}}
{{< /cards >}}
