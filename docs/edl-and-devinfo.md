# EDL, Sahara, Firehose и `devinfo` на Redmi 9T NFC (`lemon`)

Команды и параметры ниже проверены на устройстве 30.12.2026; выводы из статического анализа и вторичных источников помечены отдельно.

> [!CAUTION]
> Запись в разделы через EDL может привести к кирпичу. Перед любой записью:
> 1. Снимите и проверьте резервные копии затрагиваемых разделов (и как минимум `persist`, `modemst1/2`, `fsg`, `fsc`, `devinfo`, `misc`, `vbmeta`).
> 2. Убедитесь, что порт `COMxx` в командах совпадает с фактическим.
> 3. После записи всегда делайте контрольное чтение и сравнивайте SHA-256.

## 1. Вход в EDL (9008)

1. Отключить USB.
2. Отключить разъём аккумулятора (задняя крышка снята).
3. Замкнуть контакты тест-поинта.
4. Подключить USB.
5. Проверить в Диспетчере устройств / PnP: `Qualcomm HS-USB QDLoader 9008 (COMxx)`.

Команда `adb reboot edl` на заблокированной MIUI 14 **не работает**: телефон просто перезагружается в систему. Альтернатива — только тест-поинт.

Выход из EDL после операций: снять перемычку, подключить аккумулятор, передёрнуть USB. Если Windows показывает «сбой запроса дескриптора устройства» — см. раздел 8.

## 2. Геометрия разделов (сектор 4096 Б)

По GPT / `rawprogram*.xml` стокового пакета V14:

| LUN | Раздел | Start sector | Секторов | Размер |
|---:|---|---:|---:|---:|
| 0 | `frp` | 152 | 128 | 512 КиБ |
| 0 | `persist` | 6424 | 8192 | 32 МиБ |
| 0 | `persistbak` | 14616 | 8192 | 32 МиБ |
| 0 | `recovery` | 22808 | 32768 | 128 МиБ |
| 4 | `vbmeta` | 30 | 16 | 64 КиБ |
| 4 | `abl` | 2046 | 256 | 1 МиБ |
| 4 | `ablbak` | 2302 | 256 | 1 МиБ |
| 4 | `featenabler` | 5118 | 32 | 128 КиБ |
| 4 | `featenablerbak` | 5150 | 32 | 128 КиБ |
| 4 | `misc` | 5438 | 256 | 1 МиБ |
| 4 | `dtbo` | 14654 | 4096 | 16 МиБ |
| 4 | **`devinfo`** | **47422** | **16384** | **64 МиБ** |
| 4 | `boot` | 80190 | 32768 | 128 МиБ |
| 5 | `fsc` | 32 | 32 | 128 КиБ |
| 5 | `fsc` (дубль) | 2112 | 32 | 128 КиБ |
| 5 | `modemst1` | 64 | 512 | 2 МиБ |
| 5 | `modemst2` | 576 | 512 | 2 МиБ |
| 5 | `fsg` | 1088 | 512 | 2 МиБ |
| 5 | `fsgall` | 1600 | 512 | 2 МиБ |

`devinfo` в исходном состоянии — полностью нулевой (64 МиБ). Первый сектор: `start_sector=47422`, `start_byte_hex=0xb93e000`.

## 3. Загрузка firehose (Sahara)

- No-auth `prog_firehose_ddr.elf`: 660 620 Б; стоковый образ — `_work/rom_v14_fastboot/images/prog_firehose_ddr.elf.stock` (672 124 Б).
- `QSaharaServer.exe` и `fh_loader.exe` — из MiFlashPro (`XiaoMiFlash`).

Рабочий вызов:

```powershell
# Рабочий каталог = каталог, где лежит prog_firehose_ddr.elf
QSaharaServer.exe -p \\.\COM20 -s 13:prog_firehose_ddr.elf
```

Ожидаемые строки в логе:

```text
Requested ID 13, file: "...\prog_firehose_ddr.elf"
656708 bytes transferred in ... seconds
File transferred successfully
Sahara protocol completed
```

Важно:

- При запуске из другого каталога с относительным путём: `Could not find the file 'prog_firehose_ddr.elf'` → `Sahara protocol error`. После такой ошибки устройство может остаться в Sahara; `fh_loader` в этом случае пишет, что цель говорит на Sahara, а не Firehose.
- Повторный запуск Sahara без физического переподключения может зависнуть; запуск с абсолютным путём после ошибки тоже завис примерно на 90 с. Надёжнее: отключить USB, снова войти в EDL тест-поинтом, запустить Sahara из каталога с файлом.
- После успешного Sahara и `fh_loader --noreset` устройство остаётся в Firehose, и следующие вызовы `fh_loader` идут без повторного Sahara — пока не было физического переподключения.

