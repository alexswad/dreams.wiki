## SERVERSIDE ONLY  

### DREAMS:ThinkSelf() `SERVER`  
Called before any player think, allows for updating ent positions & dream variables  

### DREAMS:EntityTakeDamage(ply, attacker, inflictor, dmg) `SERVER`  
Called when the player takes damage from anything, including outside of Dreams  
_DEFAULT:_ `Dreams.Meta.EntityTakeDamage(self, ply, attacker, inflictor, dmg)`  
- Will prevent anything but players in dreams from hurting other dreaming players

## CLIENTSIDE ONLY

### DREAMS:Draw(ply: LocalPlayer) `CLIENT`  
Called during RenderScene after SetupFog and CalcView, provides a 3D camera space. Draw other clientside models or effects here  
_DEFAULT:_ Dreams.Meta.Draw(self, ply, DEBUG)  
- Automatically draws the room the player is in and other players  
- DEBUG will draw the bounding boxes of all solids if set to 1, Face normals if set to 2, and Face Normals and the Bounding Boxes if set to 3

### DREAMS:DrawHUD(ply: LocalPlayer, w, h) `CLIENT`
Called during RenderScene after all other render hooks and provides a 2D camera space   
    
**YOU MUST CALL THIS FUNCTION BELOW AT SOME POINT!! NOT DOING SO WILL CAUSE NO HUD TO RENDER INSTEAD!**  
`Dreams.Meta.DrawHUD(self, ply, w, h, render_glua)`  
- if `render_glua` is set to false the default GLua panel containing Derma Elements will not render

### DREAMS:HUDShouldDraw(ply: LocalPlayer, HUDElement: str) `CLIENT`
Allows you to prevent default HUD elements from being rendered. See https://wiki.facepunch.com/gmod/GM:HUDShouldDraw

### DREAMS:CalcView(ply: LocalPlayer, view: table) `CLIENT`
Calculates the players view position by edting the table, see https://wiki.facepunch.com/gmod/Structures/CamData
`DEFAULT:` Dreams.Meta.CalcView(self, ply, view) (no return necessary)
- Calculates the players view at their position with the default height (64)

### DREAMS:SetupFog(ply: LocalPlayer) `CLIENT`
Works like GM:SetupWorldFog(), use render.Fog* functions and return true to finish setting up fog

### DREAMS:EntityEmitSound(tbl) `CLIENT`
Allows manipulation of clientside sounds while dreaming. Return false to prevent  
See https://wiki.facepunch.com/gmod/GM:EntityEmitSound
Due to EmitSounds limitations, not all sounds can be accessed or prevented, which is extremely unfortunate 
_DEFAULT_: Dreams.Meta.EntityEmitSound(self, tbl)
- Will prevent all sounds except those emitted from LocalPlayer()

## SHARED
### DREAMS:Think(ply) `SHARED`
Called once for every player on Server and the LocalPlayer on Client during the Think hook

### DREAMS:Start(ply) `SHARED`
Called when a player starts a dream on Server or the LocalPlayer on Client. Responsible for player setup serverside
_DEFAULT_: `Dreams.Meta.Start(self, ply)`
- Setups the player's positioning in the real world so the player can be networked. You would normally want to call this unless you know what your doing

### DREAMS:End(ply) `SHARED`
Called when a player ends a dream on Server or the LocalPlayer on Client.

### DREAMS:SwitchWeapon(ply, old, new) `PREDICTED`
Return true to prevent the player from switching their weapon. Switching to nothing will still call this hook
_DEFAULT_: `Dreams.Meta.SwitchWeapon(self, ply, old, new)`
- Prevents the player from switching to anything except nothing