# grzegorz2047.pl

Kod strony [grzegorz2047.pl](https://grzegorz2047.pl/): pliki serwerowe i pluginy do Hytale i Minecrafta oraz kilka
mniejszych stron i eksperymentów. To zwykły HTML, CSS i JavaScript, bez budowania.

## Co tu jest

| Katalog | Zawartość |
|---|---|
| [`index.html`](index.html) | strona główna z odnośnikami do plików serwerowych i pluginów |
| [`ekosystem/`](https://grzegorz2047.pl/ekosystem/) | NEAT – Laboratorium Ekosystemu, symulacja z ewoluującymi sieciami neuronowymi |
| [`hive/`](https://grzegorz2047.pl/hive/) | wpisy z bloga na Hive |
| [`hive/gems/`](https://grzegorz2047.pl/hive/gems/) | wyszukiwarka wpisów z wysoką nagrodą i małą liczbą głosów |
| [`hive/nfc/`](https://grzegorz2047.pl/hive/nfc/) | test odczytu i zapisu tagów NFC |
| `hive/follow-bot/` | test biblioteki hive-tx |
| `polygon/` | test połączenia z MetaMask |
| `private-chat-bot/` | test czatu z modelem na własnym serwerze |
| `fivem/` | przykładowe skrypty do FiveM w plikach ZIP |
| `old/` | poprzednia wersja strony |

Strony opisane jako test to eksperymenty. Nie wpisuj w nich kluczy ani prywatnych danych.

## Podgląd na komputerze

W głównym katalogu:

```sh
python -m http.server 8000
```

Strona będzie pod adresem http://localhost:8000/.

Ekosystem ma własny serwer i testy. Wymaga tylko Node.js, bez `npm install`:

```sh
cd ekosystem
npm start
npm run verify
```

## Publikacja

GitHub Pages publikuje gałąź `master`. Domenę ustawia plik `CNAME`, a `.nojekyll` wyłącza przetwarzanie przez Jekylla.
Inne moje strony, na przykład [AIM Language](https://grzegorz2047.pl/aim-language/), działają w tej samej domenie, ale
mają osobne repozytoria.
