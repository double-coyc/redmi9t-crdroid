# Журнал попыток: Redmi 9T NFC `lemon`

Дата: **30.12.2026**. Серийный номер устройства и личные идентификаторы аккаунтов не публикуются (заменены на `<serial>`); порт EDL в примерах — `COM20`.

## Исходное состояние

- Xiaomi Redmi 9T NFC `lemon` (`M2010J19SY`), MIUI 14 `V14.0.5.0.SJQMIXM`, Android 12 (`V140`).
- Загрузчик заблокирован:
  - `ro.boot.flash.locked = 1`
  - `ro.boot.verifiedbootstate = green`
  - `ro.boot.vbmeta.device_state = locked`
- В системе могло быть подключено второе adb-устройство, поэтому все команды выполнялись с `-s <serial>`.
- Цель: crDroid 12.15 Official (Android 16, `chime`, 2026-12-25) + MindTheGapps 16.0 arm64.

## 1. Скачивание и проверка файлов

| Файл | Размер, байт | SHA-256 |
|---|---:|---|
| `crDroidAndroid-16.0-20261225-chime-v12.15.zip` | 1 647 573 096 | `279a9c92932e90ebc930cb5e4770a536068beae66b2425976e034d19f75f52d3` |
| `MindTheGapps-16.0.0-arm64-20261023_034858.zip` | 523 923 293 | `6929593937cd85541228e4e5db9cbb5455338bf33c75eabf610de632ac155810` |
| `OrangeFox-R12.0_14-Unofficial-chime.zip` | 71 554 473 | `ee2494a05173deac2575f6fc1db96502c9c539d11e7b5880a1c607894e0a42da` |

- zip crDroid проверен: внутри есть `boot.img` (~128 МиБ), `dtbo.img` (~16 МиБ), `recovery.img` (~128 МиБ).
- Решено (до попыток прошивки): `boot`/`dtbo`/`recovery` брать из сборки crDroid 12.15, а не из старых образов 12.5 и не из OrangeFox.
- По инструкции crDroid: удалить Google-аккаунты (FRP), затем `fastboot flash boot` → `flash dtbo` → `flash recovery` → `fastboot reboot recovery` → Format data/factory reset → Apply update → Apply from ADB → sideload crDroid → reboot to recovery → sideload GApps → reboot system.
- Firmware на странице crDroid — `V13.0.6.0.SJQMIXM`; на телефоне `V14.0.5.0.SJQMIXM` (новее).

## 2. Резервные копии

### 2.1. `/sdcard`

- Скопированы 837 файлов, ~263 МБ, в `_work/backup/lemon_sdcard_20261230/sdcard/sdcard/`.
- Дополнительно снят список пакетов (`pkg_list.txt`, 29 139 Б); в репозиторий он не кладётся.

### 2.2. EDL-бэкап разделов

Через EDL (тест-поинт, аккумулятор отключён, `Qualcomm HS-USB QDLoader 9008 (COM20)`) прочитаны разделы:

| Файл | Размер, байт | SHA-256 (из `SHA256SUMS.txt`) |
|---|---:|---|
| `devinfo.bin` | 67 108 864 | `3b6a07d0d404fab4e23b6d34bc6696a6a312dd92821332385e5af7c01c421351` |
| `frp.bin` | 524 288 | `8e9bdbf1012f89f4dec7c733daf3dadc7a6be1c581891e0e891fa466ecf72497` |
| `fsc.bin` | 131 072 | `fa43239bcee7b97ca62f007cc68487560a39e19f74f3dde7486db3f98df8e471` |
| `fsg.bin` | 2 097 152 | `e9fedbac0e7cbfe951c50c5c708f730a2d8f822b992ca84c4543ccb2af13c55f` |
| `fsgall.bin` | 2 097 152 | `ade2133af114980dc47b8b65dc8027f76ee4ad23659ed3716c8fed9e65285627` |
| `misc.bin` | 1 048 576 | `e7eae3dc27554bbf915a4c11f983e2952ed3166025e88a098bdb50809c64d7d3` |
| `modemst1.bin` | 2 097 152 | `0edd010f5bb3afd70e4fe28fdbe0079ada90c425e22a073feb91aef447cebce9` |
| `modemst2.bin` | 2 097 152 | `19bbbc0f6fba3c5acf103f0b14e646a9048b1ffd7231db8c89e0567ba8503a66` |
| `persist.bin` | 33 554 432 | `d449a51db4e2a05d671be748de14ce9b6eaedae601d9da62bd0d6fdefbd1dd66` |
| `persistbak.bin` | 33 554 432 | `dccb711d89c078676ea0ca616b5f36c6ef30c5707c56ec09b86283531c03a96c` |
| `vbmeta.bin` | 65 536 | `7c8d63fe1de9f3db52031a94ee41746f714249ad39e54d88f96c9ab1dc8b747e` |

`devinfo.bin` (64 МиБ) — полностью нулевой. Это исходное состояние, к которому потом вернулись.

