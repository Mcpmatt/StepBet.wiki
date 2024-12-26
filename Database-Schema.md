# Database Schema

## Purpose

Documents the Firestore database structure used in Step Bet, detailing the collections, documents, and relationships that manage user data, activity tracking, and feedback.

## Collections and Documents

### Users Collection
* **Fields**:
    * `email`: String
    * `display_name`: String
    * `photo_url`: Image Path
    * `uid`: String
    * `created_time`: DateTime
    * `phone_number`: String
    * `has_cashed_out`: Boolean
    * `token_count`: Integer
    * `title`: String
    * `has_cashed_out_plinko`: Boolean
    * `step_count`: Integer
    * `vault_value`: Integer
    * `userFeedback`: Boolean
    * `bets_placed`: Integer
    * `total_bet_amount`: Integer

### UserFeedback Collection
* **Fields**:
    * `satisfaction`: Double
    * `easeOfUse`: Double
    * `NetPromoterScore`: Double
    * `Comments`: String
    * `user`: Doc Reference (users)

### Steps Collection
* **Fields**:
    * `event_time`: DateTime
    * `user`: Doc Reference (users)
    * `step_count`: Integer

## Relationships

### User to UserFeedback
* One-to-One relationship
* User document referenced in UserFeedback collection
* Tracks user satisfaction and app experience

### User to Steps
* One-to-Many relationship
* User document referenced in Steps collection
* Records step entries over time

## JSON Schema

```json
{
  "users": {
    "email": "string",
    "display_name": "string",
    "photo_url": "string",
    "uid": "string",
    "created_time": "datetime",
    "phone_number": "string",
    "has_cashed_out": "boolean",
    "token_count": "integer",
    "title": "string",
    "has_cashed_out_plinko": "boolean",
    "step_count": "integer",
    "vault_value": "integer",
    "userFeedback": "boolean",
    "bets_placed": "integer",
    "total_bet_amount": "integer"
  },
  "userFeedback": {
    "satisfaction": "double",
    "easeOfUse": "double",
    "NetPromoterScore": "double",
    "Comments": "string",
    "user": "reference"
  },
  "steps": {
    "event_time": "datetime",
    "user": "reference",
    "step_count": "integer"
  }
}