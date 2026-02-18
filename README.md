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


### Kod do wklejenia w configuration.yaml w sensory



    - sensor:
      - name: "Czas do rozładowania baterii"
        unique_id: bateria_czas_realny
        icon: mdi:battery-clock
        state: >
          {# --- KONFIGURACJA --- #}
          {% set v_min = 49.0 %}
          {% set v_curr = states('sensor.dessmonitor_battery_voltage') | float(0) %}
          {% set power_w = states('sensor.92b32505105562_battery_discharge_power') | float(0) %}
          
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



