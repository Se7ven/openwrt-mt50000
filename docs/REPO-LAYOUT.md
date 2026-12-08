[**Русский**](REPO-LAYOUT.md) · [**English**](en/REPO-LAYOUT.md)

# Карта репозитория: что где лежит

Ниже — полный список файлов репозитория с назначением. Пути указаны от корня репозитория.

---

## 1. GitHub Actions — `.github/workflows/`

### `build-vanilla.yml` — пайплайн 1 (vanilla OpenWrt)

Собирает прошивку из **чистого upstream** `https://github.com/openwrt/openwrt`.

Входные параметры (`workflow_dispatch`):

| Параметр | По умолчанию | Назначение |
|---|---|---|
| `ref` | `main` | ветка или тег OpenWrt (`main`, `openwrt-25.12`, `v24.10.5`, любой SHA) |
| `switch_driver` | `dsa` | `dsa` — in-tree драйвер RTL8366UB; `swconfig` — out-of-tree драйвер Realtek |
| `profile` | `full` | `full` — все фрагменты из `config/fragments/`; `minimal` — только target |
| `jobs` | `8` | количество параллельных задач сборки |
| `strict_patches` | `true` | валить сборку, если какой-либо патч не применился |

Триггеры: ручной запуск, `push` в `main` (по изменениям в `patches/`, `config/`, `scripts/`), ежедневный `schedule`.

Шаги: установка зависимостей → освобождение диска → кэш `dl/` и ccache → `scripts/build.sh --source upstream` → сборка артефактов → `actions/upload-artifact`.

### `build-glinet.yml` — пайплайн 2 (GL.iNet)

Собирает прошивку из **форка GL.iNet** `https://github.com/GLiNet-Tech/openwrt`, ветка `mt5000`.
Набор входных параметров тот же, но `ref` по умолчанию — `mt5000`.

Отличие от vanilla: патчи поддержки MT5000 не накладываются (они уже в ветке), добавляется только рантайм-конфигурация GL.iNet.

---

## 2. Скрипты сборки — `scripts/`

| Файл | Назначение |
|---|---|
| `common.sh` | общие функции: логирование, определение версии ядра дерева (`kernel_series`), поиск каталога kernel-патчей (`pending_dir`), мелкие утилиты. Подключается через `.` всеми остальными скриптами. |
| `fetch-source.sh` | клонирование исходников: `--source upstream|glinet`, `--ref <branch|tag|sha>`, `--dest <dir>`. При повторном запуске использует существующий checkout и делает `git fetch`. |
| `apply-patches.sh` | применение серии патчей из `patches/<flavour>/series`. Директивы: `require-series`, `apply`, `pending`. Есть каскад `git apply` → `git apply -3` → `patch -p1 --fuzz=3`. Режимы `--strict`/`--no-strict`. Дополнительно ставит out-of-tree драйвер `package/kernel/rtl8366ub` при `--switch-driver swconfig`. |
| `install-runtime.sh` | создаёт в дереве пакет `package/glinet-mt5000-defaults` с файлами из `config/runtime/<variant>/`. Файлы `uci-defaults` и `init.d` становятся частью образа. Пакет обязан иметь поля `TITLE`, `CATEGORY`, `SECTION` и `VERSION` (без `VERSION` сборка через `apk` (OpenWrt 2026) падает), `PKG_NAME`/`PKG_VERSION` должны быть заданы **до** `include $(INCLUDE_DIR)/package.mk` (иначе `PKG_BUILD_DIR` пуст), а для пакета без исходников нужен пустой `Build/Compile` и `Build/Prepare` — как у `package/base-files`. |
| `gen-config.sh` | генерация `.config`: `make defconfig` → merge `config/buildinfo/<flavour>.config.buildinfo` → merge фрагментов `config/fragments/*.config` → merge рантайм-добавок (пакет `glinet-mt5000-defaults`, `kmod-rtl8366ub` для swconfig) → финальный `make defconfig` + проверка, что нужные устройству пакеты (`kmod-phy-mediatek-2p5g`, `mt7987-2p5g-phy-firmware`) остались выбранными; устройство выбирается в `.config` ещё до первого `defconfig`, иначе default-ы из `DEVICE_PACKAGES` теряются. |
| `merge-config.py` | слияние конфиг-фрагментов с `.config` (в upstream в 2026 году убрали режим `diffconfig.sh -m`, поэтому merger свой). Умеет разбирать `tmp/.config-target.in` и снимать остальных членов Kconfig-`choice` (target/subtarget/устройство) — без этого `make defconfig` оставляет старый профиль, а новый молча выбрасывает. |
| `verify-kernel-patches.sh` | предполётная проверка kernel-патчей: распаковывает ядро, применяет относящиеся к нашим файлам патчи OpenWrt и проверяет наши патчи — иначе сборка падает в `toolchain/kernel-headers` через час работы. |
| `build.sh` | главный оркестратор: fetch → patches → runtime → feeds → config → `make download` → `make` → collect. |
| `collect-artifacts.sh` | копирование готовых образов (`*gl-mt5000*`), `.config`, `config.buildinfo` в каталог вывода + `SHA256SUMS` + `build-info.txt`. Файлы получают префикс `<release id>` = `mt5000-<источник>-<ветка/тег>-<драйвер>-<дата-время UTC>`, он же используется как тег GitHub-релиза. Рядом кладутся `release.md` (описание релиза) и `release.json` (тег/имя/параметры — их использует workflow). |

