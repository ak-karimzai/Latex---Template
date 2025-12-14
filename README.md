# Шаблон выпускной работы (LaTeX)

Минимальный шаблон на `lualatex` с подключенным `biblatex` (`biber`). Заполните разделы своими данными и добавьте рисунки в `assets/`.

## Структура
- `main-page.tex` — точка входа, подключает все разделы.
- `00-title.tex` … `70-appendix.tex` — файлы с содержанием разделов (заглушки).
- `preambule.inc.tex` — набор пакетов и форматирование.
- `ref-lib.bib` — источники для библиографии.
- `assets/` — директория для изображений (оставлен `.gitkeep`).
- `makefile` — команды сборки.

## Требования
- `lualatex`
- `biber`
- (опционально) `make`

## Сборка
```sh
make pdf        # собрать без библиографии
make with-bib   # собрать с библиографией
make clean      # удалить временные файлы
```

Если `make` недоступен, можно выполнить вручную:
```sh
lualatex -interaction=nonstopmode main-page.tex
biber --nodieonerror main-page
lualatex -interaction=nonstopmode main-page.tex
lualatex -interaction=nonstopmode main-page.tex
```

## Как пользоваться
1. Заполните титульный лист в `00-title.tex`.
2. Вставьте свой текст в разделы (`01-abstract.tex`, `10-introduction.tex` и т.д.).
3. Добавьте сокращения в `02-abbreviations.tex`.
4. Поместите изображения в `assets/` и подключайте через `\includegraphics`.
5. Добавьте записи в `ref-lib.bib` и ссылайтесь с помощью `\cite{key}`.
6. Соберите проект (`make with-bib`), чтобы проверить верстку и список литературы.

## Советы
- Не удаляйте подключение `preambule.inc.tex` — там все настройки оформления.
- Если появляются ошибки по шрифтам, убедитесь, что установлен Times New Roman или замените в преамбуле.
- Для стабильной нумерации убедитесь, что используете `lualatex` (а не `pdflatex`).
