# Funky-Cat

Gra przeglądarkowa „Funky Cat na różowo” z muzyką Marcina Nowakowskiego.

## Co jest w grze

- **Trzy postacie** są dostępne od początku. Kliknij portret lub użyj strzałek w lewo i w prawo w menu. Gra pamięta wybór na tym urządzeniu.
- **Łapanie monet**. Ksiądz wysuwa tacę w kierunku ruchu, polityk zbiera kolejne złote monety na przemian do prawej i lewej kieszeni, a saksofonista przechyla instrument i łapie je w czarę. Dwa złote znaczniki nad kotem pomagają celować. Każda postać ma własną dekorację sceny i animację co 50 trafień z rzędu.
- Moneta na ostatnim odcinku lotu zmierza do poruszającego się rekwizytu. Trafienie przypada na uderzenie w muzyce. Zasięg, punktacja i moment akcentów są identyczne dla całej trójki.
- **3 etapy** jednego utworu: Wejście, Solówka i Wielki finał. Jedna gwiazdka odblokowuje kolejny etap.
- **Cały koncert:** trzy etapy z rzędu z jednym combo i osobnym rankingiem. Odblokowuje go gwiazdka w etapie 3.
- **Na werbel** to trzy krótkie rundy po 16 uderzeń. Najpierw słychać cztery uderzenia pałeczek w tempie 116 BPM. Odliczanie 4, 3, 2, 1 kończy się turkusowym sygnałem „TERAZ!” na pierwsze „dwa”. Stukaj w ekran lub naciskaj spację na drugą i czwartą miarę taktu. Wcześniejsze próby podczas odliczania nie odbierają pierwszego punktu. Pauza przed pierwszą próbą wznawia pełne odliczanie. Dźwięki odliczania można wyłączyć razem z efektami nut. Kolejne rundy dopuszczają odchylenia do 140, 105 i 75 ms. Wynik 12/16 w Rozgrzewce odblokowuje złotą marynarkę. Rekordy zapisują się lokalnie i nie wpływają na konkurs.
- **Scena** przedstawia klub jazzowy z kurtynami, oświetleniem, perkusją, kontrabasem i kocią publicznością. Kocur z saksofonem porusza się w rytm muzyki. Trzy różowe nuty ×2 z rzędu uruchamiają dodatkowe światła na osiem uderzeń.
- **Garderoba** zawiera 9 strojów saksofonisty za gwiazdki, combo, koncert i grę na werblu. Stroje zmieniają tylko wygląd. Zimowa trasa jest otwarta dla wszystkich w grudniu.
- **12 odznak**, ranking na urządzeniu, karta wyniku do udostępnienia oraz wersja polska i angielska.
- **Konkursy:** wynik liczy serwer (`wix/`). Nuty i zasady punktacji w `index.html` muszą zgadzać się z plikami `wix/funkycat-data.js` i `wix/funkycat-scorer.js`.

## Pliki

- `index.html`: cała gra
- `audio/` zawiera muzykę etapów i próbkę werbla z utworu (`snare.wav`, 105 ms)
- `img/`: ikony i obrazek podglądu linku
- `manifest.webmanifest`: dane do dodania gry do ekranu głównego
- `wix/`: serwerowa część konkursów

## Rytm

- Pauza wycisza muzykę, efekty i odliczanie w ciągu 14 ms przed wyjściem dźwięku. Po wznowieniu gra używa nowego toru dźwięku i wraca do zapamiętanego miejsca. Pauza przed pierwszym uderzeniem w „Na werbel” rozpoczyna odliczanie od nowa.
- Głośność akcentów można niezależnie zmieniać w ustawieniach. Zmiana mnożnika i finał nie dokładają klaśnięcia.
- Przy dużym opóźnieniu słuchawek gra przewiduje ruch kota. Przy szybkiej zmianie kierunku w serii może cicho podkreślić uderzenie z wyprzedzeniem. Jeśli moment na dźwięk już minął, późne złapanie nuty daje punkty bez dodatkowego dźwięku.
- Dźwięki akcentów są planowane na uderzenia perkusji. Bonusy ×2 leżą na werblu (2 i 4), wyjątkiem jest początek refrenu na „raz”. Deszcz nut idzie równymi ósemkami.
- Czas nut, które mają dźwięk, jest zmierzony w nagraniu, a nie wzięty z równej siatki. Perkusista gra ok. 5-19 ms przed siatką.
- Złota nuta znika w chwili swojego uderzenia, nie wcześniej.
- `sync` w danych etapu to krótki odcisk nagrania. Po nim gra znajduje dokładny początek muzyki w każdej przeglądarce. Po podmianie pliku mp3 trzeba go policzyć od nowa.

## Uruchamianie

Gra znajduje się w pliku `index.html`, a muzyka w folderze `audio/`. W katalogu gry uruchom np. `python3 -m http.server 8000 --bind 127.0.0.1` i otwórz http://127.0.0.1:8000/ w przeglądarce. Otwieranie samego `index.html` z dysku może zablokować dostęp do muzyki.

## Publikacja

GitHub Pages publikuje katalog główny (`/`) gałęzi `main`, z ustawieniem **Deploy from a branch**. Plik `.nojekyll` umożliwia publikację statycznej strony bez przetwarzania Jekyll.

Po poprawnym wdrożeniu gra powinna być dostępna pod adresem:

https://mn74-pixel.github.io/Funky-Cat/

Stan publikacji można sprawdzić w zakładce **Actions** oraz **Settings → Pages** repozytorium.
