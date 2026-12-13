# WorkDrive: protokół (szkic do zatwierdzenia)

Dec 14, 2026 · @Andzrej · status: **SZKIC**, wymaga zatwierdzenia przez człowieka w E0b

Ten dokument jest wiążącą specyfikacją dla agentów implementujących WorkDrive (plan v2). Powstał na podstawie planu. Miejsca, które są założeniem tego szkicu, a nie wynikają wprost z planu, oznaczono **[założenie]**. Każde z nich trzeba potwierdzić albo zmienić przy zatwierdzaniu. Pytania bez rozstrzygnięcia są na końcu.

Zmiana tego dokumentu po zatwierdzeniu to osobny commit w PR, w sekcji „zmiany protokołu”.

## 1. Pojęcia

| Pojęcie | Znaczenie |
| --- | --- |
| Dysk (`filesystem`) | Jedno drzewo plików. Jedna przestrzeń ma jeden dysk. Identyfikator `fs_id` (UUID). |
| Węzeł (`node`) | Plik albo folder. Identyfikator `node_id` (UUID), stały przy zmianie nazwy i przeniesieniu. Korzeń dysku ma własny `node_id`. |
| Wersja (`version`) | Niezmienna zawartość pliku: lista chunków. Identyfikator `version_id` (UUID). Plik wskazuje jedną wersję bieżącą. |
| Chunk | Kawałek zawartości: 8 MiB (ostatni krótszy), nazwany SHA-256 (hex, małe litery). |
| `tick` | Licznik zapisów dysku. Każda zmiana w dysku dostaje kolejny `tick`; węzeł pamięta `tick` swojej ostatniej zmiany. |
| `children_rev` | Rewizja listy dzieci folderu. Rośnie, gdy zmienia się zbiór bezpośrednich dzieci albo ich metadane (nazwa, typ, rozmiar, wersja bieżąca). |
| Kosz | Węzły i wersje oznaczone jako usunięte (`deleted_at`), możliwe do przywrócenia przez 30 dni (D11). |

## 2. Kontrakt limitów i nazw (`packages/contract`)

Jeden `contract.json` czytają klient i serwer. Serwer jest ostatecznym sędzią; klient sprawdza wcześniej, żeby odrzucić zmianę lokalnie.

| Limit | Wartość | Błąd |
| --- | --- | --- |
| Rozmiar chunku | 8 MiB (8 388 608 B) | — |
| Maks. rozmiar pliku | 4 GiB − 1 B (limit WebClient) | `413 EFBIG` |
| Długość nazwy | 127 znaków po normalizacji NFC **[założenie: znaki = punkty kodowe Unicode]** | `400 EINVALNAME` |
| Głębokość | 10 poziomów pod korzeniem | `412 ELIMIT` |
| Elementy w folderze | 4096 | `412 ELIMIT` |

**Reguły nazw** (odrzucane przy tworzeniu i zmianie nazwy, na każdym kliencie):

- puste, `.` i `..`;
- znaki `<>:"/\|?*` oraz znaki sterujące U+0000–U+001F;
- kropka lub spacja na końcu;
- nazwy zarezerwowane Windows, bez względu na wielkość liter i rozszerzenie: `CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9` (np. `con.txt` też odrzucone).

**Porównywanie nazw:** `normalized_name = casefold(NFC(name))`. Dwie nazwy kolidują, jeśli mają ten sam `normalized_name` w tym samym folderze. Zapisywana i zwracana jest nazwa w NFC z oryginalną wielkością liter.

## 3. Uwierzytelnianie API

- Nagłówek `Authorization: Bearer <token>`.
- Do E8: token deweloperski z konfiguracji, za interfejsem `Authorizer` (dostęp do wszystkich dysków w środowisku deweloperskim).
- Od E8: JWT dostępu z E6b (5 min). `Authorizer` wywołuje `authorize(user, action, space)`; akcje: `read`, `write`, `admin`.
- Dysk spoza uprawnień daje `404 ENOENT` (nie ujawnia istnienia) **[założenie]**; brak uprawnienia do akcji na widocznym dysku daje `403 EACCES`.

