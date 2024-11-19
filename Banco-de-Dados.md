

### Diagrama:
```mermaid
erDiagram
    User {
        int id PK
        string name
        string email
        string password
        date birth_date
        string phone
        datetime created_at
        bool status
    }

    Allergy {
        int id PK
        string name
        string description
        string severity_level
        string general_recommendations
    }

    UserAllergy {
        int id PK
        int user_id FK
        int allergy_id FK
        date diagnosis_date
        string notes
        string qr_code_hash
    }

    Symptom {
        int id PK
        string name
        string description
        string severity_level
        string recommended_actions
    }

    AllergySymptom {
        int id PK
        int allergy_id FK
        int symptom_id FK
    }

    Product {
        int id PK
        string name
        string description
        string brand
        string barcode
        string ingredients
        bool status
        datetime created_at
    }

    ProductAllergy {
        int id PK
        int product_id FK
        int allergy_id FK
        string risk_level
        string notes
    }

    ProductReview {
        int id PK
        int user_id FK
        int product_id FK
        int rating
        string comment
        datetime review_date
    }

    Venue {
        int id PK
        string name
        string address
        string phone
        string business_hours
        string venue_type
        bool status
        float latitude
        float longitude
    }

    VenueAllergy {
        int id PK
        int venue_id FK
        int allergy_id FK
        string safety_level
        string notes
    }

    VenueReview {
        int id PK
        int user_id FK
        int venue_id FK
        int rating
        string comment
        datetime review_date
    }

    Doctor {
        int id PK
        string name
        string license_number
        string specialty
        string address
        string phone
        string email
        bool status
    }

    DoctorAllergy {
        int id PK
        int doctor_id FK
        int allergy_id FK
        string expertise_level
    }

    DoctorReview {
        int id PK
        int user_id FK
        int doctor_id FK
        int rating
        string comment
        datetime review_date
    }

    User ||--o{ UserAllergy : has
    Allergy ||--o{ UserAllergy : associated
    Allergy ||--o{ AllergySymptom : has
    Symptom ||--o{ AllergySymptom : belongs
    Product ||--o{ ProductAllergy : has
    Allergy ||--o{ ProductAllergy : associated
    User ||--o{ ProductReview : reviews
    Product ||--o{ ProductReview : receives
    Venue ||--o{ VenueAllergy : has
    Allergy ||--o{ VenueAllergy : associated
    User ||--o{ VenueReview : reviews
    Venue ||--o{ VenueReview : receives
    Doctor ||--o{ DoctorAllergy : has
    Allergy ||--o{ DoctorAllergy : associated
    User ||--o{ DoctorReview : reviews
    Doctor ||--o{ DoctorReview : receives
```