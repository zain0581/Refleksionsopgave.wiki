# Objektorienteret Analyse og Design (OOAD)

Objektorienteret Analyse og Design (OOAD) er en metode til at analysere og designe et system ved at fokusere på objekter og klasser. Denne tilgang til softwareudvikling betragter enhver enhed som et objekt, der har egenskaber (attributter) og adfærd (metoder). OOAD er afgørende for udviklingen af komplekse systemer og tilbyder flere fordele, herunder:

## Forståelse af Systemet
OOAD muliggør dybdegående forståelse af systemet ved at opdele det i mindre, genkendelige enheder (objekter). Dette gør det lettere at identificere og løse komplekse problemer.

## Genbrug af Kode
Ved at oprette klassebiblioteker med genanvendelige objekter kan udviklere genbruge kode. Dette sparer tid og reducerer fejl, da velafprøvet kode kan anvendes på tværs af forskellige projekter.

## Fleksibilitet og Skalerbarhed
OOAD tillader udviklere at ændre systemet mere fleksibelt, da ændringer i en klasse ikke nødvendigvis påvirker andre dele af systemet. Dette gør systemet mere skalerbart og tilpasningsdygtigt.

## Vedligeholdelse af Kode
Kode vedligeholdes lettere, da ændringer i et objekt påvirker kun den pågældende klasse. Dette gør det muligt for udviklere at arbejde på specifikke moduler uden at ændre hele koden.

## Udviklingshastighed
OOAD tillader udviklere at arbejde parallelt på forskellige dele af systemet, hvilket accelererer udviklingsprocessen. Dette gør det muligt for holdet at opnå hurtigere resultater og levere softwareprodukter hurtigere til kunderne.

### Grundlæggende Koncepter i OOAD:

- **Klasser og Objekter:** Klasser definerer objekternes egenskaber og adfærd. Objekter er konkrete instanser af klasser.

- **Nedarvning:** Nedarvning tillader en klasse at arve egenskaber og metoder fra en anden klasse. Dette fremmer genbrug af kode og etablerer hierarkier mellem klasser.

- **Polymorfisme:** Polymorfisme gør det muligt for objekter af forskellige klasser at reagere på samme metodekald på deres egen unikke måde. Dette øger fleksibiliteten i systemet.

- **Abstraktion:** Abstraktion indebærer at fokusere på de væsentlige træk i et objekt og ignorere irrelevante detaljer. Dette hjælper med at reducere kompleksiteten og forbedre forståelsen af systemet.

- **Kohæsion og Kobling:** Kohæsion refererer til graden af sammenhørighed inden for en klasse, mens kobling refererer til graden af afhængighed mellem klasser. Høj kohæsion og lav kobling er mål for godt design.

OOAD er afgørende for udviklingen af moderne, robuste og fleksible softwareapplikationer. Ved at forstå og anvende OOAD-principper kan udviklere skabe sofistikerede systemer, der opfylder brugernes behov og forventninger.




## ER/Diagram
![db_diagram](https://github.com/zain0581/Refleksionsopgave/assets/97877518/ccd6d185-835d-4283-a9f0-ed2b51b865da)






## Flow chart

                 +----------------------------------------+
                  |            Library Management           |
                  |                System                  |
                  +----------------------------------------+
                             |
                             V
            +---------------------------------+
            |         User Input Menu         |
            +---------------------------------+
                 /         |          \
                /          |           \
               V           V            V
    +-----------------+  +-----------------+  +-----------------+
    |   1. Add Book   |  | 2. Borrow Book  |  | 3. Return Book  |
    +-----------------+  +-----------------+  +-----------------+
               |           |           |
               V           V           V
     +----------------+ +-----------------+
     |   Enter Book   | |  Enter User ID  |
     |  Details Menu  | |   and Book ID   |
     +----------------+ +-----------------+
               |           |           |
               V           V           V
