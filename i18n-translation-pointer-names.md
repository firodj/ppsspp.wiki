In order to have a consistent code-base in PPSSPP, please use these pointer names when you require a translated string somewhere:

Pointer name | Translation section name
--- | ---
a | Audio
co | Controls
cw | CwCheats
des | DesktopUI
dev | Developer
di | Dialog
e | Error
ga | Game
ge | General
gr | Graphics
iz | InstallZip
km | KeyMapping
ms | MainSettings
mc | MappableControls
n | Networking
ps | PostShaders
cr | PSPCredits
sc | Screen
st | Store
sy | System
u | Upgrade

Example syntax in code:
```c++
I18NCategory *ps = GetI18NCategory("PostShaders");
```