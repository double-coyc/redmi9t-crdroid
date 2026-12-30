# Статический анализ `abl.elf` и `xbl.elf` (Redmi 9T NFC `lemon`, V14)

Исследование ведётся по стоковым образам из fastboot-пакета `V14.0.5.0.SJQMIXM` (`_work/rom_v14_fastboot/images/`). Сами разделы `abl`, `ablbak`, `xbl`, `xbl_config` с живого телефона через EDL ещё **не снимались** — перед любой записью их нужно прочитать и сверить.

Обозначения адресов:

- в таблице строк (раздел 1.2) — смещения в **распакованном буфере** `LinuxLoader` (897 224 Б, как в предыдущей версии документа);
- в разделах с разбором кода и в разделе про XBL — **RVA** PE-образа (совпадает с виртуальным адресом, imagebase `0`); для внутреннего PE `LinuxLoader` смещение в распакованном буфере = RVA + `0xB8`.

## 1. `abl.elf`

- Размер файла: 208 896 Б (`0x33000`).
- ELF32, little-endian, ARM (`e_machine = 40`), entry `0x9fa00000`, 3 program header, таблицы секций нет.
- Полезная нагрузка — `PT_LOAD`: `p_offset = 0x3000`, `p_vaddr = 0x9fa00000`, `p_filesz = 0x30000`.

### 1.1. Внешний UEFI Firmware Volume

По смещению `0x3000` лежит UEFI FV:

| Поле | Смещение | Значение |
|---|---:|---|
| ZeroVector | `0x3000` | 16 нулевых байт |
| FileSystemGuid | `0x3010` | `78 e5 8c 8c 3d 8a 1c 4f 99 35 89 61 85 c3 2d d3` (FFS2: `8C8CE578-8A3D-4F1C-9935-896185C32DD3`) |
| FvLength | `0x3020` | `0x30000` |
| Signature | `0x3028` | `_FVH` |
| Attributes | `0x302C` | `0x0003feff` |
| HeaderLength | `0x3030` | `0x48` |
| Revision | `0x3037` | 2 |
| BlockMap | `0x3038` | 0x180 блоков по 0x200 байт |

FFS-файл по смещению `0x3048`:

| Поле | Значение |
|---|---|
| Name GUID | `93 fd 21 9e 72 9c 15 4c 8c 4b e7 7f 1d b2 d7 92` (`9E21FD93-9C72-4C15-8C4B-E77F1DB2D792`) |
| Type | `0x0b` |
| Size | `0x24f9d` (151 453 Б) |
| State | `0xf8` |

Секция по смещению `0x3060`:

| Поле | Смещение | Значение |
|---|---:|---|
| Size | `0x3060` | `0x24f85` |
| Type | `0x3063` | `0x02` (GUID-defined) |
| SectionDefinitionGuid | `0x3064` | `98 58 4e ee 14 39 59 42 9d 6e dc 7b d7 94 03 cf` (LZMA: `EE4E5898-3914-4259-9D6E-DC7BD79403CF`) |
| DataOffset | `0x3074` | `0x0018` |
| Attributes | `0x3076` | `0x0001` |
| LZMA-поток | `0x3078` | `5d 00 00 00 01 c8 b0 0d 00 00 00 ...` |

LZMA-alone:

- properties `0x5d` (lc=3, lp=0, pb=2);
- dictionary `0x01000000` (16 МиБ);
- uncompressed size `0x0db0c8` = **897 224 Б**;
- сжатые данные: с `0x3078` по `0x27fe4`, длина 151 405 Б; дальше до конца сегмента — `0xFF`;
- распаковка `lzma.decompress(..., format=lzma.FORMAT_ALONE)` проходит без ошибок.

### 1.2. Распакованные данные

- Первые 8 байт: `04 00 00 19 c4 b0 0d 17` (заголовок внутренней секции).
- Далее (со смещения `+8`) — внутренний UEFI FV: FFS2 GUID по `+0x18`, FvLength `0xdb0c0`, `_FVH` по `+0x30`.
- Внутри — один UEFI-образ `LinuxLoader` (PE32+, machine `0xaa64`, AArch64) и пути сборки EDK2/QcomModulePkg (`.../vendor/bootable/bootloader/edk2/...`).
- PE-образ `LinuxLoader`: файл PE начинается со смещения `0xB8` распакованного буфера; `.text` RVA `0x1000` размер `0xBF000`, `.data` RVA `0xC0000`, `.reloc` RVA `0xDA000`.

