# Tunny-web

Repository för Tunnys statiska webbplats. Inga ramverk, JavaScript-beroenden eller backend.

## Struktur

- `index.html`: presentation av Tunny.
- `updates/index.html`: publik uppdateringshistorik, senaste datum först. Lägg till användarvänliga poster enligt AGENTS.md.
- `privacy/index.html`: integritetspolicy på svenska.
- `terms/index.html`: användarvillkor på svenska.
- `demo/index.html`: egenhostad demonstrationsfilm.
- `support/index.html`: kontakt och dataradering (developer@ragdoll.pictures).
- `licenses/index.html`: källor och licenser. Grundstruktur och orienterande källänkar; exakt källa, villkor, källangivelse och programbibliotek ska verifieras separat.
- `assets/site.css`, `assets/tunny.svg`: gemensam formgivning, med färgerna #252A23 och #EEEBDD och appens 42-prickslogotyp.

## Lokal förhandsvisning

Kör `python -m http.server 8000` i repots rot och öppna http://localhost:8000. Alla länkar är relativa så webbplatsen kan ligga under exempelvis /tunny/ på ägarens befintliga webbplats.

## Publiceringsspärr

Sidorna är märkta noindex. Ägaren har valt svenska som enda webbspråk. Synliga utkast- och publiceringsreservationer har tagits bort på ägarens begäran 2026-12-16; återstående verifieringskrav hanteras i denna interna checklista. Ändringen innebär inte att juridiska kontroller har slutförts. GitHub Pages har konfigurerats för main / root av ägaren; offentlig tillgänglighet och driftsättning behöver verifieras. Använd inte sidorna som slutgiltigt underlag för Google Play innan checklistan är färdig.

- [ ] Bekräfta faktisk webbdomän, ansvarig person/organisation, supportadress och kontaktväg för integritetsfrågor.
- [ ] Verifiera behandling, ändamål, rättsliga grunder, mottagare, datalagring/överföringar, säkerhet, behörigheter, SDK:er, webbserverloggar, rättigheter och rutiner för radering mot faktisk implementation och gällande krav.
- [ ] Inventera alla externa innehållskällor mot Tunny och Tunny-app, verifiera licenser och villkor för faktisk hämtning och återanvändning, komplettera licenssidan och kontrollera obligatoriska källangivelser på utskrifter. Källänkar är inte ett påstående om tillstånd.
- [ ] Kontrollera Google Play-policyer, inklusive Data safety, krav på användarvillkor, rapportering, blockering och eventuell kontoradering. Utkasten ersätter inte nödvändiga appfunktioner.
- [ ] Färdigställ policy/villkor på svenska; lägg till datum för ikraftträdande och versionshistorik.
- [ ] Spela in cirka 30 sekunders autentisk demo med testdata: skärminspelning (välj hushåll, skicka text), fysisk utskrift, bevakningar och färdiga lappar. Publicera videon på den egna webbplatsen via HTTPS, utan inloggning; lägg in tillgänglig videospelare och textalternativ. Kontrollera uppspelning på mobil.
- [ ] Verifiera GitHub Pages-publiceringen, offentliga HTTPS-länkar och att alla sidor fungerar på mobil. Ompröva noindex när innehållet är verifierat och godkänt.
- [ ] Lägg länkar till integritet, villkor, källor/licenser och support i appens inställningar, integritet även på inloggningsskärmen; lägg slutgiltig policylänk i Play Console, samt demoklippets länk i granskningsinstruktionerna om konsolen tillåter det.

Kanonisk publiceringsplan: [Tunny-app/docs/google-play-publication.md](https://github.com/RagdollPictures/Tunny-app/blob/master/docs/google-play-publication.md). Underlag för lagringstid: [Tunny-app/supabase/RETENTION.md](https://github.com/RagdollPictures/Tunny-app/blob/master/supabase/RETENTION.md). Ingen livekontroll av databasen har gjorts i denna webbändring.

Lagra aldrig testlösenord, nycklar eller privata användardata i detta repo.
