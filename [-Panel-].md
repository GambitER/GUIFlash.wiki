### Компонент Panel

***

      COMPONENT_TYPE.PANEL = 'Panel'

_Компонент Panel позволяет создать контейнер для размещения в нем других компонентов._

***

#### Пример Python кода для создания компонента "Panel":

***

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE, COMPONENT_ALIGN

    g_guiFlash.createComponent('testSprite', COMPONENT_TYPE.PANEL, {'x': -400, 'y': 100, 'drag': True, 'border': True, 'alignX': COMPONENT_ALIGN.RIGHT, 'alignY': COMPONENT_ALIGN.TOP})

    g_guiFlash.createComponent('testSprite.testImage', COMPONENT_TYPE.IMAGE, {'image': '../maps/icons/tooltip/resourceTooltip.png', 'width': 250, 'height': 130, 'alpha': 0.5, 'tooltip': 'Tooltip Image'})

    g_guiFlash.createComponent('testSprite.testText', COMPONENT_TYPE.LABEL, {'text': '<b>Label Text</b>', 'x': 20, 'y': 100, 'tooltip': 'Tooltip Text'})

***

#### Свойства, доступные для управления компонентом:

***
* **[alpha](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#alpha)** : _Number_ = **1**

      Указывает значение альфа-прозрачности объекта. Допустимые значения находятся в диапазоне 0 (полностью прозрачный) — 1 (полностью непрозрачный).

* **[height](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#height)** : _Number_ = **0**
   
      Указывает высоту объекта в пикселях.

* **[rotation](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#rotation)** : _Number_ = **0**

      Указывает поворот объекта (в градусах). Значения от 0 до 180 задают поворот по часовой стрелке. Значения от 0 до -180 задают поворот против часовой стрелки. 

* **[scaleX](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#scaleX)** : _Number_ = **1**

      Указывает горизонтальное масштабирование объекта (в процентах). 1,0 соответствует масштабу 100%.

* **[scaleY](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#scaleY)** : _Number_ = **1**

      Указывает вертикальное масштабирование объекта (в процентах). 1,0 соответствует масштабу 100%.

* **[visible](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#visible)** : _Boolean_ = **True**

      Определяет видимость экранного объекта.

* **[width](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#width)** : _Number_ = **0**

      Указывает ширину объекта в пикселях.

* **[x](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#x)** : _Number_ = **0**

      Указывает координату X объекта, связанную с локальными координатами родительского контейнера.

* **[y](https://help.adobe.com/ru_RU/FlashPlatform/reference/actionscript/3/flash/display/DisplayObject.html#y)** : _Number_ = **0**

      Указывает координату Y объекта, связанную с локальными координатами родительского контейнера.