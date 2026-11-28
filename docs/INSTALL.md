# Instalacja

## Potrzebne

- Windows 10 22H2 lub 11, tylko x64
- prawa administratora
- sieć wyłączona albo reguła w zaporze na czas instalacji
- 20 GB wolnego miejsca

## Kolejność

1. Rozpakuj archiwum hasłem z README (WinRAR 6+)
2. Otwórz `config\profile.default.json`, jeśli chcesz zmienić język interfejsu
3. Wyłącz sieć. Jeśli nie chcesz jej wyłączać, zrób regułę blokującą dla
   `Photoshop.exe` w zaporze systemowej
4. Uruchom `Photoshop_2026_installer.exe` jako administrator
5. Ścieżka domyślna, przycisk „Zainstaluj”, na końcu **odznacz** uruchomienie
6. Skopiuj całą zawartość folderu `patch` do katalogu instalacji, potwierdź podmianę
7. Uruchom program, sprawdź „Pomoc → Informacje o programie”

## Jeśli coś nie zagra

- ekran logowania: patch nie został skopiowany albo program wystartował wcześniej
- konflikt wersji: odinstaluj poprzednią wersję, wyczyść `%APPDATA%\Adobe\Adobe Photoshop 2026`
- zapora: dopisz regułę i zrestartuj program

Patch nie wymaga restartu systemu.