## 3. Попытка офлайн-разблокировки через `devinfo`

### 3.1. Вход в EDL и загрузка firehose

- Телефон переведён в EDL замыканием тест-поинта при отключённом аккумуляторе; в PnP: `Qualcomm HS-USB QDLoader 9008 (COM20)`.
- Использовался no-auth `prog_firehose_ddr.elf` (660 620 Б), `QSaharaServer.exe` из MiFlashPro.
- Первый запуск с относительным путём из неверного рабочего каталога упал:
  - `ERROR: function: find_file:110 Could not find the file 'prog_firehose_ddr.elf'`
  - `Matching input image for ID 13 not found`
  - `Sahara protocol error`
- Повторный запуск с абсолютным путём завис на 90 с (порт/устройство осталось в промежуточном состоянии); после физического переподключения и запуска из каталога с `prog_firehose_ddr.elf` Sahara прошёл:
  - `Requested ID 13, file: "...\prog_firehose_ddr.elf"`
  - `656708 bytes transferred ...`
  - `File transferred successfully`
  - `Sahara protocol completed`

### 3.2. Геометрия `devinfo`

- GPT: сектор 4096 Б.
- LUN4: `devinfo` начинается с сектора `47422`, длина 16 384 сектора (64 МиБ).
- Для записи первого сектора использовался XML:

  ```xml
  <data>
    <program SECTOR_SIZE_IN_BYTES="4096" file_sector_offset="0"
      filename="devinfo_unlock_head.bin" label="devinfo"
      num_partition_sectors="1" partofsingleimage="false"
      physical_partition_number="4" readbackverify="false"
      size_in_KB="4.0" sparse="false" start_byte_hex="0xb93e000" start_sector="47422"/>
  </data>
  ```

- Вызов:

  ```powershell
  fh_loader.exe --port=\\.\COM20 --sendxml=program_devinfo_head.xml `
    --search_path=<edl-dir> --mainoutputdir=<edl-dir> `
    --noprompt --noreset --loglevel=0 --memoryname=ufs
  ```

### 3.3. Запись патча

Файл `devinfo_unlock_head.bin` (4096 Б, SHA-256 `082e6ade2a0b6a73601c7e6cd9d8a4f4d505f2d9c480eff5fa7403304542f969`):

- `0x0000..0x000C`: `ANDROID-BOOT!`
- `0x0010`, `0x0018`, `0x001C`, `0x0020`, `0x0024`: `0x01`
- остальное — нули.

Запись завершилась `{All Finished Successfully}`. Контрольное чтение первого сектора (`readback_devinfo_head_after.xml`) вернуло 4096 Б с тем же SHA-256 `082e6ade…2f969` — патч на месте.

### 3.4. Проверка после загрузки

- Пользователь подключил аккумулятор и передёрнул USB; телефон загрузился в MIUI.
- Проверка:

  ```text
  ro.boot.flash.locked=1
  ro.boot.verifiedbootstate=green
  ro.boot.vbmeta.device_state=locked
  ```

- **Итог: разблокировки нет.** `devinfo`-патч на MIUI 14 / SM6115 не сработал.

### 3.5. `adb reboot edl`

- Попытка перевести телефон в EDL командой `adb -s <serial> reboot edl` на заблокированной MIUI не удалась: телефон перезагрузился обратно в систему, adb снова его увидел.

## 4. Откат `devinfo`

- Телефон снова переведён в EDL тест-поинтом (аккумулятор отключён).
- Sahara загружен заново (рабочий каталог — каталог с `prog_firehose_ddr.elf`, команда `-p \\.\COM20 -s 13:prog_firehose_ddr.elf`).
- Чтение до отката (`readback_devinfo_head_pre_restore.xml`): 4096 Б, SHA-256 `082e6ade…2f969` — патч всё ещё на месте.
- Запись нулей (`program_devinfo_zero_head.xml`, `devinfo_zero_head.bin` — 4096 нулей): `{All Finished Successfully}`.
- Контрольное чтение (`readback_devinfo_head_restored.xml`):
  - размер 4096 Б;
  - SHA-256 `ad7facb2586fc6e966c004d7d1d16b024f5805ff7cb47c7a85dabd8b48892ca7`;
  - ненулевых байт: 0;
  - совпадает с исходным состоянием из бэкапа.

### 4.1. Возврат к обычной загрузке

- После подключения аккумулятора и передёргивания USB Windows показала «Неизвестное USB-устройство (сбой запроса дескриптора устройства)», adb устройство не видел; долгое удержание Power не помогало (телефон оставался в firehose после `--noreset`).
- Решение: отключить USB, отсоединить разъём аккумулятора на 10–15 с, убедиться, что тест-поинт не замкнут, подключить аккумулятор и USB.
- Телефон штатно загрузился в MIUI 14:
  - `ro.boot.flash.locked = 1`
  - `ro.boot.verifiedbootstate = green`
  - `ro.boot.vbmeta.device_state = locked`
  - Android 12, `V140`, `sys.boot_completed = 1`.

