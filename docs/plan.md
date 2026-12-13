# WorkDrive: etapowy plan implementacji (v2)

Dec 14, 2026 · @Andzrej · rewizja v1 z 13.12 po przeglądzie dev-team (PM, Architekt, Developer, QA)

WorkDrive to dysk zespołowy w chmurze: pliki widoczne w Finderze i Eksploratorze Windows, bajty przechowywane w S3, własne konta i rozliczenia. Plan ma etapy E0–E14, z których większe są podzielone na części (np. E3a–E3c). Każda część kończy się PR-em z testami, które agent uruchamia sam, i krótkim testem ręcznym dla człowieka.

## Co zmieniło się względem v1

1. **Protokół spisany w repo przed kodem.** Szkic `docs/protocol.md` jest już w repo; E0b go domyka i dodaje `docs/decisions.md` (D1–D13), zatwierdzane przez człowieka. To one są specyfikacją dla agentów.
2. **Bramki CI dopasowane do runnerów.** Runnery GitHub macOS i Windows nie uruchamiają kontenerów Linux, więc testy z Dockerem idą tylko na Linuksie. Montowanie i Electron idą na własnym runnerze.
3. **Dwa spike'i na starcie.** S1 wybiera stos (baza klienta, migracje, biblioteka WebDAV, emulator S3). S2 sprawdza Windows WebClient z Office, zanim powstanie reszta klienta.
4. **Duże etapy podzielone** (E0, E1, E2, E3, E4, E5, E6, E12, E13), z limitem rozmiaru PR.
5. **Bezpieczeństwo protokołu:** izolacja `filesystem_id` od E1, deduplikacja tylko w obrębie dysku, podpisany checksum SHA-256 na presigned PUT, GC typu mark-and-sweep z karencją, lokalny WebDAV z hasłem na proces, PKCE w E6.
6. **Brak utraty danych jako wymóg:** odrzucona lokalna zmiana staje się kopią konfliktową, a nie tylko wpisem na liście. Do tego testy awarii (kill -9, zerwany PUT, powtórzony commit).
7. **Poprawione zależności:** `spaces.status` z ręcznym przełącznikiem w E7 (E8 i E11 testują `blocked` przed E12), E11 po E10.
8. **Kamienie milowe produktu** (alfa, beta, płatna) z kryteriami wyjścia.
9. **Skille Claude Code** przypisane do etapów i wpisane w szablon zlecenia.

## Zasady architektury

Wiążącym opisem jest `docs/protocol.md`. Poniżej zasady, na których stoi cały system.

| Zasada | W WorkDrive |
| --- | --- |
| Najpierw lokalnie | Finder i Eksplorator rozmawiają tylko z procesem na komputerze; sieć jest potrzebna tylko do sprawdzenia świeżości folderu (budżet 250 ms) i do brakujących chunków |
| Serwer nie przesyła bajtów | Klient wysyła i pobiera chunki z S3 przez presigned URL; serwer planuje, sprawdza i zapisuje. Presigned PUT z podpisanym `x-amz-checksum-sha256`, commit weryfikuje checksum przez `HeadObject` |
| Chunki adresowane hashem | Kawałki 8 MiB nazwane SHA-256, chunk już zapisany nie jest wysyłany ponownie; plan uploadu, potem commit. Klucz S3 `fs/{filesystem_id}/chunks/{sha256}`, deduplikacja tylko w obrębie dysku (bez wycieku „czy ktoś ma ten plik”) |
| Drzewo w PostgreSQL | `node_id`, `tick` na każdy zapis, `children_rev` folderu; leniwe listowanie, folder świeży przez 2 s; `filesystem_id` w każdej tabeli i zapytaniu |
| Adres nazywa obiekt | `POST …/dirs/{folder}/children/{nazwa}/mkdir`, `…/move`, `…/remove` |
| Kolejka synchronizacji | Scalanie zmian w oknie 2 s, „bezpieczny zapis” jako jeden upload, serwer wygrywa konflikty, a przegrana lokalna wersja zapisuje się jako kopia konfliktowa obok oryginału |
| Jeden kontrakt limitów | Jeden `contract.json` dla klienta i serwera: chunk 8 MiB, maks. plik 4 GiB − 1 B (limit WebClient), nazwa 127 znaków, 10 poziomów, 4096 elementów w folderze, reguły nazw Windows |
| Odporność klienta | Start offline, odbudowa utraconego magazynu, limit cache z LRU |
| Proces dla aplikacji host | Electron uruchamia jeden proces klienta na przestrzeń i rozmawia z nim JSON-em przez stdin/stdout; przekazuje token dostępu (`setToken`), klient nigdy nie dostaje refresh tokena |
| Testy | Macierz scenariuszy (stan × operacja × obserwator), dwa procesy na jednym serwerze, duże pliki; `packages/testkit` od E0b |

## Kluczowe wybory

1. **Jedna usługa API.** Moduły plików, kont, logowania i rozliczeń w jednym obrazie. Pliki sprawdzają dostęp przez interfejs `Authorizer`: do E8 implementacja z tokenem deweloperskim, od E8 wywołuje `authorize()`.
2. **Hierarchia konto → przestrzeń → dysk.** Jeden domyślny dysk na przestrzeń.
3. **Własne logowanie.** Email + TOTP i sesje według D1–D4. Klucze API dla CLI i integracji dopiero po v1.
4. **Kosz i wersje 30 dni od początku (D11).** Usunięcie jest oznaczane w bazie, a chunki bez referencji kasuje mark-and-sweep po 30 dniach plus karencja.
5. **Windows od E0.** CI na macOS, Windows i Linux. Kontrakt odrzuca nazwy niedozwolone na Windows (`CON`, `NUL`, `COM1`, znaki `<>:"\|?*`, kropka lub spacja na końcu) na każdym kliencie. Nazwy porównywane po normalizacji Unicode (NFC), bo macOS zapisuje polskie znaki inaczej (NFD) niż Windows (NFC); serwer WebDAV normalizuje ścieżki z URL na wejściu. Pliki `._*` z Maca są ukryte na Windows. Lokalny magazyn chunków jest płaski i adresowany hashem, więc głębokość drzewa nie zderza się z `MAX_PATH` (260 znaków).
6. **Montowanie przez WebDAV na obu systemach w v1.** Jeden lokalny serwer na `127.0.0.1` z losowym hasłem Basic na proces i sprawdzaniem nagłówków `Host` i `Origin` (ochrona przed innymi procesami i DNS rebinding). Na Windows usługa WebClient wymaga ustawień rejestru (domyślny limit pliku ok. 50 MB, Basic auth po HTTP), które ustawia instalator. Ryzyko sprawdza spike S2 przed E3. Natywne integracje (File Provider na Macu, Cloud Files API na Windows) po v1.
7. **Tylko PostgreSQL**, lokalnie emulator S3 w Dockerze, CI w GitHub Actions, AWS eu-central-1.

