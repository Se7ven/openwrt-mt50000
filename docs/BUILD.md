[**Русский**](BUILD.md) · [**English**](en/BUILD.md)

# Локальная сборка

## 1. Требования

* Linux (проверено на Ubuntu 22.04/24.04), ~100 ГБ свободного места, 8 ГБ RAM;
* тулчейн для сборки OpenWrt ставится автоматически, дополнительно нужен только host-компилятор.

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
    build-essential clang flex bison g++ gawk gcc-multilib \
    gettext git libncurses-dev libssl-dev python3 python3-setuptools \
    rsync swig unzip zlib1g-dev file wget
```

## 2. Сборка

### 2.1 Vanilla (upstream)

```bash
./scripts/build.sh \
    --workdir "$PWD/build" \
    --source upstream \
    --ref main \
    --switch-driver dsa \
    --profile full \
    --jobs "$(nproc)"
```

`--ref` принимает ветку, тег или SHA. Для веток, где ядро не 6.18, in-tree DSA-драйвер
не применится — используйте `--switch-driver swconfig` (см. ниже) или ветку `main`.

### 2.2 GL.iNet (ветка `mt5000`)

```bash
./scripts/build.sh \
    --workdir "$PWD/build-gl" \
    --source glinet \
    --ref mt5000 \
    --switch-driver dsa \
    --profile full \
    --jobs "$(nproc)"