## 4. `fh_loader.exe`: проверенные параметры

```powershell
fh_loader.exe --port=\\.\COM20 --sendxml=readback_devinfo_head_before.xml `
  --search_path=<edl-dir> --mainoutputdir=<edl-dir> `
  --noprompt --noreset --loglevel=0 --memoryname=ufs
```

- `--memoryname=ufs` обязателен: без него ошибка `Failed to open device, type:eMMC...`.
- `--loglevel=0` обязателен: при `--loglevel>=1` чтение обрывается/зависает примерно через 110 с.
- Читать кусками не больше 8 МиБ за один XML (`devinfo` 64 МиБ читали 8 частями).
- `--noprompt --noreset`: без сброса, чтобы следующие вызовы шли подряд.
- `port_trace.txt` пишется в `--mainoutputdir`.

## 5. XML для чтения и записи

Чтение 1 сектора (4096 Б) из `devinfo`:

```xml
<?xml version="1.0" ?>
<data>
  <read SECTOR_SIZE_IN_BYTES="4096" filename="devinfo_head.bin" label="devinfo"
    num_partition_sectors="1" physical_partition_number="4" start_sector="47422"/>
</data>
```

Запись 1 сектора (4096 Б) в `devinfo`:

```xml
<?xml version="1.0" ?>
<data>
  <program SECTOR_SIZE_IN_BYTES="4096" file_sector_offset="0" filename="devinfo_head.bin"
    label="devinfo" num_partition_sectors="1" partofsingleimage="false"
    physical_partition_number="4" readbackverify="false" size_in_KB="4.0"
    sparse="false" start_byte_hex="0xb93e000" start_sector="47422"/>
</data>
```

## 6. Что писали в `devinfo` и что получили

Патч-гипотеза: в первый сектор `devinfo` положить `ANDROID-BOOT!` и единичные флаги (как в старых методах для Qualcomm Xiaomi):

- `0x0000..0x000C` — `ANDROID-BOOT!` (13 байт);
- `0x0010`, `0x0018`, `0x001C`, `0x0020`, `0x0024` — `0x01`.

Файл `devinfo_unlock_head.bin`, SHA-256 `082e6ade2a0b6a73601c7e6cd9d8a4f4d505f2d9c480eff5fa7403304542f969`.

Результат:

- запись прошла, контрольное чтение совпало;
- после перезагрузки: `ro.boot.flash.locked=1`, `ro.boot.verifiedbootstate=green`, `ro.boot.vbmeta.device_state=locked`;
- **разблокировки не произошло**.

Откат: запись 4096 нулей (`ad7facb2586fc6e966c004d7d1d16b024f5805ff7cb47c7a85dabd8b48892ca7`), контрольное чтение — все нули, 0 ненулевых байт.

## 7. Почему это не сработало (рабочая гипотеза по анализу ABL и вторичным источникам)

В распакованном `abl.elf` есть и `ANDROID-BOOT!`, и `SetDeviceUnlockValue`, но также есть:

- проверка токена: `Token Length: %d`, `Error Get Token: %r`, `Error Verify Token: %r`, `Token Verify Failed, Reboot the device`;
- `IsAllowUnlock is %d`, `Flashing Unlock is not allowed`;
- `Error Locate Token Protocol`, `Error Locate MiToken Protocol: %r`, `MiToken: Locate EfiChipinfo Protocol Failed`;
- `Error Verify Edl Token: %r`, `Edl Token Verify Failed`;
- `[Loren]SetDeviceUnlockValue(UNLOCK, FALSE)`.

Похоже, на SM6115 загрузчик недостаточно «убедить» флагами в `devinfo`: нужен валидный подписанный токен (и/или проверка через защищённый протокол/чип). Это совпадает с предупреждениями источников, что `devinfo`-хак — для старых платформ.

## 8. Возврат к нормальной загрузке после `--noreset`

Если после подключения аккумулятора Windows показывает «Неизвестное USB-устройство (сбой запроса дескриптора устройства)» и adb не видит телефон:

1. Отключить USB.
2. Отключить разъём аккумулятора на 10–15 с.
3. Убедиться, что тест-поинт не замкнут.
4. Подключить аккумулятор.
5. Подключить USB.

После этого телефон штатно загрузился в MIUI 14.