Смещения строк в распакованном буфере (897 224 Б):

| Смещение | Строка |
|---:|---|
| `0xae6a6` | ` androidboot.verifiedbootstate=` |
| `0xae6cc` | `orange` |
| `0xae6d3` | `yellow` |
| `0xae7aa` | `State: Unlocked, AvbSlotVerify returned %a, continue boot` |
| `0xae817` | `Unlocked` |
| `0xae820` | `Locked` |
| `0xaeb99` | `Boot State is orange!` |
| `0xaebe7` | `[Loren]DISPLAY_LOCK!` |
| `0xb00b8` | `unlocked` |
| `0xb6bbc` | `Error Locate MiToken Protocol: %r` |
| `0xb6d10` | `MiToken: Locate EfiChipinfo Protocol Failed` |
| `0xb8c57` | `ANDROID-BOOT!` |
| `0xb8c82` | `ReadRollbackIndex DeviceInfo not initalized` |
| `0xb8dfb` | `Unable set the unlock value: %r` |
| `0xb8e1c` | `Unable set the unlock critical value: %r` |
| `0xbaeec` | `Flashing Unlock is not allowed` |
| `0xbaee2` | `unlocked!` |
| `0xbbb79` | `Flashing is not allowed in Lock State` |
| `0xbba0e` | `IsAllowUnlock is %d` |
| `0xbba44` | `Error Get Token Length: %r` |
| `0xbba60` | `Token Length: %d` |
| `0xbba72` | `Error Get Token: %r` |
| `0xbba87` | `token` |
| `0xbc454` | `Error Locate Token Protocol` |
| `0xbc49a` | `Error Verify Token: %r` |
| `0xbc4b2` | `Token Verify Failed, Reboot the device` |
| `0xbc528` | `Device is already locked!` |
| `0xbc542` | `[Loren]SetDeviceUnlockValue(UNLOCK, FALSE);` |
| `0xbc56f` | `[Loren]SetDeviceUnlockValue(UNLOCK_CRITICAL, FALSE);` |
| `0xbc703` | `Device unlocked: %a` |
| `0xbc717` | `Device critical unlocked: %a` |
| `0xbca83` | `Error Verify Edl Token: %r` |
| `0xbca9f` | `Edl Token Verify Failed` |

Также среди строк: `oem unlock`, `oem lock`, `flashing unlock`, `flashing lock`, `flashing get_unlock_ability`, `unlock` / `lock`, `get unlock ability`, `reboot-bootloader`, `fastboot` и стандартные команды fastboot.

### 1.3. Таблица fastboot-команд

В образе с RVA `0xBD048` лежит таблица обработчиков: записи по 16 байт `{ const char *name; void (*handler)(); }` (перед первой записью, по `0xBD040`, — нулевой указатель). Найденные команды и обработчики (RVA):

| Команда | Обработчик |
|---|---:|
| `flash:` | `0x36514` |
| `erase:` | `0x37980` |
| `set_active` | `0x345E0` |
| `oem unlock`, `flashing unlock` | `0x37D6C` |
| `oem lock`, `flashing lock` | `0x37FAC` |
| `flashing get_unlock_ability` | `0x380D8` |
| `oem enable-charger-screen` | `0x38154` |
| `oem disable-charger-screen` | `0x381A8` |
| `oem off-mode-charge` | `0x381FC` |
| `oem select-display-panel` | `0x3835C` |
| `oem device-info` | `0x386D0` |
| `continue` | `0x3879C` |
| `reboot` | `0x38848` |
| `reboot-recovery` | `0x38884` |
| `reboot-fastboot` | `0x388DC` |
| `oem fbreason` | `0x38934` |
| `reboot-bootloader` | `0x389B4` |
| `getvar:` | `0x389F8` |
| `download:` | `0x38C90` |
| `oem edl` | `0x38E70` |
| `oem poweroff` | `0x390D0` |
| `oem lkmsg` | `0x39110` |
| `oem lpmsg` | `0x39170` |
| `oem display-cmdline` | `0x39200` |

