
# Server Usages

## serverLikeNumber(server)
serverLikeNumber is a command that gets the liked number of a certain server and will return the server liked number shown on namemc. Please enter the server ip address in the server field. 
Please not this does not use scraping and uses there api. This just lens the uuids, so you can see how much people are liking it.
### example
```
test = namepy()
example = test.serverLikeNumber(server='mc.hypixel.net') #for server you can do any server ip
print(example)
```
### output
Will return a int for how many people are liking the server.
```
101
```

## verifylike(server, uuid(optional), username(optional))
Uuid, and username is optional although you must use one or the other, uuid is for entering uuid so verify a like via uuid, and same thing for username.

### example
```
test = namepy()
example = test.verifyLike(server='mc.hypixel.net', username='lasscat') #keep in mind you can use uuid also!
print(example)
```
### output
Will return true or false.
```
false
```

Thanks for reading!