# `GUIFlash`

> Позволяет динамически создавать компоненты для отображения текстовой и графической информации в Flash интерфейсе игры World of Tanks. Создание и управление компонентами производится через Python скрипты (модификации клиента).

&nbsp;

***

#### `Важно!` Для использования необходимо:

&nbsp;

**`01.`** _(обязательно)_ добавить пакет **[gambiter.guiflash_0.x.x.wotmod](https://github.com/GambitER/GUIFlash/releases)** в папку для модификаций игры.

```php
Папка для установки: ..\World_of_Tanks\mods\0.x.x\, где 0.x.x - версия клиента.
```

&nbsp;

**`02.`** _(обязательно)_ в Python скрипт своей модификации добавить код импорта основного класса _g_guiFlash_:

```python
from gambiter import g_guiFlash
```

&nbsp;

**`03.`** _(рекомендовано)_ в Python скрипт своей модификации добавить код импорта списка доступных типов компонентов _COMPONENT_TYPE_:

```python
from gambiter.flash import COMPONENT_TYPE
```

&nbsp;

**`04.`** _(при необходимости)_ в Python скрипт своей модификации добавить код импорта списка доступных вариантов выравнивания компонентов _COMPONENT_ALIGN_:

```python
from gambiter.flash import COMPONENT_ALIGN
```

&nbsp;

**`05.`** _(все готово)_ после чего можно передавать команды на создание необходимых компонентов и динамического изменения их свойств (положение, размер и т. п.).

> `Пример использования:` [**Hello, world!**](https://github.com/GambitER/GUIFlash/wiki/Hello,-world!)

&nbsp;

***

#### Подробнее про доступные типы компоненты [Components](https://github.com/GambitER/GUIFlash/wiki/.-Components).

#### Подробнее про доступные команды управления компонентами [Commands](https://github.com/GambitER/GUIFlash/wiki/.-Commands).