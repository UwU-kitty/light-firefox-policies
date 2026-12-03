# 🦊 Light Firefox Policies

A straightforward, system-level configuration to disable telemetry and AI features in vanilla Firefox, without the need for third-party forks.

---

## 🇺🇸 ENGLISH

### About Policies
Firefox has a built-in policy system that allows administrators to disable or enable specific settings for all users at the system level. You can view the official documentation by typing `about:policies#documentation` in the Firefox address bar, or by visiting the [Mozilla Policy Templates reference](https://firefox-admin-docs.mozilla.org/reference/policies/). 

This repository provides a clean, minimal `policies.json` configuration designed to completely disable telemetry, data collection, and generative AI features.

### Installation
Run the following command to download the configuration file to the required system directory:
```bash
sudo curl -#Lo /usr/lib/firefox/distribution/policies.json https://raw.githubusercontent.com/UwU-kitty/light-firefox-policies/refs/heads/main/policies.json
```

**Important:** To ensure the policies are applied correctly (especially after changes or updates), it is highly recommended to clear the Firefox startup cache:
```bash
rm -rf ~/.cache/mozilla/firefox/*/startupCache
```

After that, restart Firefox and verify that the policies are successfully active by visiting `about:policies#active`.

### Uninstallation
If you ever need to revert to the default Firefox behavior, simply remove the policy file:
```bash
sudo rm /usr/lib/firefox/distribution/policies.json
```
*(Don't forget to clear the startup cache again and restart Firefox).*

### ⚠️ Troubleshooting & Note for Linux Beginners
This repository is designed to simplify Firefox hardening. However, if you are new to Linux, you might eventually forget that this system-level policy is active and wonder why a specific new feature (like a browser AI tool or certain sync options) isn't working. 

To make your life easier and prevent frustration, a helper script is included to quickly toggle these policies. 

1. First, clone this repository to a safe folder in your home directory:
```bash
git clone https://github.com/UwU-kitty/light-firefox-policies.git ~/firefox-policies-rescue
cd ~/firefox-policies-rescue
chmod +x for-smurf
```

2. To **remove** the policies (restore default Firefox behavior):
```bash
sudo ./for-smurf rm
```

3. To **re-apply** the policies later:
```bash
sudo ./for-smurf cp
```

---

## 🇷🇺 РУССКИЙ

### О политиках
В Firefox есть система политик, позволяющая отключать или включать определённые настройки для всех пользователей на уровне системы. Вы можете просмотреть эти настройки, введя `about:policies#documentation` в адресной строке или перейдя по ссылке [Mozilla Policy Templates](https://firefox-admin-docs.mozilla.org/reference/policies/). Этот репозиторий предоставляет простую конфигурацию, полностью отключающую функции телеметрии и ИИ.

### Помощь с установкой
Эта команда загрузит файл в нужный системный каталог:
```bash
sudo curl -#Lo /usr/lib/firefox/distribution/policies.json https://raw.githubusercontent.com/UwU-kitty/light-firefox-policies/refs/heads/main/policies.json
```

**Важно:** По техническим особенностям Firefox, для гарантированного применения политик необходимо очистить кэш запуска в домашней папке:
```bash
rm -rf ~/.cache/mozilla/firefox/*/startupCache
```

После этого перезапустите Firefox и проверьте применение политик по ссылке `about:policies#active`.

### Удаление
Если по какой-то причине вам понадобится вернуть браузер к исходному состоянию, просто удалите файл политик:
```bash
sudo rm /usr/lib/firefox/distribution/policies.json
```
*(Не забудьте также очистить кэш и перезапустить браузер).*

### ⚠️ Предупреждение и помощь для новичков
Данный репозиторий создан для упрощения настройки Firefox. Однако, если вы еще новичок в Linux, есть риск, что со временем вы забудете о существовании этого файла. А потом будете удивляться или злиться, почему какая-то новая функция "не работает". 

Чтобы этого избежать, в репозиторий добавлен вспомогательный скрипт для быстрого управления файлом.

1. Сначала склонируйте репозиторий в надежную папку:
```bash
git clone https://github.com/UwU-kitty/light-firefox-policies.git ~/Если-сломался-файрфокс-то-читай-README
cd ~/Если-сломался-файрфокс-то-читай-README
chmod +x for-smurf
```

2. Чтобы **удалить** политики (вернуть стандартное поведение Firefox):
```bash
sudo ./for-smurf rm
```

3. Чтобы **вернуть** их обратно, когда разберетесь:
```bash
sudo ./for-smurf cp
```

Всем удачи! 🚀
