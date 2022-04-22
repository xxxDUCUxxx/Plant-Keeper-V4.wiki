**Welcome to the Plant-Keeper-V4  with Blynk **!

 Modul de supraveghere si comanda pe baza de uP Arduino modul Wemos D1 in care avem deja de la Ver3 urmatoarele
  - sensor temperatura si umiditate cu DTH11 pe pin?
  - senzor temperetura cu DS18 (stick) Onewire
  - sensor umiditate sol (soil moisture) citire pe care o face pe portul analogic
  - comanda Pompa sau electrovalva irigatie
  - comanda deschidere si inchidere ventilatie laterala : aceasta se face cu comanda catre un motor DC 12Vcc cu inversare de polaritati
    prin doua relee deci folosim doua iesiri de la Wemos

 Modulul functioneaza prin platforma Blynk astfel:
  - pe pagina principala avem grafic evolutie soli moisture; avem 4 zone cu destinatia 4 plante diferite cu specificatii diferite de irigare;
    mai jos avem indicatorii de temperatura si umiditate. AICI avem jos si butonul de activare si dezactivare al aplicatiei.
     ATENTIE! Daca modulul este dazactivat nu mai poti pornii nici  pompa de irigat
  - pe pagina 2 (tab2) avem selectiile pentru functionarea fiecarei zone din cele patru adica in modul MANUAL, Auto sau dupa timp iar mai jos avem
    "water amount" in care setezi cata apa sa curga (de fapt este timp de aclansare pompa), "interval" este timpul la care se repeta irigarea (din 12 in 12 ore adica dimineata si seara), "nivel umiditate" adica sa porneasca pompa la un anumit nivel de umiditate sol, "mimimum interval - in AUTO mode" adica  trebuia sa testez ca nu mai stiu lol.
   - pe pagina 3 (tab3) avem butoane de comanda SUS JOS a motorului ventilatie automata cu slider de secunde ridicare si coborare DAR 
   ATENTIE! timpii se dovedesc a fi diferiti la urcare si coborare completa si deci se va implementa versiune V4 cu intrerupatoare la capete de cursa.


 Varianta asta (V4) implementeaza switch-uri limitatoare de cursa si se scoate obtiune de timp a motorului de ventilatie.