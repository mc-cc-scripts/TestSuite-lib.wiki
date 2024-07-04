# vectorTest-lib
CC comes with a Vector Type, which needs to be emulated to test programms utilizing it.
To use it in a testing env. like busted:

```lua
-- this needs to be GLOBAL, to take effect in the script you are trying to test
-- in CC, "new" is a global "type"
new = require('.vector.lua')
-- or
new = scm:load('vector')
```
The script should then handle "new" just like the <a link="https://tweaked.cc/module/vector.html">CC Documentation</a> describes.


## Requirements
- a script simulating lua "Classes & instances"
  - SCM, which will load the script as needed
  - or <a link="http://lua-users.org/wiki/SimpleLuaClasses">SimpleLuaClasses from lua-users</a> - named: ccClass.lua in ./libs folder