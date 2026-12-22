# Configurare Alarma Intruzie Sonoff DW2 (Away Mode + Android Critical)

Ghid rapid pentru configurarea notificarii fortate pe telefon cand se deschide usa si nu este nimeni acasa, folosind **serverul Lenovo cu Home Assistant**, **detectie duala de prezenta** (`zone.home` SAU `Google Home Away`) si **Android `alarm_stream_max`**.

## 1. Copiere Blueprint pe serverul Lenovo

1. Copiaza fisierul [dw2_intrusion_alert.yaml](blueprints/dw2_intrusion_alert.yaml) in folderul Home Assistant:

   ```text
   /config/blueprints/automation/dw2_intrusion_alert.yaml
   ```

2. In Home Assistant, mergi la **Developer Tools -> YAML -> Reload Automations** (sau restart rapid).

## 2. Creare helper pentru Google Home Away

1. Deschide **Settings -> Devices & Services -> Helpers -> Create Helper -> Toggle**.
2. Seteaza:
   - **Name:** `Google Home Away`
   - Asigura-te ca Entity ID-ul rezultat este `input_boolean.google_home_away`.
3. Lasa helper-ul **OFF** in mod normal (devine **ON** cand Google Home intra in modul Away).

## 3. Sincronizare Google Home (Away / Home)

1. Expune entitatea `input_boolean.google_home_away` catre Google Assistant din Home Assistant (Nabu Casa / **Settings -> Voice Assistants -> Expose**, sau sectiunea `google_assistant:` din `configuration.yaml`).
2. In aplicatia **Google Home -> Automations -> Household Routines**:
   - **Away:** adauga actiunea de a porni (`Turn ON`) `Google Home Away`.
   - **Home:** adauga actiunea de a opri (`Turn OFF`) `Google Home Away`.

> **Notă:** Automatizarea se armeaza cand ori **Home Assistant** vede `zone.home < 1`, ori **Google Home Away** este **ON** (`OR`). Daca oricare dintre ele confirma ca esti plecat, alerta este activa.

## 4. Creare automatizare din Blueprint

1. Mergi la **Settings -> Automations & Scenes -> Blueprints**.
2. Selecteaza **Sonoff DW2 — Away-Mode Intrusion Alert (Android Critical)** -> **Create Automation**.
3. Completeaza campurile:
   - **Door Sensor:** entitatea DW2 (`binary_sensor.<nume>_door`).
   - **Home Zone:** `zone.home`.
   - **Google Home Away Helper:** `input_boolean.google_home_away`.
   - **Android Notify Service:** `notify.mobile_app_<nume_telefon>` (il gasesti in **Developer Tools -> Actions** cautand `notify.mobile_app_`). Poti lasa `notify.notify` pentru toate dispozitivele mobile.
   - **Android Alarm Channel:** `alarm_stream_max` (forteaza volum maxim peste Silent/DND).
   - **Entry Delay:** `0` secunde pentru alerta instant (sau `10`-`20` secunde daca GPS-ul intarzie cand intri in casa).
   - **Repeat Count / Repeat Interval:** implicit `5` repetari la `20` secunde (poti opri mai devreme cu butonul **Opreste Alarma**).
4. Salveaza automatizarea.

## 5. Setari obligatorii pe Android (o singura data)

1. **Settings -> Apps -> Home Assistant -> Battery -> Unrestricted** (altfel Android poate intarzia notificarea in Doze Mode).
2. Dupa prima notificare de test, verifica canalul de notificare creat (`alarm_stream_max`) in **Settings -> Apps -> Home Assistant -> Notifications**:
   - Activeaza **Override Do Not Disturb** (daca telefonul afiseaza aceasta optiune).
   - Verifica sa fie permise sunetul si vibratia.

## 6. Test cap-coada (sigur)

1. Pune telefonul pe **Silent / Do Not Disturb**.
2. Din Home Assistant, comuta manual **Google Home Away** pe **ON**.
3. Deschide usa echipata cu senzorul DW2.
4. Verifica:
   - Telefonul suna la volum maxim si vibreaza imediat, chiar daca inchizi usa la loc.
   - Apasa butonul **Opreste Alarma** din notificare: alerta se opreste si notificarea se sterge.
5. Comuta manual **Google Home Away** inapoi pe **OFF**.

## 7. Nota pentru pana de curent (Lenovo vs. Router)

- Laptopul/serverul **Lenovo** are baterie proprie, deci Home Assistant si receptia **BLE BTHome V2** continua sa functioneze si fara curent.
- Pentru ca notificarea push sa poata **pleca pe internet** catre telefon in timpul unei pene de curent, alimenteaza routerul/ONT-ul dintr-un **mini UPS DC (12V)** sau configureaza un backup prin hotspot mobil / tether USB catre serverul Lenovo.
