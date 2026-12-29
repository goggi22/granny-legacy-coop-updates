# Horror Co-op Launcher

Единый нативный Rust-лаунчер **1.4.6** для кооператива в девяти играх: **Granny Legacy**, **Granny Chapter Two**, **Granny 3**, **The House of Slendrina**, **Slendrina Asylum**, **Slendrina The School**, **Slendrina The Forest**, **The Child of Slendrina** и **Slendrina X**. Выберите серию и игру, укажите её оригинальный EXE, а лаунчер установит подходящий мод.

**[Скачать Horror Co-op Launcher для Windows x64](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.6/GrannyCoopLauncher.zip)** · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.6/GrannyCoopLauncher.zip.sha256) · [Что нового в 1.4.6](https://github.com/goggi22/granny-legacy-coop-updates/releases/tag/launcher-v1.4.6)

![Выбор серии в Horror Co-op Launcher 1.4.6](launcher.png)

## Первый запуск

1. Закройте игру. Распакуйте ZIP в отдельную папку, запустите `GrannyCoopLauncher.exe`.
2. Выберите **Granny** или **Slendrina**. В первой серии три игры Granny, во второй — шесть игр Slendrina.
3. Под карточкой укажите оригинальный EXE нужной игры из таблицы. Для игр Slendrina используется кнопка **Папка игры**.
4. Нажмите **Играть** и дождитесь установки. При первом запуске Granny подготовка библиотек может занять несколько минут.

| Игра | Версия игры | Файл игры | Версия мода | Игроков |
| --- | --- | --- | --- | --- |
| Granny Legacy | 1.9.2 | `Granny Legacy.exe` | 0.5.0-alpha.10 | до 3 |
| Granny Chapter Two | 1.2.1 | `Granny Chapter Two.exe` | 0.5.8 | до 6 |
| Granny 3 | 1.0 (x86) | `Granny 3.exe` | 1.1.2 | до 6 |
| The House of Slendrina | Unity Mono 2022.3.62f2, совместимая сборка | `House of Slendrina.exe` | Alpha 1 Online | до 3 |
| Slendrina Asylum | Unity Mono, совместимая сборка | `Slendrina Asylum.exe` | Alpha 1.1 Online | до 3 |
| Slendrina The School | Unity Mono, совместимая сборка | `Slendrina The School.exe` | Alpha 1 Online | до 3 |
| Slendrina The Forest | Unity Mono, совместимая сборка | `Slendrina The Forest.exe` | Alpha 1 Online | до 3 |
| The Child of Slendrina | Unity Mono, совместимая сборка | `The Child of Slendrina.exe` | Alpha 1 Online | до 3 |
| Slendrina X | Unity Mono, совместимая сборка | `Slendrina X.exe` | Alpha 1.4 Online | до 3 |

Основной Rust-лаунчер работает на Windows 10/11 x64 без Electron, WebView2 и .NET Framework. Установщики игр Slendrina используют .NET Framework 4.8. Игры не входят в архив; у каждого игрока нужна своя совместимая копия. Не смешивайте папки и загрузчики разных игр.

Если у вас версия ниже 1.4.1, скачайте новый ZIP и один раз замените EXE. Начиная с 1.4.1 лаунчер автоматически проверяет подписанный канал при запуске, скачивает новые версии и безопасно перезапускается. Сохранённые пути игр не сбрасываются. Без интернета можно продолжить работу с установленной версией. Назад к выбору серии — кнопкой **Серии** или Escape.

![Карточки трёх глав Granny](launcher-granny.png)

## Как играть вместе

Все четыре игры поддерживают кооператив через Relay по коду комнаты. У игроков должны совпадать игра и версия мода. Granny также поддерживает прямое соединение через LAN/VPN. Для House отдельный сервер уже работает, поэтому запускать локальный Relay для интернет-игры не нужно. Хост остаётся в игре до конца раунда.

### Глава I · Granny Legacy

**0.5.0-alpha.10** · обычный кооператив и Granny Hunt.

- Интернет: **Co-op → Rooms → Create Room**; друзья подключаются через **Join by Code** или список комнат, если комната публичная.
- Hunt: один участник управляет Бабкой, остальные должны выбраться из дома. В alpha.10 обновлены движение на лестницах, дальность удара и восстановление зависшего подключения после смены дня.
- Для прямого соединения в LAN/VPN используйте следующие шаги:

1. Хост открывает **Co-op → Network → Direct / IP + VPN**, затем **Continue to Create → Create Direct Room**.
2. В **Invite Friends → Host LAN / VPN Addresses** хост выбирает свой IPv4 в общей сети кнопкой **Next IP**, нажимает **Copy** и отправляет адрес друзьям.
3. Гости открывают **Co-op → Rooms → Join by Code**, вводят адрес вместе с портом, например `10.0.0.5:26960`, и нажимают **Connect**. После **Ready** у всех гостей хост нажимает **Start Game**.

### Глава II · Granny Chapter Two

**Chapter Two Co-op 0.5.8 (стабильный релиз)** · до 6 игроков.

В 0.5.8 общий радиоэфир синхронизирован для авторизованных комнат, а при включении ближе к окончанию фрагмента предусмотрено достаточное время воспроизведения.

В 0.5.6 гранаты синхронизированы для всей команды. Нажмите E, чтобы открыть ящик и взять гранату свободными руками. ЛКМ запускает бросок с запалом на три секунды. В режиме выживания взрыв опасен для всей команды. Обычный сброс оставляет гранату без запала.

В 0.5.5 дробовик может обезвредить сразу двух врагов. Команда видит время отключения. Метки следуют за целями, мануал вертолёта общий, а предметы после гибели остаются у ног игрока. Владелец приватного радио может предоставить временный доступ комнате Relay, даже если он вошёл гостем.

1. В главном меню нажмите **COOP** или **F6**. На вкладке **SURVIVOR** выберите персонажа.
2. Для игры через интернет хост открывает **ROOMS → CREATE ROOM**, указывает название, лимит игроков и сложность, выбирает **INVITE ONLY** или **PUBLIC / LISTED** и создаёт комнату. Друзья подключаются из списка комнат или через **JOIN BY CODE** по коду приглашения (и паролю, если задан).
3. Для прямого соединения в одной сети или через VPN используйте **NETWORK → HOST DIRECT / JOIN DIRECT**, IP хоста и UDP-порт 26961.
4. Гости нажимают **READY**. Хост выбирает режим, затем **START MATCH**. Сложность Easy / Normal / Hard / Extreme задаёт хост; Practice остаётся мирным.

**Что доступно в Chapter Two**

- Совместное выживание и четыре маршрута побега, включая лодку и вертолёт; общие двери, ящики, защёлки, предметы, механизмы, боезапас и смена дней.
- Синхронизация врагов, их атак, шагов и реплик; укрытия под столом и кроватью, спасение напарника, восстановление предметов при отключении.
- Плавные анимации ходьбы, бега, приседания, подбора и использования предметов, подъёма и спуска по лестнице.
- Девять эмоций, включая Gangnam Style, Take the L, Floss, Hype, Fresh и Electro Shuffle. Зажмите **Alt**, выберите эмоцию мышью и отпустите Alt. Во время танца доступно движение от третьего лица.
- Командные метки по нажатию колёсика мыши (Mouse3): предметы, двери, места и враги; видимый враг после метки на 8 секунд обводится контуром у всех, в том числе через стены. Исправлен устойчивый выход с лестницы на обоих этажах.
- Наблюдение с вращением камеры и приближением/отдалением; радио с синхронизацией, Дед танцует возле включённого радио. Пользовательское радио использует отдельный приватный доступ; в публичный архив музыка и ключи доступа не входят.

Для совместной игры обновитесь у всех участников до одной версии. Тесты выполнены на изолированных копиях Unity с прямым UDP и локальным Relay; реальный удалённый WAN-сеанс на отдельных компьютерах не заявлен.

[История релизов и изменения 0.5.8](https://github.com/goggi22/granny-legacy-coop-updates/releases/tag/v0.5.8)

### Глава III · Granny 3

**Granny 3 Co-op 1.1.2** · до 6 игроков · оригинальная Granny 3 версии 1.0, IL2CPP x86.

1.1.2: исправлены Слендрина, модели игроков, синхронизация лифта, наблюдение, таймер смерти и индикатор отмычки. Выстрелы Деда в меню по-прежнему отключены; в одиночной игре доступен возврат в кооп (F6).

Холодное лобби у особняка: живые 3D-модели, выбор персонажа, список игроков с реальным пингом, готовность и кик у хоста. Звук и графика настраиваются отдельно для каждого клиента.

1. Выберите `Granny 3.exe` на третьей карточке. Новое главное меню кооператива откроется автоматически.
2. Хост создаёт **Host relay**, гости вводят код и нажимают **Join relay**. Для LAN/VPN доступны **Host LAN / Join LAN** и порт `26963`.
3. Хост выбирает Practice/Co-op, Easy/Normal/Hard/Extreme, Бабку и/или Деда, Слендрину и вступление. Гости нажимают Ready.
4. **Alt** — эмоции, **Mouse3** — командная метка, **Tab**, ПКМ и колесо — наблюдение; удерживайте E для взлома замков и освобождения из капкана.

Общие предметы, шкафы и двери, скрытые ключи, вазы и вода, доска, костёр, мишка/колыбель, кокос и гильотина, ружьё/рогатка, враги, боеприпасы, капканы, дни и смерти, переподключение, три персонажа и совместный побег через ворота. В оригинальной версии 1.0 доступен именно этот маршрут; все шесть нативных раскладок проверены до победы. Финальная сборка прошла **30 сценариев и 1515 автоматизированных проверок**. Это не гарантия каждого ручного взаимодействия или совместимости с другими версиями игры. Сетевой ИИ адаптирован под кооператив. Отдельный HTTPS/UDP Relay проверен пятью гостевыми каналами; игровой WAN-сеанс на отдельных ПК пока не заявлен.

**[Релиз Granny 3 Co-op 1.1.2](https://github.com/goggi22/granny-legacy-coop-updates/releases/tag/granny3-v1.1.2)**

### Slendrina · The House of Slendrina

**House of Slendrina Co-op Alpha 1 Online** · до 3 игроков.

![Карточки всех шести игр Slendrina](launcher-slendrina.png)

1. Выберите **Slendrina → The House of Slendrina**, затем оригинальный EXE.
2. Запустите игру и нажмите **Coop** в главном меню. Relay по умолчанию: `https://itsd4wg.cv/house`.
3. Хост создаёт комнату и передаёт друзьям код. Гости вводят код и подключаются. Хост выбирает Easy, Normal или Hard и запускает матч.
4. У каждого игрока собственная Слендрина и локальные скримеры. Ключи, восемь частей картины, двери и головоломки общие.
5. Если один игрок погибает, раунд автоматически начинается заново у всей команды без пересоздания комнаты. Финальная катсцена запускается у всех.

**Управление:** E — взаимодействие, C / левый Ctrl — присесть, Alt — эмоции, Mouse3 — метка, Tab — карта, ← / → — этажи. Мая, Ева и Ника доступны в качестве моделей игроков.

Публичный VPS Relay отделён от Granny. Проверены HTTPS, два гостевых UDP-канала и подключение трёх реальных процессов Unity с общим раундом и подбором ключа. Полное ручное прохождение на трёх разных ПК пока не проверено.

[Скачать мод отдельно](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.1/HouseCoop-Alpha1-Online.zip) · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.1/HouseCoop-Alpha1-Online.zip.sha256)

### Slendrina · Asylum

**Asylum Co-op Alpha 1.1 Online** · до 3 игроков.

- Общие восемь страниц дневника, ключи, двери, ящики, шкафы и лечебные предметы.
- Слендрина и скримеры локальные; мать Слендрины общая: хост симулирует её ИИ, погоню и взаимодействие с дверями, а действия и урон синхронизируются.
- Мая, Ева, Ника, эмоции, метки; автоматический перезапуск общего раунда при смерти любого игрока и общий финал.
- Хост создаёт комнату в Coop, гости вводят код. Relay: `https://itsd4wg.cv/asylum`. Проверены 60 контрольных событий на трёх процессах, в том числе через VPS.

- В Alpha 1.1 исправлено обнаружение хоста матерью через невидимые триггеры. Реальные стены блокируют видимость; проверены атаки каждого игрока, шкафы и двери. Обновление прежней официальной Alpha 1 выполняется безопасно.
[Скачать мод отдельно](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.2/AsylumCoop-Alpha1.1-Online.zip) · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.2/AsylumCoop-Alpha1.1-Online.zip.sha256)

### Slendrina · The School

**The School Co-op Alpha 1 Online** · до 3 игроков.

- Общие восемь предохранителей, ключи, двери, аптечки, медвежонок, пазл фотографии и родная финальная катсцена.
- Мая, Ева, Ника, эмоции, метки и карта четырёх этажей.
- У каждого локальная Слендрина и скримеры; при смерти одного игрока весь раунд автоматически перезапускается. Финал запускается сразу у всех.
- Хост создаёт комнату в Coop, гости вводят код. Relay: `https://itsd4wg.cv/school`. Проверены 43 локальных и 12 VPS-сценариев на трёх процессах.

[Скачать мод отдельно](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.1/SchoolCoop-Alpha1-Online.zip) · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.1/SchoolCoop-Alpha1-Online.zip.sha256)

