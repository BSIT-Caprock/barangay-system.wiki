## Schema

[2023-10-27.zip](https://github.com/BSIT-Caprock/barangay-system/files/13184307/2023-10-27.zip)


## Database\Migrations

- ...create_barangays...
  - barangay_keys
  - barangay_records
- ...create_documents...
  - document_templates
  - document_requests
- ...create_households...
  - household_keys
  - household_records
- ...create_residents...
  - suffixes
  - birth_places
  - citizenships
  - occupations
  - streets
  - zones
  - residence_addresses
  - resident_keys
  - resident_records
- ...create_personnels...
  - personnel_keys
  - personnel_records

## App\Models

- Abstract
  - KeyModel.php
  - RecordModel.php
- Barangays
  - Barangay.php
  - BarangayRecord.php
- Documents
  - DocumentTemplate.php
  - DocumentRequest.php
- Households
  - Household.php
  - HouseholdRecord.php
- Lists
  - Places
  - Citizenships
  - Occupations
  - Streets
  - Zones
- Personnel
  - Personnel.php
  - PersonnelRecord.php
- Residents
  - Resident.php
  - ResidentRecord.php
- User.php

## Database\Factories

- Barangays
  - BarangayFactory.php
  - BarangayRecordFactory.php
- Documents
  - DocumentTemplateFactory.php
  - DocumentRequestFactory.php
- Households
  - HouseholdFactory.php
  - HouseholdRecordFactory.php
- Personnel
  - PersonnelFactory.php
  - PersonnelRecordFactory.php
- Residents
  - ResidentFactory.php
  - ResidentRecordFactory.php
- UserFactory.php

## Database\Seeders

- DatabaseSeeder
- TestDatabaseSeeder
