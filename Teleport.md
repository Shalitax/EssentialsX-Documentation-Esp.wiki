
**Teleport**
*** 
Permite que los usuarios puedan teletransportarse a otros jugadores.

**EssentialsX.configuration.xml**

    <TPAConfig Interval="3" Expiration="15" />

**Configuraciones:**

 - **Interval="3"**  - Cantidad de segundos que tardara un usuario en teletransportarse a otro.
 - **Expiration="15"** - Ingresa la cantidad de segundos que tardara la petición de tpa en expirar.

**Comandos:**

1. <b>/tpa [usuario] </b>
	Este comando permite enviar una petición de teleport a otro usuario.
2. <b>/tpa accept</b>
	Acepta la petición de teleport si es enviada por otro jugador.
3. <b>/tpa mode [group/global]</b>
   - Si introduces **"/tpa mode group"**, sólo los jugadores de tu grupo podrán enviarte solicitudes de tpa, y si introduces **"/tpa mode global"**, cualquiera podrá enviarte solicitudes.

**Permisos:**

 - **tpa** - `<Permission Cooldown="0">tpa</Permission>`