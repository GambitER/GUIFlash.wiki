### Компонент Label

***

      COMPONENT_TYPE.LABEL = 'Label'

_Компонент Label позволяет создать текстовое поле для отображения динамического текста._

***

#### Свойства, доступные для управления компонентом:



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

#### Пример Python кода для создания компонента "Label":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    g_guiFlash.createComponent('testLabel', COMPONENT_TYPE.LABEL, {'text': '<b>Label Text</b>', 'x': 250, 'y': 250, 'tooltip': 'Tooltip Text'})

***

