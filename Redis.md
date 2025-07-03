
# Redis is a versatile, simple and fast technology, which is widely used in system design interview.

# Basic Concept
* Written in C, operation fast
* In memory
* Single thread
* Multiple data structures supported
> * Strings
> * Hashes
> * Lists
> * Sets
> * Sorted Sets, etc
* Supported different communication patterns: like pub/sub, stream etc...

# Features
* Communication Protocol
> * Gossip Protocol: In redis cluster, Each node maintains some awareness of other nodes via a gossip protocol.

# Limitations
> * Redis expects all the data for a given request to be on a single node! Choosing how to structure your keys is how you scale Redis.

# Play With Redis
## Prerequest
### Install redis with homebrew
brew install redis

###  Start the redis server
brew services start redis

###  (Optional) Check the redis server's status
brew services info redis

###  Interact with redis by using 'redis-cli'
example as(6379 is the default port number of redis server):

"Desktop % redis-cli

127.0.0.1:6379> "

### Stop redis server
 % brew services stop redis

Stopping `redis`... (might take a while)
==> Successfully stopped `redis` (label: homebrew.mxcl.redis)

## Basic Cases
### Case 1: PING the redis server
127.0.0.1:6379> PING

PONG

127.0.0.1:6379>

### Case 2: set a key-value pair
127.0.0.1:6379> set key_hello "Hello Redis"

OK

127.0.0.1:6379> get key_hello

"Hello Redis"

### Case 3: Increment a number
127.0.0.1:6379> set number1 100

OK

127.0.0.1:6379> incr number1

(integer) 101

127.0.0.1:6379> get number1

"101"

### Case 4: Add elements into list
127.0.0.1:6379> lpush list1 "item1"

(integer) 1

127.0.0.1:6379> lpush list1 "item2"

(integer) 2

127.0.0.1:6379> lrange list1 0 -1

1) "item2"
2) "item1"

### Case 5: Add elements into a set
127.0.0.1:6379> sadd myset "e1" "e2" "e3"

(integer) 3

127.0.0.1:6379> sadd myset "e4" "e5"

(integer) 2

127.0.0.1:6379> smembers myset

1) "e1"
2) "e2"
3) "e3"
4) "e4"
5) "e5"

### Quit redis-cli tool
127.0.0.1:6379> QUIT

* Usage
> * Cache
> * Distributed Lock
> * Leaderboards
> * Rate limiter
> * Pub/Sub
> * Proximity Search
> * Event Sourcing