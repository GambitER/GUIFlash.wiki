# `GUIFlash` Порядок подключения:

&nbsp;

**`01.` `(обязательно)`**

> Добавить пакет **[gambiter.guiflash_0.x.x.wotmod](https://github.com/GambitER/GUIFlash/releases)** в папку для модификаций игры

```php
Папка для установки: ..\World_of_Tanks\mods\0.x.x\, где 0.x.x - версия клиента.
```

&nbsp;

**`02.` `(обязательно)`**

> В Python скрипт своей модификации добавить код импорта основного класса

```python
from gambiter import g_guiFlash
```

&nbsp;

**`03.` `(рекомендовано)`**

> В Python скрипт своей модификации добавить код импорта списка доступных типов компонентов

```python
from gambiter.flash import COMPONENT_TYPE
```

&nbsp;

**`04.` `(при необходимости)`**

> В Python скрипт своей модификации добавить код импорта списка доступных вариантов выравнивания компонентов

```python
from gambiter.flash import COMPONENT_ALIGN
```

&nbsp;

**`05.` `(все готово)`**

> Теперь можно создавать необходимые компоненты и динамически изменять их свойства

```python
# простой пример

from gambiter import g_guiFlash
from gambiter.flash import COMPONENT_TYPE

g_guiFlash.createComponent('testLabel', COMPONENT_TYPE.LABEL, {'text': 'Hello, world!'})
g_guiFlash.updateComponent('testLabel', {'x': 200, 'y': 500})
```

&nbsp;

***

#### Подробнее про доступные типы компоненты [Components](https://github.com/GambitER/GUIFlash/wiki/.-Components).

#### Подробнее про доступные команды управления компонентами [Commands](https://github.com/GambitER/GUIFlash/wiki/.-Commands).