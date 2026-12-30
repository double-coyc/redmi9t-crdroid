# Источники, файлы и контрольные суммы

Все хеши ниже посчитаны локально для скачанных копий. Сами бинарники, архивы прошивок и резервные копии в git не попадают (см. корневой `.gitignore`).

## 1. Прошивка и дополнения

| Файл | Размер, байт | SHA-256 | Откуда |
|---|---:|---|---|
| `crDroidAndroid-16.0-20261225-chime-v12.15.zip` | 1 647 573 096 | `279a9c92932e90ebc930cb5e4770a536068beae66b2425976e034d19f75f52d3` | crDroid Official для `chime`, страница загрузки `https://crdroid.net/chime/12` |
| `MindTheGapps-16.0.0-arm64-20261023_034858.zip` | 523 923 293 | `6929593937cd85541228e4e5db9cbb5455338bf33c75eabf610de632ac155810` | MindTheGapps 16.0 arm64, ссылка со страницы GApps LineageOS |
| `OrangeFox-R12.0_14-Unofficial-chime.zip` | 71 554 473 | `ee2494a05173deac2575f6fc1db96502c9c539d11e7b5880a1c607894e0a42da` | Неофициальный OrangeFox для `chime`; скачан, но не использовался |

- Инструкция по установке crDroid: `https://crdroid.net/chime/12/install`.
- На странице установки указана firmware `V13.0.6.0.SJQMIXM`; на телефоне уже `V14.0.5.0.SJQMIXM` (новее).
- Внутри zip crDroid 12.15: `boot.img`, `dtbo.img`, `recovery.img` — их и планировалось использовать вместо старых образов 12.5 и OrangeFox.

## 2. Стоковая прошивка V14 и разобранные образы

Локальный архив: `lime_global_images_V14.0.5.0.SJQMIXM_20230619.0000.00_12.0_global_917a4eb0bb.tgz`.

Из него в `_work/rom_v14_fastboot/images/` распакованы, в частности:

- `abl.elf` — 208 896 Б (ELF32, внутри UEFI FV + LZMA);
- `xbl.elf` — 3 992 896 Б (ELF64);
- `xbl_config.elf` — 43 052 Б (ELF64);
- `rawprogram4.xml`, `gpt_main4.bin` — геометрия разделов.

Копия раздела `vbmeta` с живого устройства (из EDL-бэкапа): 65 536 Б, SHA-256 `7c8d63fe1de9f3db52031a94ee41746f714249ad39e54d88f96c9ab1dc8b747e`.

## 3. Резервные копии

Локально в `_work/backup/`:

- `lemon_sdcard_20261230/` — `/sdcard`, 837 файлов, ~263 МБ;
- `lemon_edl_20261230/` — EDL-бэкап разделов и `SHA256SUMS.txt`.

Основные хеши из `SHA256SUMS.txt`:

| Раздел | Размер, байт | SHA-256 |
|---|---:|---|
| `devinfo` (исходный, все нули) | 67 108 864 | `3b6a07d0d404fab4e23b6d34bc6696a6a312dd92821332385e5af7c01c421351` |
| `frp` | 524 288 | `8e9bdbf1012f89f4dec7c733daf3dadc7a6be1c581891e0e891fa466ecf72497` |
| `fsc` | 131 072 | `fa43239bcee7b97ca62f007cc68487560a39e19f74f3dde7486db3f98df8e471` |
| `fsg` | 2 097 152 | `e9fedbac0e7cbfe951c50c5c708f730a2d8f822b992ca84c4543ccb2af13c55f` |
| `fsgall` | 2 097 152 | `ade2133af114980dc47b8b65dc8027f76ee4ad23659ed3716c8fed9e65285627` |
| `misc` | 1 048 576 | `e7eae3dc27554bbf915a4c11f983e2952ed3166025e88a098bdb50809c64d7d3` |
| `modemst1` | 2 097 152 | `0edd010f5bb3afd70e4fe28fdbe0079ada90c425e22a073feb91aef447cebce9` |
| `modemst2` | 2 097 152 | `19bbbc0f6fba3c5acf103f0b14e646a9048b1ffd7231db8c89e0567ba8503a66` |
| `persist` | 33 554 432 | `d449a51db4e2a05d671be748de14ce9b6eaedae601d9da62bd0d6fdefbd1dd66` |
| `persistbak` | 33 554 432 | `dccb711d89c078676ea0ca616b5f36c6ef30c5707c56ec09b86283531c03a96c` |
| `vbmeta` | 65 536 | `7c8d63fe1de9f3db52031a94ee41746f714249ad39e54d88f96c9ab1dc8b747e` |

