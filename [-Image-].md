### Компонент Image

***

      COMPONENT_TYPE.IMAGE = 'Image'

_Компонент Image позволяет импортировать изображение для отображения на сцене (файл формата *.jpg, *.png и т. д.)._

***

#### Пример Python кода для создания компонента "Image":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    props = {'image': '../maps/icons/tooltip/resourceTooltip.png', 'x': 200, 'y': 200, 'width': 250, 'height': 130, 'drag': True, 'border': True, 'tooltip': 'Hello, world!'}

    g_guiFlash.createComponent('testImage', COMPONENT_TYPE.IMAGE, props)

***

#### Свойства, доступные для управления компонентом:

* [image](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#image--string--)
* [imageAlt](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#imagealt--string--)
* [visible](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#visible--boolean--true)
* [width](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#width--number--0)
* [height](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#height--number--0)
* [autoSize](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#autosize--boolean--true)
* [x](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#x--number--0)
* [y](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#y--number--0)
* [alignX](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#alignx--string--left)
* [alignY](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#aligny--string--top)
* [index](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#index--number--0)
* [alpha](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#alpha--number--1)
* [rotation](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#rotation--number--0)
* [tooltip](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#tooltip--string--)
* [drag](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#drag--boolean--false)
* [border](https://github.com/GambitER/GUIFlash/wiki/%5B-Image-%5D#border--boolean--false)

***

##### `image` : _String_ = ""

    Указывает основной (абсолютный или относительный) URL-адрес загружаемого файла. Относительный путь должен относиться к папке "\gui\flash\" клиента игры World of Tanks.

***

##### `imageAlt` : _String_ = ""

    Указывает альтернативный (абсолютный или относительный) URL-адрес загружаемого файла. Используется при возникновении проблем с загрузкой файла по основному адресу. Относительный путь должен относиться к папке "\gui\flash\" клиента игры World of Tanks.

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

##### `autoSize` : _Boolean_ = True

    Устанавливает автоматическую настройку размеров объекта при изменении его содержимого.

***

##### `x` : _Number_ = 0

    Указывает координату X объекта, связанную с локальными координатами родительского контейнера. Находится в зависимости от значения выравнивания объекта alignX.

***

##### `y` : _Number_ = 0

    Указывает координату Y объекта, связанную с локальными координатами родительского контейнера. Находится в зависимости от значения выравнивания объекта alignY.

***

##### `alignX` : _String_ = "left"

    Устанавливает выравнивание положения объекта относительно рабочей области по горизонтали. Влияет на положение, заданное координатой X. Допустимые значения: "left", "center" и "right".

***

##### `alignY` : _String_ = "top"

    Устанавливает выравнивание положения объекта относительно рабочей области по вертикали. Влияет на положение, заданное координатой Y. Допустимые значения: "top", "center" и "bottom".

***

##### `index` : _Number_ = 0

    Устанавливает глубину положения объекта внутри родительского контейнера.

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