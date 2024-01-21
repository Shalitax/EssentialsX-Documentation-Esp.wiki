
**Warps**
*** 
Permite crear zonas teletranspórtales dentro del servidor. 

**EssentialsX.configuration.xml**

    <WarpConfig BlockMoving="true" />

**Configuraciones:**

 - **BlockMoving="true**  - Si esta habilitado, se cancelara el warp si el jugador se mueve.
***
**Comandos:**

1. <b>/setwarp [Nombre] [Permiso] [Cooldown]</b> 

	Crea un warp dentro del servidor.
	El cooldown es la cantidad de segundos que se demora el jugador hasta llegar al warp.

	    Ejemplo: /setwarp Seattle warp.publico 5
	    
	- Permiso: **warps**

	- Ejemplo de permiso para utilizar warp: 
		**`<Permission Cooldown="0">warp.publico</Permission>`**


2. <b>/warp [Nombre]</b> 

	Este comando permite utilizar un warp.

	    Ejemplo: /warp seattle
	- Permiso: **warps**
 3. <b>/warps</b> 

	Este comando permite ver el listado de warps disponibles.

	    Ejemplo: /warps

	- Permiso: **warps**

***