## 4. Format błędów

Każdy błąd ma ciało JSON:

```json
{ "code": "ESTALE", "message": "node tick mismatch", "details": { "current_tick": 1842 } }
```

| HTTP | `code` | Kiedy |
| --- | --- | --- |
| 400 | `EINVALNAME` | nazwa łamie reguły z sekcji 2 |
| 400 | `EINVAL` | niepoprawne ciało żądania, przeniesienie folderu do własnego potomka |
| 401 | `EAUTH` | brak lub nieważny token |
| 403 | `EACCES` | brak uprawnienia do akcji (np. rola tylko do odczytu, przestrzeń `blocked`) |
| 404 | `ENOENT` | węzeł, wersja, upload lub dysk nie istnieje albo jest niewidoczny |
| 409 | `EEXIST` | kolizja nazwy w folderze docelowym |
| 409 | `ESTALE` | `expected_tick` nie zgadza się z bieżącym `tick` węzła |
| 409 | `ENOTEMPTY` | `remove` folderu, który ma dzieci |
| 409 | `ENOTDIR` / `EISDIR` | operacja na węźle złego typu |
| 409 | `EMISSINGCHUNK` | commit, a chunku brak w S3 lub ma zły rozmiar/checksum |
| 412 | `ELIMIT` | przekroczona głębokość albo liczba elementów w folderze |
| 413 | `EFBIG` | plik większy niż limit |
| 429 | `ERATE` | limit żądań |

## 5. Model danych (PostgreSQL)

Każda tabela plików ma `fs_id`, a każde zapytanie filtruje po `fs_id`.

```text
filesystems(fs_id PK, root_node_id, tick bigint, bytes_logical bigint, created_at)
nodes(fs_id, node_id PK, parent_id, name, normalized_name, type file|dir,
      tick, children_rev, current_version_id, size, mtime, deleted_at, purge_at)
  UNIQUE(fs_id, parent_id, normalized_name) WHERE deleted_at IS NULL
versions(fs_id, version_id PK, node_id, size, created_at, created_by,
         deleted_at, purge_at)
version_chunks(fs_id, version_id, seq, sha256, size)  PK(version_id, seq)
chunks(fs_id, sha256, size, unreferenced_since, held_until)  PK(fs_id, sha256)
uploads(fs_id, upload_id PK, parent_id, name, node_id, expected_tick,
        size, mtime, expires_at, committed_version_id)
```

**Zapis:** każda operacja zmieniająca drzewo to jedna transakcja, która:

1. pobiera `UPDATE filesystems SET tick = tick + 1 … RETURNING tick` (serializuje zapisy w obrębie dysku) **[założenie; skrót: gorący wiersz na dysk, do zmiany, gdy benchmark pokaże kolejkę]**;
2. sprawdza `expected_tick`, nazwy i limity;
3. ustawia nowy `tick` na zmienionych węzłach i zwiększa `children_rev` każdego folderu, którego lista dzieci się zmieniła (przy `move` oba foldery).

Równoczesne utworzenie tej samej nazwy rozstrzyga unikalny indeks: jeden zapis wygrywa, drugi dostaje `409 EEXIST`.

## 6. Klucze S3

| Obiekt | Klucz |
| --- | --- |
| Chunk | `fs/{fs_id}/chunks/{sha256}` |
| Manifest wersji | `fs/{fs_id}/versions/{version_id}/index.json` |

Deduplikacja chunków działa tylko w obrębie dysku. Bucket ma SSE-KMS z S3 Bucket Key i regułę lifecycle kasującą niedokończone uploady wieloczęściowe.

`index.json` (zapisywany przez serwer przy commicie, kopia stanu z bazy na potrzeby odtworzenia):

```json
{ "version_id": "…", "node_id": "…", "size": 16777300, "chunk_size": 8388608,
  "chunks": [ { "sha256": "…", "size": 8388608 }, { "sha256": "…", "size": 8388608 }, { "sha256": "…", "size": 84 } ] }
```

