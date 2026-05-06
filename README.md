ESP32 / RP2040 - LORA APRS Wachdog on PIC12F508 / PIC12C508 / PIC12F509 / PIC12F519

======================================================================================================================================================================

Hello,

The link below https://youtu.be/nRldeLVpA94 contains a short guide on modifying a standard, 

low-cost TP4056/DW01A based charger to work with solar panels and 18650 batteries for powering LoRa modules.

Key Technical Features:

Under-Voltage Protection: The system automatically disconnects the LoRa module when the voltage drops below 2.5V and reconnects once the voltage recovers.

Startup Delay (Anti-Oscillation): I have implemented a power-on delay to prevent rapid power-cycling. 

This ensures the solar panel has enough time to sufficiently charge the battery before the LoRa module initializes, avoiding voltage dips and potential hangs.

Hardware Watchdog: A PIC12F508 microcontroller serves as an external watchdog. It monitors the TX line for anomalies. 

If the module freezes, stays in TX mode for too long, or remains inactive for an extended period, the PIC triggers a hardware reset of the LoRa module.

This solution is currently in the testing phase.

Best regards,

Daniel SP6QKX . 06.05.2026 

======================================================================================================================================================================

„Polish version” 
Witam,

Rozwiązanie problemu zawieszania sie Modułów LORA na ESP32 oraz RP2040 itp . 

https://youtu.be/nRldeLVpA94

Pod linkiem znajduje się instrukcja modyfikacji popularnej ładowarki opartej na układach TP4056 oraz DW01A. Układ został przystosowany do współpracy 

z panelem fotowoltaicznym oraz ogniwem 18650, służąc do zasilania modułu LoRa. 

Kluczowe funkcjonalności projektu:

Zabezpieczenie podnapięciowe (UVLO): Przy spadku napięcia poniżej 2.5V zasilanie modułu LoRa zostaje odcięte. 

System restartuje się automatycznie po powrocie do włąsciwego poziomu napięcia.

Histereza i opóźnienie załączenia: Zaimplementowałem zwłokę czasową przy ponownym uruchomieniu. Zapobiega to oscylacjom napięcia (tzw. "pompowniu"), 

pozwalając panelowi słonecznemu na wstępne podładowanie ogniwa przed startem energochłonnego modułu.

Zewnętrzny Watchdog: Wykorzystałem mikrokontroler PIC12F508, który monitoruje linię TX. 

Układ resetuje moduł LoRa w przypadku zawieszenia się komunikacji, zbyt długiego stanu wysokiego na linii lub przedłużającej się bezczynności.

Obecnie rozwiązanie znajduje się w fazie testów. 

Pozdrawiam .

Daniel SP6QKX . 06.05.2026 


Pozdrawiam,

======================================================================================================================================================================
