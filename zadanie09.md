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

## Wynik kroku `Usługa log zapisała próbę`:

## Dlaczego test dymny sprawdza log usługi `log`, skoro odpowiedź dla użytkownika i tak przychodzi z backendu?

