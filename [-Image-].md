### Компонент Image

***

      COMPONENT_TYPE.IMAGE = 'Image'

_Компонент Image позволяет импортировать изображение для отображения на сцене (файл формата *.jpg, *.png и т. д.)._

***

#### Свойства, доступные для управления компонентом:

* [image](https://github.com/GambitER/GUIFlash/wiki/_Props#image--str--)
* [imageAlt](https://github.com/GambitER/GUIFlash/wiki/_Props#imagealt--str--)
* [visible](https://github.com/GambitER/GUIFlash/wiki/_Props#visible--bool--true)
* [width](https://github.com/GambitER/GUIFlash/wiki/_Props#width--int--0)
* [height](https://github.com/GambitER/GUIFlash/wiki/_Props#height--int--0)
* [autoSize](https://github.com/GambitER/GUIFlash/wiki/_Props#autosize--bool--true)
* [x](https://github.com/GambitER/GUIFlash/wiki/_Props#x--int--0)
* [y](https://github.com/GambitER/GUIFlash/wiki/_Props#y--int--0)
* [alignX](https://github.com/GambitER/GUIFlash/wiki/_Props#alignx--str--left)
* [alignY](https://github.com/GambitER/GUIFlash/wiki/_Props#aligny--str--top)
* [index](https://github.com/GambitER/GUIFlash/wiki/_Props#index--int--0)
* [alpha](https://github.com/GambitER/GUIFlash/wiki/_Props#alpha--int--1)
* [rotation](https://github.com/GambitER/GUIFlash/wiki/_Props#rotation--int--0)
* [tooltip](https://github.com/GambitER/GUIFlash/wiki/_Props#tooltip--str--)
* [drag](https://github.com/GambitER/GUIFlash/wiki/_Props#drag--bool--false)
* [limit](https://github.com/GambitER/GUIFlash/wiki/_Props#limit--bool--true)
* [border](https://github.com/GambitER/GUIFlash/wiki/_Props#border--bool--false)
* [fullStats](https://github.com/GambitER/GUIFlash/wiki/_Props#fullstats--bool--false)
* [radialMenu](https://github.com/GambitER/GUIFlash/wiki/_Props#radialmenu--bool--false)

***

#### Пример Python кода для создания компонента "Image":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    props = {'image': '../maps/icons/tooltip/resourceTooltip.png', 'x': 200, 'y': 200, 'width': 250, 'height': 130, 'drag': True, 'border': True, 'tooltip': 'Hello, world!'}

    g_guiFlash.createComponent('testImage', COMPONENT_TYPE.IMAGE, props)

***