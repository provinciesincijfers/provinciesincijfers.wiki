Installatie: https://desktop.github.com/ en klik op "Download for Windows (64 bit)". De installatie kan normaal gezien zonder admin rechten.
Geef de tool toegang tot je Github account. Dit lijkt NIET te werken in Internet Explorer. je kan de URL gewoon kopiëren naar Chrome of Firefox.

### Een project toevoegen

Een bestaand project van Github toevoegen (bijvoorbeeld "gebiedsniveaus")  
File > Clone repository  
Ga naar het tabblad "URL" en vul iets in als `https://github.com/provinciesincijfers/kadaster-post-processing/`
Kies een handige lokale map. Ik werk zelf met `c:\github`. Let even op: soms komt je data terecht in bv `c:\github\project\project`, terwijl je gewoon c`:\github\project\` wou.

Voor meer informatie, ga dan naar [deze pagina binnen JiveDocumentation](https://github.com/provinciesincijfers/JiveDocumentation/blob/master/Gebruiksaanwijzing%20JiveDocumentation.md#hoe-documenten-aanmakenuploadenbewerken-via-github-desktop) waar de vervolgstappen worden uitgelegd en geïllustreerd. 

### Tips:
- Werken op gedeelde projecten gaat best als je een Maintainer bent. Anders kan je niet rechtsreeks bestanden verwerken en moet je complexer werken om de wijzigingen goedgekeurd te krijgen
- Samen aan een project werken gaat best als je dezelfde mappenstructuur aanhoudt. Standaard:
  - zet enkel scripts en niet-gevoelige data op Github. Als je steeds c:\github als basismap gebruikt, dan kan je vanuit verschillende projecten dezelfde basisdata gebruiken
  - gevoelige data hoort op Alfresco te staan. Maar die data kan je niet rechtsreeks aanspreken vanuit scripts. Je hebt dus meestal een lokale kopie nodig; die uiteraard NIET mee mag naar Github. Dit soort bestanden zetten we steeds in c:\temp\naam-van-het-project
  
  

