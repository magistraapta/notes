# MVP
- user should be able to track their workout
- user should be able to track their running
- user should be able to see their running route
- user should be able to see their running or workout result (distance, weight, calorie, etc.)
# Core Entities
Based on the MVP, we can define the core entities including the user to store user identity and workout to store users workout result.
### User
- id
- Username
- Email
- Password
### Workout
- id
- user_id
- workoutType
- distance
- calorie
- speed
# API Design
The API design is pretty simple, 
```bash
{ POST } v1/auth/login
Req Body
{
	"email":
	"password"
}
```

```bash
{ GET } v1/workout/{id}
Response:
{
	"id",
	"name",
	"workoutType",
	"distance",
	"calorie",
	"speed"
}
```

```bash
{ GET} v1/workout/
Response:
{
	workouts: []
}
```
