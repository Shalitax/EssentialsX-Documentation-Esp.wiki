
**SpawnProtection**
*** 
Esta complemento crea una protección temporal cuando los jugadores aparezcan en el spawn. La protección durara hasta que el usuario se mueva o ejecute algún comando.

**EssentialsX.configuration.xml**

      <SpawnProtectionConfiguration Enabled="true" VanishMode="true" ProtectionSeconds="10" ExpireOnExecuteCommand="false">
    <Effects>
      <unsignedShort>116</unsignedShort>
    </Effects>
  </SpawnProtectionConfiguration>

**Configuraciones:**

 - **Enabled="true"**  - Habilita o deshabilita el SpawnProtection.
 - **VanishMode="true"** -  Si esta activado los usuarios serán invisibles durante la proteccion del spawn.
 - **ProtectionSeconds="10"** - Define la cantidad de segundos que durara la protección de spawn.
 - **ExpireOnExecuteCommand="false"** - Si esta habilitado el jugador perderá la protección si este ejecuta algún comando.

**Efectos**:
 -  `<unsignedShort>116</unsignedShort>` - Define el efecto visual cuando un jugador se le remueve la protección.