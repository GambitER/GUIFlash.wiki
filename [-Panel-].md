### Компонент Panel

***

      COMPONENT_TYPE.PANEL = 'Panel'

_Компонент Panel позволяет создать контейнер для размещения в нем других компонентов._

***

#### Свойства, доступные для управления компонентом:

* [visible](https://github.com/GambitER/GUIFlash/wiki/_Props#visible--boolean--true)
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

#### Пример Python кода для создания компонента "Panel":

    from gambiter import g_guiFlash
    from gambiter.flash import COMPONENT_TYPE, COMPONENT_ALIGN

    g_guiFlash.createComponent('testPanel', COMPONENT_TYPE.PANEL, {'x': -500, 'y': 25, 'drag': True, 'border': True, 'alignX': COMPONENT_ALIGN.RIGHT, 'alignY': COMPONENT_ALIGN.TOP})

    g_guiFlash.createComponent('testPanel.testImage', COMPONENT_TYPE.IMAGE, {'image': '../maps/icons/tooltip/resourceTooltip.png', 'width': 250, 'height': 130, 'alpha': 0.5, 'tooltip': 'Tooltip Image'})

    g_guiFlash.createComponent('testPanel.testLabel', COMPONENT_TYPE.LABEL, {'text': '<b>Label Text</b>', 'x': 20, 'y': 100, 'drag': True, 'border': True, 'tooltip': 'Tooltip Text'})

***