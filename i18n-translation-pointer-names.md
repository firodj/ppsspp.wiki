In order to have a consistent code-base in PPSSPP, please use these pointer names when you require a translated string somewhere:

Pointer name | Translation section name
--- | ---
a | Audio
co | Controls
cr | PSPCredits
cw | CwCheats
di | Dialog
des | DesktopUI
dev | Developer
e | Error
ge | General
ga | Game
gr | Graphics
iz | InstallZip
km | KeyMapping
mc | MappableControls
ms | MainSettings
n | Networking
sc | Screen
st | Store
sy | System
ps | PostShaders
u | Upgrade

Example syntax in code:
```c++
I18NCategory *ps = GetI18NCategory("PostShaders");
```