## 7. API plików

Prefiks: `/v1/fs/{fs_id}`. Adres nazywa obiekt: operacja na dziecku to `…/dirs/{dir_id}/children/{name}/<akcja>`, gdzie `name` jest zakodowane w URL (procent-kodowanie UTF-8 w NFC). Odpowiedzi z węzłem zwracają obiekt:

```json
{ "node_id": "…", "parent_id": "…", "name": "Raport.pdf", "type": "file",
  "tick": 1842, "children_rev": null, "size": 120334, "mtime": "2026-12-14T10:00:00Z",
  "version_id": "…" }
```

### 7.1 Dysk

| Metoda i ścieżka | Opis |
| --- | --- |
| `POST /v1/fs` | Utworzenie dysku (do E7 tylko z tokenem deweloperskim; od E7 robi to utworzenie przestrzeni). Zwraca `fs_id`, `root_node_id`. |
| `GET /v1/fs/{fs_id}/stats` | `{ tick, bytes_logical, nodes, files, dirs }`. `bytes_logical` obejmuje kosz. |

### 7.2 Drzewo

| Metoda i ścieżka | Ciało | Wynik |
| --- | --- | --- |
| `GET …/dirs/{dir_id}/children?cursor=&limit=` | — | `{ children_rev, items: [węzeł], next_cursor }`; `limit` domyślnie 500, maks. 1000 **[założenie]**; kolejność po `normalized_name` |
| `GET …/dirs/{dir_id}/children` z `If-None-Match: "<children_rev>"` | — | `304`, jeśli lista się nie zmieniła; w przeciwnym razie pierwsza strona |
| `GET …/dirs/{dir_id}/children/{name}` | — | jeden węzeł (świeżość jednego dziecka, np. przed otwarciem pliku) |
| `POST …/dirs/{dir_id}/children/{name}/mkdir` | `{}` | `201` + węzeł |
| `POST …/dirs/{dir_id}/children/{name}/move` | `{ expected_tick, target_dir_id, target_name, replace: false }` | węzeł po przeniesieniu |
| `POST …/dirs/{dir_id}/children/{name}/remove` | `{ expected_tick }` | `204`; węzeł trafia do kosza |

Zasady:

- `move` w obrębie folderu to zmiana nazwy. Przeniesienie folderu do własnego potomka daje `400 EINVAL`. `replace: true` przenosi istniejący cel do kosza w tej samej transakcji (potrzebne dla zapisu Office: plik tymczasowy + MOVE na oryginał).
- `remove` nie jest rekurencyjne: folder z dziećmi daje `409 ENOTEMPTY`. Klient usuwa drzewo od liści w górę.
- `mkdir` istniejącej nazwy daje `409 EEXIST`, także dla innej wielkości liter i innej normalizacji.

### 7.3 Upload pliku (plan, potem commit)

Bajty nie przechodzą przez serwer. Klient dzieli plik na chunki, liczy SHA-256 każdego i prosi o plan.

**1. Plan:** `POST …/dirs/{dir_id}/children/{name}/upload-plan`

```json
{ "expected_tick": 1840, "size": 16777300, "mtime": "2026-12-14T10:00:00Z",
  "chunks": [ { "sha256": "…", "size": 8388608 }, … ] }
```

`expected_tick` to `tick` nadpisywanego pliku albo `null` dla nowego pliku. Serwer sprawdza nazwę, limity i `expected_tick`, zapisuje upload i odpowiada:

```json
{ "upload_id": "…", "expires_at": "…",
  "missing": [ { "sha256": "…", "url": "https://…", "method": "PUT",
                 "headers": { "x-amz-checksum-sha256": "<base64>", "content-length": "8388608" } } ] }
```

- `missing` zawiera tylko chunki, których ten dysk jeszcze nie ma. Chunk już zapisany nie dostaje URL.
- Presigned PUT podpisuje `x-amz-checksum-sha256` i `Content-Length`, więc S3 odrzuci bajty, które nie pasują do zadeklarowanego hasha.
- Wszystkie chunki z planu, także już obecne, dostają `held_until = expires_at`, żeby GC ich nie skasował w trakcie uploadu (sekcja 9).
- Ważność URL i uploadu: 15 min **[założenie]**.

