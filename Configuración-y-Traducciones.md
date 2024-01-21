# EssentialsX.configuration.xml

```xml
    <?xml version="1.0" encoding="utf-8"?>
    <EnvyEssentialsPremiumConfiguration xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <Image>https://i.imgur.com/WbrztLy.png</Image>
      <EnableKits>false</EnableKits>
      <EnableBotClima>false</EnableBotClima>
      <AutoClearConfig Time_Barricades="300" Time_Items="300" Enabled="false" Enabled_Messages="true" Vehicles="false" Time_Vehicles="300" Structures="false" Time_Structures="300" Barricades="false" Items="true" />
      <AntiSpamConfig Enabled="true" Interval="1" />
      <NoNameConfig Enabled="false" Bypass="true" />
      <SpawnProtectionConfiguration Enabled="false" VanishMode="true" ProtectionSeconds="10" ExpireOnExecuteCommand="false">
        <Effects>
          <unsignedShort>116</unsignedShort>
        </Effects>
      </SpawnProtectionConfiguration>
      <DeathMessagesConfig Enabled="true">
        <ShowLocation>false</ShowLocation>
        <imageShotSkull>https://i.imgur.com/TI8crYO.png</imageShotSkull>
        <imageShot>https://i.imgur.com/UJOer5b.png</imageShot>
        <imageMelee>https://i.imgur.com/gsXt2ei.png</imageMelee>
        <imagePunch>https://i.imgur.com/LKAjfGI.png</imagePunch>
        <imageBleeding>https://image.flaticon.com/icons/png/512/893/893529.png</imageBleeding>
        <imageSuicide>https://i.imgur.com/mTqDQ5a.png</imageSuicide>
        <imageMissile>https://i.imgur.com/4eBKjTi.png</imageMissile>
        <imageCharge>https://i.imgur.com/EQ7W9AC.png</imageCharge>
        <imageSentryKill>https://i.imgur.com/MvwiL5f.png</imageSentryKill>
        <imageBreath>https://i.imgur.com/NDluydk.png</imageBreath>
        <imageBones>https://i.imgur.com/z35JGao.png</imageBones>
        <imageZombie>https://i.imgur.com/XSE67mc.png</imageZombie>
        <imageRoadkill>https://i.imgur.com/9BvATcQ.png</imageRoadkill>
        <imageBoulder>https://i.imgur.com/2xKRw3F.png</imageBoulder>
        <imageKillForAdmin>https://i.imgur.com/CzDQW7U.png</imageKillForAdmin>
        <imageGrenadeDeath>https://i.imgur.com/zyj6exE.png</imageGrenadeDeath>
        <imageSplash>https://i.imgur.com/OOl3sYk.png</imageSplash>
        <imageAcid>https://i.imgur.com/Py9A99X.png</imageAcid>
        <imageShred>https://i.imgur.com/0NslDtx.png</imageShred>
        <imageShredFood>https://cdn-icons-png.flaticon.com/512/4605/4605605.png</imageShredFood>
        <imageShredWater>https://i.imgur.com/Ft1FFQZ.png</imageShredWater>
        <imageShredInfection>https://i.imgur.com/QsJ1wnM.png</imageShredInfection>
        <imageVehicleExplosion>https://cdn0.iconfinder.com/data/icons/miscellaneous-8-1/128/auto_accident_car_explosion_burning-512.png</imageVehicleExplosion>
        <onShotSkull>(color=yellow){0}(/color) Fue asesinado de un disparo a la cabeza por (color=#FF0090){1}(/color)[{2}♥] con {3} a {4} metros</onShotSkull>
        <onShot>(color=yellow){0}(/color) Fue asesinado por (color=#FF0090){1}(/color)[{2}♥] con {3} a {4} metros</onShot>
        <onMelee>(color=#FF0090){0}(/color)[{1}♥] Mutilo a (color=yellow){2}(/color) con {3}</onMelee>
        <onPunch>(color=#FF0090){1}(/color)[{2}♥] golpeo hasta la muerte a (color=yellow){0}(/color)</onPunch>
        <onBleeding>(color=#FF0090){0}(/color) Ha muerto desangrado.</onBleeding>
        <onSuicide>(color=#FF0090){0}(/color) Decidio acabar con su vida :(</onSuicide>
        <onMissile>(color=#FF0090){0}(/color) Recibio un misilazo</onMissile>
        <onCharge>(color=#FF0090){0}(/color) Ha muerto por una explosion.</onCharge>
        <onSentryKill>(color=#FF0090){0}(/color) Murio por una sentry armada</onSentryKill>
        <onBreath>(color=#FF0090){0}(/color) Ha muerto por falta de oxigeno.</onBreath>
        <onBones>(color=#FF0090){0}(/color) Ha muerto por fracturas.</onBones>
        <onZombie>(color=#FF0090){0}(/color) Ha muerto por un zombie.</onZombie>
        <onRoadkill>{0} Ha atropellado a {2} usando un ({1})</onRoadkill>
        <onBoulder>(color=#FF0090){0}(/color) Ha muerto por un zombie gigante.</onBoulder>
        <onKillForAdmin>(color=#FF0090){0}(/color) Ha muerto por un administrador</onKillForAdmin>
        <onGrenadeDeath>(color=#FF0090){0}(/color) Ha muerto por una explosion de una granada.</onGrenadeDeath>
        <onSplash>(color=#FF0090){0}(/color) Ha muerto causas desconocidas.</onSplash>
        <onAcid>(color=#FF0090){0}(/color) Ha muerto por acido.</onAcid>
        <onShred>(color=#FF0090){0}(/color) Ha muerto pinchado por una barricada.</onShred>
        <onFood>(color=#FF0090){0}(/color) Murio de hambre.</onFood>
        <onWater>(color=#FF0090){0}(/color) Murio deshidratado.</onWater>
        <onInfection>(color=#FF0090){0}(/color) Se murio a causa de una infeccion.</onInfection>
        <OnVehicleExplosion>(color=#FF0090){0}(/color) Ha muerto por una explosion de un vehiculo.</OnVehicleExplosion>
        <From>Desde {0}</From>
      </DeathMessagesConfig>
      <DutyConfig Enabled="false" Permission="envy.duty" OffAdmin="false" />
      <TPAConfig Interval="3" Expiration="15" />
      <HomeConfig Interval="5" BlockMoving="true" NoSpamMessages="true" />
      <ItemBlockConfig Enabled="false">
        <Items>
          <Item ID="5" Permission="bypass.5" />
        </Items>
      </ItemBlockConfig>
      <WarpConfig BlockMoving="true" />
      <BlockDamageConfig Enabled="false" BlockDamageOfStructure="false" BlockDamageOfBarricades="false" BlockDamageOfVehicles="false" BlockDamageOfVehicles_Tire="false" />
      <CheckLagConfig Enabled="true" AutoShutdown="false" Seconds="0" />
      <StatsConfig Enabled="true" TopMax="3" UI="false" />
      <NoGlobalMessageConfig Enabled="false" PermissionBypass="envy.admin" />
      <TextCommands>
        <TextCommand Name="reglas" Icon="" Help=":V">
          <Messages>
            <string>No utilizar hacks</string>
            <string>No seas toxico en el chat</string>
            <string>Diviertete y pasala bien</string>
          </Messages>
        </TextCommand>
      </TextCommands>
      <BlockRepairConfig Enabled="false" Barricades="false" Structures="false" Vehicles="false">
        <BypassBarricades>envy.barricades</BypassBarricades>
        <BypassStructures>envy.structures</BypassStructures>
        <BypassVehicles>envy.vehicles</BypassVehicles>
      </BlockRepairConfig>
      <DecalRemoverConfig Enabled="true" />
      <RankConfig Enabled="false" />
      <VaultPluginConfig Enabled="false">
        <Vaults>
          <Vault Name="Basic" Permission="envy.vault.vip" SizeX="50" SizeY="50" />
          <Vault Name="Vip" Permission="envy.vault.user" SizeX="10" SizeY="10" />
        </Vaults>
      </VaultPluginConfig>
      <AntiAdminAbuseConfig Enabled="false" />
      <OldGravityConfig Enabled="false">
        <GravityMultiplier>0.97</GravityMultiplier>
      </OldGravityConfig>
      <JoinMessagesConfig Enabled="true" />
      <LobbyConfiguration Enabled="false" PositionCoords="" />
      <SalvageModifierConfiguration Enabled="false">
        <SalvageRanks>
          <SalvageRanks Permission="marga.vipalto" Force="0.1" />
          <SalvageRanks Permission="marga.vipnoob" Force="5" />
        </SalvageRanks>
      </SalvageModifierConfiguration>
      <CommandHelperConfig Enabled="true" Icon="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Logo_informations.svg/1024px-Logo_informations.svg.png" />
      <AnnouncerConfig Enabled="false" Interval="600" RandomMessages="false">
        <Messages>
          <Message Message="#1 - Usando /kits puedes ver los kits disponibles del servidor" Image="url here" />
          <Message Message="#2 - Con /tell [player] [message] puedes mandar mensajes privados" Image="url here" />
          <Message Message="#3 - Usando /tpa [nombre] puedes telentransportarte a tu amigo" Image="url here" />
          <Message Message="#4 - Colocando una cama y si la claimeas puedes usar /home para telentransportarte a la cama" Image="url here" />
          <Message Message="#5 - Usando /discord pueden ir al discord y contactar a Margarita#8172" Image="url here" />
        </Messages>
      </AnnouncerConfig>
      <RepairLogConfig Enabled="false" Interval="300" />
    </EnvyEssentialsPremiumConfiguration>
```
# EssentialsX.en.translation.xml
```xml
    <?xml version="1.0" encoding="utf-8"?>
    <Translations xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <Translation Id="player:not:found" Value="Usuario no encontrado o invalido" />
      <Translation Id="command:catch:noplayersnearby" Value="No hay jugadores cercanos" />
      <Translation Id="command:repair" Value="Has reparado todos tus objetos" />
      <Translation Id="command:clear:allobjects" Value="Has removido los items del suelo" />
      <Translation Id="command:clear:allvehicles" Value="Has removido todos los vehiculos" />
      <Translation Id="command:clear:circlevehicles" Value="Has eliminado {0} vehiculos del mapa" />
      <Translation Id="command:pvp_enabled" Value="Has habilitado el PVP en el servidor" />
      <Translation Id="command:pvp_disabled" Value="Has deshabilitado el PVP en el servidor" />
      <Translation Id="command:ping" Value="La latencia de {0} es {1} ms" />
      <Translation Id="command:jump_success" Value="Te has teletransportado" />
      <Translation Id="command:i_success" Value="Te has otorgado {0} [{1}] x {2}" />
      <Translation Id="command:i_success_to" Value="Has otorgado el item a {0} [{1}] x {2}" />
      <Translation Id="command:jump_failed" Value="No se encontro un espacio para saltar" />
      <Translation Id="command:door_failed" Value="No se ha encontrado alguna puerta" />
      <Translation Id="command:freeze" Value="Has congelado a {0}" />
      <Translation Id="command:repairvehicle_success" Value="Has reparado tu vehiculo exitosamente" />
      <Translation Id="command:repairvehicle_failed" Value="No se ha podido reparar ti vehiculo, Tienes que estar adentro." />
      <Translation Id="command:refuel_failed" Value="No has apuntado a un generador" />
      <Translation Id="command:refuel_success" Value="Has recargado el generador" />
      <Translation Id="command:getip" Value="Nombre: {0} IP: {1}" />
      <Translation Id="player:teleported:admin" Value="Has sido teletransportado a: (color=red){0}(/color)" />
      <Translation Id="admin:ban" Value="{0} Ha baneado al jugador {1} por {2}" />
      <Translation Id="admin:ban:permanent" Value="(color=red)Permanentemente(/color)" />
      <Translation Id="admin:ban:joined" Value="{0} Ha sido baneado por utilizar multi-cuenta" />
      <Translation Id="admin:unban" Value="{0} Ha sido desbaneado {1}" />
      <Translation Id="admin:tpall" Value="Has teletransportado a todos los usuarios a tu ubicacion" />
      <Translation Id="admin:clearinventory:self" Value="Has eliminado todo tu inventario" />
      <Translation Id="admin:clearinventory:NoPermission" Value="(color=red)No tienes suficientes permisos(/color)" />
      <Translation Id="admin:clearinventory:other" Value="Has limpiado el inventario de: (color=red){0}(/color)" />
      <Translation Id="admin:clearinventory:other_private" Value="{0} Borro tu inventario en modo administrador." />
      <Translation Id="admin:back:nodeath" Value="No has muerto todavia." />
      <Translation Id="admin:door" Value="Has {0} la puerta." />
      <Translation Id="admin:door:notfound" Value="No estas apuntando a ninguna puerta" />
      <Translation Id="admin:storage:notfound" Value="No estas apuntando a un cofre" />
      <Translation Id="admin:yourposition" Value="Tu posición es {0}." />
      <Translation Id="admin:speed" Value="Te has aumentado la velocidad" />
      <Translation Id="player:maxskills" Value="Has incrementado tus skills al maximo." />
      <Translation Id="player:tell:syntax" Value="Utiliza /tell (color=red)[player](/color) [message]" />
      <Translation Id="player:tell:yourself" Value="No puedes enviarte un mensaje a ti mismo" />
      <Translation Id="player:tell:send" Value="-&gt; [{0}] {1}" />
      <Translation Id="player:tell:receive" Value="&lt;- [{0}] {1}" />
      <Translation Id="AutoClearPlugin:removein" Value="El servidor eliminara todos los {1} del suelo en {0} segundos" />
      <Translation Id="AutoClearPlugin:removed" Value="El servidor se ha limpiado exitosamente" />
      <Translation Id="AntiSpamPlugin:antispam" Value="[ANTISPAM] Tienes que esperar un par de segundos." />
      <Translation Id="DutyPlugin:admin" Value="{0} Ahora esta en modo administrador" />
      <Translation Id="DutyPlugin:unadmin" Value="{0} Ya no esta en modo administrador" />
      <Translation Id="DutyPlugin:nopermission" Value="No tienes los permisos para utilizar el duty " />
      <Translation Id="TPA:syntax" Value="Utiliza /tpa &lt;player&gt; [/tpa cancel | /tpa deny | /tpa accept ]" />
      <Translation Id="TPA:cancel" Value="Has cancelado el tpa de: {0}" />
      <Translation Id="TPA:grouponly" Value="{0} Tiene bloqueado la solicitud de teleport" />
      <Translation Id="TPA:mode:group" Value="Solo un miembro de tu mismo equipo puede enviarte tpa" />
      <Translation Id="TPA:mode:global" Value="Todos los usuarios pueden enviarte tpa" />
      <Translation Id="TPA:yourself" Value="No puedes enviarte tpa a ti mismo." />
      <Translation Id="TPA:notpa" Value="No tienes solicitudes pendientes de teleport." />
      <Translation Id="TPA:send" Value="Has enviado una solicitud de teleport a: (b){0}(/b)" />
      <Translation Id="TPA:receive" Value="{0} Te ha enviado una solicitud de teleport. Utiliza (b)/tpa accept(/b) para aceptar." />
      <Translation Id="TPA:already" Value="Ya has enviado una solicitud para teleport." />
      <Translation Id="TPA:accept" Value="Has aceptado la solicitud de teleport de (b){0}(/b)" />
      <Translation Id="TPA:failure" Value="Se ha cancelado el teleport por que hay un objeto que impide el paso" />
      <Translation Id="TPA:dead" Value="Tu o {0} estan muertos. Se ha cancelado el teleport" />
      <Translation Id="TPA:teleported" Value="Te han teletransportado a: {0}" />
      <Translation Id="TPA:teleporting" Value="Te estas teletransportando a {0} espera {1} segundos" />
      <Translation Id="TPA:canceled" Value="Has cancelado la peticion de teleport" />
      <Translation Id="HOME:moving" Value="Te has movido, se ha cancelado el teleport" />
      <Translation Id="HOME:teleporting" Value="Estaras en tu cama en {0} segundos" />
      <Translation Id="HOME:noteleport" Value="Tu cama esta bloqueda por un objeto o fue destruida" />
      <Translation Id="HOME:teleported" Value="Te has teletransportado a tu cama" />
      <Translation Id="HOME:already:teleporting" Value="Ya te estas teletransportado" />
      <Translation Id="HOME:nobed" Value="Tu cama esta bloqueda por un objeto o fue destruida" />
      <Translation Id="HOME:invehicle" Value="No puedes ir a tu cama si estas adentro de un vehiculo" />
      <Translation Id="WARP:ADMIN:alreadyexists" Value="Ya hay un warp con ese nombre" />
      <Translation Id="WARP:ADMIN:noexists" Value="El warp indicado no existe" />
      <Translation Id="WARP:ADMIN:created" Value="Has creado el warp {0}" />
      <Translation Id="WARP:noexist" Value="El warp es incorrecto o no existe" />
      <Translation Id="WARP:nowarps" Value="No hay warps creados en este servidor" />
      <Translation Id="WARP:nopermission" Value="No tienes los permisos suficientes para utilizar este warp" />
      <Translation Id="WARP:youareteleporting" Value="Ya te estas teletransportando" />
      <Translation Id="WARP:teleporting" Value="Teletransportando... espera {0} segundos para el teleport" />
      <Translation Id="WARP:moving" Value="Te has movido, se ha cancelado el teleport." />
      <Translation Id="WARP:teleported" Value="Te has teletransportado al warp: {0}" />
      <Translation Id="WARP:syntax:warp" Value="Utiliza /warp &lt;nombredelwarp&gt;" />
      <Translation Id="WARP:list" Value="Warps Disponibles: {0}" />
      <Translation Id="RepairLogPlugin:Message" Value="[RAID] No se puede reparar una estructura o barricada que haya sido dañada" />
      <Translation Id="StatsPlugin:YourStats" Value="Estas en el top: {0} con {1} asesinatos y {2} muertes" />
      <Translation Id="StatsPlugin:Top" Value="[N° {0}] - {1}  [{2} asesinatos / {3} muertes] KD: {4}" />
      <Translation Id="StatsPlugin:StatsOther" Value="{0} Esta en el top: {1} con {2} asesinatos y {3} muertes" />
      <Translation Id="ItemBlock:BlockItem" Value="Este objeto esta bloqueado en el servidor" />
      <Translation Id="NoChatGlobalPlugin:Message" Value="No se puede escribir a través del chat general del servidor" />
      <Translation Id="Ban" Value="{0} Ha baneado a {1} por {2}" />
      <Translation Id="Unban" Value="{0} Ha sido desbaneado" />
      <Translation Id="Mute" Value="Estas muteado, debes esperar {0} segundos" />
      <Translation Id="Admin:Mute" Value="Has sido muteado por {0} por {1} segundos." />
      <Translation Id="Unmute" Value="Se te ha removido el mute" />
      <Translation Id="Admin:Unmute" Value="{0} Te ha removido el mute" />
      <Translation Id="RankPlugin:Unmute" Value="{0} Te ha removido el mute" />
      <Translation Id="Rank:Congratulations" Value="{0} ha conseguido el rango (color=red){1}(/color)" />
      <Translation Id="JoinMessages:Join" Value="{0} ha entrado al servidor" />
      <Translation Id="JoinMessages:Leave" Value="{0} se fue de nuestro servidor :(" />
      <Translation Id="AntiSpawnProtection:Expire" Value="Ya no tienes proteccion del spawn" />
      <Translation Id="AntiSpawnProtection:New" Value="Tienes {0} segundos de proteccion dentro del spawn" />
      <Translation Id="AntiAdminAbuse:Abuse" Value="{0} Esta haciendo admin abuse al jugador: {1} utlizando {2}" />
      <Translation Id="AntiAdminAbuse:Abuse:Admin" Value="(color=cyan)ADMIN(/color)" />
      <Translation Id="AntiAdminAbuse:Abuse:God" Value="(color=red)GOD(/color)" />
      <Translation Id="AntiAdminAbuse:Abuse:Vanish" Value="(color=yellow)VANISH(/color)" />
      <Translation Id="CommandHelperPlugin:use" Value="Comando invalido... quizas querias ingresar (color=yellow){0}(/color)?" />
      <Translation Id="CommandHelperPlugin:nocommand" Value="No encontramos ningun comando para que te ayude" />
      <Translation Id="VAULT:nostorage" Value="No tienes que tener ningun storage abierto" />
      <Translation Id="VAULT:novaults" Value="No tienes ningun vault disponible" />
      <Translation Id="VAULT:vaults" Value="Vaults Disponibles: {0}" />
    </Translations>
```

