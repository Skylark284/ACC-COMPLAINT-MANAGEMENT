# Database Design

## 1. Introduction

This document describes the proposed database structure for the ACC Complaint Management System.

The database will organize complaint records, user information, uploaded documents and case progress.

## 2. Proposed Database Entities

### 2.1 Users

Stores information about authorized system users.

Fields:
- user_id (Primary Key)
- full_name
- email
- password_hash
- role
- created_at

### 2.2 Complaints

Stores complaint information.

Fields:
- complaint_id (Primary Key)
- complainant_id (Foreign Key)
- complaint_reference
- complaint_category
- complaint_description
- submission_date
- current_status

### 2.3 Complainants

Stores information about individuals submitting complaints.

Fields:
- complainant_id (Primary Key)
- full_name
- contact_information
- created_at

### 2.4 Documents

Stores metadata about uploaded complaint documents.

Fields:
- document_id (Primary Key)
- complaint_id (Foreign Key)
- document_name
- document_type
- storage_reference
- upload_date

### 2.5 Case History

Tracks changes in complaint status.

Fields:
- history_id (Primary Key)
- complaint_id (Foreign Key)
- previous_status
- new_status
- changed_by
- change_date
- remarks

### 2.6 Drafts

Supports the save-and-resume complaint functionality.

Fields:
- draft_id (Primary Key)
- user_id (Foreign Key)
- draft_reference
- draft_data
- last_updated

### 2.7 Audit Logs

Records important activities performed within the system.

Fields:
- log_id (Primary Key)
- user_id (Foreign Key)
- action
- record_type
- record_id
- timestamp

## 3. Entity Relationships

- One complainant may submit multiple complaints.
- One complaint may have multiple documents.
- One complaint may have multiple status history records.
- One authorized user may manage multiple complaints.
- One user may save multiple drafts.
- Important user actions should generate audit records.

## 4. Database Security

The database should support:
- Access control.
- Secure storage.
- Data encryption.
- Regular backups.
- Protection of confidential information.
- Appropriate data retention policies.

## 5. Privacy Considerations

Real complaint information must not be used in the hackathon demonstration.

Sensitive information should only be accessible to authorized users.

## 6. Database Technology

The database technology will be selected after evaluating the system requirements and implementation environment.

## 7. Design Status

This is a proposed logical database design and will be refined during implementation.
