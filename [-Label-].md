### Компонент Label

***

      COMPONENT_TYPE.LABEL = 'Label'

_Компонент Label позволяет создать текстовое поле для отображения динамического текста._

***

#### Пример Python кода для создания компонента "Label":

***

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    g_guiFlash.createComponent('testText', COMPONENT_TYPE.LABEL, {'text': '<b>Label Text</b>', 'x': 250, 'y': 250, 'tooltip': 'Tooltip Text'})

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