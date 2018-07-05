**USERS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
| id  | integer  | not null, primary_key |
| username  | string  | not null, indexed, unique |
|  email | string  | not null, indexed, unique |
|  password_digest | string  | not null |
|  session_token | string  | not null, indexed, unique |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
|  home_location_id | integer  | foreign_key, not null |
| hosting? | string | not null, 4 possible values |
|travelling?| string|not null, 4 possible values|
|age|integer|not null|
|bio|string|   |
|occupation |string|  |
|gender|string|not null, 4 possible choices|
|education|string| various possible choices|
|language_id|integer| not null, foreign_key|

home_location_id references location
language_id references languages


**REVIEWS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
|id|integer|not null, primary_key, indexed|
|review|string|not null|
|reviewer_id|integer|not null, foreign_key, indexed|
|reviewie_id|integer|not null, foreign_key, indexed|

reviewer and reviewie_id references users


**BOOKINGS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
|id|integer|not null. primary_key, indexed|
|host_id|integer|not null, foreign_key indexed|
| traveler_id | integer | not null, foreign_key, indexed |
| start_date | datetime | not null |
| end_date | datetime | not null |
| location_id | integer | not null, foreign_key, indexed |

host and traveler id reference users

[:host_id, :traveler_id, :start_date, :end_date, :location_id]   unique: true


**LOCATIONS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
|id| integer | not null, primary_key, indexed |
| city | string | not null, unique |
|country |string | not null |


**LANGUAGES**

|Column Name| Data Type | Details |
|---------|----------|---------|
|id ||integer | not null, indexed, primary_key|
|language|string | not null, unique |