## Architektura docelowa

WorkDrive składa się z jednego API w chmurze i klienta na każdym komputerze; bajty plików idą zawsze między klientem a S3.

- **API** (`apps/api`, Node 24, TypeScript): moduły `auth`, `accounts`, `files` (drzewo, wersje, presigned URL, kosz), `billing`, `usage`. PostgreSQL. Ten sam obraz w trybie `worker` wykonuje zadania czasowe (GC chunków, retencja kosza, przejścia stanów płatności, dzienne zużycie).
- **Klient** (`apps/client`): proces Node na komputerze. Lokalny magazyn (metadane + chunki), serwer WebDAV na `127.0.0.1`, kolejka synchronizacji.
- **Aplikacja desktop** (`apps/desktop`, Electron, Mac i Windows): logowanie PKCE, tokeny w `safeStorage`, jeden proces klienta na przestrzeń, montowanie dysków.
- **Panel web** (`apps/web`) dla admina; obsługuje też stronę logowania dla PKCE.
- **Wspólne pakiety:** `packages/contract` (limity, reguły nazw, typy API, kody błędów), `packages/testkit` (macierz scenariuszy, uruchamianie stosu w testach, fake S3 z wstrzykiwaniem błędów).
- **Dokumenty w repo:** `docs/protocol.md`, `docs/decisions.md` (D1–D13 i nowe decyzje), `docs/adr/` (decyzje techniczne ze spike'ów).
- **Środowiska:** lokalnie `docker compose` (PostgreSQL, emulator S3, Mailpit, Stripe CLI od E12a); na AWS ECS Fargate, RDS PostgreSQL, S3 z SSE-KMS i S3 Bucket Key, SES, EventBridge Scheduler.

## Zasady pracy agenta

Każda część etapu to jedna gałąź i jeden PR, scalany dopiero po zielonych bramkach. Następna część startuje z `main` po scaleniu poprzedniej.

- **Gałąź i opis.** Gałąź `etap/E<n>-<nazwa>`. Na początku agent zapisuje `.ideas/NNN.ideas.md` (cel, zakres, testy, ryzyka), przygotowany skillem `ecc:prp-plan`. Wpis w `CHANGELOG.md` i aktualizacja `AGENTS.md`.
- **Specyfikacja.** Wiążą `docs/protocol.md` i `docs/decisions.md`. Zmiana protokołu to osobny commit w PR, opisany w sekcji „zmiany protokołu” i zatwierdzany przez człowieka.
- **Zależności.** Przed dodaniem zależności agent używa `ecc:search-first`.
- **Rozmiar PR.** Do ok. 1500 linii netto bez plików generowanych i migracji. Większy zakres: agent zatrzymuje się i proponuje podział w `.ideas`.
- **Bramki CI:**
  - **Bramka A** (każdy PR, macOS, Windows, Linux): `npm run check` = lint, typy, testy jednostkowe i in-process bez Dockera (contract, magazyn klienta, WebDAV na fake API, fake S3).
  - **Bramka B** (każdy PR, Linux): Testcontainers / `docker compose`: suita API, `litmus`, od E4a e2e z dwoma klientami, macierz scenariuszy.
  - **Bramka C** (PR dotykające `apps/client`, `apps/desktop`, instalatora; od E5): własne runnery macOS 14+ i Windows 11 z WebClient: smoke montowania i Playwright `_electron`. Wymagana do scalenia, bez furtki „jeśli runner pozwala”.
  - **Nocne:** plik 2 GB, benchmark wydajności, Stripe test clocks, smoke na AWS dev.
- **Ochrona testów.** Test nie może być wyłączony, pominięty, osłabiony (zmiana asercji, tolerancji, progu) ani usunięty z macierzy bez opisu w sekcji PR „zmiany w testach”. CI pilnuje, że liczba testów i wierszy macierzy nie spada (ratchet). Flaky test: jedno ponowienie, potem raport w PR, nie `skip`.
- **Czas w testach.** Wszystko, co zależy od czasu, bierze go ze wstrzykiwanego `Clock` z timerami: sesje, trial, kosz, zużycie, ale też okno scalania 2 s, ważność świeżości 2 s i pauza `auth`. Testy przesuwają zegar, nie czekają. Budżety ściennego czasu (250 ms, MB/s) mierzy nocny benchmark względem `perf-baseline.json`; regresja > 20% blokuje, zmiana baseline to osobny commit z uzasadnieniem.
- **Demo dla człowieka.** Każdy PR zawiera test ręczny do 10 minut jako listę kroków z oczekiwanym wynikiem.
- **Sekrety.** Tylko zmienne środowiskowe i sekrety GitHub.
- **Raport.** Opis PR: co zrobiono, wyniki bramek z liczbami testów, zmiany w testach i w protokole, czego nie zrobiono i dlaczego, zamknięte decyzje (link do ADR).
- **Definicja ukończenia (każdy PR):** zielone bramki A i B (oraz C, jeśli dotyczy); testy z sekcji etapu; aktualny OpenAPI; wpis w CHANGELOG; zero `skip`; `/code-review` i, dla etapów E1–E2, E6–E8, E11, E14, `/security-review` bez uwag wysokiej wagi.

## Skille Claude Code dla implementacji

Skille i agenty zainstalowane obecnie (plugin `ecc`, wbudowane, `ponytail`), które realnie pomagają. Szablon zlecenia na końcu planu wpisuje je w przebieg pracy.

**W każdym etapie**

| Krok | Skill / agent | Po co |
| --- | --- | --- |
| Plan etapu | `ecc:prp-plan` | `.ideas/NNN.ideas.md` z zakresem, testami, ryzykami |
| Nowa zależność | `ecc:search-first`, `ecc:documentation-lookup` | sprawdzić gotowe rozwiązanie i aktualne API biblioteki |
| Implementacja | `ecc:tdd-workflow` (agent `ecc:tdd-guide`) | test przed kodem |
| Minimalny kod | `ponytail` | bez abstrakcji „na zapas”, skróty oznaczone `shortcut:` |
| Przed PR | `ecc:verification-loop`, `ecc:quality-gate` | build, typy, lint, testy, bezpieczeństwo w jednym przebiegu |
| Przegląd | `/code-review`, agent `ecc:typescript-reviewer`, `/simplify` | błędy, idiomy TS, uproszczenia |
| Testy w PR | agent `ecc:pr-test-analyzer` | czy testy pokrywają zakres i nie zostały osłabione |
| Błędy | agent `ecc:silent-failure-hunter` | połknięte wyjątki, ciche gubienie zmian |
| CI czerwone | agent `ecc:build-error-resolver` | szybka naprawa buildu na 3 systemach |
| Decyzja zamknięta | `ecc:architecture-decision-records` | ADR w `docs/adr/` |
| PR | `ecc:pr`, `ecc:git-workflow` | gałąź, opis, raport bramek |

**Per etap**

| Etap | Skille / agenty |
| --- | --- |
| E0a–E0b, S1 | `ecc:contract-first`, `ecc:typescript-patterns`, `ecc:docker-patterns`, `ecc:module-governance`, `ecc:test-coverage` (raport, bez progu) |
| S2 | `ecc:windows-desktop-e2e`, `ecc:benchmark` |
| E1–E2 | `ecc:api-design`, `ecc:postgres-patterns`, `ecc:database-migrations`, `ecc:backend-patterns`, `ecc:hexagonal-architecture`, `ecc:error-handling`, `ecc:content-hash-cache-pattern`; agenty `ecc:database-reviewer`, `ecc:security-reviewer` |
| E3–E4 | `ecc:hexagonal-architecture`, `ecc:error-handling`, `ecc:data-throughput-accelerator`, `ecc:benchmark`, `ecc:module-regression`; agent `ecc:silent-failure-hunter` |
| E5, E11 | `ecc:windows-desktop-e2e`, `ecc:e2e-testing`, `ecc:agent-security-hardening` (Electron); agent `ecc:e2e-runner` |
| E6–E8 | `ecc:security-review`, `/security-review`; agent `ecc:security-reviewer` |
| E9 | `ecc:deployment-patterns`, `ecc:docker-patterns`, `ecc:security-scan` |
| E10 | `ecc:react-patterns`, `ecc:react-testing`, `ecc:frontend-a11y`, `ecc:browser-qa`, `ecc:e2e-testing`, `ecc:i18n-sync`; agent `ecc:react-reviewer` |
| E12–E13 | `ecc:customer-billing-ops`, `ecc:finance-billing-ops`, `ecc:ai-regression-testing` (złote testy księgi), `ecc:change-impact` (zmiany automatu stanów) |
| E14 | `ecc:production-audit`, `ecc:web-perimeter-owasp-2025-audit`, `ecc:security-scan`, `ecc:canary-watch` |

Pominięte celowo: `ecc:feature-dev`, `ecc:orch-*`, `ecc:prp-implement` (dublują szablon zlecenia), `ecc:council` i `ecc:santa-method` (tylko przy spornej decyzji, nie w każdym etapie).

## Etapy E0–E8: dysk zespołowy i konta

### E0a. Fundament repozytorium

**Cel:** puste, ale kompletne monorepo z CI na trzech systemach.

**Zakres:** npm workspaces, TypeScript, ESLint, Vitest, Prettier, cache zależności w CI; `AGENTS.md` z zasadami z tego planu. `packages/contract`: limity (chunk 8 MiB, maks. plik 4 GiB − 1 B, nazwa 127 znaków, 10 poziomów, 4096 elementów w folderze) i funkcja sprawdzania nazw (reguły Windows, porównanie bez wielkości liter po normalizacji NFC). Adapter `Clock` z timerami. GitHub Actions: bramka A na Ubuntu, macOS, Windows; tabela w `AGENTS.md`, które testy biegną na którym systemie. Ratchet liczby testów.

**Testy automatyczne:** bramka A zielona na 3 systemach; testy kontraktu nazw (każda nazwa zakazana na Windows odrzucona, `Zażółć.txt` w NFD i NFC to ta sama nazwa, `Raport.pdf` i `raport.pdf` kolidują); testy właściwości (fast-check) dla normalizacji i kolizji wielkości liter.

### E0b. Stos lokalny, protokół i testkit

**Cel:** lokalny stos działa, a protokół i decyzje są spisane w repo.

**Zakres:** `docker-compose.yml`: PostgreSQL 17, emulator S3 (z S1), Mailpit. Adapter `Mailer`. `docs/protocol.md` (szkic z 14.12 już jest w repo; E0b rozstrzyga jego pytania otwarte i miejsca **[założenie]**; endpointy, stany wersji, kody błędów, semantyka `tick` i `children_rev`, plan/commit uploadu, GC) i `docs/decisions.md` (D1–D13 oraz tabela „Decyzje do podjęcia”) zatwierdzone przez człowieka. `packages/testkit`: szkielet macierzy scenariuszy i fake S3 z wstrzykiwaniem błędów (500, zerwanie w połowie PUT, opóźnienie, wygasły URL). Bramka B na Linuksie.

**Testy automatyczne:** skrypt smoke `docker compose up`; testy fake S3.

**Test ręczny:** przegląd `docs/protocol.md` przez człowieka (to jest bramka).

### S1. Spike: wybór stosu (bez kodu produkcyjnego)

**Cel:** decyzje techniczne zamknięte w ADR, zanim powstanie kod, który od nich zależy.

**Zakres:** porównanie i ADR dla: lokalnej bazy klienta (rekomendacja `better-sqlite3` z prebuiltami na 3 systemy; `node:sqlite` w Node 24 nadal eksperymentalny), warstwy dostępu do PostgreSQL i migracji (Kysely lub Drizzle + migracje SQL), biblioteki WebDAV npm vs własna implementacja (kryterium: `litmus` + Finder + MiniRedir), emulatora S3 (MinIO zarchiwizowany; ocenić Garage, SeaweedFS, LocalStack pod kątem presigned URL i `x-amz-checksum-sha256`).

**Testy automatyczne:** prototypy w gałęzi spike na 3 systemach; wynik tylko w ADR.

### S2. Spike: Windows WebClient i Office

**Cel:** potwierdzić, że WebDAV na Windows jest wystarczający dla v1, zanim zbudujemy resztę klienta.

**Zakres:** równolegle z E1. Atrapa serwera WebDAV (biblioteka z S1) z losowym hasłem Basic na `127.0.0.1`, ustawienia rejestru, `net use`, kopiowanie 1 GB, zapis w Wordzie i Excelu, pomiar MB/s, to samo na Macu. Uruchomienie własnych runnerów macOS i Windows 11 dla bramki C.

**Wynik:** ADR „idziemy dalej / plan B” z liczbami. Plan B do decyzji (patrz pytania otwarte).

### E1a. API: drzewo plików, odczyt i tworzenie

**Cel:** serwer przechowuje drzewo katalogów dysku, z izolacją dysków od pierwszego dnia.

**Zakres:** `apps/api`, migracje, schemat: `filesystems`, `nodes` (`filesystem_id`, `node_id`, rodzic, nazwa, nazwa znormalizowana, typ, `tick`, `children_rev`, `deleted_at`). Każde zapytanie filtruje po `filesystem_id`. Endpointy: utworzenie dysku (bez kont), lista dzieci stronicowana, sprawdzenie świeżości jednego dziecka, `mkdir`. Dostęp przez token deweloperski za interfejsem `Authorizer`. OpenAPI i Swagger.

**Testy automatyczne:** suita kontraktowa HTTP na PostgreSQL w Testcontainers (bramka B); kolizja nazwy bez względu na wielkość liter daje `EEXIST`; 4097. element folderu daje `412`; nazwa zakazana daje `400`; dwa równoczesne `mkdir` tej samej nazwy: jeden wygrywa, drugi dostaje konflikt; token dysku A nie widzi dysku B.

### E1b. API: przenoszenie, usuwanie, statystyki

**Zakres:** `move` (wykrywanie cykli, kolizja nazw, przeniesienie między folderami), `remove` (bez rekursji, od liści w górę), `stats`. Test parametryczny generowany z OpenAPI: każdy endpoint × token obcego dysku daje `403`/`404`; nowy endpoint bez wpisu oblewa test.

**Testy automatyczne:** nieaktualny `tick` daje `409`; przeniesienie folderu do własnego potomka odrzucone; wyścig `move` i `remove` na tym samym węźle; test izolacji z OpenAPI.

### E2a. API: bajty plików i wersje

**Cel:** plik trafia do S3 bez przechodzenia przez serwer, a serwer nie przyjmie chunku, którego klient nie wysłał.

**Zakres:** plan uploadu (lista hashy chunków, presigned PUT z podpisanym `x-amz-checksum-sha256` i `Content-Length` tylko dla brakujących w tym dysku), odświeżenie planu, commit (idempotentny; `HeadObject` sprawdza obecność, rozmiar i checksum; zapisuje wersję i `index.json`), `read-targets` (presigned GET ważne 15 min). Reguła lifecycle S3 dla niedokończonych uploadów.

**Testy automatyczne:** upload i download 1 MB, 100 MB i pliku dwuchunkowego z porównaniem SHA-256; chunk już zapisany nie dostaje URL; commit bez chunku odrzucony; chunk o złym checksumie odrzucony przez S3; commit powtórzony dwa razy daje jedną wersję; presigned URL nie działa dla innego klucza, metody ani po wygaśnięciu; zerwany PUT (fake S3) i ponowienie kończą się poprawnym plikiem.

### E2b. API: kosz, retencja i licznik bajtów (D11)

**Cel:** usunięty lub nadpisany plik da się przywrócić przez 30 dni, a GC nigdy nie kasuje chunku w użyciu.

**Zakres:** usunięcie i nadpisanie oznaczają węzeł lub wersję jako usunięte. GC chunków jako mark-and-sweep z karencją: chunk bez referencji przez 30 dni + N godzin trafia do skasowania; commit odwołujący się do oznaczonego chunku go wskrzesza. Zadanie w trybie `worker`. Endpointy kosza: lista, przywrócenie (konflikt nazwy daje sufiks), lista wersji. Licznik bajtów logicznych dysku razem z koszem.

**Testy automatyczne:** usuń i przywróć daje identyczne bajty; po przesunięciu zegara o 30 dni obiekty znikają z S3; chunk współdzielony przez dwie wersje przeżywa usunięcie jednej; wyścig plan uploadu ↔ GC na zegarze nie gubi chunku; licznik bajtów zgodny z zawartością bazy.

### E3a. Klient: lokalny magazyn

**Cel:** trwały lokalny magazyn odporny na awarie, na Macu, Windows i Linux.

**Zakres:** `apps/client`. Metadane w bazie z S1, chunki w płaskim katalogu adresowanym hashem, zapis przez plik tymczasowy + rename z ponowieniami na `EBUSY`/`EPERM` (Windows), weryfikacja hasha przy odczycie, limit wielkości cache, blokada przed drugim procesem, odbudowa utraconego magazynu. Szyfrowanie cache: polegamy na FileVault/BitLocker (zapis w dokumentacji).

**Testy automatyczne (bramka A):** `kill -9` w trakcie zapisu nie zostawia uszkodzonego pliku; uszkodzony chunk wykryty przy odczycie; drugi proces dostaje błąd blokady; usunięcie magazynu w trakcie pracy prowadzi do odbudowy.

### E3b. Klient: serwer WebDAV, metody podstawowe

**Zakres:** serwer WebDAV na `127.0.0.1` (biblioteka lub własny, według S1): PROPFIND (`Depth: 0/1`, bez `infinity`), GET z Range, PUT (strumieniowo), MKCOL, MOVE, COPY, DELETE, `OPTIONS` z nagłówkami dla MiniRedir. Losowe hasło Basic na proces (przez stdin), walidacja `Host`, odrzucanie żądań z `Origin`. Normalizacja ścieżek z URL do NFC. Sprawdzanie nazw z `packages/contract`.

**Testy automatyczne:** `litmus` w Dockerze (bramka B); odczyt z Range; żądanie bez hasła daje `401`, z obcym `Host` lub `Origin` odrzucone; ścieżka w NFD i NFC trafia w ten sam plik.

### E3c. Klient: blokady i macierz scenariuszy

**Zakres:** LOCK i UNLOCK (klasa 2, Finder i Office ich używają), zapis Office (plik tymczasowy + MOVE na oryginał, `~$*`). Macierz w `packages/testkit`: stany początkowe (pusty folder, drzewo 3 poziomów, nazwy z `#`, `%`, spacjami i polskimi znakami, warianty wielkości liter, plik dwuchunkowy, plik zablokowany) × operacje × obserwatorzy.

**Testy automatyczne:** macierz scenariuszy w procesie na 3 systemach (bramka A); sekwencja zapisu Office odtworzona w teście.

### E4a. Klient: synchronizacja, odczyt i zapis

**Cel:** dwa komputery współdzielą dysk i widzą nawzajem swoje zmiany.

**Zakres:** otwarcie dysku i listowanie tylko otwieranych folderów; sprawdzanie świeżości (2 s ważności, 250 ms budżetu, oba na `Clock`); kolejka ze scalaniem zmian w 2 s i „bezpiecznym zapisem” jako jednym uploadem; 4 operacje i 8 uploadów równolegle, strumieniowe hashowanie (ok. 64 MiB bufora); ponawianie z backoffem i odświeżanie wygasłych presigned URL; pobieranie brakujących chunków z czytaniem z wyprzedzeniem.

**Testy automatyczne:** e2e na `docker compose` z dwoma procesami klienta (bramka B): zmiany A widoczne w B, to samo po restarcie B; cała macierz scenariuszy przez dwa procesy; `kill -9` klienta w połowie uploadu i po restarcie brak duplikatów i uszkodzonych plików; plik 256 MB z asercją przyrostu RSS < 64 MiB. Plik 2 GB: nocny job.

### E4b. Klient: offline, konflikty, cache

**Zakres:** praca offline i wznowienie; serwer wygrywa konflikty, przegrana lokalna wersja zapisuje się jako kopia konfliktowa (`nazwa (konflikt, <urządzenie>, <data>).ext`) i trafia na listę odrzuconych zmian; usuwanie z cache najdawniej używanych plików już obecnych na serwerze; linia statusu `fully_synced` i `safe_to_stop`.

**Testy automatyczne:** zmiany B przy wyłączonym API docierają do A po jego powrocie; równoczesny zapis tego samego pliku z A i B: wersja serwera wygrywa, kopia konfliktowa istnieje, żaden bajt nie ginie; magazyn B skasowany w trakcie pracy odbudowuje się; LRU nie usuwa pliku, który nie jest jeszcze na serwerze.

### E5a. Montowanie na Macu

**Cel:** dysk WorkDrive jest widoczny w Finderze.

**Zakres:** montowanie WebDAV (`mount_webdav` lub Finder) z hasłem procesu. Nazwy lokalne, które nie opuszczają komputera: `.DS_Store`, pliki blokady Office `~$*`; obsługa `._*`. Pomiar szybkości kopiowania w MB/s do `perf-baseline.json`.

**Testy automatyczne (bramka C):** smoke montowania na runnerze macOS (1 MB i 100 MB, SHA-256).

### E5b. Montowanie na Windows

**Cel:** dysk WorkDrive jest widoczny w Eksploratorze Windows.

**Zakres:** usługa WebClient, ustawienia rejestru (`FileSizeLimitInBytes` do maks. 4 GB, `BasicAuthLevel` dla HTTP na `127.0.0.1`), mapowanie litery dysku (`net use`), skrypt instalacyjny. Nazwy lokalne: `desktop.ini`, `Thumbs.db`, `~$*`; pliki `._*` ukryte.

**Testy automatyczne (bramka C):** to samo co E5a przez zmapowaną literę na własnym runnerze Windows 11.

**Test ręczny:** (1) Mac i PC na jednym dysku: plik z Maca widoczny na PC po ok. 2 s. (2) Kopiowanie 500 MB w obie strony, SHA-256 zgodne. Zapis w Wordzie i Excelu na obu systemach przeniesiony do checklisty wydania alfa.

**Kamień milowy: Alfa wewnętrzna** (po E5b). Token deweloperski, zespół testuje montowanie na prawdziwych Macach i PC. Kryterium wyjścia: tydzień pracy 3 osób bez utraty danych i bez ręcznej naprawy magazynu.

### E6a. Tożsamość: rejestracja i TOTP (D1, D2)

**Cel:** użytkownik rejestruje się i włącza TOTP zgodnie z decyzjami.

**Zakres:** moduł `auth`, tabele `users`, `recovery_codes`, `audit_events`. Rejestracja admina i link aktywacyjny; włączenie TOTP (QR z URI `otpauth`); 10 jednorazowych kodów odzyskiwania (hashowane); seed TOTP szyfrowany (adapter `Encryptor`); ten sam kod TOTP nie przejdzie dwa razy; logowanie email + TOTP; limit prób.

**Testy automatyczne:** jednostkowe TOTP (okno ±1, powtórka kodu, replay między urządzeniami); brute force kończy się `429`; e2e przez API Mailpit: rejestracja, aktywacja, logowanie.

**Test ręczny:** rejestracja z Google Authenticator na telefonie.

### E6b. Sesje, tokeny i PKCE (D4)

**Zakres:** tabele `sessions`, `refresh_tokens`, `trusted_devices`. Token dostępu JWT 5 min i rotowany refresh token: 7 dni bezczynności, twardo 30 dni, ponowne użycie unieważnia całą rodzinę sesji; kod mailem na nowym urządzeniu i przy akcjach admina; wylogowanie; samodzielny reset TOTP (kod odzyskiwania albo link mailem z odczekaniem 24 h). Endpointy authorization code + PKCE (S256) z przekierowaniem na loopback, dla E11.

**Testy automatyczne:** integracyjne z zegarem (wygaśnięcie po 7 dniach bezczynności, po 30 dniach mimo aktywności, reset po 24 h); ponowne użycie refresh tokena; wyścig dwóch odświeżeń tym samym tokenem; JWT z `alg=none`, wygasły, zły `aud` odrzucone; PKCE ze złym `code_verifier` odrzucone.

### E7. Konta, przestrzenie, zaproszenia i role (D3, D4, D11, D12)

**Cel:** admin zakłada przestrzenie i zaprasza współpracowników z rolą pełną lub tylko do odczytu.

**Zakres:** moduł `accounts`, tabele `accounts`, `spaces` (z polem `status`: na razie `active` lub `blocked`, przełączane ręcznie przez admina systemu lub seed; E12 tylko automatyzuje przejścia), `memberships`, `invitations`. Konto tworzone przy rejestracji; przestrzeń z nazwą unikalną w koncie (`UNIQUE(account_id, normalized_name)`), limit 10; utworzenie przestrzeni tworzy jej dysk. Zaproszenie mailem z rolą per przestrzeń; istniejący użytkownik dostaje dostęp do kolejnego konta tą samą tożsamością; odebranie dostępu; przekazanie własności z potwierdzeniem obu stron. Jedna funkcja `authorize(user, action, space)`. `GET /me/spaces` grupuje przestrzenie po kontach.

**Testy automatyczne:** tabela decyzji `authorize` jako test parametryczny (rola × status × akcja); unikalność nazwy (wielkość liter, polskie znaki); 11. przestrzeń odrzucona; izolacja: admin konta A nie widzi ani nie zmienia konta B (test z OpenAPI z E1b rozszerzony o konta); przekazanie własności w transakcji.

### E8. Dostęp do plików przez konta WorkDrive

**Cel:** token deweloperski znika; pliki otwierają tylko zalogowani użytkownicy z grantem.

**Zakres:** `Authorizer` z E1a korzysta z `authorize()`. Klient przyjmuje token `Bearer` od aplikacji host komendą `setToken` (stdin/stdout); aplikacja host odświeża token, klient nigdy nie dostaje refresh tokena. W trybie deweloperskim komenda `login`. Rola tylko do odczytu: klient od razu odrzuca lokalne zmiany (`403` w WebDAV), zmiany innych dalej docierają. Odebranie dostępu: synchronizacja pauzuje z powodem `auth`, lokalne zmiany czekają; nowe `read-targets` dają `403`. Blokada (D6, `spaces.status = blocked`): współpracownik bez dostępu, admin tylko odczyt i pobieranie.

**Testy automatyczne:** macierz scenariuszy przez dwa procesy z dwoma prawdziwymi użytkownikami; rola tylko do odczytu: każdy zapis WebDAV daje `403`, odczyt działa; odebranie grantu: pauza `auth` po następnym sprawdzeniu świeżości (na `Clock`, bez „60 s” na zegarze ściennym); status `blocked`: współpracownik odcięty, admin czyta; żądanie z tokenem innego konta daje `403`; wygasły token bez `setToken`: pauza `auth`, nie utrata zmian.

## Etapy E9–E14: dostęp, aplikacje, płatności, start

### E9. Infrastruktura AWS dev i CD

**Cel:** stos WorkDrive działa na koncie AWS dev, wdrażany z GitHub Actions.

**Zakres:** IaC (AWS CDK w TypeScript) w eu-central-1: VPC, RDS PostgreSQL 17, bucket S3 danych (SSE-KMS z S3 Bucket Key, blokada dostępu publicznego, lifecycle dla niedokończonych uploadów), KMS, SES (sandbox; od razu wniosek o wyjście z sandboxu), ECS Fargate (API i `worker`), ALB z TLS, logi CloudWatch. Wdrożenie przez OIDC przy pushu do `main`, bez kluczy długoterminowych. Zamówienie certyfikatów podpisu (Apple Developer ID, podpis Windows), bo trwa długo.

**Testy automatyczne:** `cdk diff` w każdym PR; po wdrożeniu smoke: healthcheck, rejestracja testowego użytkownika, upload i download 100 MB przez bibliotekę klienta na prawdziwym S3 z porównaniem SHA-256 (sprawdza też checksum presigned PUT); smoke działa na izolowanym prefiksie i sprząta po sobie.

### E10. Panel web admina

**Cel:** admin obsługuje konto bez linii poleceń.

**Zakres:** rejestracja, logowanie (także jako strona logowania PKCE dla E11), włączenie TOTP, przestrzenie, zaproszenia, role, odbieranie dostępu, kosz z przywracaniem. Strona płatności jako zaślepka do E12. Przeglądarka plików po v1.

**Testy automatyczne:** Playwright na `docker compose`: admin zakłada konto, zaprasza, współpracownik aktywuje przez link z Mailpit i widzi przestrzeń; przywrócenie pliku z kosza; testy komponentów; podstawowy audyt dostępności (axe).

### E11. Aplikacja desktop Electron (Mac i Windows)

**Cel:** współpracownik instaluje aplikację, loguje się i widzi przestrzenie jako dyski.

**Zakres:** logowanie PKCE z przekierowaniem na loopback (strona z E10); tokeny tylko w procesie głównym, `safeStorage`; `contextIsolation`, `sandbox`, bez `nodeIntegration`. Jeden proces klienta na przestrzeń, protokół JSON przez stdin/stdout (`setToken`, hasło WebDAV). Lista przestrzeni z nazwą konta (D3). Automatyczne montowanie z E5, ikona w zasobniku, status synchronizacji, lista odrzuconych zmian i kopii konfliktowych, baner blokady (D6). Instalator Windows ustawia WebClient i rejestr.

**Testy automatyczne:** testy jednostkowe procesu głównego i protokołu; Playwright `_electron` na runnerach macOS i Windows (bramka C); ręczna zmiana `spaces.status` na `blocked` w trakcie synchronizacji pokazuje baner i przełącza dysk w tryb tylko do odczytu; niepodpisane instalatory budowane w CI.

**Kamień milowy: Beta** (po E11). Prawdziwi użytkownicy, bez płatności. Kryterium wyjścia: 2 tygodnie, co najmniej 3 zespoły, zero utraty danych, lista odrzuconych zmian przejrzana.

### E12a. Płatności Stripe: subskrypcja i webhooki (D5, D7, D10)

**Cel:** przestrzeń ma subskrypcję, a stan płatności dociera do WorkDrive niezawodnie.

**Zakres:** Stripe CLI w `docker compose`. Klient Stripe na konto, subskrypcja 25 $ na przestrzeń (waluta i VAT według decyzji przed E12); trial 6 dni tylko dla pierwszej przestrzeni (`trial_used`); kolejne wymagają karty i płatności przed utworzeniem. Webhooki z weryfikacją podpisu, zapisywane idempotentnie po `event.id`, obiekt pobierany ponownie przed zmianą stanu.

**Testy automatyczne:** zły podpis daje `400`; duplikat `event.id` przetworzony raz; zdarzenia poza kolejnością dają poprawny stan; testy z mockiem Stripe w bramce B; nocny job ze Stripe test clocks.

### E12b. Automat stanów przestrzeni (D6)

**Zakres:** automat stanów: `trialing`, `active`, `past_due`, `blocked`, `pending_deletion`, `trash`, `deleted`; ścieżka trialu 6 + 6 dni i ścieżka opłaconej 14 + 14 + 30 dni. Kolumna `next_transition_at` i codzienny sweep; maile ostrzegawcze; skasowanie usuwa dysk przestrzeni (przez kosz i GC z E2b).

**Testy automatyczne:** test każdej pary stan × zdarzenie; pełne ścieżki na przesuwanym zegarze; sweep uruchomiony dwa razy nie robi podwójnych przejść; e2e: po trialu admin ma tylko odczyt, współpracownik jest odcięty, po płatności wszystko wraca.

### E13a. Zużycie: snapshot i ceny (D8, D9)

**Cel:** admin widzi dzienny koszt.

**Zakres:** dzienny snapshot bajtów logicznych przestrzeni z licznika E2b (z koszem); transfer liczony z bajtów chunków w wydanych `read-targets`, w v1 tylko pokazywany, nie fakturowany; tabela cen z AWS Price List API dla eu-central-1 z miesięcznym snapshotem; marża w tabeli z datą obowiązywania (start 50%); dzienny podgląd w panelu.

**Testy automatyczne:** złote testy kosztu dziennego (wejście, kwota co do centa); zmiana marży działa od daty obowiązywania.

### E13b. Rozliczenie (D13)

**Cel:** faktura miesięczna zgadza się z księgą.

**Zakres:** co 7 dni pozycja w Stripe z kluczem `usage-{space}-{isoWeek}`; próg wcześniejszej faktury z konfiguracji.

**Testy automatyczne:** złote testy księgi; dwukrotne uruchomienie tygodnia daje jedną pozycję; test clock: faktura miesięczna to 25 $ i 4 linie zgodne z księgą.

### E14. Faktury KSeF i przygotowanie do startu

**Cel:** produkcja gotowa do pierwszych płacących klientów.

**Zakres:** adapter systemu fakturowego zasilany `invoice.paid` (interfejs i atrapa; dostawca po decyzji księgowego); podpis i notaryzacja aplikacji (Developer ID, podpis Windows); WAF i limity logowania, CloudTrail, GuardDuty; alarmy CloudWatch i dyżur; backup RDS z testem odtworzenia; RODO: usunięcie konta, eksport danych, regulamin, DPA; runbooki; środowisko prod. Automatyczne aktualizacje po v1.

**Testy automatyczne:** `invoice.paid` w sandboxie fakturowni tworzy fakturę; odtworzenie bazy z backupu przechodzi smoke z E9, z pomiarem RPO i RTO; podpisane instalatory przechodzą Gatekeeper i SmartScreen.

**Bramka ludzka:** pentest bez błędów krytycznych (właściciel: człowiek, nie agent).

**Kamień milowy: Płatna wersja** (po E14).

## Kolejność i równoległość

Ścieżka krytyczna to E0a → E0b → E1a → E1b → E2a → E2b → E3a–c → E4a → E4b → E8 → E10 → E11. Wersja do testów z prawdziwymi użytkownikami, bez płatności, to E0–E11.

1. E0a Fundament: start.
2. S1 Spike stosu: równolegle z E0a, przed E0b.
3. E0b Stos lokalny, protokół, testkit: po E0a i S1.
4. S2 Spike Windows WebClient: po S1, równolegle z E1.
5. E1a, E1b Drzewo plików: po E0b.
6. E2a, E2b Bajty, wersje, kosz: po E1b.
7. E3a–E3c Magazyn i WebDAV: po E0b i S2, równolegle z E1–E2.
8. E4a, E4b Synchronizacja: po E2b i E3c.
9. E5a, E5b Montowanie: po E3c, końcowo po E4b. Alfa wewnętrzna.
10. E6a, E6b Tożsamość: po E1a, równolegle ze ścieżką plików.
11. E7 Konta i role: po E6b i E2b.
12. E8 Dostęp przez konta: po E4b i E7.
13. E9 AWS: po E2a, równolegle.
14. E10 Panel web: po E8.
15. E11 Electron: po E5b, E8 i E10. Beta.
16. E12a, E12b Płatności: po E10, po decyzji o walucie i VAT.
17. E13a, E13b Zużycie: po E12b.
18. E14 Start: na końcu. Płatna wersja.

## Decyzje do podjęcia

Każda decyzja ma rekomendację, według której agent pracuje, dopóki nie zapadnie inna. Zamknięta decyzja trafia do `docs/adr/`.

| Decyzja | Rekomendacja | Przed etapem |
| --- | --- | --- |
| Źródło protokołu | `docs/protocol.md`, szkic domykany w E0b i zatwierdzany przez człowieka | E0b |
| Runnery CI | Testy z Dockerem tylko na Linuksie; własne runnery macOS 14+ i Windows 11 dla montowania i Electron | E0a (runnery przed E5) |
| Emulator S3 lokalnie | Garage, SeaweedFS lub LocalStack zamiast zarchiwizowanego MinIO; wymóg: presigned URL i `x-amz-checksum-sha256`; sprawdzane także na AWS dev | S1 |
| Lokalna baza metadanych klienta | `better-sqlite3` (prebuilty na 3 systemy); `node:sqlite` dopiero, gdy będzie stabilny | S1 |
| Dostęp do PostgreSQL i migracje | Kysely lub Drizzle + migracje SQL, expand/contract | S1 |
| Serwer WebDAV | Ocena gotowej biblioteki npm; własna implementacja, jeśli nie przejdzie `litmus`, Findera i MiniRedir | S1 |
| Nazwy niedozwolone na Windows | Odrzucać przy tworzeniu na każdym kliencie | E0a |
| Maks. rozmiar pliku | 4 GiB − 1 B (limit WebClient) | E0a |
| Jedna usługa API czy dwie | Jedna, z modułami | E1a |
| Zasięg deduplikacji chunków | Tylko w obrębie dysku (`fs/{id}/chunks/…`) | E2a |
| Integralność chunków | Podpisany `x-amz-checksum-sha256` + `HeadObject` przy commicie | E2a |
| Kosz i GC | Oznaczenie usunięcia w bazie, mark-and-sweep z karencją, odroczone kasowanie S3 | E2b |
| Bajty do rozliczenia | Logiczne (suma wersji, z koszem), nie fizyczne po deduplikacji | E2b |
| Lokalne uwierzytelnianie WebDAV | Losowe hasło Basic na proces, walidacja `Host` i `Origin` | E3b |
| Szyfrowanie lokalnego cache | FileVault / BitLocker, opisane w dokumentacji | E3a |
| Konflikty zapisu | Serwer wygrywa, lokalna wersja jako kopia konfliktowa | E4b |
| Montowanie | WebDAV na obu systemach w v1; File Provider i Cloud Files API po v1 | S2 |
| Minimalne wersje systemów | macOS 14+, Windows 11 (Windows 10 bez wsparcia od 10.2025) | S2 |
| Odświeżanie tokenów klienta | Aplikacja host odświeża, klient dostaje token przez `setToken` | E8 |
| Narzędzie IaC | AWS CDK w TypeScript | E9 |
| Waluta, VAT, Stripe Tax | USD czy PLN do ustalenia z księgowym | E12a |
| Fakturowanie transferu | W v1 tylko podgląd, bez fakturowania | E13a |
| Pomiar transferu | Na start z `read-targets`, logi S3 po v1 | E13a |
| Próg wcześniejszej faktury | 20 $ (propozycja z raportu) | E13b |
| RODO: usunięcie konta, eksport | Endpointy i procedura w E14 | E14 |
| OSS, KSeF i dostawca faktur | Z księgowym | E14 |

## Pytania otwarte

1. **Plan B dla Windows.** Jeśli S2 wypadnie źle (wydajność albo Office), czy v1 startuje tylko na Macu, czy czekamy na Cloud Files API?
2. **Runnery.** Kto stawia i utrzymuje własne runnery macOS i Windows 11 dla bramki C i jaki jest na nie budżet?

## Szablon zlecenia etapu dla agenta

Ten tekst wkleja się agentowi na start każdej części etapu, podmieniając numer i nazwę.

```markdown
Realizujesz etap E<n> „<nazwa>” z planu „WorkDrive: etapowy plan implementacji (v2)”.

1. Przeczytaj AGENTS.md, docs/protocol.md, docs/decisions.md i sekcję etapu E<n> w planie.
2. Specyfikacją zachowania jest docs/protocol.md. Przed dodaniem zależności użyj skilla ecc:search-first.
3. Utwórz gałąź etap/E<n>-<nazwa> z aktualnego main.
4. Skillem ecc:prp-plan przygotuj .ideas/NNN.ideas.md: cel, zakres, testy, ryzyka, otwarte pytania. Jeśli zakres przekracza ok. 1500 linii netto, zatrzymaj się i zaproponuj podział.
5. Implementuj według ecc:tdd-workflow: najpierw testy z sekcji „Testy automatyczne”, potem kod. Pisz minimalny kod (ponytail). Skille z tabeli „Per etap” dla E<n> stosuj w swoim obszarze. Rzeczy spoza zakresu zapisz w .ideas.
6. Nie wyłączaj, nie pomijaj, nie osłabiaj i nie usuwaj żadnego testu. Każdą zmianę w istniejących testach opisz w sekcji PR „zmiany w testach”.
7. Uruchom ecc:verification-loop i ecc:quality-gate, potem bramki A i B (oraz C, jeśli dotyczy). Czerwone CI: agent ecc:build-error-resolver.
8. Przegląd: /code-review, agent ecc:typescript-reviewer, agent ecc:pr-test-analyzer, agent ecc:silent-failure-hunter; dla etapów z bezpieczeństwem także /security-review i agent ecc:security-reviewer; dla bazy agent ecc:database-reviewer. Napraw uwagi wysokiej wagi.
9. Każdą zamkniętą decyzję zapisz jako ADR (ecc:architecture-decision-records). Uzupełnij CHANGELOG.md i AGENTS.md.
10. Otwórz PR (ecc:pr) z: opisem zmian, wynikami bramek (liczby testów), zmianami w testach i protokole, instrukcją testu ręcznego do 10 minut (kroki + oczekiwany wynik), listą rzeczy niezrobionych.
11. Jeśli decyzja z tabeli „Decyzje do podjęcia” nie zapadła, pracuj według rekomendacji i zaznacz to w PR.
```

## Źródła

- Raport „Konta i płatności WorkDrive na AWS” i „Rejestr decyzji WorkDrive” (D1–D13) w plikach projektu; do przeniesienia do `docs/decisions.md` w E0b.
- Przegląd dev-team (PM, Architekt, Developer, QA), 14.12.2026.
- [Microsoft: limit 50 000 000 bajtów w kliencie WebDAV](https://support.microsoft.com/en-au/topic/folder-copy-error-message-when-downloading-a-file-that-is-larger-than-50000000-bytes-from-a-web-folder-815e2949-0f56-ec25-db7d-b6d860a31f77)
- [Microsoft: ustawienia rejestru WebDAV Redirector](https://learn.microsoft.com/ja-jp/archive/blogs/robert_mcmurray/webdav-redirector-registry-settings)
- [Microsoft: Configure alternative SMB ports](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-ports) (uzasadnienie rezygnacji z własnego SMB)
