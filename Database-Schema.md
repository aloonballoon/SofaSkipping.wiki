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
| hosting_status | string | not null, 4 possible values |
|traveling_status| string|not null, 4 possible values|
|age|integer|not null|
|bio|string|   |
|occupation |string|  |
|gender|string|not null, 4 possible choices|
|education|string| various possible choices|
|language|string| not null|

home_location_id references location


**REVIEWS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
|id|integer|not null, primary_key, indexed|
|review|string|not null|
|reviewer_id|integer|not null, foreign_key, indexed|
|reviewee_id|integer|not null, foreign_key, indexed|

reviewer and reviewee_id references users


**BOOKINGS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
|id|integer|not null. primary_key, indexed|
|host_id|integer|not null, foreign_key indexed|
| traveler_id | integer | not null, foreign_key, indexed |
| start_date | datetime | not null |
| end_date | datetime | not null |

host and traveler id reference users

[:host_id, :traveler_id, :start_date, :end_date, :location_id]   unique: true


**LOCATIONS**

| Column Name  | Data Type | Details
| ------------- | ------------- |----------|
|id| integer | not null, primary_key, indexed |
| city | string | not null, unique |
|country |string | not null |
|city_latitude|integer|not null|
|city_longitude|integer|not null|
|image_url|string|not null|


**STOCK_IMAGES**

| Column Name  | Data Type | Details
|-------------|---------------------|--------------------|
|id|integer|primary_key, not null, indexed|
|image_tag|string|not null|
|image_url|string|not null|