Все скрипты — POSIX/bash, запускаются из корня репозитория, путь к репозиторию определяется автоматически (`BUILDER_ROOT`).

---

## 3. Патчи — `patches/`

### `patches/vanilla/series`

Манифест серии (формат: `<директива> <аргумент>`):

```
require-series 6.18      # kernel-версия, нужная следующим kernel-патчам
apply   0001-...patch     # патч применяется к дереву OpenWrt
pending kernel/940-...    # патч копируется в target/linux/generic/pending-<версия>/
```

Условия записей (после имени файла):

| Условие | Смысл |
|---|---|
| `driver=dsa` / `driver=swconfig` | запись используется только с этим драйвером свитча |
| `series=6.18` | запись используется только с таким ядром |
| `optional` | запись пропускается с предупреждением, если она не подходит дереву |

Проверка версии ядра выполняется **только для записей, которые действительно ставятся**:
в режиме `swconfig` DSA-патчи отбрасываются по условию `driver=`, и требование
«ядро 6.18» не проверяется — поэтому ветки со старым ядром (25.12 и т.п.) собираются.

### `patches/vanilla/*.patch` (применяются к дереву)

| Файл | Что делает | Источник |
|---|---|---|
| `0001-mediatek-dts-add-mt7987a-glinet-gl-mt5000.patch` | добавляет `target/linux/mediatek/dts/mt7987a-glinet-gl-mt5000.dts` | ветка `mt5000` GL.iNet |
| `0002-mediatek-image-add-glinet-gl-mt5000.patch` | добавляет определение образа `Device/glinet_gl-mt5000` в `target/linux/mediatek/image/filogic.mk` | ветка `mt5000` GL.iNet |
| `0003-mediatek-filogic-base-files-add-mt5000-network.patch` | `board.d/02_network` (DSA): LAN = `lan1 lan2` (порты DSA-свитча), WAN = `eth1` | ветка `mt5000` GL.iNet |
| `0003s-mediatek-filogic-base-files-add-mt5000-network-swconfig.patch` | `board.d/02_network` (swconfig): LAN = `eth0.1`, коммутатор `switch0` с портами `0:lan`, `1:lan`, `17@eth0` — как в стоке GL.iNet | стоковая прошивка GL.iNet 4.9.0 |
| `0004-mediatek-filogic-base-files-add-mt5000-upgrade.patch` | `upgrade/platform.sh`: разрешает sysupgrade на MT5000 | ветка `mt5000` GL.iNet |
| `0005-mediatek-filogic-kconfig-enable-rtl8366ub.patch` | `target/linux/mediatek/filogic/config-6.18`: `CONFIG_NET_DSA_REALTEK{,_MDIO,_RTL8366UB}=y` | ветка `mt5000` GL.iNet |

### `patches/vanilla/kernel/*.patch` (kernel-патчи, ставятся в `pending-<версия>/`)

| Файл | Что делает | Оригинал GL.iNet |
|---|---|---|
| `990-01-net-dsa-realtek-add-rtl8366ub.patch` | **in-tree DSA-драйвер RTL8366UB + 802.1Q-теггер** (`drivers/net/dsa/realtek/rtl8366ub_*`, `net/dsa/tag_rtl8366ub_8021q.c`, Kconfig `NET_DSA_REALTEK_RTL8366UB`, `NET_DSA_TAG_RTL8366UB_8021Q`) | `795-10-net-dsa-realtek-add-rtl8366ub.patch` |
| `990-02-net-mediatek-rtl8366ub-ppe-offload.patch` | интеграция теггера с `mtk_eth_soc`/`mtk_ppe_offload`/flowtable (без него PPE не видит EtherType и не работает WAN→LAN offload); hunks ребейснуты на текущий main (учтены реворк PPE `795-01..795-09`/`797-01`/`797-02`, `num_tags`-проверка и `967-4x`/YT922X, целочисленный возврат `nft_dev_path_info`) | `795-11-net-mediatek-use-native-dsa-special-tags.patch` + `999-90-net-mediatek-rtl8366ub-ppe-offload.patch` (в GL.iNet с 2026-11-05 разделены на два патча) |

Номера переименованы с `795-xx` на `990-xx`, чтобы патчи применялись **после** всех
штатных патчей OpenWrt (в `pending-6.18` максимальный номер 936, в `backport-6.18` — 942).

Контекст kernel-патчей зависит от версии ядра: `990-01`/`990-02` перегенерированы
под linux 6.18.64 с kernel-патчами `openwrt/openwrt@main`. Раньше отдельный
`990-03` нёс фикс гонки dummy-NAPI из `795-11`; теперь этот фикс есть в самом
ядре (с 6.18.60), поэтому патч удалён. При обновлении ядра
используйте `tools/regen-kernel-patches.sh`, а перед сборкой —
`scripts/verify-kernel-patches.sh` (предполётная проверка).

