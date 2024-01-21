**ItemBlock**
*** 
Permite prohibir ciertos items hacia los jugadores. Si un item esta en la lista, el usuario no podrá tener este ítem en su inventario.

**EssentialsX.configuration.xml**

    <ItemBlockConfig Enabled="true">
    <Items>
      <Item ID="5" Permission="bypass.5" />
    </Items>
  </ItemBlockConfig>

**Configuraciones:**

- **Enabled="true"** - Habilita o deshabilita el bloqueador de ítems.

**Utilizacion:**

 - **Item ID="5"**  - Ingresa la ID del item que quieres bloquear.
 - **Permission="bypass.5"** - Ingresa el permiso bypass. Este permiso permite utilizar el item forzadamente incluso si esta bloqueado.

**Ejemplo de varios items:**

	   <ItemBlockConfig Enabled="true">
        <Items>
          <Item ID="5" Permission="bypass.5" />
          <Item ID="363" Permission="bypass.363" />
          <Item ID="15" Permission="bypass.15" />
          <Item ID="81" Permission="bypass.81" />
          <Item ID="1900" Permission="bypass.1900" />
          <Item ID="1300" Permission="bypass.1300" />
          <Item ID="261" Permission="bypass.261" />
          <Item ID="371" Permission="bypass.371" />
          <Item ID="75" Permission="bypass.75" />
       </Items>

**Ejemplo de permisos:**
	
    <Group>
      <Id>VIP</Id>
      <DisplayName>VIP</DisplayName>
      <Prefix />
      <Suffix />
      <Color>#F0FFFF</Color>
      <Members />
      <Priority>100</Priority>
      <Permissions>
        <Permission Cooldown="0">bypass.15</Permission>
        <Permission Cooldown="0">bypass.81</Permission>
      </Permissions>
    </Group>

En este grupo de permisos el grupo VIP podrá utilizar el item 15 y 81 aunque estén bloqueados globalmente.
