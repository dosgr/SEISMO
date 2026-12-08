**Ελληνικά** · [English](README.md)

# ΣΕΙΣΜΟΡΟΥΛΕΤΑ — Ο παλμός της Γης!

![Η Γη πάνω από έναν τροχό ρουλέτας με σεισμική κυματομορφή, το σήμα SEISMO και την ελληνική σημαία](images/social-el.jpg)

[![Κώδικας AGPL v3](https://img.shields.io/badge/code-AGPL%20v3-327653)](LICENSE)
[![Περιεχόμενο CC BY-SA 4.0](https://img.shields.io/badge/content-CC%20BY--SA%204.0-37617e)](LICENSE-CONTENT.md)
[![Vanilla JavaScript](https://img.shields.io/badge/browser-Vanilla%20JavaScript-e4b858)](js/)

**Born in Greece, Powered by Earth.**

[Άνοιξε τη Σεισμορουλέτα στα ελληνικά](https://dos.gr/seismo/) · [Open SEISMO in English](https://dos.gr/seismo/en/)

Η Σεισμορουλέτα είναι δωρεάν πείραμα ανοιχτού κώδικα που ενώνει τη σεισμολογία, τα μαθηματικά, την τεχνολογία, την παιδεία και το παιχνίδι. Με το **SPIN**, ο browser δεσμεύει ένα μελλοντικό παράθυρο UTC και ζητά μετρήσεις σε σχεδόν πραγματικό χρόνο από ελληνικά και διεθνή σεισμολογικά δίκτυα. Αν τρεις διαφορετικοί σταθμοί καλύψουν έγκαιρα όλο το παράθυρο, ο αναπαραγώγιμος υπολογισμός δίνει έναν αριθμό από 0 έως 36. Σε άλλη περίπτωση εμφανίζεται **NO RESULT**.

- Κάθε επισκέπτης ξεκινά και ελέγχει τους δικούς του γύρους. Τα παράθυρα μπορεί να επικαλύπτονται και τα αποτελέσματα να συσχετίζονται.
- Η εφαρμογή χρησιμοποιεί HTML5, CSS3 και Vanilla JavaScript. Οι σταθμοί και οι προτεραιότητες βρίσκονται στο [stations.txt](stations.txt).
- Οι δύο γλώσσες χρησιμοποιούν τον ίδιο υπολογισμό. Η εξαγωγή περιλαμβάνει το αποτύπωμα καταλόγου, τα στοιχεία των δειγμάτων και το αποτέλεσμα.
- Οι μάρκες είναι εικονικές. Η εφαρμογή λειτουργεί χωρίς πληρωμές, συνδρομές, χρηματικά στοιχήματα ή έπαθλα.

## Έκδοση v1.1.1

Η δίγλωσση ενότητα υποστήριξης και το επαγγελματικό πλαίσιο dos.gr ρυθμίζονται από ένα αρχείο. Το δημόσιο πακέτο έχει τις πληρωμές απενεργοποιημένες και τους προορισμούς κενούς. Δες τις [ρυθμίσεις και τους όρους παρόχων](docs/SUPPORT.el.md).

## Έκδοση v1.1.0

Η έκδοση Greek First – Global Fallback δίνει προτεραιότητα σε ελληνικούς φυσικούς σταθμούς μέσω EarthScope και EPOS France, με SCEDC και διεθνές EarthScope ως άμεσες εφεδρείες. Οι διαδρομές GEOFON παραμένουν διαθέσιμες στη διαγνωστική λειτουργία 330 s. Η ρουλέτα εμφανίζει χώρα οργάνου και παρόχου, ηλικία δείγματος σε UTC, απόκριση και πληρότητα. Στη δοκιμή της 27ης Νοεμβρίου 2026 ολοκληρώθηκαν πέντε από τους πέντε γύρους 20 s με ελληνικά δεδομένα. Η ηλικία των τελευταίων επιλεγμένων δειγμάτων ήταν 6,93–10,32 s. Δες τους [κανόνες και τα αποδεικτικά](ALGORITHM.md) και τις [οδηγίες εγκατάστασης](docs/INSTALL.el.md).

[Επίσημο αποθετήριο](https://github.com/dosgr/SEISMO) · [(ↄ) Copyleft](https://en.wikipedia.org/wiki/Copyleft)

## Χρήση και επαλήθευση

| Οδηγός | Ελληνικά | English |
|---|---|---|
| Εγκατάσταση και τοπική χρήση | [Εγκατάσταση](docs/INSTALL.el.md) | [Installation](docs/INSTALL.md) |
| Υπολογισμός και επαλήθευση | [Αλγόριθμος](ALGORITHM.md) | [Algorithm](docs/ALGORITHM.md) |
| Σχεδιασμός, δοκιμές και όρια | [Τεχνική έκθεση](docs/PHASE-5.el.md) | [Technical notes](docs/SCIENCE.md) |
| Άδειες δεδομένων και γραφικών | [Απόδοση](NOTICE.md) | [Attribution](docs/NOTICE.en.md) |

**Ιδέα & δημιουργία** — Λυκούργος Κεκεμπάνος | [Lyk.Gr](https://lyk.gr/)  
Με τη συνδρομή της τεχνητής νοημοσύνης GPT.  
Copyleft 2026 — AGPL v3 / CC BY-SA 4.0.

[Λήψη του ZIP παραγωγής](https://github.com/dosgr/SEISMO/releases/download/v1.1.1/SEISMO-v1.1.1-public.zip) · [Μετρήσεις της Φάσης 9 και όροι παρόχων](docs/PHASE-9.el.md)

## Η εφαρμογή στον browser

![Στιγμιότυπο της ελληνικής Σεισμορουλέτας από τη ζωντανή εφαρμογή](docs/browser-el.jpg)


## Citation / Βιβλιογραφική αναφορά

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24961677.svg)](https://doi.org/10.5281/zenodo.24961677)

Use the DOI for the archived release you used. Για την παραπομπή σου χρησιμοποίησε το DOI της έκδοσης που χρησιμοποίησες. [Concept DOI](https://doi.org/10.5281/zenodo.24961677) · [CITATION.cff](CITATION.cff).

### Archival & Preservation / Αρχειοθέτηση

Versions ending in `-archive.1` are documented archival source variants with original neutral support icons. Each ZIP contains the original release, commit, and per-file checksums in `ARCHIVAL-VARIANT.md`.

Οι εκδόσεις με κατάληξη `-archive.1` είναι τεκμηριωμένα αρχειακά αντίγραφα με ουδέτερα γραφικά υποστήριξης. Το αρχικό release, το commit και τα αποτυπώματα ανά αρχείο περιγράφονται στο `ARCHIVAL-VARIANT.md`.

- [v1.0.0](https://github.com/dosgr/SEISMO/releases/tag/v1.0.0) · [v1.0.0 — 10.5281/zenodo.24961679](https://doi.org/10.5281/zenodo.24961679)
- [v1.1.0](https://github.com/dosgr/SEISMO/releases/tag/v1.1.0) · [v1.1.0 — 10.5281/zenodo.24961710](https://doi.org/10.5281/zenodo.24961710)
- [v1.1.1](https://github.com/dosgr/SEISMO/releases/tag/v1.1.1) · [v1.1.1-archive.1 — 10.5281/zenodo.24961975](https://doi.org/10.5281/zenodo.24961975)

Kekempanos, L. (2026). *SEISMO – Σεισμορουλέτα* (v1.1.1-archive.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24961975

```bibtex
@software{kekempanos2026seismo,
  author = {Kekempanos, Lykourgos},
  title = {SEISMO – Σεισμορουλέτα},
  year = {2026},
  version = {v1.1.1-archive.1},
  doi = {10.5281/zenodo.24961975},
  publisher = {Zenodo}
}
```
