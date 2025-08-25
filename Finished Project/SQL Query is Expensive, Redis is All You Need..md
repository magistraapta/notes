# Introduction
Some SQL query is expensive, it's require a long time to get data from the Database and send it back to the user. There's several thing you can do to improve your backend performance, by improve the query or use in-memory database like Redis. Query Caching is a technique to reduce the process time to get data from the Database by store it in-memory database. In this article I'll show you how to reduce latency by using Query Caching with Redis.

# How it works?
![[Redis-caching.png]]

Before using Redis, the client will send the request to the server and server will send it to the Database and and server will wait the query to complete then send the data back to the client.
With Redis the first request will come from database but it will be stored in in-memory redis database. If the client want to get the data again the data will be come from redis and it will make the respone time faster since the server doesnt need to call the DB to get the data since the data is already in Redis.

Here's how to use Redis in go.

```go
// create he user handler to get user detail


type UserHandler struct {

	db *gorm.DB
	
	rdb *redis.Client

}


// dependency injection
func NewUserHandler(db *gorm.DB, rdb *redis.Client) *UserHandler {

	return &UserHandler{db: db, rdb: rdb}

}

// user handler

func (h *UserHandler) GetUser(w http.ResponseWriter, r *http.Request) {
	source := ""
	
	startTime := time.Now()
	
	id := r.URL.Path[len("/user/"):]
	
	
	if id == "" {
	
	http.Error(w, "missing id", http.StatusBadRequest)
	
	return
	
	}
	
	  
	cacheKey := fmt.Sprintf("user:%s", id)
	
	  
	// check if the data exist in redis
	cachedUser, err := h.rdb.Get(r.Context(), cacheKey).Result()
	
	
	if err == redis.Nil {
	
		var user model.User
		
		  
		
		result := h.db.First(&user, id)
		
		if result.Error != nil {
		
		if errors.Is(result.Error, gorm.ErrRecordNotFound) {
		
		http.Error(w, "user not found", http.StatusNotFound)
		
			return
	
		}
	
		http.Error(w, "internal server error", http.StatusInternalServerError)
		
		return
	
	}
	
	  
	
	userDataBytes, _ := json.Marshal(user)

	// set the data in redis if it's doesn't exist
	
	h.rdb.Set(r.Context(), cacheKey, userDataBytes, 5*time.Minute)
	
	  
	
	source = "database"
	
	  
	// response shcema
	resp := Response{
	
		Source: source,
		
		Data: user,
		
	}

	w.Header().Set("Content-Type", "application/json")
	
	json.NewEncoder(w).Encode(resp)
	
	  
	} else if err != nil {
	
		http.Error(w, "failed to query Redis", http.StatusInternalServerError)
		
		return
	
	} else {
		// if the data not stored in redis, run the SQL query
		var user model.User
		
		if err := json.Unmarshal([]byte(cachedUser), &user); err != nil {
		
			http.Error(w, "failed to unmarshal user data", http.StatusInternalServerError)
		
		return
	
	}
	
	  
	
	source = "redis"
	
	// Respond with the user data from Redis
	
	w.Header().Set("Content-Type", "application/json")
	
	resp := Response{
	
		Source: source,
		
		Data: user,
	
	}
	
	json.NewEncoder(w).Encode(resp)
	
	}
	
	duration := time.Since(startTime)
	
	fmt.Printf("Request getting user detail with Redis: %s \n", duration)

}
```

Here's the example of getting user data with without redis. it take 32ms for the user to get user data from the database.
![[Screenshot 2025-04-28 at 13.47.21.png]]

and here's the the example of getting user data with redis, it's only required 2ms and 30ms faster than accessing the user data directly from database.

![[Screenshot 2025-04-28 at 13.47.31.png]]

```json
{

	"driver1": {

		"name": "HAM",
		
		"data": [
		
			{
			
				"distance": 9.560277777777777,
				
				"speed": 271.0
			
			},
			
			{
			
				"distance": 27.760277777777777,
				
				"speed": 273.0
		]
	},
	"driver2": {

		"name": "LEC",
		
		"data": [
		
			{
			
				"distance": 9.560277777777777,
				
				"speed": 271.0
			
			},
			
			{
			
				"distance": 27.760277777777777,
				
				"speed": 273.0
		]
	},
}
```