У `getvar:` (`0x389F8`) и соседних обработчиков есть свои строки и вызовы протокола MiToken; в этом документе они детально не разбирались, кроме отмеченного ниже.

### 1.4. `flashing unlock` / `oem unlock` (RVA `0x37D6C`)

Разобранный путь (адреса — RVA, `0x37D6C`–`0x37FA8`):

1. Через `LocateProtocol` ищется UEFI-протокол с GUID `0C00A314-11A1-4D7A-A5C8-70BD5F88E7DF` (GUID лежит по RVA `0xBF50C`). Ошибки: `Error Locate MiToken Protocol: %r`, затем `Error Locate Token Protocol`.
2. У протокола вызывается метод по смещению `+8` (thunk `0x3A648`: `ldr x8,[x0,#8]; br x8`) с нулевым буфером — получить длину токена (`*len = 0x80`).
3. Через `0x39BC` выделяется буфер, метод `+8` вызывается с буфером — протокол записывает в него токен.
4. Метод протокола по смещению `+0x10` вызывается как `VerifyToken(iface, token, downloaded_data, downloaded_len)`, где `downloaded_data` — данные, переданные с fastboot-командой (payload).
5. Если проверка не прошла (код возврата ≠ 0): логи `Error Verify Token: %r`, `Token Verify Failed, Reboot the device`, затем `reboot(2)` (вызов `0x13520`) — устройство перезагружается, состояние блокировки не меняется.
6. Если проверка прошла: вызов `0x1F738` (в логах связан со строкой `Reset Device State Failed.`), затем `SetDeviceUnlockValue(0, 1)` (`UNLOCK = TRUE`, вызов `0x37F70`) и `SetDeviceUnlockValue(1, 1)` (`UNLOCK_CRITICAL = TRUE`, вызов `0x37F7C`); далее собирается команда вида `recovery\n--wipe_data\n--reason=MasterClearConfirm...` и выполняется `reboot(1)` (recovery) для очистки данных.

Вывод: в самом обработчике `flashing unlock` / `oem unlock` нет ветвлений по `devinfo` или по `IsAllowUnlock`. Успех возможен только при валидной подписи под токеном, который выдаёт XBL.

### 1.5. `flashing lock` / `oem lock` (RVA `0x37FAC`)

- Читает текущие флаги: `0x278E8` (байт `UNLOCK`, `0xCFF98+0xD`) и `0x278F8` (байт `UNLOCK_CRITICAL`, `0xCFF98+0xE`).
- Если оба равны FALSE — печатает `Device is already locked!` и выходит.
- Иначе вызывает `SetDeviceUnlockValue(0, 0)` (`0x3800C`) и `SetDeviceUnlockValue(1, 0)` (`0x38040`), пишет в лог `[Loren]SetDeviceUnlockValue(UNLOCK, FALSE);` и `[Loren]SetDeviceUnlockValue(UNLOCK_CRITICAL, FALSE);`, вызывает `0x1F738` и при успехе перезагружается в recovery с очисткой данных; при ошибке — `Reset Device State Failed.`.
- Токен для блокировки не требуется — только для разблокировки.

### 1.6. `flash` (RVA `0x36514`) и проверка состояния

В обработчике `flash:` видны проверки `0x278E8` (`UNLOCK`) и `0x278F8` (`UNLOCK_CRITICAL`) с сообщениями `Flashing is not allowed in Lock State`, `Flashing is not allowed for Critical Partitions`, `Flashing is not allowed for protected Partitions\n`, `Flashing of %s is not allowed in %a state` — то есть запись разделов в заблокированном состоянии запрещена на уровне ABL.

### 1.7. `SetDeviceUnlockValue` (`0x27BC8`), блок `0xCFF98` и путь в XBL

- Глобальный блок состояния в `.data` по RVA `0xCFF98`; геттеры: `0x278E8` (`+0xD`, `UNLOCK`), `0x278F8` (`+0xE`, `UNLOCK_CRITICAL`), `0x27918` (`+0xF`), `0x27908` (`+0x90`).
- `SetDeviceUnlockValue(w0 = which, w1 = value)` (`0x27BC8`):
  - пишет байт `value` в `[0xCFF98 + 0xD]` (which = 0) или `[0xCFF98 + 0xE]` (which = 1);
  - вызывает `0x1EE88(1, 0xCFF98, 0xA18)` — запись буфера состояния размером `0xA18` байт;
  - вызывает `0x1F738`; при ошибках логирует `Unable set the unlock value: %r` / `Unable set the unlock critical value: %r`.
