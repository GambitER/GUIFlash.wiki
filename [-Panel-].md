### Компонент Panel

***

      COMPONENT_TYPE.PANEL = 'Panel'

_Компонент Panel позволяет создать контейнер для размещения в нем других компонентов._

***

#### Пример Python кода для создания компонента "Panel":

***

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE, COMPONENT_ALIGN

    g_guiFlash.createComponent('testPanel', COMPONENT_TYPE.PANEL, {'x': -500, 'y': 25, 'drag': True, 'border': True, 'alignX': COMPONENT_ALIGN.RIGHT, 'alignY': COMPONENT_ALIGN.TOP})

    g_guiFlash.createComponent('testPanel.testImage', COMPONENT_TYPE.IMAGE, {'image': '../maps/icons/tooltip/resourceTooltip.png', 'width': 250, 'height': 130, 'alpha': 0.5, 'tooltip': 'Tooltip Image'})

    g_guiFlash.createComponent('testPanel.testLabel', COMPONENT_TYPE.LABEL, {'text': '<b>Label Text</b>', 'x': 20, 'y': 100, 'drag': True, 'border': True, 'tooltip': 'Tooltip Text'})

***

#### Свойства, доступные для управления компонентом:

***

##### `visible` : _Boolean_ = True

    Определяет видимость экранного объекта.

***

##### `width` : _Number_ = 0

    Указывает ширину объекта в пикселях.

***

##### `height` : _Number_ = 0
   
    Указывает высоту объекта в пикселях.

***

##### `x` : _Number_ = 0

    Указывает координату положения объекта по горизонтали, связанную с локальными координатами родительского контейнера.

***

##### `y` : _Number_ = 0

    Указывает координату Y объекта, связанную с локальными координатами родительского контейнера.

***

##### `alpha` : _Number_ = 1

    Указывает значение альфа-прозрачности объекта. Допустимые значения находятся в диапазоне 0 (полностью прозрачный) — 1 (полностью непрозрачный).

***

##### `rotation` : _Number_ = 0

    Указывает поворот объекта (в градусах). Значения от 0 до 180 задают поворот по часовой стрелке. Значения от 0 до -180 задают поворот против часовой стрелки. 

***

##### `tooltip` : _String_ = ""

    Устанавливает текст всплывающей подсказки, отображаемой при наведении указателя мыши на объект. При значении "" (пустая строка) подсказка не отображается.

***


##### `drag` : _Boolean_ = False

    Определяет возможность перетаскивания объекта с помощью мыши.

***

##### `border` : _Boolean_ = False

    Определяет видимость полупрозрачной рамки вокруг объекта при наведении на него указателя мыли.

***

##### `index` : _Number_ = 0

    Устанавливает глубину положения объекта внутри родительского контейнера.

***

##### `autoSize` : _Boolean_ = True

    Устанавливает автоматическую настройку размеров объекта при изменении его содержимого.

***

##### `alignX` : _String_ = ""

    Устанавливает выравнивание положения объекта относительно рабочей области по горизонтали.

***

##### `alignY` : _String_ = ""

    Устанавливает выравнивание положения объекта относительно рабочей области по вертикали.

***

class COMPONENT_ALIGN(object):
    LEFT = 'left'
    RIGHT = 'right'
    CENTER = 'center'
    TOP = "top"
    BOTTOM = 'bottom'