### `patches/glinet/series`

Пустой манифест: ветка GL.iNet `mt5000` уже содержит DTS, образ, board-скрипты и kernel-патчи.
Место для локальных правок.

### `tools/regen-patches.sh`

Пересобирает всю серию `patches/vanilla/` из двух источников:
`openwrt/openwrt@main` (база) и `GLiNet-Tech/openwrt@mt5000` (изменения).
Используется, когда upstream обновился и контекст патчей «поехал».

### `tools/regen-kernel-patches.sh`

Пересобирает kernel-патч `990-03` под актуальную версию ядра ветки: распаковывает
ядро, применяет kernel-патчи OpenWrt и наши `990-01`/`990-02`, после чего
генерирует патч заново. Если фикс уже влит в ядро upstream (как в 6.18.60),
скрипт удаляет локальный `990-03`. Вызывается вручную, когда ядро в ветке
обновилось.

### `tools/extract-stock-defaults.sh`

Скачивает стоковую прошивку GL.iNet для MT5000, распаковывает squashfs и печатает
`/etc/board.d/*`, `/etc/uci-defaults/*`, `/etc/config/{dhcp,firewall}` и список
пакетов — эталон для `config/runtime/`.

---

## 4. Конфигурация сборки — `config/`

### `config/buildinfo/*.config.buildinfo`

Обязательная часть конфига в синтаксисе `diffconfig`. Содержит цель, устройство, rootfs и пакеты,
без которых роутер не работает.

* `vanilla.config.buildinfo` — для сборки из upstream.
* `glinet.config.buildinfo` — для сборки из ветки GL.iNet (отличия помечены комментариями).

### `config/fragments/*.config`

Опциональные наборы, добавляются поверх buildinfo (в алфавитном порядке):

| Файл | Содержимое |
|---|---|
| `00-target.config` | target/subtarget/device, тип rootfs и его размер |
| `10-network.config` | dnsmasq/firewall4, инструменты, offload MediaTek (PPE/HNAT) |
| `20-storage.config` | USB 3.0, файловые системы (ext4/vfat/f2fs/ntfs/exfat), mount-utils |
| `30-vpn.config` | OpenVPN, WireGuard, Tailscale, ZeroTier + их LuCI-протоколы; kernel-модули VPN: PPP/PPTP/L2TP, стек IPsec (XFRM), CryptoAPI-преобразования, GRE/IPIP/SIT-туннели, `tun` |
| `40-luci.config` | LuCI и модули; русский язык интерфейса через `CONFIG_LUCI_LANG_ru` |
| `50-services.config` | chrony, AdGuardHome, SmartDNS, SQM, утилиты (mwan3 намеренно не включён: его нет в составе пакетов ни в ванильной сборке, ни в ветке GL.iNet) |

### `config/runtime/<variant>/`

Рантайм-конфигурация, устанавливаемая в образ пакетом `glinet-mt5000-defaults`.

```
config/runtime/dsa/files/etc/
├── init.d/gl-mt5000-led            # белый LED "system" включается при старте
└── uci-defaults/99_gl-mt5000-defaults   # IP, DHCP, hostname, IPv6, firewall, console.gl-inet.com
config/runtime/swconfig/files/etc/
├── init.d/gl-mt5000-led
└── uci-defaults/99_gl-mt5000-defaults
```

Раскладку коммутатора в режиме `swconfig` задаёт не этот пакет, а `board.d/02_network`
(патч `0003s-...-swconfig.patch`) — так же, как в стоковой прошивке GL.iNet.

Важно: `/etc/config/*` **не** переопределяются пакетами (иначе конфликт с `dnsmasq`/`firewall4`),
всё применяется через `uci-defaults` — ровно так же, как это делает стоковая прошивка GL.iNet.

---

## 5. Документация — `docs/`

| Файл | Содержимое |
|---|---|
| `REPO-LAYOUT.md` | этот файл |
| `BUILD.md` | локальная сборка, кэш и ccache, добавление фич, отладка |
| `FLASHING.md` | прошивка через web-UI и по UART, восстановление стоковой прошивки |
| `GLINET-DEFAULTS.md` | таблица соответствия дефолтов GL.iNet (4.9.0) и нашей конфигурации |
| `en/REPO-LAYOUT.md` | английская версия этого файла |
| `en/BUILD.md` | английская версия: локальная сборка, кэш и ccache, отладка |
| `en/FLASHING.md` | английская версия: прошивка и восстановление стока |
| `en/GLINET-DEFAULTS.md` | английская версия: таблица дефолтов GL.iNet |

В каждом документе (и в обоих README) вверху есть переключатель языка:
**Русский · English**.

---

## 6. Прочее

| Файл | Назначение |
|---|---|
| `.gitignore` | исключает рабочие каталоги сборки (`build/`, `.work/`, `.patchgen/`) |
| `LICENSE` | MIT |