- `0x1EE88` ищет протокол с GUID `8E5EFF91-21B6-47D3-AF2B-C15A01E020EC` (GUID лежит по RVA `0xBF49C`) и вызывает его метод по смещению `+8` с параметрами `(iface, 1, 0xCFF98, 0xA18)`. Строки ошибок: `Unable to locate VB protocol: %r`, `VBRwDevice failed with: %r`.
- Парная функция чтения (район `0x1F638`) ищет тот же GUID и при ошибке пишет `Error Reading the secure state: %r`.
- В распакованном `xbl.elf` GUID `8E5EFF91-21B6-47D3-AF2B-C15A01E020EC` присутствует (смещение `0xB2824` распакованного внутреннего FV) рядом с модулем `VerifiedBootDxe` и строками `VB: RWDeviceState: Cannot read security state with no rpmb check!`, `VB: RWDeviceState: Succeed using rpmb!`.

Итог: состояние блокировки (буфер `0xA18` байт) читается и пишется не напрямую через `devinfo`, а через Qualcomm Verified Boot протокол в XBL (`VerifiedBootDxe`). В строках модуля упоминаются оба транспорта — `devinfo` и RPMB; какой именно используется на `lemon`, отдельно не проверялось. Это объясняет, почему запись `ANDROID-BOOT!` в `devinfo` не изменила состояние.

### 1.8. `flashing get_unlock_ability` (`0x380D8`), `oem device-info` (`0x386D0`), `oem edl` (`0x38E70`)

- `flashing get_unlock_ability` печатает `get_unlock_ability: %d`; значение берётся из глобальной переменной по RVA `0xD8BF8` (отдельно не трассировалось).
- `oem device-info` (`0x386D0`) использует строки `Device unlocked: %a`, `Device critical unlocked: %a` и т.п.
- `oem edl` (`0x38E70`) содержит проверку EDL-токена: строки `Error Verify Edl Token: %r`, `Edl Token Verify Failed` (ссылки в `0x390A8`, `0x390B4`). Это согласуется с наблюдением: `adb reboot edl` на заблокированном MIUI не переводит телефон в EDL, вход — только тест-поинтом.

### 1.9. `IsAllowUnlock` и вторичные наблюдения

- Строка `IsAllowUnlock is %d` используется в отдельной функции (xref в районе `0x35F14`); рядом — строки `IsAllowUnlock is %d`, `Error Reading FRP partition: %r`, `Error Locate MiToken Protocol: %r`, `Error Get Token Length: %r`, `Error Get Token: %r`, `token`, `crc`. По разбору эта функция читает FRP-раздел, берёт `последний байт & 1` и сохраняет результат в поле/лог.
- В наблюдении сообщества (issue `YuKongA/ghostlock-app#727`, вторичный источник, на нашем устройстве не проверялось) отмечено, что `IsAllowUnlock`, производный от FRP, не является гейтом разблокировки: в пути `flashing unlock` (`0x37D6C`) этот флаг не проверяется, а верификация MiToken идёт глубже (TZ/SCM). Наш статический разбор с этим согласуется: в `0x37D6C` вызова этой функции нет.

### 1.10. Что это значит

- Штатный офлайн-путь через `devinfo` сам по себе не может сработать: обработчик unlock проверяет подпись токена через протокол XBL и меняет состояние через Qualcomm Verified Boot (`VerifiedBootDxe`), а не прямой записью в `devinfo`.
- Без приватного ключа Xiaomi валидную подпись получить нельзя; остаются только гипотетические уязвимости в XBL/ABL/TZ либо подмена состояния Verified Boot (в том числе если используется RPMB) — это не проверялось.
- Следующий шаг — проверить экспериментально гипотезу об аутентификации ABL в XBL (патченый ABL → отказ загрузки) с полным EDL-бэкапом и откатом; это отдельный план, требующий согласования.

## 2. `xbl.elf`