**2. Wysyłka:** klient wysyła brakujące chunki prosto do S3 (maks. 8 równolegle). Po wygaśnięciu URL: `POST …/uploads/{upload_id}/refresh` zwraca nowe `missing` (już wysłane chunki znikają z listy).

**3. Commit:** `POST …/uploads/{upload_id}/commit`

- Serwer sprawdza każdy chunk z planu przez `HeadObject` (obecność, rozmiar, checksum). Brak albo niezgodność daje `409 EMISSINGCHUNK` z listą hashy.
- Ponownie sprawdza `expected_tick`: jeśli plik zmienił się w międzyczasie, `409 ESTALE` (konflikt rozstrzyga klient, sekcja 10).
- W jednej transakcji: tworzy wersję i `version_chunks`, ustawia ją jako bieżącą, poprzednią wersję oznacza jako usuniętą (`deleted_at`, trafia do listy wersji i kosza), dopisuje chunki, aktualizuje `bytes_logical`, `tick` i `children_rev`. Potem zapisuje `index.json`.
- Commit jest idempotentny po `upload_id`: powtórzony zwraca ten sam wynik, a nie drugą wersję.

### 7.4 Odczyt pliku

`GET …/nodes/{node_id}/read-targets?version_id=`

```json
{ "version_id": "…", "size": 16777300, "expires_at": "…",
  "chunks": [ { "sha256": "…", "offset": 0, "size": 8388608, "url": "https://…" }, … ] }
```

Presigned GET ważne 15 min. Klient weryfikuje SHA-256 każdego pobranego chunku. Bez `version_id` zwraca wersję bieżącą. Od E13a serwer liczy wydane bajty jako transfer (tylko podgląd w v1).

### 7.5 Wersje i kosz

| Metoda i ścieżka | Opis |
| --- | --- |
| `GET …/nodes/{node_id}/versions` | wersje pliku (bieżąca i usunięte, niewyczyszczone), od najnowszej |
| `GET …/trash?cursor=` | węzły w koszu: `node_id`, dawna ścieżka, `deleted_at`, `purge_at` |
| `POST …/trash/{node_id}/restore` | przywraca węzeł (i jego poddrzewo) w dawne miejsce |
| `POST …/nodes/{node_id}/versions/{version_id}/restore` | ustawia starą wersję jako bieżącą (bieżąca trafia do wersji usuniętych) |

- Przywrócenie przy kolizji nazwy dodaje sufiks: `Raport (1).pdf`, `Raport (2).pdf` **[założenie co do formatu]**.
- Jeśli dawny folder nadrzędny też jest w koszu, przywracany jest razem z nim **[założenie]**.
- `purge_at = deleted_at + 30 dni`. Po tym terminie worker usuwa węzeł lub wersję z bazy na stałe.

## 8. Świeżość (klient)

- Folder jest świeży przez **2 s** od ostatniego potwierdzenia `children_rev`. W tym czasie klient odpowiada z lokalnego magazynu bez sieci.
- Po 2 s klient wysyła listowanie z `If-None-Match`. Budżet: **250 ms**. Jeśli odpowiedź nie zdąży, klient odpowiada z lokalnego stanu i kończy sprawdzenie w tle.
- Klient listuje tylko foldery, które ktoś otwiera (leniwie).
- Oba czasy biorą zegar z `Clock`; testy przesuwają zegar.

## 9. Kosz i GC chunków (worker)

Mark-and-sweep z karencją, bez polegania na samych licznikach referencji:

1. **Czyszczenie:** węzły i wersje z `purge_at < now` są usuwane z bazy (z `version_chunks`).
2. **Mark:** chunk dysku, do którego nie odwołuje się żadna wersja, dostaje `unreferenced_since = now` (jeśli było `NULL`). Chunk, do którego znów jest odwołanie, wraca do `NULL`.
3. **Sweep:** chunk z `unreferenced_since < now − 24 h` **[założenie: karencja 24 h]** i `held_until` w przeszłości (lub `NULL`) jest kasowany z S3, potem z bazy.

