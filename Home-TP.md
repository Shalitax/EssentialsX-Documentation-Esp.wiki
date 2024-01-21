
**Home**
*** 
Permite que los usuarios puedan teletransportarse a su cama desde un comando.

**EssentialsX.configuration.xml**

    <HomeConfig Interval="5" BlockMoving="true" NoSpamMessages="true" />

**Configuraciones:**

 - **Interval="5""**  - Cantidad de segundos que tardara un usuario en teletransportarse a su cama.
 - **BlockMoving="true"** - Si esta activado se cancelara el teleport si el jugador se mueve.

**Comandos:**

1. <b>/home</b>
	Este comando permite que el usuario pueda irse a su cama.

**Permisos:**

 - **home** - `<Permission Cooldown="0">home</Permission>`