- Размер файла: 3 992 896 Б.
- ELF64, little-endian, 17 program header, таблицы секций нет.
- В файле есть цепочки сертификатов: `Xiaomi Root CA`, `Xiaomi Attestation CA`, `SecTools`, `SecTools Test User`.
- Полезные строки:
  - `APPSBL` (`0x5839`), `OEM_MISC` (`0x5801`);
  - `SecBoot` (`0xb9211`), `PIL` (`0xb7826`);
  - `redmi_lock.bmp.gz`, `redmi_unlock.bmp.gz`, `unlock.bmp.gz`, `POCO_lock.bmp.gz`, `POCO_unlock.bmp.gz`, `fastboot.bmp.gz`, `destroyed.bmp.gz` (`0x3c38a6` и рядом);
  - `LzmaDecompress.c`, `ZlibDecompress.c`, `GuidedSectionExtraction.c`, `Decompress Failed - %r` (район `0xa8e80`–`0xaaf60`).
- `xbl_config.elf`: 43 052 Б, ELF64, содержит сертификаты Xiaomi; отдельной логики разблокировки в строках не видно.

### 2.1. Распаковка и внутренний FV

- По смещению `0x79480` в `xbl.elf` лежит UEFI FV (`_FVH`, длина `0x2F0000`, `HeaderLength 0x48`, ExtendedHeaderOffset `0x60`).
- В FV по смещению `0x40428` есть FFS-файл типа `0x0B` (GUID `9E21FD93-9C72-4C15-8C4B-E77F1DB2D792`, размер `0x1D4DEF`); внутри — GUID-defined секция с GUID `1D301FE9-BE79-4353-91C2-D23BC959AE0C` (gzip, `DataOffset 0x18`).
- gzip-распаковка даёт `0x576088` байт: внутри секция `FVIMAGE` (тип `0x17`) с вложенным FV длиной `0x576080` байт.
- В вложенном FV лежат DXE-модули; среди них найден `MiTokenDxe.efi` (PE32+, `machine 0xaa64`, entry RVA `0x1000`, imagebase `0`, `SizeOfImage 0xD000`, секции `.text` RVA `0x1000`/`0x9000`, `.data` RVA `0xA000`/`0x2000`, `.reloc` RVA `0xC000`/`0x1000`; в файле inner FV начинается по смещению `0x796AC`).

### 2.2. `MiTokenDxe` — что делает протокол

Строки модуля: `MiTokenDxe`, `MiToken: Locate Rng Protocol Failed`, `MiToken: Get Random Number Failed`, `MiToken: Locate EfiChipinfo Protocol Failed`, `MiToken: Get Serial Number Failed`, `MiToken: Convert token to base64 error`, `Mi_Token: VerifyTokenInternal Failed!, ret = %x`.

- В `.data` по RVA `0xA088` лежит GUID `0C00A314-11A1-4D7A-A5C8-70BD5F88E7DF` — тот же, что ABL ищет в `LocateProtocol` в `0x37D6C` (функция установки протокола — `0x20D8`, `InstallMultipleProtocolInterfaces`).
- Там же, по RVA `0xA018`, присутствует старый GUID `068AAE46-BDC6-4073-85D5-31C5EEF19A15` (тот, что описан в разборе `4B5F5F4B/Xiaomi-bootloader` для `ginkgo`); его назначение в нашем образе не исследовалось.
- Интерфейс протокола (структура в `.data` по RVA `0xA830`): `{ 1, GetToken (0x1D98), VerifyToken (0x2068), функция 0x20D0 }`.
- `GetToken` (`0x1D98`):
  - при нулевом буфере возвращает требуемую длину `0x80`;
  - иначе собирает бинарный токен и возвращает его ASCII-представление: для `lemon` (6-символьное кодовое имя) это 36 байт (`0x24`). Структура: заголовок `55 01 01 <длина>`, затем `01 10` + 16 случайных байт (RNG-протокол UEFI), затем `03 <длина>` + кодовое имя (`lemon`/`lime`/`citrus`/`pomelo` из таблицы по PCBA-конфигурации), затем `02 00` + 4 байта серийного номера из `EfiChipinfo`-протокола. Бинарный токен кодируется URL-safe base64 (алфавит `A-Za-z0-9-_`, строка `0x80C00`), результат кэшируется в глобальном буфере в `.data` (`0xAAB0`) на время загрузки.