## 5. Поиск информации (Google и Google AI Mode)

Вторичные источники; выводы не проверялись на устройстве. Запросы делались именно по `lemon` / Redmi 9T NFC и родственным `lime`/`citrus` (SM6115). Основные выводы:

- Google AI Mode: бесплатных гарантированно рабочих офлайн-способов разблокировки загрузчика для `lemon` на MIUI 14 нет; `devinfo` упирается в криптографическую проверку/токен, возможны бутлуп/кирпич.
- Инженерные прошивки (`LIME_Engineering_QL2880…`, `citrus eng firmware`) загрузчик не разблокируют; после них `fastboot flashing unlock` на заблокированном устройстве не проходит.
- Тема XDA про Redmi 9T (`lime`) и EDL-тестпоинт без официального метода: рабочего бесплатного решения нет; EDL не меняет статус загрузчика.
- Готовых публичных патченых `abl`/`xbl` под SM6115 с подтверждёнными случаями для `lemon` нет; старые патчи (MSM89xx) не подходят; риск hard brick.
- Платные инструменты (EMT, UnlockTool, Hydra) для `lemon`/`lime` в основном прошивка/восстановление/снятие аккаунта; подтверждённых публичных кейсов анлока загрузчика не найдено; нужны интернет и лицензия.
- «MiUnlockTool» и подобные скрипты с GitHub всё равно обращаются к серверу Xiaomi (аккаунт + интернет + ожидание).

## 6. Статический анализ `abl.elf` / `xbl.elf`

Выполнен без записи в телефон (см. [abl-xbl-analysis.md](abl-xbl-analysis.md)):

- `abl.elf` распакован: UEFI FV → LZMA → внутренний FV 897 224 Б с `LinuxLoader` (PE32+, AArch64).
- Найдена и разобрана таблица fastboot-команд (RVA `0xBD048`).
- `flashing unlock` / `oem unlock` (RVA `0x37D6C`): через протокол `MiToken` (GUID `0C00A314-11A1-4D7A-A5C8-70BD5F88E7DF`) запрашивается токен (метод `+8`), затем вызывается `VerifyToken` (метод `+0x10`) с переданным с fastboot payload. При ошибке — `Token Verify Failed, Reboot the device` и перезагрузка; при успехе — `ResetDeviceState`, `SetDeviceUnlockValue(0, 1)`, `SetDeviceUnlockValue(1, 1)` и перезагрузка в recovery с очисткой данных. Проверки `devinfo`/`IsAllowUnlock` в обработчике нет.
- `flashing lock` / `oem lock` (RVA `0x37FAC`) сбрасывает `UNLOCK`/`UNLOCK_CRITICAL` через `SetDeviceUnlockValue` (RVA `0x27BC8`) без токена.
- `SetDeviceUnlockValue` пишет блок состояния `0xCFF98` (буфер `0xA18` байт) через протокол Qualcomm Verified Boot (GUID `8E5EFF91-21B6-47D3-AF2B-C15A01E020EC`, метод `+8`). В XBL его реализует `VerifiedBootDxe`; в строках модуля упоминаются транспорт `devinfo` и RPMB.
- `flash:` (RVA `0x36514`) запрещает запись в заблокированном состоянии и для критических/защищённых разделов.
- `xbl.elf` распакован до вложенного FV; найден DXE-модуль `MiTokenDxe` с тем же GUID протокола. `GetToken` собирает бинарный токен (для `lemon` — 36 байт: заголовок, 16 случайных байт RNG, кодовое имя `lemon`, 4 байта серийного номера `EfiChipinfo`) и кодирует его URL-safe base64. `VerifyToken` проверяет RSA-подпись ключом по RVA `0xA850` (131 слово, экспонента `0x10001`); слова ключа побайтно совпадают с `extracted_key` из `4B5F5F4B/Xiaomi-bootloader` (`ginkgo`).
- `xbl.elf` также содержит цепочки сертификатов Xiaomi, строки `APPSBL`, `SecBoot`, `PIL`, LZMA-декомпрессор и ресурсы `*_lock.bmp.gz` / `*_unlock.bmp.gz`.
- Вывод: патч `devinfo` не мог разблокировать телефон, так как обработчик unlock не читает `devinfo` и требует валидную подпись токена. Следующий шаг — экспериментальная проверка гипотезы об аутентификации ABL в XBL (требует отдельного согласования и EDL-бэкапа).

## Текущее состояние

- Телефон: Redmi 9T NFC `lemon`, MIUI 14 `V14.0.5.0.SJQMIXM`, Android 12, загрузчик **locked**, `verifiedbootstate=green`.
- `devinfo`: восстановлен в полностью нулевое состояние (проверено чтением).
- crDroid/MindTheGapps: скачаны и проверены, но **не прошивались**.
- Данные пользователя: на месте; `/sdcard` и ключевые разделы забэкаплены.
