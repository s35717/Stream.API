# Stream API Tasks

Projekt zawiera zadania praktyczne z użyciem **Java Stream API** na przykładzie systemu zamówień e-commerce.

## Struktura projektu

Klasa `StreamApiTasks` zawiera:
- modele danych: `Product`, `OrderItem`, `Order`
- enum `OrderStatus` (NEW, PAID, SHIPPED, DELIVERED, CANCELLED)
- przykładowe dane (`sampleOrders`)
- zadania do implementacji przy użyciu Stream API

## Zadania

| Metoda | Opis |
|--------|------|
| `activeOrderIds` | Lista ID zamówień bez anulowanych |
| `ordersAbove` | Zamówienia powyżej podanej wartości (malejąco) |
| `uniqueCustomerNames` | Unikalne nazwy klientów (alfabetycznie) |
| `soldProductNames` | Nazwy sprzedanych produktów (bez anulowanych) |
| `totalRevenue` | Łączny przychód ze wszystkich zamówień |
| `averageDeliveredOrderValue` | Średnia wartość dostarczonych zamówień |
| `countByStatus` | Liczba zamówień według statusu |
| `revenueByCategory` | Przychód według kategorii produktów |
| `topCustomers` | Top N klientów według wydanej kwoty |
| `partitionActiveOrdersByValue` | Podział aktywnych zamówień względem progu wartości |
| `mostExpensiveDeliveredOrder` | Najdroższe dostarczone zamówienie |
| `activeOrderStatistics` | Statystyki wartości aktywnych zamówień |

## Technologie

- Java 17+
- Java Stream API
- Records
- Sealed classes / Enums

## Uruchomienie

```bash
javac StreamApiTasks.java
java StreamApiTasks
```
