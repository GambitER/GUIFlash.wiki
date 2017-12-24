### Компонент Image

***

      COMPONENT_TYPE.IMAGE = 'Image'

_Компонент Image позволяет импортировать изображение для отображения на сцене (файл формата *.jpg, *.png и т. д.)._

***

#### Свойства, доступные для управления компонентом:

* [image](https://github.com/GambitER/GUIFlash/wiki/_Props#image--string--)
* [imageAlt](https://github.com/GambitER/GUIFlash/wiki/_Props#imagealt--string--)
* [visible](https://github.com/GambitER/GUIFlash/wiki/_Props#visible--boolean--true)
* [width](https://github.com/GambitER/GUIFlash/wiki/_Props#width--number--0)
* [height](https://github.com/GambitER/GUIFlash/wiki/_Props#height--number--0)
* [autoSize](https://github.com/GambitER/GUIFlash/wiki/_Props#autosize--boolean--true)
* [x](https://github.com/GambitER/GUIFlash/wiki/_Props#x--number--0)
* [y](https://github.com/GambitER/GUIFlash/wiki/_Props#y--number--0)
* [alignX](https://github.com/GambitER/GUIFlash/wiki/_Props#alignx--string--left)
* [alignY](https://github.com/GambitER/GUIFlash/wiki/_Props#aligny--string--top)
* [index](https://github.com/GambitER/GUIFlash/wiki/_Props#index--number--0)
* [alpha](https://github.com/GambitER/GUIFlash/wiki/_Props#alpha--number--1)
* [rotation](https://github.com/GambitER/GUIFlash/wiki/_Props#rotation--number--0)
* [tooltip](https://github.com/GambitER/GUIFlash/wiki/_Props#tooltip--string--)
* [drag](https://github.com/GambitER/GUIFlash/wiki/_Props#drag--boolean--false)
* [border](https://github.com/GambitER/GUIFlash/wiki/_Props#border--boolean--false)

***

#### Пример Python кода для создания компонента "Image":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    props = {'image': '../maps/icons/tooltip/resourceTooltip.png', 'x': 200, 'y': 200, 'width': 250, 'height': 130, 'drag': True, 'border': True, 'tooltip': 'Hello, world!'}

    g_guiFlash.createComponent('testImage', COMPONENT_TYPE.IMAGE, props)

***