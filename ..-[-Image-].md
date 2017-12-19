### Пример Python кода для создания компонента '_Image_':

***

`from gambiter import g_guiFlash`

`from gambiter.flash import COMPONENT_TYPE`

`props = {'x': 200, 'y': 200, 'width': 250, 'height': 130, 'drag': True, 'border': True, 'tooltip': 'Hello, world!', 'image': '../maps/icons/tooltip/resourceTooltip.png'}`

`g_guiFlash.createComponent('imageAlias', COMPONENT_TYPE.IMAGE, props)`

***

### Свойства, доступные для управления компонентом:

...