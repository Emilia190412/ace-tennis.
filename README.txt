# ACE Tennis – hemsida och installerbar app

Den här mappen innehåller ACE med samma befintliga HTML-gränssnitt. Endast PWA-installationsmetadata, appikoner och service worker för appskal/offline-cache har lagts till.

## Publicera som hemsida
1. Ladda upp hela innehållet i mappen `ace_app` till en statisk webbhost (t.ex. Netlify, Vercel eller GitHub Pages).
2. Publicera över HTTPS.
3. Öppna webbplatsens adress i Safari/Chrome.

## Installera på mobilen
- iPhone: öppna adressen i Safari → Dela → Lägg till på hemskärmen.
- Android: öppna adressen i Chrome → Installera appen / Lägg till på startskärmen.

## Viktigt innan gruppen börjar använda den
Den ursprungliga appen använder `localStorage` och kontrollerar användarnamn/lösenord i webbläsarens JavaScript. Det betyder:
- Konton, svar och chatt delas INTE mellan olika personers telefoner.
- Det är inte säker autentisering för en publik webbplats.
- Standardkontot `admin / tennis123` och testkontona finns kvar från originalkoden.

För gemensam ACE med riktiga separata konton, delad närvaro och chatt i realtid krävs en backend/databas och serverbaserad autentisering. Det går inte att slå på en sådan tjänst utan att skapa/ansluta ett projekt och konfigurera dess nycklar. Den här leveransen påstår därför inte att synkning mellan kompisar redan fungerar.

## Ändringar
Utseende och befintlig applikationslogik har lämnats kvar. Tillagt:
- `manifest.webmanifest` för installation som app
- `sw.js` för cache av appens egna filer
- ikoner för hemskärm/app
- länkar och registrering för PWA i `index.html`
