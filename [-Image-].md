### Компонент Image

***

      COMPONENT_TYPE.IMAGE = 'Image'

_Компонент Image позволяет импортировать для отображения файл с изображением (формата *.jpg, *.png и т. д.)._

***

#### Пример Python кода для создания компонента "Image":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    props = {'image': '../maps/icons/tooltip/resourceTooltip.png', 'x': 200, 'y': 200, 'width': 250, 'height': 130, 'drag': True, 'border': True, 'tooltip': 'Hello, world!'}

    g_guiFlash.createComponent('testImage', COMPONENT_TYPE.IMAGE, props)

***

#### Свойства, доступные для управления компонентом:

* image
* imageAlt
* [visible](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D/_edit#visible--boolean--true)
* x
* y
* width
* height
* alpha
* rotation

***

##### `visible` : _Boolean_ = True

    Определяет видимость экранного объекта.

***

##### `x` : _Number_ = 0

    Указывает координату X объекта, связанную с локальными координатами родительского контейнера.

***

##### `y` : _Number_ = 0

    Указывает координату Y объекта, связанную с локальными координатами родительского контейнера.

***

##### `width` : _Number_ = 0

    Указывает ширину объекта в пикселях.

***

##### `height` : _Number_ = 0
   
    Указывает высоту объекта в пикселях.

***

##### `alpha` : _Number_ = 1

    Указывает значение альфа-прозрачности объекта. Допустимые значения находятся в диапазоне 0 (полностью прозрачный) — 1 (полностью непрозрачный).

***

##### `rotation` : _Number_ = 0

    Указывает поворот объекта (в градусах). Значения от 0 до 180 задают поворот по часовой стрелке. Значения от 0 до -180 задают поворот против часовой стрелки. 

***