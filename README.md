# Гайд на установку Qt и QtCreator в РФ на macOS

## Установка Qt

1) Устанавливаем [HomeBrew](https://brew.sh/)
2) Устанавливаем Qt, например, 5 версии
```
brew install qt5
```

## Установка Qt Creator

1) Выбираем зеркало

- [Yandex](https://mirror.yandex.ru/mirrors/qt.io/official_releases/qtcreator/)
- [DannHauer](https://qt-mirror.dannhauer.de/official_releases/qtcreator/)

2) Выбираем последнюю версию и скачиваем .dmg файл под
3) Далее запускаем .dmg файл и устанавливаем как обычное приложение

## Связываем Qt Creator с Qt

1) Ищем путь до Qt

- Ищем директорию с Qt
```
find $(brew --prefix) -name "qt*"
```

- Из полученного выделяем путь до версии Qt включительно, например,

```
/opt/homebrew/Cellar/qt@5/5.15.17
```

2) Вставляем полученный путь в Qt Creator и готово!

3) Если вы пропустили возможность указать путь до Qt при первом запуске, то укажите его при создании проекта.

## Замечание

Способ работает и на Linux, и на Windows, ведь на зеркалах есть версии под них тоже, но HomeBrew нету, поэтому можно попробовать использовать
[Chocolatey](https://chocolatey.org/) на Windows или встроенный в Ваш Linux-дистрибутив пакетный менеджер.
