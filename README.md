# Pausen

Demo: korte bevegelses- og pustepauser for arbeidsdagen. Fire spor etter behov: Løsne opp, Mer futt, Ved pulten, Pust og ro. Tips for kontor og for renhold og fysisk jobb.

- Statisk nettside for GitHub Pages. Ingen server.
- Ingen eksterne skrifter, ingen informasjonskapsler, ingen skript utenfra.
- Anonym telling av sidevisninger med GoatCounter (enkle-verktoy.goatcounter.com), via et enkelt bilde-kall. Bare sti og `?s=`-pause telles. Egne pauser telles som `?egen-pause` uten innhold. Åpning fra hjemskjerm merkes `hjemskjerm`.
- GitHub lagrer IP-adressen til besøkende på GitHub Pages av sikkerhetshensyn. Det har appen ingen kontroll over.
- Valgt spor, innstillinger og antall pauser lagres bare i nettleseren på enheten (localStorage).

- Service worker (`sw.js`) lagrer appens egne filer så den virker uten nett, og gir installeringsknapp på Android.
- Påminnelser lages som en kalenderfil (.ics) på telefonen. Ingen server, ingen varsler fra nettsiden.
- Egne pauser lages fra øvelsesbanken og lagres på telefonen. Lenke til egen pause: `?e=skulder.30,hake.30&n=Navn`.
- Direktelenke: `?s=mikro`, `?s=hel`, `?s=reis`, `?s=stol`, `?s=p1`, `?s=p3` åpner rett i en pause.

Øvelser og tekster ligger i `index.html` (objektene `EX` og `SESS`).