Патч `devinfo` (первый сектор, 4096 Б) имел SHA-256 `082e6ade2a0b6a73601c7e6cd9d8a4f4d505f2d9c480eff5fa7403304542f969`; после отката сектор снова нулевой (`ad7facb2586fc6e966c004d7d1d16b024f5805ff7cb47c7a85dabd8b48892ca7`).

## 4. Инструменты

- `QSaharaServer.exe`, `fh_loader.exe`, `XiaoMiFlash.exe` — из MiFlashPro (`_work/tools/MiFlashPro/app/XiaoMiFlash/`).
- `adb.exe` — platform-tools (`_work/tools/platform-tools/`).
- `fastboot.exe` — также в MiFlashPro (`BL_To_EDL_Tool`).
- `prog_firehose_ddr.elf` — no-auth firehose, 660 620 Б, SHA-256 `b059ebb9b328b856053a9109971eb9d310ba68ea0d4df5828f4a043f01f015e6`. Стоковый `prog_firehose_ddr.elf.stock` (672 124 Б) лежит в `_work/rom_v14_fastboot/images/`.

## 5. Публикации и обсуждения

- XDA, тема про Redmi 9T (`lime`) и EDL-тестпоинт без официального метода: `https://xdaforums.com/t/4331847/` (инженерная прошивка `LIME_Engineering_QL2880-lime-V065-Q-0613_by-VD171.zip`, пароль `VD171`). Вывод из темы: загрузчик она не разблокирует.
- XDA, тема об инженерной прошивке POCO M3 (`citrus`, mifirm id 99) — также не про разблокировку.
- Платные боксы (EMT, UnlockTool, Hydra): по открытым данным — прошивка/восстановление/снятие аккаунта; подтверждённых публичных случаев разблокировки загрузчика `lemon` не найдено, нужны интернет и лицензия.
- `https://github.com/4B5F5F4B/Xiaomi-bootloader` — README, `fastboot/unlock.py`, `verify/verify.c` (разбор `ginkgo`, MIUI 11). Вторичный источник; использован для сравнения формата токена и ключа. Ключ проверки в `MiTokenDxe` из стокового `xbl.elf` V14 для `lemon` побайтно совпал с `extracted_key` из `verify/verify.c`.
- `https://github.com/keyarr/oems24-audit` — независимый разбор Qualcomm Verified Boot на Samsung Galaxy S24 Ultra (декомпилированные DXE-модули). Вторичный источник; использован для сопоставления GUID `8E5EFF91-21B6-47D3-AF2B-C15A01E020EC` с `gEfiQcomVerifiedBootProtocolGuid` и метода `VBRwDeviceState` (`+8`, `0` — чтение, `1` — запись). На `lemon` это отдельно не проверялось.
- `https://github.com/YuKongA/ghostlock-app/issues/727` — вторичное наблюдение о том, что `IsAllowUnlock` (по `frp`) не является гейтом разблокировки и что проверка токена уходит глубже. На нашем устройстве не проверялось.

## 6. Оговорки

- Материалы из Google и Google AI Mode — вторичные, ИИ может ошибаться; перед выводами их стоит перепроверять по первоисточникам.
- Официальный путь разблокировки (Mi Unlock) требует интернет, Mi-аккаунт и период ожидания; офлайн-альтернативы среди платных/бесплатных инструментов для `lemon` не подтверждены.
- Серийные номера, идентификаторы аккаунтов и личные данные в репозиторий не включаются.
