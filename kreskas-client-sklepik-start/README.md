# Sklepik Kreska's Client

Pliki z tego repozytorium trafiają do „Kosmetyków” u każdego, kto ma moda w wersji 1.5.0 lub nowszej.
Nie trzeba wydawać nowej wersji: gra sama sprawdza nowości po starcie i potem co 10 minut.

## Jak dodać produkt

1. Wejdź tu do folderu `pelerynki` albo `czapki`.
2. Kliknij **Add file → Upload files** i wybierz plik.
3. Kliknij **Commit changes**. Gotowe.

| Plik | Co z niego będzie |
|---|---|
| `pelerynki/Lisek [200].png` | pelerynka „Lisek” za 200 monet w zakładce „Zwykłe” |
| `pelerynki/Pelerynki Marin/Nowa [500].png` | pelerynka w zakładce „Pelerynki Marin” |
| `pelerynki/Koty/Mruczek.png` | darmowa pelerynka w nowej zakładce „Koty” |
| `czapki/Beret [120].bbmodel` | czapka „Beret” za 120 monet |

**Pelerynka** to zwykły obrazek PNG albo JPG. Mod sam go przytnie i zrobi też elytrę. Najlepszy jest pionowy, np. 500 × 800.
Szeroki zostanie przycięty po bokach, a bardzo wysoki od dołu. Działa też gotowa tekstura pelerynki (np. 64 × 32).

**Czapka** to projekt z darmowego [Blockbencha](https://www.blockbench.net). Pobierz stąd `czapki/_szablon.bbmodel`, przerób,
zapisz pod inną nazwą i wrzuć do `czapki`. Głowa gracza w szablonie jest tylko do podglądu. Czapka musi być z klocków (Add Cube) i mieć teksturę.

## Zmiany

- **Zmiana wyglądu:** wrzuć nowy plik o tej samej nazwie. Kto kupił, dostanie nową wersję.
- **Zmiana ceny:** zmień liczbę w nawiasie w nazwie pliku. Kto kupił, nadal ma.
- **Zmiana nazwy** tworzy nowy produkt: stary znika, a nowy trzeba kupić od nowa.
- **Wycofanie:** usuń plik. Produkt zniknie u wszystkich, a po przywróceniu kupujący dostaną go z powrotem.
- **Szkic:** plik o nazwie zaczynającej się od `_` nie trafia do sklepiku.

Dwie pelerynki nie mogą mieć tej samej nazwy, nawet w różnych zakładkach. To samo dotyczy czapek.

## Coś się nie pojawiło?

Zajrzyj do pliku `config/neomenu-sklepik/bledy.txt` w folderze Minecrafta. Jest tam napisane, czego mod nie mógł wczytać i dlaczego.
