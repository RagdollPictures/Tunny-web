# Tunny-web

Privat arbetsrepo för Tunnys statiska webbplats inför Google Play. Inga ramverk, JavaScript-beroenden eller backend.

## Struktur

- `index.html`: presentation av Tunny.
- `privacy/index.html`: tvåspråkigt policyutkast.
- `terms/index.html`: tvåspråkigt villkorsutkast.
- `demo/index.html`: plats för en egenhostad demonstrationsfilm.
- `support/index.html`: kontakt och dataradering (kontaktadress ej fastställd).
- `assets/site.css`, `assets/tunny.svg`: gemensam formgivning, med färgerna #252A23 och #EEEBDD och appens 42-prickslogotyp.

## Lokal förhandsvisning

Kör `python -m http.server 8000` i repots rot och öppna http://localhost:8000. Alla länkar är relativa så webbplatsen kan ligga under exempelvis /tunny/ på ägarens befintliga webbplats.

## Publiceringsspärr

Sidorna är utkast och märkta noindex; repot är privat. Publicera inte dessa som slutgiltiga policyer innan nedanstående är färdigt. Ingen hosting har konfigurerats.

- [ ] Bekräfta faktisk webbdomän, ansvarig person/organisation, supportadress och kontaktväg för integritetsfrågor.
- [ ] Verifiera behandling, ändamål, rättsliga grunder, mottagare, datalagring/överföringar, säkerhet, behörigheter, SDK:er, webbserverloggar, rättigheter och rutiner för radering mot faktisk implementation och gällande krav.
- [ ] Kontrollera Google Play-policyer, inklusive Data safety, krav på användarvillkor, rapportering, blockering och eventuell kontoradering. Utkasten ersätter inte nödvändiga appfunktioner.
- [ ] Färdigställ policy/villkor på svenska och engelska; lägg till datum för ikraftträdande och versionshistorik.
- [ ] Spela in cirka 30 sekunders autentisk demo med testdata: skärminspelning (välj hushåll, skicka text), fysisk utskrift, bevakningar och färdiga lappar. Publicera videon på den egna webbplatsen via HTTPS, utan inloggning; lägg in tillgänglig videospelare och textalternativ. Kontrollera uppspelning på mobil.
- [ ] Publicera på den egna webbplatsen, verifiera offentliga HTTPS-länkar och att alla sidor fungerar på mobil. Ta bort utkastmarkeringar och noindex efter godkännande.
- [ ] Lägg slutgiltig policylänk i appen och Play Console, samt demoklippets länk i granskningsinstruktionerna om konsolen tillåter det.

Kanonisk publiceringsplan: [Tunny-app/docs/google-play-publication.md](https://github.com/RagdollPictures/Tunny-app/blob/master/docs/google-play-publication.md). Underlag för lagringstid: [Tunny-app/supabase/RETENTION.md](https://github.com/RagdollPictures/Tunny-app/blob/master/supabase/RETENTION.md). Ingen livekontroll av databasen har gjorts i denna webbändring.

Lagra aldrig testlösenord, nycklar eller privata användardata i detta repo.