```

### 2.3 Повторная сборка (кэш)

`scripts/build.sh` переиспользует каталог `--workdir`: дерево OpenWrt, `dl/` (исходники пакетов)
и toolchain остаются на месте. Для полной пересборки:

```bash
rm -rf build/openwrt/{staging_dir,build_dir,tmp}   # сбросить только сборочные каталоги
rm -rf build/openwrt/.config                         # сбросить конфиг
```

Полная очистка: `rm -rf build`.

## 3. Что делает `scripts/build.sh`

1. **fetch** — клонирует исходники (`--source`, `--ref`).
2. **patches** — применяет серию из `patches/<flavour>/series`:
   * `apply` — патч к дереву (`git apply` → `git apply -3` → `patch --fuzz=3`);
   * `pending` — kernel-патч копируется в `target/linux/generic/pending-<версия ядра>/`,
     имя каталога определяется автоматически по дереву;
   * `require-series` — проверяет, что версия ядра дерева совпадает с требуемой
     (сейчас 6.18). При несовпадении в строгом режиме сборка падает с понятным сообщением.
3. **runtime** — добавляет пакет `glinet-mt5000-defaults` с дефолтами GL.iNet.
4. **feeds** — `scripts/feeds update -a && scripts/feeds install -a`.
5. **config** — `scripts/gen-config.sh`: `make defconfig` + merge buildinfo/фрагментов + `make defconfig` + проверка, что
обязательные пакеты устройства уцелели (см. §4.1).
6. **build** — `make download -jN` и `make -jN V=s`.
7. **artifacts** — `scripts/collect-artifacts.sh` складывает образы в `<workdir>/out/`.

## 4. Конфигурация сборки

### 4.1 Слои

```
config/buildinfo/<flavour>.config.buildinfo   # обязательное
config/fragments/*.config                     # опциональное (алфавитный порядок)
+ рантайм-добавки (glinet-mt5000-defaults, kmod-rtl8366ub для swconfig)
```

Скрипт `gen-config.sh` мержит слои через `scripts/merge-config.py` (собственная реализация,
потому что в upstream в 2026 году убрали режим `diffconfig.sh -m`), а затем запускает
`make defconfig`, который разруливает зависимости и отбрасывает неизвестные символы.
Неизвестные символы (например, `luci-app-openvpn` в новом LuCI, где его переименовали
в `luci-proto-openvpn`) игнорируются с предупреждением — поэтому в фрагментах оставлены
оба варианта написания.

Устройство должно быть выбрано в `.config` **до первого** `make defconfig` (`gen-config.sh`
записывает выбор сам): пакеты устройства (`DEVICE_PACKAGES`) попадают в конфигурацию через
опцию `default DEFAULT_<package>` выбранного профиля, а kconfig не применяет такой default
к символу, у которого в `.config` уже есть явное значение. При пустом `.config`
(свежий checkout, как в CI) первое разрешение выбирает другой профиль, и записанные им
значения «is not set» переживают финальное разрешение - образ молча теряет эти пакеты;
именно так однажды исчезли драйвер и прошивка встроенного 2.5G PHY WAN-порта. Поэтому
скрипт проверяет результат разрешения: пакеты, без которых устройство не работает
(`kmod-phy-mediatek-2p5g`, `mt7987-2p5g-phy-firmware`), обязаны остаться выбранными, иначе
сборка прерывается; пакеты, которые этот tree знает, но которые всё равно отброшены,
выводятся как предупреждение.

### 4.2 Свой набор пакетов

Создайте файл, например `config/fragments/60-my.config`:

```
CONFIG_PACKAGE_luci-app-tailscale-community=y
CONFIG_PACKAGE_kmod-dummy=y
```

и подключите его:

```bash
./scripts/build.sh --workdir build --source upstream --ref main --profile custom \
                    --fragment config/fragments/60-my.config
```

Либо просто добавьте его в `config/fragments/` — при `--profile full` подхватятся все файлы.

### 4.3 «Минимальный» образ

```bash
./scripts/build.sh ... --profile minimal
```

Остаётся только target + обязательные пакеты (dnsmasq, firewall4, LuCI, базовые kmod).

## 5. Режим `swconfig`
```bash
./scripts/build.sh ... --switch-driver swconfig
```

Скрипт `apply-patches.sh` клонирует `https://github.com/gl-inet/gl-rtl8366ub` в
`package/kernel/rtl8366ub` и вырезает из его Makefile установку диагностического скрипта
(в upstream-репозитории этого файла нет, сборка падала бы на `INSTALL_BIN`).

Рантайм-конфиг при этом берётся из `config/runtime/swconfig/` — он повторяет раскладку
коммутатора из стоковой прошивки GL.iNet 4.9.0:

```
switch0:  порт 0 → LAN1, порт 1 → LAN2, порт 17 (CPU) → eth0
LAN:      eth0.1 (CPU-порт коммутатора)
WAN:      eth1 (внутренний PHY)
```

Эта раскладка прописывается в `board.d/02_network` (патч `0003s-...-swconfig.patch`),
поэтому в режиме `swconfig` дополнительных uci-defaults для коммутатора не требуется.

> ⚠️ Out-of-tree драйвер написан под старые ядра; на ядре 6.18 он может не собраться.
> В таком случае используйте `--switch-driver dsa` на ветке с ядром 6.18.
> Обратная ситуация тоже возможна: драйвер не собирается на 6.12 —
> тогда нужен `dsa` и ветка с ядром 6.18.

## 6. Пересборка серии патчей

Если upstream обновился и патчи перестали применяться:

```bash
./tools/regen-patches.sh
git diff patches/vanilla/
```

Скрипт заново скачивает базу (`openwrt/openwrt@main`) и изменения
(`GLiNet-Tech/openwrt@mt5000`) и пересобирает `patches/vanilla/*.patch`.

### 6.1. Kernel-патчи (драйвер RTL8366UB)

Kernel-патчи применяются сборкой ядра командой `patch -p1`: если ядро в ветке
обновилось, их контекст перестаёт совпадать и сборка падает в
`toolchain/kernel-headers`. Чтобы этого не ждать:

* **до сборки** выполняется предполётная проверка
  (`scripts/verify-kernel-patches.sh`, вызывается из `scripts/build.sh` после
  `make download`): она распаковывает ядро, применяет относящиеся к нашим
  файлам kernel-патчи OpenWrt и проверяет наши патчи. Проверка занимает
  несколько минут и экономит часы сборки; отключается `--skip-verify`;
* **перегенерировать** патч под новое ядро:

```bash
# в дереве OpenWrt должен лежать тарбол ядра: make download
./tools/regen-kernel-patches.sh --tree /path/to/openwrt
git diff patches/vanilla/kernel/
```

Скрипт сам определяет версию ядра (`target/linux/generic/kernel-<series>`),
применяет kernel-патчи OpenWrt и наши `990-01`/`990-02`, после чего
пересобирает `990-03` (фикс гонки в `mtk_eth_soc.c`) под актуальный код ядра.
Если фикс уже влит в ядро upstream (так стало в linux 6.18.60), скрипт вместо
этого удаляет локальный `990-03` — его запись нужно убрать из
`patches/vanilla/series`.

> Номера `990-xx` выбраны с запасом: kernel-патчи применяются в алфавитном
> порядке, и наши должны идти **после** всех штатных патчей OpenWrt
> (сейчас максимальный номер в `pending-6.18` — 936, в `backport-6.18` — 942).

## 6.2. Релизы и имена файлов

Каждый билд получает идентификатор (он же тег GitHub-релиза и префикс имён файлов):

```
mt5000-<источник>-<ветка/тег>-<драйвер свитча>-<YYYYMMDD-HHMM UTC>
```

Например:

```
mt5000-upstream-main-dsa-20261021-1432
mt5000-glinet-mt5000-swconfig-20261021-1432
```

Штамп времени можно задать вручную (иначе берётся текущее время UTC):

```bash
./scripts/build.sh --workdir build --source upstream --ref main --stamp 20261021-1432
```

В каталоге вывода появляются:

| Файл | Содержимое |
|---|---|
| `mt5000-…-<stamp>-openwrt-…-sysupgrade.bin` | образ для sysupgrade |
| `mt5000-…-<stamp>-openwrt-…-factory.bin` | полный образ для U-Boot |
| `mt5000-…-<stamp>.config` / `.config.buildinfo` | конфигурация сборки |
| `build-info.txt` | сводка: источник, ref, коммит, драйвер, ядро, дата |
| `release.md` | описание релиза (таблица параметров) |
| `release.json` | тег, имя и параметры релиза в машинном виде |
| `SHA256SUMS` | контрольные суммы |

Создать такой же релиз локально (в GitHub CLI):

```bash
gh release create "$(python3 -c "import json;print(json.load(open('build/out/release.json'))['tag'])")" \
    build/out/* --title "..." --notes-file build/out/release.md
```

## 7. Отладка
```bash
# применить патчи вручную к локальному дереву
./scripts/apply-patches.sh --tree /path/to/openwrt --series patches/vanilla/series --strict

# посмотреть, что именно изменилось
cd /path/to/openwrt && git status && git diff

# пересобрать только конфиг
cd /path/to/openwrt && make defconfig && \
  python3 ../scripts/merge-config.py --config .config \
          --merge ../config/buildinfo/vanilla.config.buildinfo && \
  make defconfig
```

Частые проблемы:

| Симптом | Причина |
|---|---|
| `the MT5000 device is not selected in .config` | в `.config` остался выбранным другой профиль: target/subtarget/устройство — члены Kconfig-`choice`, и `make defconfig` сохраняет старого члена choice. `scripts/merge-config.py` снимает остальных членов автоматически (`--kconfig tmp/.config-target.in`), но если файл сгенерированной Kconfig отсутствует — снимите старый символ вручную: `# CONFIG_TARGET_mediatek_filogic_DEVICE_openwrt_one is not set` |
| `patch does not apply` | upstream изменил контекст — прогоните `tools/regen-patches.sh` |
| `Patch failed! Please fix .../990-0x-...` | ядро обновилось и контекст kernel-патча не совпал: для `990-03` — `tools/regen-kernel-patches.sh --tree <openwrt>` (см. §6.1, он же удаляет `990-03`, если фикс уже в ядре); для `990-01`/`990-02` — ребейс hunks на новый main вручную (`include/net/dsa.h`, `mtk_ppe_offload.c` меняются чаще всего); предварительно ловится проверкой `scripts/verify-kernel-patches.sh` |
| `kernel series mismatch` | ветка не 6.18 — нужен `--switch-driver swconfig` (для `dsa` ошибка выглядит как `... needs kernel 6.18, but the tree uses 6.12`) |
| `unknown package` в `filogic.mk` | в ветке нет `mt7987-2p5g-phy-firmware` — берите `main` |
| не собирается `kmod-rtl8366ub` | out-of-tree драйвер не совместим с новым ядром → `dsa` |
| `luci-app-*` не появился | пакет переименован, см. `config/fragments/40-luci.config` |
| пакет `glinet-mt5000-defaults` не создан | в `package/glinet-mt5000-defaults/Makefile` не хватает `include $(INCLUDE_DIR)/package.mk` |
| `Package/glinet-mt5000-defaults is missing the VERSION field` | OpenWrt 2026 (сборка через `apk`) требует у пакета поля `TITLE`, `CATEGORY`, `SECTION` и `VERSION` — они задаются в `scripts/install-runtime.sh` |
| `No targets specified and no makefile found` (в `build_dir/...//.built`) | `PKG_NAME`/`PKG_VERSION` должны быть заданы **до** `include $(INCLUDE_DIR)/package.mk`: `include/package.mk` вычисляет `PKG_BUILD_DIR` в момент включения. Пакет без исходников также должен объявлять пустой `Build/Compile` и `Build/Prepare` (как `package/base-files`) |
| `label '...' defined but not used [-Werror=unused-label]` | в kernel-патче осталась метка, на которую никто не переходит — перегенерируйте патч (`tools/regen-kernel-patches.sh`) |
| `CMake Error: File .../build_dir/hostpkg/libubox-<date>/ubox.pc.in does not exist` (падает `ERROR: package/libs/libubox [host] failed to build`) | временная поломка upstream, к нашему репозиторию отношения не имеет: в libubox `8d82a5f` (2026-11-27) в `CMakeLists.txt` остался `CONFIGURE_FILE(ubox.pc.in ...)`, хотя файл уже переименовали в `libubox.pc.in`. Починено в libubox `1844187`, в main OpenWrt — с 2026-11-27 13:23 UTC: достаточно перезапустить сборку, head подтянется. Если нужна воспроизводимость — запустите workflow с `ref` на заведомо рабочий коммит |
| WAN не поднимается: линка нет, `ip link`/`ethtool eth1` показывают `NO-CARRIER` | WAN этого устройства - встроенный 2.5G PHY SoC (`gmac1` -> `phy15` в DTS), ему нужны `kmod-phy-mediatek-2p5g` и `mt7987-2p5g-phy-firmware` (файлы `/lib/firmware/mediatek/mt7987/i2p5ge-phy-*.bin`), без них PHY не инициализируется. Проверить в образе: `opkg list-installed | grep 2p5g` и `ls /lib/firmware/mediatek`. Пакеты закреплены в `config/buildinfo/*.config.buildinfo`; `gen-config.sh` выбирает устройство до первого `make defconfig` и проверяет эти пакеты в конце (см. §4.1). Если такой образ уже прошит: `opkg install kmod-phy-mediatek-2p5g mt7987-2p5g-phy-firmware` (нужен доступный feeds-репозиторий) либо перепрошить образ из сборки после исправления |
| В образе нет `luci-i18n-*-ru`, интерфейс LuCI остался на английском | переводы LuCI объявлены как `HIDDEN` в `luci.mk`: у них нет пункта меню, значение берётся из `default LUCI_LANG_<lang>`, поэтому `CONFIG_PACKAGE_luci-i18n-base-ru=y` не работает. Язык включается одной строкой: `CONFIG_LUCI_LANG_ru=y` (она стоит в `config/fragments/40-luci.config`) — подтягиваются переводы всех установленных пакетов LuCI |
| `gen-config.sh` предупреждает `packages that the configuration asks for but that are not selected: ...` | какой-то слой конфигурации просит пакет, который `make defconfig` не выбрал: пакет переименован upstream, относится к неустановленному фиду или не выполнен его `DEPENDS`. Имя проверяется в сгенерированном `tmp/.config-package.in` дерева OpenWrt; строку с несуществующим именем нужно убрать. Пакеты, без которых образ нерабочий, вынесены в `REQUIRED_PACKAGES` в `scripts/gen-config.sh` — их отсутствие останавливает сборку |
| Пакет `kmod-...` установлен, но в нём только `/etc/modules.d/...`, файла `.ko` нет | алгоритм уже встроен в ядро: `target/linux/generic/config-6.18` и `target/linux/mediatek/filogic/config-6.18` задают его как `=y` (например, `CONFIG_CRYPTO_CTR/GCM/CCM/GHASH`, `CONFIG_CRYPTO_CMAC/DEFLATE`). Пакет kmod в этом случае пустой - штатное поведение OpenWrt, функциональность в образе есть и видна в `/lib/modules/$(uname -r)/modules.builtin`. |
