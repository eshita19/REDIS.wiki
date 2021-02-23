# Redis
  - It no SQL key value store.
  - It can be used for Caching, User session management, Pub/Sub, Geospatial.
# Run redis
  - Go to src folder and run ./redis-server
  - Go to src folder and run ./redis-cli
## Datatypes:
 ### String : https://redis.io/commands#string
   - set myKey mYVal
   - get myKey myVal
   - set myKey mYVal ex 10 (Expiry 10 seconds)
   - set myKey mYVal (XX/NX)(Existing/Non existing)
 ### List: https://redis.io/commands#list (Ordered Collection)
   - lpush myList 1
   - lpush myList 2
   - rpush myList3
   - llen myList
   - linsert myList 4 0
   - lpop myList 

