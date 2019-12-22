Welcome to the Jerringpriset wiki!

Jerringprisets bildelement och design är skapade av **Aminata Merete Grut**.<br> 
Script och html-kod för inbäddning via html-blobb(*) är skapade av **Niklas Emilsson**.

(*) html-blobben är en yta som bäddas in via SR:s "sandbox".
De aktuella html-blobbarna skapas separat och har nummer.<br>
Första omgången: https://embed.sr.se/html/xxxxx <br>
Andra omgången: https://embed.sr.se/html/67608

Html-koden bäddades in på följande sida:
https://sverigesradio.se/sida/gruppsida.aspx?programid=3295&grupp=16930&artikel=7348062

Och så här ser inbäddningskoden ut:
    `<div class="html-blob">
        <iframe class="html-blob__iframe" scrolling="no" src="https://embed.sr.se/html/67608" data-iframe-id="67608"></iframe>
    </div>`

Designen inleddes med arbete i **Adobe XD**, där utvecklaren fick länk till exportsida för utveckling.
Vi upptäckte sedan att det också fungerade bra att arbeta med export av **SVG-filer** för att få de data som behövdes. I slutfasen gick vi över till att arbeta med **Adobe Photoshop** för skiss och export av **PNG** som underlag (som laddades upp som fil till SR:s webb).

Koden har i det här utförandet lagts ovanpå bildelement som skapats i Adobe Photoshop och sparats ner som png.
Några statiska grafiska element ligger kvar i bildelementen: loggor i bild, namn på idrottaren, inledande fras. Övriga grafiska element har skapats med hjälp av kod: "play"-knappen och ring runt den, CTA-knappar, typsnitt och text på CTA, ram runt CTA, text direkt under CTA, mörk platta under bilden och text i grönt "Motivering", samt ram runt hela grafiken. Även ett script för **slumpgenerator** har skapats.

Den slutliga html-kod som bäddas in på sidan utgörs av en rad kodsnuttar eller **snippets** som alla är byggda på samma sätt, med redaktörbar text och redaktörbara länkar till de olika funktionerna: ljud, bild, telefonnummer för röstning, webbadress för att rösta, djuplänk till SVT:s app DUO och motiveringstext. Kodsnuttarna skiljs i blobben åt av ett komma. Text och länkar är enkelt redaktörbara för webbredaktörer med lite kunskap om html. Script för slumpgenerator har också infogats i blobben, så att olika kandidater visas i topp varje gång en användare uppdaterar sidan. 

**Detta sätt att arbeta** – med redaktörbar kod i html-blobb – **har sparat mycket tid och arbete** i utvecklingen, eftersom text och länkar är lätta att redigera för en webbredaktör, dvs det behövs inte utvecklarkompetens för att ändra dem. Vi kunde på detta sätt också starta vår utveckling mycket tidigare än om vi skulle behövt vänta på all de elva kandidaternas namn, alla länkar till ljud och motvieringstexterna. 

Aminata 2019-12-20
