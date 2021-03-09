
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


# Cape Usages

## getCapeUsers(capeid)
This function will get all users using a cape via scraping the website. Enter the capeid, or cape hash at the end of the url.
![](https://i.imgur.com/JPk51Rw.png)

### example
```
test = namepy()
example = test.getCapeUsers(capeid='d3c7ac835b24eb29') # you cause any cape hash!
print(example)
```

### output
```
akronman1
```

## capeUserNumber(capeid)
This function will get all users of a cape via scraping the website and then outputting the number of people using the cape. Capeid, or cape hash found at the end of the url.
![](https://i.imgur.com/JPk51Rw.png)

### example
```
test = namepy()
example = test.capeUserNumber(capeid='d3c7ac835b24eb29')
print(example)
```

### output
```
1
```
