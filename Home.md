##### World of Tanks - Mods
## .. GUIFlash ..
_Позволяет динамически создавать компоненты для отображения текстовой и графической информации в Flash интерфейсе игры World of Tanks. Создание и управление компонентами производится через Python скрипты (модификации клиента)._

Для использования необходимо добавить пакет **[gambiter.guiflash_0.x.x.wotmod](https://github.com/GambitER/GUIFlash/releases)** в папку для модификаций игры.

    Папка для установки:

    ..\World_of_Tanks\mods\0.x.x\, где 0.x.x - версия клиента.

**`Внимание!`** Для подключения необходимо в Python скрипт своей модификации добавить код импорта класса GUIFlash:

    from gambiter import g_guiFlash

После чего можно передавать команды на создание необходимых компонентов и динамического изменения их свойств (положение, размер и т. п.).

Например:

> [**Hello, world!**](https://github.com/GambitER/GUIFlash/wiki/Hello,-world!)

Подробнее в разделе [**Components**](https://github.com/GambitER/GUIFlash/wiki/.-Components).