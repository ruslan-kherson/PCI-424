# PCI-424
Driver for MOTU PCI-424 Catalina/Tahoe

Приложение писалось для карты 24I/O в macOS. Как будут работать другие карты - не знаю. Тестировал только на этой.

Чтоб происходило переключение дефолтных стерео каналов ввода/вывода звука, в терминале выполнить : “sudo rm -rf /Library/Preferences/Audio/*” и “sudo killall coreaudiod”, так как утилита Audio-Midi Setup захватывает управление драйвером. Использовать Audio-Midi Setup не рекомендуется.

Для установки MOTU Audio Installer требует две перезагрузки ПК. Два раза подтверждать разрешение для MOTU.

Минимальная версия мак ос Catalina, тестировалось в Tahoe.

С обсуждением или вопросами сюда [AppleLife](https://applelife.ru/threads/motu-pci-424.2979532)
