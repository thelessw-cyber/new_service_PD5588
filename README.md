# Szybka diagnostyka przy łóżku pacjenta (POCT)

Projekt końcowy z przedmiotu **System kontroli wersji**. Repozytorium zawiera dokumentację rozwoju nowej usługi medycznej, prowadzoną przy użyciu GIT i GitHub.

## Opis usługi
Usługa polega na wykonywaniu wybranych badań laboratoryjnych (np. gazometria, troponina, glukoza, parametry krzepnięcia) bezpośrednio przy pacjencie na oddziale, za pomocą przenośnych analizatorów. Wynik jest dostępny w kilka minut i trafia do dokumentacji pacjenta. Celem jest skrócenie czasu oczekiwania na wynik i przyspieszenie decyzji klinicznych.

## Dokumenty w repozytorium
| Plik | Zawartość |
|---|---|
| `opis_uslugi.txt` | opis usługi, cele i korzyści dla pacjentów |
| `plan_wdrozenia.txt` | etapy wdrożenia wraz z terminami |
| `ryzyka.txt` | potencjalne ryzyka związane z usługą |
| `kampania_marketingowa.txt` | plan kampanii informacyjnej (gałąź `marketing`) |
| `ankieta_pacjentow.txt` | pytania ankiety dla pacjentów (gałąź `marketing`) |
| `images/logo.png` | logo usługi (plik binarny) |
| `.gitignore` | ignoruje plik `moje_notatki.txt` |
| `.gitattributes` | oznacza pliki `*.png` jako binarne |

## Praca z repozytorium
**Pobranie repozytorium:**

```bash
git clone git@github.com:thelessw-cyber/new_service_PD5588.git
cd new_service_PD5588
```

**Nawigowanie po gałęziach:**

```bash
git branch            # lista gałęzi
git switch marketing  # przełączenie na gałąź marketing
git switch main       # powrót na gałąź główną
```

**Przywracanie wcześniejszych wersji dokumentów:**

```bash
git log --oneline                          # historia commitów
git restore --source=<hash> <plik>         # przywrócenie pliku z danego commitu
git switch --detach v1.0                   # podgląd wersji oznaczonej tagiem v1.0
```

## Wykorzystane polecenia GIT
| Polecenie | Zastosowanie w projekcie |
|---|---|
| `git init` | utworzenie repozytorium `new_service` |
| `git add`, `git commit` | dodawanie plików i zapisywanie zmian |
| `git status`, `git log --oneline --graph` | sprawdzanie stanu i historii |
| `git switch -c marketing` | utworzenie gałęzi marketing |
| `git merge marketing` | scalenie
cat > README.md <<'EOF'
# Szybka diagnostyka przy łóżku pacjenta (POCT)

Projekt końcowy z przedmiotu **System kontroli wersji**. Repozytorium zawiera dokumentację rozwoju nowej usługi medycznej, prowadzoną przy użyciu GIT i GitHub.

## Opis usługi
Usługa polega na wykonywaniu wybranych badań laboratoryjnych (np. gazometria, troponina, glukoza, parametry krzepnięcia) bezpośrednio przy pacjencie na oddziale, za pomocą przenośnych analizatorów. Wynik jest dostępny w kilka minut i trafia do dokumentacji pacjenta. Celem jest skrócenie czasu oczekiwania na wynik i przyspieszenie decyzji klinicznych.

## Dokumenty w repozytorium
| Plik | Zawartość |
|---|---|
| `opis_uslugi.txt` | opis usługi, cele i korzyści dla pacjentów |
| `plan_wdrozenia.txt` | etapy wdrożenia wraz z terminami |
| `ryzyka.txt` | potencjalne ryzyka związane z usługą |
| `kampania_marketingowa.txt` | plan kampanii informacyjnej (gałąź `marketing`) |
| `ankieta_pacjentow.txt` | pytania ankiety dla pacjentów (gałąź `marketing`) |
| `images/logo.png` | logo usługi (plik binarny) |
| `.gitignore` | ignoruje plik `moje_notatki.txt` |
| `.gitattributes` | oznacza pliki `*.png` jako binarne |

## Praca z repozytorium
**Pobranie repozytorium:**

```bash
git clone git@github.com:thelessw-cyber/new_service_PD5588.git
cd new_service_PD5588
```

**Nawigowanie po gałęziach:**

```bash
git branch            # lista gałęzi
git switch marketing  # przełączenie na gałąź marketing
git switch main       # powrót na gałąź główną
```

**Przywracanie wcześniejszych wersji dokumentów:**

```bash
git log --oneline                          # historia commitów
git restore --source=<hash> <plik>         # przywrócenie pliku z danego commitu
git switch --detach v1.0                   # podgląd wersji oznaczonej tagiem v1.0
```

## Wykorzystane polecenia GIT
| Polecenie | Zastosowanie w projekcie |
|---|---|
| `git init` | utworzenie repozytorium `new_service` |
| `git add`, `git commit` | dodawanie plików i zapisywanie zmian |
| `git status`, `git log --oneline --graph` | sprawdzanie stanu i historii |
| `git switch -c marketing` | utworzenie gałęzi marketing |
| `git merge marketing` | scalenie gałęzi z główną |
| `git tag -a v1.0` | oznaczenie gotowej wersji dokumentacji |
| `git remote add origin`, `git push` | połączenie z GitHubem i wysłanie zmian |

## Napotkane problemy
- Przy kopiowaniu logo z komputera na serwer (`scp`) za pierwszym razem wpisałam błędne hasło. Ponowiłam polecenie i plik skopiował się poprawnie.
- W trakcie pracy zmieniłam temat usługi na własny, więc usunęłam lokalne repozytorium (które nie było jeszcze wysłane na GitHub) i utworzyłam je od nowa.

## Tryb scalenia gałęzi marketing
GIT scalił gałąź `marketing` z `main` w trybie **fast-forward**. Po utworzeniu gałęzi `marketing` na gałęzi `main` nie pojawiły się żadne nowe commity, więc `main` był bezpośrednim przodkiem `marketing`. GIT nie musiał łączyć dwóch rozbieżnych historii, tylko przesunął wskaźnik `main` na ostatni commit gałęzi `marketing`. Nie powstał osobny commit scalający.

W zadaniu GIT_7 było inaczej: obie gałęzie (`main` i `test`) miały własne, różne commity zmieniające to samo miejsce w `README.md`. Historie się rozeszły, więc fast-forward nie był możliwy. GIT zastosował scalanie z nowym commitem scalającym (strategia `ort`), wykrył konflikt i trzeba było rozwiązać go ręcznie.