Gwarancje:

- Plan uploadu ustawia `held_until`, a commit zeruje `unreferenced_since` w transakcji, więc chunk pominięty w planie jako „już jest” nie zniknie przed commitem.
- Chunk współdzielony przez dwie wersje przeżywa usunięcie jednej z nich.
- `bytes_logical` = suma rozmiarów wszystkich niewyczyszczonych wersji (z koszem). To podstawa rozliczenia (bajty logiczne, nie fizyczne po deduplikacji).

## 10. Synchronizacja (klient)

**Kolejka zmian lokalnych:**

- Zmiany z WebDAV trafiają najpierw do lokalnego magazynu (trwale), potem do kolejki.
- Zmiany tego samego pliku scalają się w oknie **2 s**. „Bezpieczny zapis” (zapis do pliku tymczasowego i zamiana nazwy na oryginał, w tym sekwencja Office) wysyła się jako jeden upload zawartości końcowej do oryginalnego węzła.
- Równoległość: **4** operacje na drzewie i **8** uploadów chunków.
- Błędy sieci i `5xx`: ponawianie z wykładniczym backoffem. Wygasły URL: `refresh`.

**Konflikty (serwer wygrywa, bez utraty danych):**

| Sytuacja | Zachowanie klienta |
| --- | --- |
| Zapis pliku dostaje `ESTALE` | Pobiera wersję z serwera jako bieżącą; lokalną zawartość wysyła jako nowy plik `Nazwa (konflikt, <urządzenie>, <RRRR-MM-DD HHmm>).ext` w tym samym folderze; wpis na liście odrzuconych zmian |
| `move` / `remove` / `mkdir` dostaje `ESTALE`, `EEXIST`, `ENOENT` | Operacja lokalna jest porzucana, stan z serwera wygrywa; wpis na liście odrzuconych zmian (zawartość plików jest na serwerze, więc nic nie ginie) |
| `403 EACCES` (tylko odczyt, `blocked`) | Zapis odrzucony już w WebDAV (`403`), nie trafia do kolejki |
| `401 EAUTH` / brak ważnego tokena | Synchronizacja pauzuje z powodem `auth`; lokalne zmiany czekają w kolejce |

**Cache:** limit rozmiaru magazynu, usuwanie najdawniej używanych chunków. Usunąć wolno tylko chunk, który jest już na serwerze (należy do zatwierdzonej wersji).

**Offline:** klient startuje bez sieci z lokalnego magazynu, zbiera zmiany w kolejce i wysyła je po powrocie API.

**Status:**

| Pole | Znaczenie |
| --- | --- |
| `fully_synced` | kolejka pusta, brak plików niezatwierdzonych na serwerze |
| `safe_to_stop` | każda zmiana przyjęta przez WebDAV jest trwale zapisana w lokalnym magazynie; proces można zatrzymać bez utraty danych (wznowi kolejkę po starcie) |
| `paused` | `null` albo powód: `auth`, `offline`, `blocked` |
| `rejected_count` | liczba wpisów na liście odrzuconych zmian |

## 11. Lokalny magazyn (klient)

- Metadane w lokalnej bazie (decyzja S1), chunki w płaskim katalogu `chunks/<pierwsze 2 znaki>/<sha256>`, niezależnym od głębokości drzewa.
- Zapis: plik tymczasowy, `fsync`, zamiana nazwy; na Windows ponowienia przy `EBUSY`/`EPERM`.
- Odczyt weryfikuje SHA-256; uszkodzony chunk jest usuwany i pobierany ponownie.
- Plik blokady chroni przed drugim procesem na tym samym magazynie.
- Utrata magazynu (katalog usunięty w trakcie pracy) prowadzi do odbudowy z serwera; niezsynchronizowane zmiany, których nie da się odtworzyć, trafiają na listę odrzuconych.

