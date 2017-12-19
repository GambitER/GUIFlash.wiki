Пример Python скрипта (_mod_example.py_) для вывода текста '**Hello, world!**':

***

`from gambiter import g_guiFlash`

`from gambiter.flash import COMPONENT_TYPE`

`props = {'x': 100, 'y': 100, 'text': 'Hello, world!', 'tooltip': 'Hello, world!'}`

`g_guiFlash.createComponent('labelAlias', COMPONENT_TYPE.LABEL, props)`

`g_guiFlash.updateComponent('labelAlias', {'drag': True, 'border': True})`

***
Скомпилируйте данный код и поместите полученный скрипт _mod_example.pyс_ в папку '**..\World_of_Tanks\res_mods\0.x.x\scripts\client\gui\mods\**', где _0.x.x_ - версия клиента.