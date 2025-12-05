# Rezultati i Feedback

## Bodovanje

Ukupan broj poena koji je mogao da se osvoji: **120 poena**:

| Kategorija | Maksimalno poena | Opis | Osvojeno |
|------------|------------------|------|----------|
| Funkcionalnost | 80 | Automatski testovi | 73 |
| Kvalitet koda | 40 | Pregled koda + unit testovi | 30 |

### Funkcionalni deo (80 poena)

| Tip testa | Maksimalno | Osvojeno | Napomena |
|-----------|------------|----------|----------|
| Public testovi | 20 | 20       | Testovi poslati unapred |
| Private testovi | 60 | 53       | Automatski testovi QA tima |
| **Ukupno** | **80** | **73**   | |

**Statistika:**
- Medijalna vrednost: 70
- Maksimum koji je neko osvojio: 79
- Minimum: 43

---

## Kvalitet

### Kvalitet koda (40 poena)

| Komponenta | Maksimalno | Osvojeno |
|------------|------------|----------|
| Sam kod | 35 | 28       |
| Unit testovi | 5 | 24% - 2  |
| **Ukupno** | **40** | **30**   |

**Statistika:**
- Medijalna vrednost: 30.5
- Maksimum koji je neko osvojio: 40
- Minimum: 5

---

## Saveti za unapređenje rešenja

- Implementirati validaciju u entitetima: npr. `Student` → `@Email` za email, `Canteen` → `@Positive` za capacity
- Implementirati global exception handling
- ResponseStatusException u kontrolerima, ne u servisima
- Globalna autentikacija, pre nego sto i dodje do servisa (u produkciji na velikim projektima i na nivou baze)
- Kod je mogao biti elegantniji
- Izdvojiti konvertere entity → dto i obrnuto (elegantno preko biblioteka npr MapStruct)
- Dodati validaciju u DTOs
- **Unit testovi!** ⚠️

---

## Zaključak

Sve u svemu, rešenje je dobro, ovo su neke sugestije za unapređenje.
Hvala ti na ucescu i hteli bismo da te ohrabrimo da se prijaviš i sledeći put

