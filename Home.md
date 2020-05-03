

1. Skoðaðu Vélbúnaður og blink: Ladyada´s lesson 0, 1 og 2 og svaraðu eftirfarandi spurningum: (4%)

    i. Hvað er þetta á Arduino og hlutverk þess (sjá mynd)? ARduino Uno  
    * Input DC Voltage. Passar að það er alltaf 5 volt í arduinoinu. 
    
    ii. Að hvaða leyti er gagnapinni 13 sérstakur í Arduino Uno?   
    * Gagnapinni 13 er tengdur við L LED ljósið.   

    iii. Hver er munurinn á digtial og analog input pinnum? 
    * Digital pinnarnir eru notaðir til þess að stjórna gengi, blikk og LED, hlusta á rofa eða tengjast flóknari íhlutum en Analog pinnarnir eru notaðir til þess að lesa sensora.   

    iv. Hjá sumum digital pinnum er tilda merki (~) fyrir PWM. Hvað er e. Pulse Width Modulation (PWM) og fyrir hvað er það notað?  
   
2. Pushbutton (Digital Input) í TinkerCad Projects (4%)

    i. Hverju myndi það breyta ef við myndum tengja viðnám fyrir hnappinn í 5V í staðinn fyrir jörð (GND)?   
    * Takkinn myndi slökkva á peruni en ekki kveikja.   

    ii. Afhverju þarf pinni 2 að vera tengdur við jörð?   
    * svo að hann komist hringinn.    

    iii. Breyttu kóðanum þannig að með að ýta á takkann þá ser slökkt á LED ljósi sem myndi annars lýsa stöðugt.  
    * https://www.tinkercad.com/things/6FwdO1UKEex-pushbutton-digital-input/editel?lessonid=EJ04BAKJFSIZYJU&projectid=OMOZACHJ9IR8LRE&collectionid=OMOZACHJ9IR8LRE&tenant=circuits#/lesson-viewer       
   
3. Potentiometer (Analog Input) í TinkerCad Projects (4%)

    i. Arduino er með 10 bita analog to digital converter (ADC). Hvernig virkar ADC og hvaða gildi er verið að vinna með?   
    * Það breytir inkomandi analog merki milli 0v - 5v í tölur frá 0 - 1023.       
  
    ii. Hvað gerist ef við tengjum digital skynjara við analog pinna?   
    * ekki neitt.  
    
4. Using the Serial Monitor í TinkerCad Projects (4%)   

    i. Hvað þýðir 9600 baud í Serial.begin(9600) og hvað gerist ef þú breytir gildinu?  
    * Baud er leið til þess að mæla "Symbol rate" og mælir "merki á sekúndu". Þegar maður breytir gildinu er arduino lengur að skrá niður í serial monitor.    
  
5. Photoresistor (Analog Input) í TinkerCad Projects (4%)     

    i. Útskýrðu færibreyturnar og gildin í map fallinu. Afhverju þarf úttakið í analogWrite að vera á bilinu 0-255?  
    analogWrite(9, map(sensorValue, 0, 1023, 0, 255));   
    * Færibreyturnar í map fallinu eru 0 - 255 afþví að það er allt týpa af birti á LED skalanum(0 er myrkur og 255 er bjartast)   
  
6. Ultrasonic Distance Sensor í TinkerCad Projects (5%)

    i. Breyttu kóðanum þannig að hann vinnur eingöngu með sentimetra.    
    * https://www.tinkercad.com/things/bfRejWfnAv7-ultrasonic-distance-sensor/editel?lessonid=EAYGNT8JL6UYXE2&projectid=OMOZACHJ9IR8LRE&collectionid=OMOZACHJ9IR8LRE&tenant=circuits#/lesson-viewer   
    ii. Hvað gerir timeout í eftirfarandi falli? pulseIn(pin, value, timeout);
    * Það slekkur á pinnanum    
  
7. Project 6: Light Theremin (hátalari og ljósviðnám) í TinkerCad Projects (5%)   
https://www.tinkercad.com/things/jK1P3z87KTM-writing-the-code/editel?lessonid=EB8JCU4ISCBWMLM&projectid=OF1PIRKISCC2EOG&collectionid=OMOZACHJ9IR8LRE&tenant=circuits#/lesson-viewer
    i. Hvað er verkhlutfall (e. duty cycle) og hvernig tengist það tíðni (e. frequency)?   
    * Verkhlutfall er hlutfalls tíma sem hlutur er aktívur eða óaktívur það tengist tíðni þannig að tíðni er annað hvort aktív eða óaktív og er þá hægt að mæla það með 1 og 0 eins og 101010 er 1/2 aktív og 1/2 óaktív af tímanum sem leið.
    ii. Tíðni (e. frequnzy) er mæld í Hertz (Hz). Útskýrðu hvernig það er gert.    
    * Tíðni 




    

    
