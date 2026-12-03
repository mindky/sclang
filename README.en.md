SC LANG

.lang localization editor for Stalcraft and Stalzone.
Version 0.6.1.
Developed in free time.
Russian version: README.md

WHAT IT DOES

SC Lang opens a .lang file. It shows keys and values. It searches text by key and value. It saves edits. It applies ready-made name replacement sets. It keeps keys. It changes only values after the = sign.

REQUIREMENTS

- Windows 10 or 11.
- .NET Framework 4.8. It comes with Windows 10 and 11.
- Game closed when you save the file.

QUICK START

1. Run sclang.exe.
2. Pick a theme on first launch.
3. Click Find .lang (Найти .lang) or Browse (Обзор).
4. Pick a .lang file.
5. Click Start (Начать).

On the next launch SC Lang opens the last file.

MAIN WINDOW

- Open (Открыть): pick a .lang file manually.
- Save (Сохранить): write changes to the current file.
- Save as (Сохранить как): save to a new file.
- Auto-find .lang (Автонайти .lang): find files in %APPDATA%\EXBO and Program Files.
- Settings (Настройки): theme, backups, preview, welcome screen.
- Preset (Пресет): pick a built-in or custom preset.
- Apply (Применить): apply the preset to the current file.
- Undo preset (Отменить пресет): restore values from before the last preset.
- Custom (Свои): create, edit or delete a custom preset.
- Search (Поиск): filter by key and value.

You cannot edit keys. Double-click a value cell to edit it.

SEARCH

- Ctrl+F: focus the search box.
- Enter or F3: next result.
- Shift+Enter or Shift+F3: previous result.
- Esc: clear the search.

Search filters rows by key and value. Case does not matter.

SAVING

- SC Lang creates a .bak copy before it writes the file.
- A setting turns the copy off.
- Encoding stays the same: UTF-8 or Windows-1251.
- Line endings stay the same.
- If the game is open, saving fails. Close the game.

BUILT-IN PRESETS

Classic

Changes names to the old versions.

- Рубеж: Долг.
- Заря: Свобода.
- Обочина: Кордон.
- Празднество: Арена Русов or Арена Ворона. SC Lang picks one variant at apply time.
- Anomalies: Разряд: Электра, Зажигалка: Жарка, Нора: Пузырь, Омут: Воронка.
- ОЦ-14М «Разряд» stays unchanged. The rule has the ОЦ-14М exception.
- Mutants: Бестия: Химера, Шавка: Слепой пёс, Упырь: Кровосос.
- Artifacts: Цибуля: Медуза, Ершик: Морской еж, Роза: Каменный цветок.

Fun

Uses the Classic rules and adds its own.

- Институт: Инсульт.
- Кузня-11: Кухня-11.
- Приток: Криветок.
- Дикий Север: Долгий Север or Шепотливый Север. SC Lang picks one variant at apply time.
- Малая Бердовка: Малая Токмачка.
- Барьер: БульБуль.
- Отражение: еинежартО.
- Черный объезд: Белый объезд.
- Убежище: Квартира Зива, Неизвестная карта or location.name.danger.zone. SC Lang picks one variant at apply time.
- Шахты: Шашки.

Anomalies, mutants and artifacts keep the Classic names in Fun.

WHAT STAYS UNCHANGED

- Убежище changes only as a standalone name.
- Names like Убежище Зверя, Убежище бандитской шайки, Убежище Дырокола, Убежище Просвещенного, Убежище Шамана and Убежище «Тайфуна» stay unchanged.
- Achievements stay unchanged. Example: Ваше Убежище посетили 1000 раз.
- Завершить «Крысятник» stays unchanged.
- The item Зарисовки Бороды stays unchanged.
- Заряженная водка stays unchanged.
- ОЦ-14М «Разряд» stays unchanged.
- ЭГ-1 «Барьер» stays unchanged.

HOW TO APPLY A PRESET

1. Open a .lang file.
2. Pick a preset.
3. Click Apply (Применить).
4. Check the preview.
5. Click Apply in the preview window.
6. Save the file.

If Classic is selected and the file contains Празднество, SC Lang asks which arena to use. The choice applies to all cases.

The Undo preset button restores values from before the last application.

CHANGE EXAMPLES

Classic

- Обочина: Кордон.
- Рубеж: Долг.
- Заря: Свобода.
- Разряд: Электра.
- Бестия: Химера.
- Роза: Каменный цветок.

Fun

