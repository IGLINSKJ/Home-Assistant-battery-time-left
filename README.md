# Home-Assistant-battery-time-left
Integracja ta powstała na szybko gdyż w swoim HA nie mam komunikacji z BMS magazynu energii, ale zalezało mi na tym, aby móc wyświetlać mniej więcej ile czasu pozostało baterii w magazynie do pełnego rozładowania bazując na danych pobieranych z chińskiego falownika hybrydowego o aktualnym jej obciążeniu w jednostce czasu.

Falownik jakim dysponowałem to Anjenji 11Kw 1-fazowy + dwie poniższe integracje (z HACS) z nim w Home Assistant. W pierwszej "zielonej" mogę za pomocą HA sterować trybem pracy, napięcia, nateżenia itp.(dostępne 95 encji), a w tej drugiej mogę odczyta dane parametry jak np. napięcie batt, obciążęnie i temperatury z falownika, także używam ich jednocześnie naprzemiennie do różnych zadań.
Jeżeli chcecie tylko odczytywać dane i na ich podstawie obliczać aktualną pojemność baterii i czas jaki został do końca jej rozładowania to w zupełności wystarczy użyć tej drugiej "żółtej" integracji. Fakt, że dessmonitor w wersji darmowej odświeża i wysyła dane co 5 min, ale to tak naprawdę nie przeszkadza przy tym orientacyjnym odczycie pojemności batt.
W moim przypadku od kilku tygodni testów ewentualne różnice jakie wynikają z faktycznego rozładowania batt. odczytanego z BMS, a tego tutaj obliczonego, mieszczą się w błędzie  +/- 3%, co uważam za dość dobre chociaż można pokusić się o rozbudowanie kodu i zbieranie średniej obciażenia z np. 10-60 min. by nie było widać drastycznych skoków w czasie gdy ktoś łączy na kilka minut czajnik z wodą lub wykupić płatne przyśpieszenie odczytu danych co 1min. w dessmonitor.  

<img width="547" height="120" alt="image" src="https://github.com/user-attachments/assets/9ef6e5be-ea48-4945-be56-b9b0540673c9" />

### Założenia:
1. Znamy pojemność naszego magazynu energii w Ah w momencie kiedy jest w 100% naładowana.
2. Znamy jakie jest napięcie batt. w momencie kiedy jest w 100% naładowana (np. 54,8v).
3. Znamy jakie jest aktualne napięcie batt. odczytane z falownika (w tym przypadku wysyłane co 5 min).
4. Znamy jakie jest aktualne obciążenie batt. podczas rozładowywania odczytane z falownika (w tym przypadku wysyłane co 5 min).

### Opis działania:
1. Na podstawie podanej pojemności startowej (w tym przypadku 314 Ah) oraz odczytanym napięciu batt. w V i jej aktualnym obciążeniu podanym w A HA obilcza ile Ah aktualnie wyciągamy z batt. i odejmuje jej od tej startowej pojemności.
2. Oblicza również w czasie rzeczywistym ile czasu pozostało do rozładowania batt. przy aktualnym ociążeniu.
3. W momencie ładowania do 100% na bazie napięcia batt. określa punkt resetowania licznika pojemności batt i w przypadku rozładowywania zaczyna obliczenia od pkt.1

### Przykład jak to wygląda w dashboard
Tak naprawdę można to wyświetlić jak się tylko chce, można też na bazie tego liczyć SoC lub co tam wyobraźnia do głowy przyniesie.

<img width="402" height="112" alt="image" src="https://github.com/user-attachments/assets/a77215b6-3044-44e1-bc53-871e962299e3" />

# Jak to wdrożyć?
Należy poniższy kod wkleić w odpowiednim miejscu oraz kod automatyzacji i pomocników również. Nazwy sensorów podmienić na własne odczytane z Waszych integracji z falownikiem.
Reszta opisu co jest od czego to już zawarta w kodzie.


