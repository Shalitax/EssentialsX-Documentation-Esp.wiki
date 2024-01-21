#  KITS
***
 1. <b>/createkit [nombre] [tiempo] [permiso]</b> 

	Este comando te permite crear kits a partir de los items que tengas    en el inventario.

	    Ejemplo: `/createkit inicio 300 kitpublico`

	- Permiso: **createkit**

	- Ejemplo de permiso para utilizar kit: **`<Permission Cooldown="0">kitpublico</Permission>`**
***
2. <b> /deletekit [nombre]</b>

	Este comando te permite eliminar un kit ya creado.

		Ejemplo: `/deletekit inicio`
	- Permiso: **deletekit**
***
3.  <b> /kit [nombre]</b>

	   Permite a un usuario utilizar un kit

	       Ejemplo: /kit inicio
	   - Permiso: **kit**
***
4.  <b>/kitcooldown [nombre]</b>

	Este comando permite cambiar el cooldown (Tiempo en el que se tarda en volver a utilizar un kit)

	    Ejemplo: /kitcooldown inicio 3600
	  
	- Permiso: **kitcooldown**
***
5. <b>/kiteconomy [nombre] [balance]</b>

	Este comando permite crear kits con dinero o experiencia (Servidores con economía)

		Ejemplo: /kiteconomy salario 10000
	- Permiso: **kiteconomy** 
***
6. **/kits**

	Este comando permite ver los kits disponibles del servidor.

	    Ejemplo: /kits

	- Permiso: **kits**
***
7. **/kitvehicle [nombre] [vehicleId]**
   Este comando permite asignar un vehículo a un kit ya existente.

		Ejemplo: /kitvehicle inicio 10
	-	Permiso: **kitvehicle** 
***
8. **/migratekit**
	Permite migrar la configuración de kits desde AviKits a EssentialsX.
	
	**Debe tener en cuenta que este comando podria migrar los kits de una forma incompleta y algunos items podrian faltar.**

***