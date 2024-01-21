
**AutoClearConfig**
*** 
Esta función permite eliminar ítems o barricadas dentro del servidor de forma automática.

**EssentialsX.configuration.xml**

    <AutoClearConfig Time_Barricades="300" Time_Items="300" Enabled="true" Enabled_Messages="true" Vehicles="false" Time_Vehicles="300" Structures="false" Time_Structures="300" Barricades="false" Items="true" />

**Configuragiones:**

 - **Time_Barricades="300"**  - Eliminara las barricadas cada 300 segundos (5 Minutos).
 - **Time_Items="300"** - Eliminara los ítems del suelo cada 300 segundos (5 Minutos).
-  **Enabled="true"** - Habilita o deshabilita **AutoClearConfig** (Cambiarlo a "false" para deshabilitarlo)
- **Enabled_Messages="true"** - Habilita o deshabilita los mensajes que se anuncian en el servidor cuando **AutoClearConfig** esta habilitado. Este anunciara periodicamente cuando se eliminen items dentro del servidor.
- **Vehicles="false"** - Habilita o deshabilita la eliminacion de vehiculos dentro del servidor (Cambiarlo a "true" si quieres habilitarlo).
- **Time_Vehicles="300"** - Eliminara los vehículos del servidor cada 300 segundos (Solo si esta habilitado).
-  **Structures="false"** - Habilita o deshabilita la eliminación de estructuras dentro del servidor (Cambiarlo a "true" si quieres habilitarlo).
- **Time_Structures="300"**- Eliminara las estructuras del servidor cada 300 segundos (Solo si esta habilitado).
- **Barricades="false"** - Habilita o deshabilita la eliminación de barricadas del mapa (Cambiarlo a "true" si quieres habilitarlo).
- **Items="true"** - Habilita o deshabilita la eliminación de ítems del suelo (Cambiarlo a "false" si quieres deshabilitarlo).