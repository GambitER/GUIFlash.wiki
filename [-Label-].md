### Компонент Label

***

      COMPONENT_TYPE.LABEL = 'Label'

_Компонент Label позволяет создать текстовое поле для отображения динамического текста._

***

#### Свойства, доступные для управления компонентом:

* [text](https://github.com/GambitER/GUIFlash/wiki/_Props#text--str--)
* [isHtml](https://github.com/GambitER/GUIFlash/wiki/_Props#ishtml--bool--true)
* [wordWrap](https://github.com/GambitER/GUIFlash/wiki/_Props#wordwrap--bool--false)
* [multiline](https://github.com/GambitER/GUIFlash/wiki/_Props#multiline--bool--false)
* [selectable](https://github.com/GambitER/GUIFlash/wiki/_Props#selectable--bool--false)
* [shadow](https://github.com/GambitER/GUIFlash/wiki/_Props#shadow--dict--distance-4-angle-45-color-0x000000-alpha-1-blurx-4-blury-4-strength-1-quality-1)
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

#### Пример Python кода для создания компонента "Label":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE

    g_guiFlash.createComponent('testLabel', COMPONENT_TYPE.LABEL, {'text': '<b>Label Text</b>', 'x': 250, 'y': 250, 'tooltip': 'Tooltip Text'})

***

