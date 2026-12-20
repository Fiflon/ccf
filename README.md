# Cassandra pod Podmanem

Plik `compose.yaml` uruchamia lokalny klaster trzech węzłów Cassandry w jednym datacenter. Każdy węzeł ma osobny, trwały wolumen danych. Konfiguracja służy do eksperymentów, nie do produkcji.

## Uruchomienie

Wymagany jest Podman oraz dostawca Compose, np. `podman-compose`. W katalogu projektu:

```bash
podman compose up -d
podman compose ps
podman compose exec cassandra-1 nodetool status
```

Węzły uruchamiają się kolejno, po osiągnięciu gotowości przez poprzednika. Pierwsze uruchomienie, w tym pobranie obrazu, może potrwać kilka minut. W `nodetool status` oczekiwane są trzy węzły w stanie `UN`.

Logi i powłoka CQL:

```bash
podman compose logs -f cassandra-1
podman compose exec cassandra-1 cqlsh
```

Po zakończeniu pracy zatrzymaj kontenery bez usuwania danych:

```bash
podman compose down
```

Wolumeny pozostają po `down`. Polecenie `podman compose down -v` usuwa również dane klastra i należy go użyć tylko wtedy, gdy ich usunięcie jest zamierzone.

## Konfiguracja

Zmienne można ustawić w środowisku przed `podman compose up -d` lub w lokalnym pliku `.env`:

| Zmienna | Domyślna wartość | Znaczenie |
| --- | --- | --- |
| `CASSANDRA_CLUSTER_NAME` | `BidLab` | Nazwa wspólna dla wszystkich węzłów |
| `CASSANDRA_DC` | `datacenter1` | Nazwa wspólnego datacenter |
| `CASSANDRA_CQL_PORT` | `9042` | Port CQL pierwszego węzła na hoście |
| `CASSANDRA_MAX_HEAP_SIZE` | `768M` | Maksymalny i początkowy rozmiar sterty JVM każdego węzła |
| `CASSANDRA_MAX_DIRECT_MEMORY_SIZE` | `512M` | Limit bezpośredniej pamięci JVM każdego węzła |

Przykład zmiany portu dla nowo tworzonych kontenerów:

```bash
CASSANDRA_CQL_PORT=9142 podman compose up -d
```

Limity pamięci JVM nie są całkowitymi limitami pamięci kontenerów. Trzy węzły wymagają dodatkowej pamięci poza stertą i pamięcią bezpośrednią. Ustawienia są przeznaczone do niewielkich testów, nie benchmarków ani produkcji. Nie zmieniaj nazwy klastra ani datacenter istniejącego klastra bez zaplanowania migracji danych.

Obraz `cassandra:latest` jest aktualizowany i może wskazywać różne wersje w kolejnych uruchomieniach. Przed eksperymentami zapisz wersję i identyfikator obrazu. Dla powtarzalnych wyników docelowo przypnij konkretną wersję lub digest, po sprawdzeniu zgodności z istniejącymi danymi.

## Keyspace do eksperymentów

Po uruchomieniu wszystkich trzech węzłów utwórz keyspace z replikacją w każdym z nich:

```bash
podman compose exec cassandra-1 cqlsh -e "CREATE KEYSPACE IF NOT EXISTS bidlab WITH replication = {'class': 'NetworkTopologyStrategy', 'datacenter1': 3};"
```

Jeśli zmieniono `CASSANDRA_DC`, zastąp `datacenter1` jego rzeczywistą wartością. `IF NOT EXISTS` nie zmieni konfiguracji replikacji istniejącego keyspace.

W `cqlsh` można ustawić poziom spójności dla kolejnych operacji za pomocą `CONSISTENCY ONE;` albo `CONSISTENCY QUORUM;`. Dla `RF = 3` kworum wymaga dwóch replik. Samo ustawienie kworum nie chroni całej sekwencji odczytu, sprawdzenia i zapisu przed współbieżnymi zmianami.

## Sieć i bezpieczeństwo

Port `9042` pierwszego węzła jest domyślnie dostępny tylko na `127.0.0.1` hosta. Pozostałe porty nie są publikowane. Kontenery podłączone do sieci Compose mogą korzystać z nazw `cassandra-1`, `cassandra-2` i `cassandra-3` na porcie `9042`. Klient uruchomiony na hoście może użyć `cqlsh` przez opublikowany port, ale sterownik wykrywający wszystkie węzły może potrzebować aplikacji w sieci Compose lub konfiguracji tłumaczenia adresów, ponieważ węzły ogłaszają adresy kontenerów.

Konfiguracja nie włącza uwierzytelniania ani TLS. Nie wystawiaj jej do niezaufanej sieci. Wszystkie trzy węzły działają na jednej maszynie, więc nie chronią przed jej awarią.