### Slendrina · The Forest

**Alpha 1 Online** · до 3 игроков. 7 ключей гроба, генератор, лом, канистра, замки и общий финал. Мама атакует хоста и обоих гостей. 56 локальных и 32 VPS-проверки.

Отдельный Relay: `https://itsd4wg.cv/forest`. Локальная Слендрина и скримеры, общие предметы, рестарт всей команды после смерти любого участника, общий финал.

[Скачать мод отдельно](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.2/ForestCoop-Alpha1-Online.zip) · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.2/ForestCoop-Alpha1-Online.zip.sha256)

### Slendrina · The Child of Slendrina

**Alpha 1 Online** · до 3 игроков. 8 фрагментов ключа, сейф, дневник, общие скрытые ключи. Ребёнок и Слендермен проверены против каждого участника. 62 локальные и 23 VPS-проверки.

Отдельный Relay: `https://itsd4wg.cv/child`. Локальная Слендрина и скримеры, общие предметы, рестарт всей команды после смерти любого участника, общий финал.

[Скачать мод отдельно](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.2/ChildCoop-Alpha1-Online.zip) · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/launcher-v1.4.2/ChildCoop-Alpha1-Online.zip.sha256)

### Slendrina · Slendrina X

**Alpha 1.4 Online** · до 3 игроков. Пазл с плитками, пианино, наковальня, меч, битва и общий финал. Монстр и два паука проверены против каждого из трёх игроков. 70 локальных и 38 VPS-проверок. В Alpha 1.1 исправлены попадания мечом по паукам, добавлены баннихоп (Space с ускорением до 1,65×), танцы в движении и камера от третьего лица. 32 целевые проверки новой сборки. Для совместной игры обновитесь все. Alpha 1.2: GoldSrc-inspired uncapped bunnyhop, air-strafe, crouch-hop, speedometer, original procedural butterfly knife with F inspect. 89 automated gameplay checks passed; no private assets. Alpha 1.3 hotfix: remote avatars no longer obstruct the native final ritual camera or book. Native duel and synchronized escape retained; 12 targeted checks passed on three real game processes. Alpha 1.4: only the host enters and fights the final ritual; guests retain normal movement in the pre-finale room. Shared key and final escape after host native transition. Update all players and create a fresh room (new handshake SlendrinaX1.4). 18 targeted native gameplay checks passed.