- `VerifyToken` (`0x2068`): вычисляет длину токена и вызывает `0x211C` → `0x23D4` с ключом по RVA `0xA850`; при несовпадении — `Mi_Token: VerifyTokenInternal Failed!, ret = %x`.
- Ключ по RVA `0xA850` (131 двойное слово, `0x20C` байт): начинается с `0x00000040`, `0x5D57403F`, `0x35FB5041`, `0x39165BA1`, `0x5B217172`, `0x20E96F4A`, …; последнее слово `0x00010001` (экспонента). Полный список из 131 слова **побайтно совпадает** с `extracted_key[0x83]` из `verify/verify.c` репозитория `4B5F5F4B/Xiaomi-bootloader` (разбор `ginkgo`, MIUI 11) — то есть в XBL `lemon` используется тот же RSA-ключ проверки подписи токена, что и в старом разборе (RSA-2048, экспонента `0x10001`).
- Функция `0x20D0` (четвёртое поле интерфейса) через SCM SIP-вызовы читает debug policy: строки `VB: readDebugPolicy: Locate SCM Status: (0x%x)`, `VB: readDebugPolicy: ScmSipSysCall Status: (0x%x)`; результат сохраняется как 4-битная маска. Точный смысл битов не проверялся.

### 2.3. `VerifiedBootDxe` и хранение состояния

- В распакованном inner FV XBL GUID `8E5EFF91-21B6-47D3-AF2B-C15A01E020EC` находится по смещению `0xB2824`; рядом строки модуля `VerifiedBootDxe` (`0xADBDC`): `VB: RWDeviceState: Cannot read security state with no rpmb check!`, `VB: RWDeviceState: Succeed using rpmb!`.
- По вторичной публикации `keyarr/oems24-audit` (декомпилированный DXE-модуль XBL Samsung Galaxy S24 Ultra) этот GUID — `gEfiQcomVerifiedBootProtocolGuid` (Qualcomm Verified Boot Protocol), а его метод `VBRwDeviceState` по смещению `+8` отвечает за чтение/запись состояния (`0` — чтение, `1` — запись); там же указаны два бэкенда, `devinfo` и RPMB. В нашем ABL этому соответствуют строки `Unable to locate VB protocol: %r`, `VBRwDevice failed with: %r`, `Error Reading the secure state: %r` и вызовы метода `+8` в `0x1EE88`/`0x1F638`. На `lemon` это отдельно не проверялось.

### 2.4. Рабочая гипотеза по XBL (остаётся проверить экспериментом)

XBL (SBL) на Qualcomm — это загрузчик, который PBL проверяет по зашитому в чип хешу/ключу. XBL, в свою очередь, загружает и аутентифицирует `APPSBL` (ABL) по ELF-хешу и цепочке сертификатов (`SecBoot`/`PIL`). Отсюда:

- Патч полезной нагрузки `abl.elf` (даже с пересчитанным LZMA) должен ломать подпись ABL → ожидаемый отказ аутентификации на раннем этапе XBL.
- Патчить `xbl.elf` бессмысленно и опасно: его проверяет PBL по fuse, модифицированный XBL не запустится.
- Прежде чем делать вывод, гипотезу нужно проверить экспериментом (с полным EDL-бэкапом `abl`, `ablbak`, `xbl`, `xbl_config` и возможностью вернуть оригинал через no-auth firehose) и зафиксировать наблюдаемое поведение (экран, EDL, цикл перезагрузок).

## 3. Ограничения текущего анализа

- Готовых дизассемблеров в окружении нет (`capstone`, `keystone`, `lief`, `pefile`, `unicorn`, `r2pipe`, `objdump`/`llvm-objdump` отсутствуют); для разбора написан минимальный дизассемблер AArch64 и вспомогательные скрипты в `_work/abl_analysis/` (в репозиторий не входят).
- Анализ статический, по образам из fastboot-пакета V14; на живом устройстве разделы ещё не сверялись.
- Не разобраны до конца: внутренности `0x1F738` (`ResetDeviceState`), точный механизм хеш-сегментов XBL для ABL, конкретные биты debug policy, детали EDL-токена (`0x38E70`) и `getvar:`.
- Вторичные источники (Google, Google AI Mode, GitHub-разборы и issue) помечены в тексте; их выводы не заменяют проверку на устройстве.
