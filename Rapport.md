

##  Deep Learning:

    Målet med detta projekt är att undersöka och förstå hur en djupinlärningsmodell analyserar en bild genom olika lager samt att se skillnaden mellan dessa lager på olika nivå. Jag använde en färdigtränad modell som heter VGG16. Det är ett CNN-nätverk som ofta används inom bildanalys för att förstå hur bilder bearbetas steg för steg i ett neuralt nätverk vilket. 
    
    Jag använde biblioteken PyTorch och Torchvision för att arbeta med det neurala närverket. PIL användes för att läsa in bilderna och Matplotlib användes för att visualisera resultaten. I koden testade jag två olika bilder som innehåller olika typer av detaljer en bild på en katt och en bild på en bil.
    
    Jag analyserade bilderna i två olika lager i modellen. Ett tidigt och ett djupare lager[0 och 20]. Innan bilderna skickades in i modellen förbereddes de genom att ändra storlek så att passa modellen. Modellen laddades med sina färdigtränade vikter från ImageNet och användes endast i testläge.

    I det första lagret [0] får vi 64 filter med upplösningen (224*224) pixlar. I detta lager fokuserar modellen på enkla visuella detaljer som kanter och linjer. I detta lager behåller bilden mycket av sitt ursprungliga utseende. Till exempel kan man tydligt se kattens ansikte och kropp samt bilens form och konturer.

    I det andra djupare lagret [20] förändras resultaten tydligt. Detta lager har 512 filter och en lägre upplösning (28*28) pixlar. Modellen fokuserar inte längre på hela bilden, utan på mer komplexa mönster. Därför blir det svårare att förstå bilden. 

    Sammanfattningsvis visar resultaten en tydlig skillnad mellan de två lagren. I det första lagret analyserar modellen enkla visulla detaljer, medan modellen i det djupare lagret fokuserar modellen på mer komplexa mönster. 
 
