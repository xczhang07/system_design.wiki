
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

# Play With Redis
## Prerequest
### Install redis with homebrew
brew install redis

###  Start the redis server
brew services start redis

###  (Optional) Check the redis server's status
brew services info redis

###  Interact with redis by using 'redis-cli'
example as:
"Desktop % redis-cli
127.0.0.1:6379> "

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



