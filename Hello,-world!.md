### Пример Python кода для отображения текста '_Hello, world!_':

***

`from gambiter import g_guiFlash`

`from gambiter.flash import COMPONENT_TYPE`

`props = {'x': 100, 'y': 100, 'drag': True, 'border': True, 'tooltip': 'Hello, world!'}`

`g_guiFlash.createComponent('labelAlias', COMPONENT_TYPE.LABEL, props)`

`g_guiFlash.updateComponent('labelAlias', {'text': 'Hello, world!'})`

***