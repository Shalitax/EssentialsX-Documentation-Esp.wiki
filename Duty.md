**Duty**
*** 
Permite que los usuarios que sean administradores puedan desactivase el modo admin temporalmente y puedan activarlo nuevamente sin necesidad de hacerlo desde consola.

**EssentialsX.configuration.xml**

    <DutyConfig Enabled="true" Permission="envy.duty" OffAdmin="false" />

**Configuraciones:**

 - **Enabled="true"**  - Habilita o deshabilita el duty.
 - **Permission="envy.duty"** - Permiso que se ingresa en el grupo de permisos (Administrador)

**Permisos:**

 - **duty** - `<Permission Cooldown="0">duty</Permission>`
 -  **envy.duty** - `<Permission Cooldown="0">envy.duty</Permission>` 