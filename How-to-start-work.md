# Main System
System hana main loading is ini.lua in folder system you can edit it and you can add file lua then edit and edit ini.lua for load your file or add library to system

## Example load file in ini.lua
### ini.lua

`loadfile("Test.lua")`
`Test.lua`
``
`print("Hello world")`
When enable plugin will print text 'Hello world' in console
Example add Library in system
### ini.lua

`os.loadLibrary("test","Test.lua")`
`local t = require("test")`
`print(t.a("Hello world"))`
### Test.lua

`local m = {}`
`function m.a(a){`
`print(a .. "?")`
`}`
`return m`
When enable plugin will print text 'Hello world?' in console