## 12. Lokalny serwer WebDAV (klient)

- Nasłuch tylko na `127.0.0.1`, port przydzielony dynamicznie.
- Basic auth: użytkownik `workdrive`, hasło losowe na proces (od aplikacji host, sekcja 13). Brak lub złe hasło daje `401`.
- Nagłówek `Host` musi być `127.0.0.1:<port>` lub `localhost:<port>`; żądanie z nagłówkiem `Origin` jest odrzucane (`403`). Chroni przed DNS rebinding i stronami w przeglądarce.
- Metody: `OPTIONS`, `PROPFIND` (`Depth: 0` i `1`; `infinity` daje `403`), `GET` z `Range`, `PUT` (strumieniowo), `MKCOL`, `MOVE`, `COPY`, `DELETE`, `LOCK`, `UNLOCK` (klasa 2).
- Ścieżki z URL są normalizowane do NFC przed jakimkolwiek porównaniem.
- `LOCK` jest lokalny dla procesu **[założenie: v1 nie propaguje blokad między komputerami]**.

**Nazwy tylko lokalne** (nie trafiają do kolejki ani na serwer): `.DS_Store`, `desktop.ini`, `Thumbs.db`, pliki blokady Office `~$*`. Pliki `._*` z Maca są synchronizowane, ale ukrywane w listingu na Windows **[założenie co do synchronizacji `._*`]**.

## 13. Protokół aplikacja host ↔ proces klienta

Aplikacja host (Electron, w trybie deweloperskim CLI) uruchamia jeden proces klienta na przestrzeń. Komunikacja: JSON, jeden obiekt na linię, przez stdin/stdout. Logi idą na stderr.

```json
→ { "id": 1, "cmd": "start", "params": { "api_url": "…", "fs_id": "…", "store_dir": "…",
     "webdav_password": "…", "cache_limit_bytes": 21474836480 } }
← { "id": 1, "ok": true, "result": { "webdav_port": 49231 } }
→ { "id": 2, "cmd": "setToken", "params": { "access_token": "…", "expires_at": "…" } }
← { "id": 2, "ok": true }
← { "event": "status", "data": { "fully_synced": false, "safe_to_stop": true, "paused": null, "rejected_count": 0 } }
← { "event": "auth_required", "data": { "reason": "expired" } }
```

| Komenda | Opis |
| --- | --- |
| `start` | otwiera magazyn, uruchamia WebDAV, zwraca port |
| `setToken` | nowy token dostępu; host wysyła go przed wygaśnięciem i po `auth_required` |
| `status` | bieżący status (sekcja 10) |
| `rejected.list` | lista odrzuconych zmian i kopii konfliktowych |
| `stop` | kończy pracę po osiągnięciu `safe_to_stop`; `{ "force": true }` kończy od razu |

Zdarzenia: `status` (przy każdej zmianie), `auth_required`, `rejected` (nowy wpis). Błąd komendy: `{ "id": n, "ok": false, "error": { "code": "…", "message": "…" } }`.

Klient nigdy nie dostaje refresh tokena; odświeża go host. W trybie deweloperskim komenda `login` (E8) pozwala zalogować się bez hosta.

## 14. Pytania otwarte

1. Czy `tick` ma być globalny na dysk (jak w tym szkicu), czy na węzeł? Globalny upraszcza „co się zmieniło od X”, ale serializuje zapisy w dysku.
2. Format nazwy kopii konfliktowej i sufiksu przy przywracaniu z kosza.
3. Czy `LOCK` ma być widoczny dla innych komputerów (blokada pliku Office w zespole), czy w v1 wystarczy lokalny?
4. Czy pliki `._*` z Maca synchronizować (zgodność z Finderem), czy traktować jako lokalne?
5. Karencja GC (24 h) i ważność uploadu (15 min): potwierdzić albo zmienić.
6. Czy potrzebny jest endpoint „zmiany od `tick` X” do szybkiego wznowienia po offline, czy wystarczy leniwe listowanie z `If-None-Match`?
