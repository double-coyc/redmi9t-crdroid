# Статический анализ `abl.elf` и `xbl.elf` (Redmi 9T NFC `lemon`, V14)

Исследование ведётся по стоковым образам из fastboot-пакета `V14.0.5.0.SJQMIXM` (`_work/rom_v14_fastboot/images/`). Сами разделы `abl`, `ablbak`, `xbl`, `xbl_config` с живого телефона через EDL ещё **не снимались** — перед любой записью их нужно прочитать и сверить.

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

Также среди строк: `oem unlock`, `oem lock`, `flashing unlock`, `flashing lock`, `flashing get_unlock_ability`, `get unlock ability`, `reboot-bootloader`, `fastboot` и стандартные команды fastboot.

### 1.3. Что из этого следует (рабочая гипотеза)

- В ABL есть и разбор `devinfo` (`ANDROID-BOOT!`), и запись флагов (`SetDeviceUnlockValue(UNLOCK/UNLOCK_CRITICAL)`).
- Но там же есть явная проверка токена (`Error Get Token`, `Error Verify Token`, `Token Verify Failed`, `Error Locate Token Protocol`) и `MiToken`/`EfiChipinfo Protocol`, а также отдельная проверка EDL-токена (`Error Verify Edl Token`).
- Похоже, на SM6115 одного флага в `devinfo` недостаточно: `flashing unlock` требует валидный подписанный токен (вероятно, от сервера Xiaomi / через защищённый протокол), а `IsAllowUnlock` управляет допустимостью команды.
- Это согласуется с тем, что наш патч `devinfo` (только `ANDROID-BOOT!` + флаги) не изменил состояние блокировки.

### 1.4. Что делать дальше с ABL

1. Установить дизассемблер (capstone/keystone или аналог) локально в `_work` и разобрать AArch64-код образа `LinuxLoader` (PE32+).
2. Найти xref к строкам `IsAllowUnlock is %d`, `Error Verify Token: %r`, `Token Verify Failed`, `SetDeviceUnlockValue`.
3. Разобрать обработчик `fastboot`-команд `flashing unlock`, `flashing get_unlock_ability`, `oem unlock`.
4. Понять, где хранится токен (`devinfo`? `oem_misc1`? `misc`?), что именно проверяется и участвует ли TEE/QSEE.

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

### 2.1. Рабочая гипотеза по XBL

XBL (SBL) на Qualcomm — это загрузчик, который PBL проверяет по зашитому в чип хешу/ключу. XBL, в свою очередь, загружает и аутентифицирует `APPSBL` (ABL) по ELF-хешу и цепочке сертификатов (`SecBoot`/`PIL`). Отсюда:

- Патч полезной нагрузки `abl.elf` (даже с пересчитанным LZMA) должен ломать подпись ABL → ожидаемый отказ аутентификации на раннем этапе XBL.
- Патчить `xbl.elf` бессмысленно и опасно: его проверяет PBL по fuse, модифицированный XBL не запустится.
- Прежде чем делать вывод, гипотезу нужно проверить экспериментом (с полным EDL-бэкапом `abl`, `ablbak`, `xbl`, `xbl_config` и возможностью вернуть оригинал через no-auth firehose) и зафиксировать наблюдаемое поведение (экран, EDL, цикл перезагрузок).

## 3. Ограничения текущего анализа

- Дизассемблер в окружении не установлен (`capstone`, `keystone`, `lief`, `pefile`, `unicorn`, `r2pipe` отсутствуют; `objdump`/`llvm-objdump` не найдены).
- Пока сделан только разбор контейнеров и строк; функции и xref ещё не разобраны.
- Образы V14 с живого устройства ещё не сверены; неизвестно, совпадают ли `abl`/`xbl` на телефоне с файлами из fastboot-пакета V14. Это надо проверить чтением через EDL до любых изменений.
