**DeathMessages**
*** 
Anuncia toda la actividad del servidor, como muertes, asesinatos, etc.

El cliente puede editar las fotos y los mensajes desde el archivo de configuración.

**EssentialsX.configuration.xml**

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

**Configuraciones:**

 - **Enabled="true"**  - Habilita o deshabilita los anuncios.

**Otros**:
 -  **`<ShowLocation>false</ShowLocation>`** - Si esta activado mostrara la ubicación en donde fue asesinado el jugador.