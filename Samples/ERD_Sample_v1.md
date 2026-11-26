The following ERD represents the proposed database structure, including its tables, primary keys, foreign keys and relationships.

```mermaid

erDiagram
    MANUFACTURERS ||--o{ VEHICLES : produces

    VEHICLES ||--o{ VEHICLE_COMPONENTS : uses
    COMPONENTS ||--o{ VEHICLE_COMPONENTS : assigned_to

    COMPONENTS ||--o| ENGINES : details
    COMPONENTS ||--o| TRANSMISSIONS : details
    COMPONENTS ||--o| BRAKES : details
    COMPONENTS ||--o| SUSPENSIONS : details
    COMPONENTS ||--o| TYRES : details
    COMPONENTS ||--o| BODYWORKS : details
    COMPONENTS ||--o| ELECTRICAL_SYSTEMS : details

    VEHICLES ||--o| VEHICLE_DIMENSIONS : has
    VEHICLES ||--o{ VEHICLE_MEDIA : contains

    VEHICLES ||--o{ VEHICLE_SOURCES : references
    SOURCES ||--o{ VEHICLE_SOURCES : documents

    MANUFACTURERS {
        int manufacturer_id PK
        varchar manufacturer_name
        varchar country
    }

    VEHICLES {
        int vehicle_id PK
        int manufacturer_id FK
        varchar model_name
        varchar variant
        year production_start
        year production_end
        text description
    }

    COMPONENTS {
        int component_id PK
        varchar component_name
        varchar component_type
        text description
    }

    ENGINES {
        int component_id PK, FK
        decimal displacement
        int cylinder_count
        varchar fuel_type
        decimal power_output
    }

    TRANSMISSIONS {
        int component_id PK, FK
        varchar transmission_type
        int gear_count
    }

    BRAKES {
        int component_id PK, FK
        varchar front_type
        varchar rear_type
    }

    SUSPENSIONS {
        int component_id PK, FK
        varchar suspension_type
        varchar front_configuration
        varchar rear_configuration
    }

    TYRES {
        int component_id PK, FK
        varchar tyre_size
        varchar tyre_type
        varchar manufacturer
    }

    BODYWORKS {
        int component_id PK, FK
        varchar bodywork_type
        varchar construction_material
        varchar coachbuilder
    }

    ELECTRICAL_SYSTEMS {
        int component_id PK, FK
        decimal voltage
        varchar electrical_type
    }

    VEHICLE_COMPONENTS {
        int vehicle_component_id PK
        int vehicle_id FK
        int component_id FK
        varchar position
        text notes
    }

    VEHICLE_DIMENSIONS {
        int dimension_id PK
        int vehicle_id FK
        decimal length_mm
        decimal width_mm
        decimal height_mm
        decimal wheelbase_mm
        decimal weight_kg
    }

    VEHICLE_MEDIA {
        int media_id PK
        int vehicle_id FK
        varchar media_name
        varchar media_type
        varchar file_path
        varchar file_format
        text description
    }

    SOURCES {
        int source_id PK
        varchar source_title
        varchar author
        varchar publication
        year publication_year
        varchar source_url
    }

    VEHICLE_SOURCES {
        int vehicle_id PK, FK
        int source_id PK, FK
        text notes
    }

```