### 1. Kod do wklejenia w configuration.yaml w sensory
Niezbędny bedzie jakiś edytor plików, np File Editor, następnie po wklejeniu zapisujemy i sprawdzamy czy nie ma błedów (przez narzedzia developerskie). Jak jest wszustko ok, to restartujemy całość.


    - sensor:
      - name: "Czas do rozładowania baterii"
        unique_id: bateria_czas_realny
        icon: mdi:battery-clock
        state: >
          {# --- KONFIGURACJA --- #}
          {% set v_min = 49.0 %}
          {% set v_curr = states('sensor.dessmonitor_battery_voltage') | float(0) %}
          {% set power_w = states('sensor.92b325xxxxxxxx_battery_discharge_power') | float(0) %}
          
          {# Pobieramy dynamiczną pojemność z Input Number #}
          {% set current_ah = states('input_number.bateria_pozostala_pojemnosc_ah') | float(0) %}

          {# --- LOGIKA CZASU --- #}
          {% if power_w > 15 and v_curr > v_min and current_ah > 0 %}
            {% set current_wh = current_ah * v_curr %}
            {% set total_seconds = (current_wh / power_w) * 3600 %}
            
            {% set hours = (total_seconds // 3600) | int %}
            {% set minutes = ((total_seconds % 3600) // 60) | int %}
            {% set seconds = (total_seconds % 60) | int %}
            
            {{ "%02d:%02d:%02d" | format(hours, minutes, seconds) }}
          {% elif current_ah <= 0 %}
            Pusta (49V)
          {% else %}
            Brak poboru / Ładowanie
          {% endif %}
        attributes:
          est_capacity_ah: "{{ states('input_number.bateria_pozostala_pojemnosc_ah') }}"
          total_capacity_ah_nominal: 314


### 3. Tworzymy dwóch pomocników i sprawdzamy czy trzeci już istnieje:
Ustawienia/Urządzenia oraz usługi/Pomocnicy

#### Bateria Pozostała Pojemność Ah (Typ=Liczba)
input_number.bateria_pozostala_pojemnosc_ah
<img width="677" height="881" alt="image" src="https://github.com/user-attachments/assets/2eb0dd67-1fb6-4774-b761-63429da4a59d" />

#### Bateria Zużycie Sumaryczne (Typ=Całka Riemanna)
sensor.bateria_zuzycie_sumaryczne

<img width="517" height="814" alt="image" src="https://github.com/user-attachments/assets/59ebe72c-abab-485d-aeed-af2017b2f9fc" />
<img width="512" height="807" alt="image" src="https://github.com/user-attachments/assets/b8485399-5e48-417a-927c-4d34eec640d5" />


#### Czas do rozładowania baterii (Typ=template)
Pomocnik powinien już być dostępny po wklejeniu i zapisaniu kodu z pkt.1 (tylko zweryfikować)
sensor.czas_do_rozladowania_magazynu

<img width="497" height="648" alt="image" src="https://github.com/user-attachments/assets/27208b7c-7daa-4bd8-99d0-a2205e2fbeb2" />


### 4. Tworzymy automatyzację, która będzie resetować naszą "wirtualną" pojemność batt. po pełnym jej naładowaniu
Pierwsza automatyzacja

        alias: "Bateria: Aktualizuj pozostałą pojemność Ah"
        description: Odejmuje zużycie energii Ah co minutę od wirtualnego licznika Ah.
        triggers:
          - minutes: /1
            trigger: time_pattern
        conditions: []
        actions:
          - variables:
              current_power: "{{ states('sensor.92b325xxxxxxxxx_battery_discharge_power') | float(0) }}"
              voltage: "{{ states('sensor.dessmonitor_battery_voltage') | float(0) }}"
              ah_per_minute: "{{ (current_power / voltage / 60) if voltage > 0 else 0 }}"
              current_ah: "{{ states('input_number.bateria_pozostala_pojemnosc_ah') | float(0) }}"
              new_ah_value: "{{ [0, current_ah - ah_per_minute] | max }}"
          - target:
              entity_id: input_number.bateria_pozostala_pojemnosc_ah
            data:
              value: "{{ new_ah_value | round(2) }}"
            action: input_number.set_value
        mode: single



Druga automatyzacja


        alias: "Bateria: Kalibracja 100% pojemności Ah"
        description: >-
          Resetuje wirtualną pojemność Ah do 314, gdy bateria jest pełna (powyżej  54.8V).
        triggers:
          - entity_id: sensor.dessmonitor_battery_voltage
            above: 54.8
            trigger: numeric_state
        conditions: []
        actions:
          - target:
              entity_id: input_number.bateria_pozostala_pojemnosc_ah
            data:
              value: 314
            action: input_number.set_value
          - action: notify.persistent_notification
            metadata: {}
            data:
              message: reset wirtualnej batt do 100%
        mode: single



To wszystko, po zapisaniu tych kroków polecam zrestartować całego Home Assistanta.