- Институт: Инсульт.
- Приток: Криветок.
- Отражение: еинежартО.
- Черный объезд: Белый объезд.
- Шахты: Шашки.
- Малая Бердовка: Малая Токмачка.

Variants

- Празднество: Арена Русов or Арена Ворона.
- Дикий Север: Долгий Север or Шепотливый Север.
- Убежище: Квартира Зива, Неизвестная карта or location.name.danger.zone.

Exact values by key

- map.location.id.north_forge.name=Кухня-11
- map.location.id.north_hrop.name=Храбрая топь

File before and after

Key map.location.id.kordon.name:

- before: Обочина
- after: Кордон

Key map.location.id.north_mines.name:

- before: Шахты
- after: Шашки

Key item.wpn.ots14m.name:

- before: ОЦ-14М «Разряд»
- after: ОЦ-14М «Разряд»

Keys stay the same. Values after the = sign change.

CUSTOM PRESETS

1. Click Custom (Свои).
2. Click New (Новый).
3. Enter a name.
4. Pick a ready change in Ready (Готовые) and click Insert (Вставить). Or fill the tabs manually.
5. Click Save (Сохранить).

The (all forms) marker inserts every case form. Example: Рубеж, Рубежа, Рубежу, Рубежем, Рубеже.

Prefixes show the source:

- [Classic]: rules from Classic.
- [Fun]: rules from Fun.
- [Classic exact] and [Fun exact]: exact values by key.

Categories: [Формы], [Локации], [Артефакты], [Мутанты], [Аномалии], [Точные значения].

Filter: Все, Формы, Classic, Fun, Classic exact, Fun exact.

Files live in custom_presets\<name>.preset.

Format:

- name=My preset
- [rules]
- Old => New
- [exact]
- key=value

Buttons: Duplicate (Дублировать), Edit (Изменить), Delete (Удалить).

OWN RULES IN PRESETS.TXT

presets.txt sits next to sclang.exe.

Text replacements:

- [classic]
- Old => New
- [fun]
- Old => New

Rules in [fun] apply together with [classic]. Case matters. Longer rules run first.

Exception:

Барьер => БульБуль || ЭГ-1 «Барьер»

If a value contains the text after ||, the rule does not apply.

Replacement variant:

- [classic]
- Празднество => Арена Русов
- Празднество => Арена Ворона

If the same Old value appears more than once, SC Lang picks one variant and uses it for all matches.

Exact values by key:

- [classic.exact]
- checkpoints.dungeon_base_duty_lesta.control_point=База «Долга»
- [fun.exact]
- map.location.id.north_forge.name=Кухня-11

Exact values apply after replacements. Fun takes classic.exact, then fun.exact.

THEMES

- Light.
- Dark.
- OLED.
- Exbo (light).
- Exbo (dark).
- Exbo (Launcher).
- STALZONE.
- Custom.

Custom theme:

- an image or GIF for the background.
- colors for the background, panels, cells, text and accent.
- color picking from the image.
- GIF animation on and off.

SETTINGS

Click Settings (Настройки) in the main window.

- theme.
- GIF animation.
- .bak backup.
- preset preview.
- show the welcome screen again.

settings.ini sits next to the program.

HOTKEYS

- Ctrl+F: search.
- Enter or F3: next result.
- Shift+Enter or Shift+F3: previous result.
- Esc: clear the search.

PROGRAM FILES

- sclang.exe: the program.
- presets.txt: built-in presets.
- settings.ini: settings.
- custom_presets: custom presets.
- sclang.ico: icon. It is the ОТС server icon.
- NativeUi.cs: dark window title bars.
- build.bat: build script.
- README.en.md: English version.
- CHANGELOG.md: version history.
- source .cs files.

TROUBLESHOOTING

File not found
Click Auto-find .lang (Автонайти .lang) or Open (Открыть) and pick the file.

Saving fails
Close the game. Check folder permissions. Run the program as administrator.

Names are broken
Close the program. Restore the .bak file. Or click Undo preset before you save.

Garbled text
The file must be UTF-8 or Windows-1251. SC Lang detects the encoding. If it does not know the encoding, save a copy of the file and open it manually.

BUILD

You need .NET Framework 4.x.

Run build.bat.

The build uses csc.exe from Windows and /codepage:65001 for Cyrillic text.

LIMITS

- Presets change values, not keys.
- Presets apply to every matching value in the file.
- Custom presets do not sync between computers.
- A large .lang file takes a few seconds to load.