# Essentials_XBotClima.configuration.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<Translations xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Translation Id="kit:existe" Value="Ya existe el kit" />
  <Translation Id="kit:list" Value="Kits Disponibles: {0}" />
  <Translation Id="kit:noexiste" Value="No existe el kit {0}" />
  <Translation Id="kit:create" Value="Has creado el kit {0}" />
  <Translation Id="kit:give:admin" Value="Has recibido el kit {0} por el administrador" />
  <Translation Id="kit:give" Value="Has obtenido el kit {0}" />
  <Translation Id="kit:cooldown" Value="Tienes Que Esperar {0} segundos para volver usar el kit" />
  <Translation Id="kit:nomoney" Value="No tienes suficiente dinero para comprar: {0}" />
  <Translation Id="kit:exist" Value="Ya existe el kit" />
  <Translation Id="kit:nokits" Value="No se han encontrado kits disponibles" />
  <Translation Id="kit:notfound" Value="No existe el kit {0}" />
  <Translation Id="kit:nopermissions" Value="No tienes suficientes permisos para utilizar los kits" />
  <Translation Id="kit:nopermission" Value="No tienes suficientes permisos para utilizar este kit" />
  <Translation Id="kit:delete" Value="El kit {0} ha sido removido" />
</Translations>
```
# Essentials_XBotClima.en.translation.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<Translations xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Translation Id="finishvote" Value="(color=#0d92f7)[BOT CLIMA](/color) Termino la votacion" />
  <Translation Id="newvote" Value="(color=#0d92f7)[BOT CLIMA](/color) Se ha iniciado una nueva votacion. Escribe {0} en el chat" />
  <Translation Id="waitingnewvote" Value="(color=#0d92f7)[BOT CLIMA](/color) Para iniciar una nueva votacion tienes que esperar {0} segundos" />
  <Translation Id="voteinprocess" Value="(color=#0d92f7)[BOT CLIMA](/color) Ya hay un voto en progreso" />
  <Translation Id="votenoexist" Value="(color=#0d92f7)[BOT CLIMA](/color) No existe el voto ingresado" />
  <Translation Id="votelist" Value="(color=#0d92f7)[BOT CLIMA](/color) [{0}] - [{1}]" />
  <Translation Id="voted" Value="(color=#0d92f7)[BOT CLIMA](/color) ¡Ya has votado. Espera unos momentos!" />
  <Translation Id="voting" Value="(color=#0d92f7)[BOT CLIMA](/color) Han votado [{0}/{1}] para [{2}]" />
  <Translation Id="voting_complete" Value="(color=#0d92f7)[BOT CLIMA](/color) La votacion fue un exito!" />
</Translations>
```

**Puede reemplazar sus archivos de texto de su plugin para obtener la traducción al español.**