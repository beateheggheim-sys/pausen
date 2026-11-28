# Pausen

Demo: korte bevegelses- og pustepauser for arbeidsdagen. Tre spor: fysisk jobb, kontor, pust og ro.

- Statisk nettside for GitHub Pages. Ingen server.
- Ingen telling av besøk, ingen eksterne skrifter, ingen informasjonskapsler. Siden henter ingenting utenfra.
- Valgt spor, innstillinger og antall pauser lagres bare i nettleseren på enheten (localStorage).
- Øvelsene er ikke gjennomgått av fysioterapeut ennå.

- Service worker (`sw.js`) lagrer appens egne filer så den virker uten nett, og gir installeringsknapp på Android.
- Påminnelser lages som en kalenderfil (.ics) på telefonen. Ingen server, ingen varsler fra nettsiden.
- Egne pauser lages fra øvelsesbanken og lagres på telefonen. Lenke til egen pause: `?e=skulder.30,hake.30&n=Navn`.
- Direktelenke: `?s=mikro`, `?s=hel`, `?s=reis`, `?s=stol`, `?s=p1`, `?s=p3` åpner rett i en pause.

Øvelser og tekster ligger i `index.html` (objektene `EX` og `SESS`).
