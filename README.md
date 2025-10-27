# Гайд на установку Qt и QtCreator в РФ на macOS / Windows / Linux (Debian / Ubuntu)

## macOS

### Установка Qt

1) Устанавливаем [HomeBrew](https://brew.sh/)
2) Устанавливаем Qt, например, 5 версии
```zsh
brew install qt5
```

### Установка Qt Creator

1) Выбираем зеркало

- [Yandex](https://mirror.yandex.ru/mirrors/qt.io/official_releases/qtcreator/)
- [DannHauer](https://qt-mirror.dannhauer.de/official_releases/qtcreator/)

2) Выбираем последнюю версию и скачиваем:
    - .dmg файл для macOS
    - .exe файл для Windows

3) Запускаем установщик

### Связываем Qt Creator с Qt

1) Ищем путь до Qt

- Ищем директорию с Qt
```zsh
find $(brew --prefix) -name "qt*"
```

- Из полученного выделяем путь до версии Qt включительно, например, `/opt/homebrew/Cellar/qt@5/5.15.17`

2) Вставляем полученный путь в Qt Creator и готово!

3) Если вы пропустили возможность указать путь до Qt при первом запуске, то укажите его при создании проекта.

## Windows

1) Скачиваем установщик с [зеркала Yandex](https://qt-mirror.dannhauer.de/development_releases/online_installers)

2) После запуска установщика нажимаем в левый нижний угол и вписываем
```
HTTP proxy: proxy.quterussia.ru, Port: 31031
```

## Linux (Ubuntu / Debian)

Вводим в терминал
```bash
sudo apt install qt5-default qtcreator
```
