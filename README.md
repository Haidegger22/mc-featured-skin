# Midnight Commander — featured skin with yellow highlight

Кастомный скин для Midnight Commander на основе `featured`, с жёлтой подсветкой выделенного файла и включёнными скрытыми файлами.

## Особенности

- 🟦 **Синий фон** панелей
- 🟡 **Жёлтый текст** при выделении (видно не перекрывая)
- 👁️ **Скрытые файлы** показаны всегда

## Установка

### 1. Скопировать скин

```bash
mkdir -p ~/.local/share/mc/skins
cp my-featured.ini ~/.local/share/mc/skins/
```

### 2. Применить

```bash
# Через конфиг (насовсем)
echo "skin=my-featured" >> ~/.config/mc/ini

# Или через флаг при запуске
mc --skin=my-featured
```

### 3. Скрытые файлы

```bash
echo "show_dot_files=true" >> ~/.config/mc/ini
```

### 4. Обёртка для терминала

```bash
cat > /usr/local/bin/mc-light << 'WRAP'
#!/bin/bash
TERM=linux mc --skin=my-featured "$@"
WRAP
chmod +x /usr/local/bin/mc-light
```

## Что меняли относительно featured

| Параметр | Было | Стало |
|----------|------|-------|
| `selected` | `black;cyan` | `yellow;blue` |
| `viewselected` | — | `yellow;blue` |

Белый текст на синем → жёлтый на синем. Подсветка видна, текст не пропадает.

## Цвета на консоли (16-color VGA)

На fbcon (фреймбуферная консоль) используется 16-цветная палитра. Скин использует стандартные именованные цвета без смены аппаратной палитры VGA.

## Файлы

- `my-featured.ini` — файл скина

## Связанные репозитории

- [zero2w-terminal-menu](https://github.com/Haidegger22/zero2w-terminal-menu) — терминальное меню для Zero 2W
- [zero2w-spotpear-3.5inch-lcd-g-st7796s](https://github.com/Haidegger22/zero2w-spotpear-3.5inch-lcd-g-st7796s) — настройка дисплея
