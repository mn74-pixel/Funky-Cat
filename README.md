# Funky-Cat

Gra przeglądarkowa „Funky Cat na różowo” z muzyką Marcina Nowakowskiego.

## Co jest w grze

- **3 etapy** jednego utworu: Wejście, Solówka i Wielki finał. Jedna gwiazdka odblokowuje kolejny etap.
- **Cały koncert:** trzy etapy z rzędu z jednym combo i osobnym rankingiem. Odblokowuje go gwiazdka w etapie 3.
- **Garderoba:** 8 strojów kota za gwiazdki, combo i koncert. Stroje zmieniają tylko wygląd. Zimowa trasa jest otwarta dla wszystkich w grudniu.
- **12 odznak**, ranking na urządzeniu, karta wyniku do udostępnienia oraz wersja polska i angielska.
- **Konkursy:** wynik liczy serwer (`wix/`). Nuty i zasady punktacji w `index.html` muszą zgadzać się z plikami `wix/funkycat-data.js` i `wix/funkycat-scorer.js`.

## Pliki

- `index.html`: cała gra
- `audio/`: muzyka etapów
- `img/`: ikony i obrazek podglądu linku
- `manifest.webmanifest`: dane do dodania gry do ekranu głównego
- `wix/`: serwerowa część konkursów

## Rytm

- Dźwięki złapanych nut odzywają się tylko na uderzeniu perkusji. Bonusy ×2 leżą na werblu (2 i 4), wyjątkiem jest początek refrenu na „raz”. Deszcz nut idzie równymi ósemkami.
- Czas nut, które mają dźwięk, jest zmierzony w nagraniu, a nie wzięty z równej siatki. Perkusista gra ok. 5-19 ms przed siatką.
- Złota nuta znika w chwili swojego uderzenia, nie wcześniej.
- `sync` w danych etapu to krótki odcisk nagrania. Po nim gra znajduje dokładny początek muzyki w każdej przeglądarce. Po podmianie pliku mp3 trzeba go policzyć od nowa.

## Uruchamianie

Gra znajduje się w pliku `index.html`, a muzyka w folderze `audio/`. Projekt nie wymaga instalacji zależności ani kompilacji.

## Publikacja

GitHub Pages publikuje katalog główny (`/`) gałęzi `main`, z ustawieniem **Deploy from a branch**. Plik `.nojekyll` umożliwia publikację statycznej strony bez przetwarzania Jekyll.

Po poprawnym wdrożeniu gra powinna być dostępna pod adresem:

https://mn74-pixel.github.io/Funky-Cat/

Stan publikacji można sprawdzić w zakładce **Actions** oraz **Settings → Pages** repozytorium.