Отдельный Relay: `https://itsd4wg.cv/slendrinax`. Локальная Слендрина и скримеры, общие предметы, рестарт всей команды после смерти любого участника, общий финал.

[Скачать мод отдельно](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/slendrinax-v0.1.4/SlendrinaXCoop-Alpha1.4-Online.zip) · [SHA-256](https://github.com/goggi22/granny-legacy-coop-updates/releases/download/slendrinax-v0.1.4/SlendrinaXCoop-Alpha1.4-Online.zip.sha256)
Все шесть игр Slendrina пока в Alpha. Полное ручное прохождение с трёх физических ПК не проверено; сетевые тесты проводились на трёх реальных процессах Unity, в том числе через VPS. У каждой игры свой Relay.

## Обновления

Для Granny лаунчер проверяет отдельные подписанные каналы, SHA-256 файлов, скачивает только изменившиеся файлы и сохраняет настройки. Резервные копии находятся в `.granny-coop-launcher/transactions` внутри папки игры. Если установка прервалась, закройте игру и откройте лаунчер снова.

Все шесть модов Slendrina встроены в лаунчер 1.4.6. При установке сохраняется резервная копия исходной `Assembly-CSharp.dll`. Лаунчер проверяет совместимость и отказывается перезаписывать неизвестные модификации. Asylum и Slendrina X Alpha 1 обновляется до Alpha 1.1 только при подтверждённых исходных и установленных файлах. Для ручного удаления используйте `Remove.cmd` из архива мода. Для установки Alpha 1.1 в Slendrina X достаточно перезапустить самообновляющийся лаунчер и запустить игру. Slendrina X official Alpha 1 and 1.1 upgrade automatically to Alpha 1.2; custom DLLs are preserved. Verified Slendrina X Alpha 1, 1.1 and 1.2 upgrade directly to Alpha 1.3; unknown/private DLLs are preserved. Verified Slendrina X Alpha 1, 1.1, 1.2 and 1.3 upgrade directly to Alpha 1.4; unknown/private DLLs are preserved. All players must restart/update before creating a new X room.

Для обычной установки достаточно `GrannyCoopLauncher.zip`. Служебные файлы Granny лаунчер скачивает сам. Сам лаунчер использует отдельный подписанный RSA/SHA-256 манифест `launcher.json` в основной ветке, не зависящий от релизов игр.

