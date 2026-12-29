# barista.support

Επικοινωνία κατόχων barista.gr (newsletters ανά μηχανή/μύλο). Static page στο GitHub Pages, δεδομένα στο Firestore (coral-network-853f6, path hub/main). Πρόσβαση μόνο με email link για τα emails του firestore.rules.

## /apografi

Απογραφή barista.gr. Κάθε υπάλληλος μπαίνει με προσωπικό link (`?k=…`). Δεδομένα στο Realtime Database του barista-support, κάτω από το `/apo`. Κανόνες πρόσβασης: `apografi/database.rules.json`. Κωδικοί, υπόλοιπα και κλειδιά δεν μπαίνουν ποτέ στο repo.
