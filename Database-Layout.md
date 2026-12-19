```mermaid
erDiagram
    companies ||--o{ users : "hat"
    companies ||--o{ kontakte : "hat"
    companies ||--o{ ausgangsrechnungen : "stellt aus"
    companies ||--o{ eingangsrechnungen : "erhält"
    kontakte ||--o{ ausgangsrechnungen : "Kunde"
    kontakte ||--o{ eingangsrechnungen : "Lieferant"
    ausgangsrechnungen ||--o{ zeilen : "enthält"

    companies {
        bigint id PK
        string firmenname
        string inhaber_name
        string strasse
        string plz
        string ort
        string land
        string email
        string telefon
        string website
        string steuernummer
        string ustid
        boolean kleinunternehmer
        string bank_name
        string iban
        string bic
        string rechnungsnummer_praefix
        int naechste_rechnungsnummer
        int zahlungsziel_tage
        text standard_zahlungsbedingungen
        timestamp created_at
        timestamp updated_at
    }

    users {
        bigint id PK
        bigint company_id FK
        string name
        string email
        string password
        string remember_token
        timestamp created_at
        timestamp updated_at
    }

    kontakte {
        bigint id PK
        bigint company_id FK
        enum typ
        string kontaktnummer
        string firmenname
        string ansprechpartner
        string strasse
        string plz
        string ort
        string land
        string email
        string telefon
        text notizen
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    ausgangsrechnungen {
        bigint id PK
        bigint company_id FK
        bigint kontakt_id FK
        string rechnungsnummer
        date rechnungsdatum
        date leistungsdatum_von
        date leistungsdatum_bis
        date faelligkeitsdatum
        decimal netto_betrag
        decimal steuersatz
        decimal steuer_betrag
        decimal brutto_betrag
        string steuer_hinweis
        string waehrung
        enum status
        date bezahlt_am
        string pdf_pfad
        text notizen
        timestamp created_at
        timestamp updated_at
    }

    zeilen {
        bigint id PK
        bigint ausgangsrechnung_id FK
        string titel
        text beschreibung
        decimal menge
        enum typ
        decimal einzelpreis
        timestamp created_at
        timestamp updated_at
    }

    eingangsrechnungen {
        bigint id PK
        bigint company_id FK
        bigint kontakt_id FK
        decimal betrag
        decimal steuersatz
        decimal vorsteuer_betrag
        date eingangsdatum
        date zahldatum
        text notizen
        string pdf_pfad
        timestamp created_at
        timestamp updated_at
    }