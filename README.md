# Kate 1C Classic

Подсветка синтаксиса встроенного языка 1С:Предприятия (BSL) и языка запросов для редактора [Kate](https://kate-editor.org/). В комплект входит светлая цветовая схема, приближенная к классической расцветке конфигуратора 1С.

## Возможности

- Русский и английский синтаксис BSL (`.bsl`, `.os`).
- Язык запросов (`.sdbl`, `.1cq`), в том числе распознаваемые запросы внутри строк BSL.
- Директивы компиляции, препроцессор, комментарии.
- Сворачивание областей, процедур, функций, условий, циклов и блоков исключений.
- Цветовая схема **1C Classic Light**.

## Цветовая схема

| Элемент | Цвет | HEX |
| --- | --- | --- |
| Фон | Белый | `#FFFFFF` |
| Ключевые слова и константы | Красный | `#FF0000` |
| Идентификаторы BSL и параметры запросов | Синий | `#0000FF` |
| Комментарии | Зелёный | `#008000` |
| Строки, числа, операторы | Чёрный | `#000000` |
| Директивы и области | Коричневый | `#993300` |

## Установка

[Скачать ZIP](https://github.com/AndreyNT/kate-1c-classic/archive/refs/heads/main.zip), распаковать и закрыть Kate. Выполнять команды из корневого каталога распакованного проекта.

### Linux

```bash
base="${XDG_DATA_HOME:-$HOME/.local/share}/org.kde.syntax-highlighting"
mkdir -p "$base/syntax" "$base/themes"
cp highlight/*.xml "$base/syntax/"
cp themes/*.theme "$base/themes/"
```

### Flatpak

```bash
base="$HOME/.var/app/org.kde.kate/data/org.kde.syntax-highlighting"
mkdir -p "$base/syntax" "$base/themes"
cp highlight/*.xml "$base/syntax/"
cp themes/*.theme "$base/themes/"
```

### Windows (PowerShell)

```powershell
$base = Join-Path $env:LOCALAPPDATA 'org.kde.syntax-highlighting'
New-Item -ItemType Directory -Force -Path "$base\syntax", "$base\themes" | Out-Null
Copy-Item highlight\*.xml "$base\syntax\"
Copy-Item themes\*.theme "$base\themes\"
```

Для версии из Microsoft Store расположение пользовательских данных может отличаться.

### Ручная установка

| Файл | Каталог внутри `org.kde.syntax-highlighting` |
| --- | --- |
| [1c-bsl-classic.xml](highlight/1c-bsl-classic.xml) | `syntax/` |
| [1c-query-classic.xml](highlight/1c-query-classic.xml) | `syntax/` |
| [1c-classic-light.theme](themes/1c-classic-light.theme) | `themes/` |

Если каталоги отсутствуют, создайте их самостоятельно.

### Настройка Kate

1. Запустите Kate.
2. В настройках редактора откройте раздел цветовых схем и выберите **1C Classic Light**.
3. Откройте [example.bsl](examples/example.bsl) или [example.sdbl](examples/example.sdbl).
4. При необходимости вручную выберите **1C BSL Classic** или **1C Query Classic** в категории Sources («Исходные тексты»). Названия меню зависят от версии и локализации Kate.

## Вставка кода из конфигуратора

Вставка текста в новую несохранённую вкладку сама по себе не переключает подсветку. Сохраните документ с расширением `.bsl` или вручную выберите режим BSL. В версиях Kate с командной строкой редактора вызовите её (обычно F7) и введите:

```text
set-highlight 1C BSL Classic
```

Для регулярной работы можно использовать пустой файл-шаблон с расширением `.bsl`. Автоматическое определение языка по вставленному тексту пока не реализовано.

## Примеры

- [Модуль BSL](examples/example.bsl).
- [Текст запроса](examples/example.sdbl).

## Структура

```text
kate-1c-classic/
├── highlight/
│   ├── 1c-bsl-classic.xml
│   └── 1c-query-classic.xml
├── themes/
│   └── 1c-classic-light.theme
├── examples/
│   ├── example.bsl
│   └── example.sdbl
├── README.md
├── CHANGELOG.md
└── .gitignore
```

## Совместимость и ограничения

Используется формат KSyntaxHighlighting. В XML указана версия движка 5.79. Полная матрица совместимости Kate, KDE Frameworks 5/6 и ОС не проверена. Открытие тестового BSL-файла подтверждено пользователем. Форматы XML и JSON проверены отдельно.

Вложенные запросы распознаются, если после открывающей кавычки следуют ВЫБРАТЬ / SELECT или УНИЧТОЖИТЬ / DROP. Динамические запросы, экранированные строки и нетипичное форматирование могут подсвечиваться неполностью. Подсветка не заменяет синтаксический анализатор.

## Обратная связь

При обнаружении ошибки [создайте Issue](https://github.com/AndreyNT/kate-1c-classic/issues/new), укажите версию Kate, ОС, способ установки, ожидаемое поведение и минимальный пример кода. Не публикуйте конфиденциальные данные.

## Полезные ссылки

- [Документация Kate: подсветка синтаксиса](https://docs.kde.org/stable_kf6/en/kate/katepart/highlight.html)
- [Документация Kate: цветовые схемы](https://docs.kde.org/stable_kf6/ru/kate/katepart/color-themes.html)
- [KSyntaxHighlighting](https://github.com/KDE/syntax-highlighting)
- [KDE-bsl-syntax](https://github.com/1c-syntax/KDE-bsl-syntax) — пример организации репозитория.

Проект не является официальным продуктом фирмы «1С» или KDE.
