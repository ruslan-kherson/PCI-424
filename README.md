# PCI-424
Driver for MOTU PCI-424 Catalina/Tahoe

Приложение писалось для карты 24I/O в macOS. Как будут работать другие карты - не знаю. Тестировал только на этой.

Весь функционал работает в реальном времени. Чтоб происходило переключение дефолтных стерео каналов ввода/вывода звука, в терминале выполнить : "sudo rm -rf /Library/Preferences/Audio/*" и 
"sudo killall coreaudiod", так как утилита Audio-Midi Setup захватывает управление драйвером. Использовать Audio-Midi Setup не рекомендуется.

Для полной работоспособности GueMix FX, необходимо частично отключить SIP. Значение в Clover 0002 (ALLow
Unrestricted FS). Либо переподписать приложение (наличие Command Line Tools for Xcode):

Снимите атрибуты карантина и лишние метаданные. Это предотвратит ошибку при переподписи

sudo xattr -cr "/Applications/CueMix FX.app"

Переподпишите приложение локальной подписью
sudo codesign --force --deep --sign - "/Applications/CueMix FX.app".

И в "Конфиденциальность и безопасность" - "Универсальный доступ" добавить разрешение для GueMix FX. 

Минимальная версия мак ос Catalina, тестировалось в Tahoe.

С обсуждением или вопросами сюда [AppleLife](https://applelife.ru/threads/motu-pci-424.2979532)
