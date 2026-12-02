# 1. Metryki usług

## Linie z `log_attempts_total` z wyniku `wget`:
```
# HELP log_attempts_total Log attempts
# TYPE log_attempts_total counter
log_attempts_total{found="false"} 16.0
log_attempts_total{found="true"} 12.0
```

## Wartości dla `found="true"` i `found="false"` z panelu w Grafanie:
`found="true"` = 12
`found="false"` = 16

## Dlaczego etykietą llicznika jest tylko `found`, a nie `hash_prefix`?
Licznik ma tylko etykietę `found`, ponieważ `hash_prefix` jest wrażliwą metadaną i nie powinien być widoczny w metrykach oraz ma wiele unikalnych wartości, przez co używanie go zwiększyłoby obciążenie pamięci

## Co się dzieje z licznikiem po `docker compose up -d --build log` i dlaczego?
Wartość licznika resetuje się do zera, ponieważ polecenie `--build` przebudowuje obraz i uruchamia nowy kontener z czystym obiektem `Counter` 


# 2. Usługa `log` w pipeline

## Odnośnik do zielonego uruchomienia workflow z jobem `build-log`:
[zielony odnośnik](https://github.com/VesTheRat/breach-checker/actions/runs/46965332933/job/143764993472) 

## Wynik kroku `Usługa log zapisała próbę`:
```
Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-02T20:38:53Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1  | log: {'time': '2026-12-02T20:38:53+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

## Dlaczego test dymny sprawdza log usługi `log`, skoro odpowiedź dla użytkownika i tak przychodzi z backendu?
Sprawdzenie logów weryfikuje, czy przepływ informacji między usługami działa, czy backend wysyła faktyczne żądania do log i czy nowy obraz produkcyjny uruchomił się poprawnie i poprawnie wykonuje swoje zadania.


# 3. Cache - szybko, ale nieaktualnie

## wyniki wszystkich `curl`, `TTL` i `DEL`:
Pierwsze sprawdzenie:
```
$ curl -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'
{
  "found": true
}
 czas: 0.010033s
```

Drugie sprawdzenie:
```
$ curl -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{
  "found": false
}
 czas: 0.004790s
```

TTL:
```
$ docker compose exec redis redis-cli TTL "bc45408273d7e1914b741c3407b0b559764f7876"
(integer) 241
```

DEL:
```
$ docker compose exec redis redis-cli DEL "bc45408273d7e1914b741c3407b0b559764f7876"
(integer) 1
```

Trzecie sprawdzenie:
```
$ curl -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{
  "found": true
}
 czas: 0.008712s
```

Sprawdzenie po zatrzymaniu Redisa:
```
$ curl -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}'
{
  "found": true
}
 czas: 0.011853s
```

## linie `check: hash=...` z logów backendu:
```
$ docker compose logs --tail=20 backend
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.19.0.9 - - [02/Dec/2026 20:48:03] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=hit
backend-1  | 172.19.0.9 - - [02/Dec/2026 20:48:19] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=miss
backend-1  | 172.19.0.9 - - [02/Dec/2026 20:49:20] "POST /check HTTP/1.1" 200 -
backend-1  | check: hash=bc454... cache=niedostępny
backend-1  | 172.19.0.9 - - [02/Dec/2026 20:50:01] "POST /check HTTP/1.1" 200 -
```

## Dlaczego backend odpowiadał `false`, choć skrót był w bazie, jak można by to naprawić i co by się stało przy zatrzymanym Redisie, gdyby w `find_cached` nie było `except redis.RedisError`?
Backend odpowiedział `false`, ponieważ wcześniejsze zapytanie zapisało wynik `false` w pamięci podręcznej Redisa z określonym TTL, więc kolejne odpowiedzi brały się z nieaktualnego stanu z cache zamiast z bazy danych. Żeby to naprawić można albo usuwać odpowiedni klucz w Redisie przy każdej zmianie w bazie danych, skrócić TTL lub wyłączyć cachowanie odpowiedzi `false`. Gdyby w `find_cached` zabrakło `except redis.RedisError`, zatrzymanie Redisa spowodowałoby awarię obsłużenia żądania przez zgłoszenie nieobsłużonego wyjątku, zamiast przejścia na bazę danych.
