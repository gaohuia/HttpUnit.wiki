
### GET Request

```
GET https://api.myip.com
```

Just one request line is needed. And every requests need at least one request line.

![GET Request](https://raw.githubusercontent.com/wiki/gaohuia/SimpleHttpRequester/images/get.png)

### POST Request

```
POST https://api.myip.com

--
username: Simple Http Requester
password:123456
--
```

![POST Request](https://raw.githubusercontent.com/wiki/gaohuia/SimpleHttpRequester/images/post.png)

### Add Customer Header

```
POST https://api.myip.com
Cookie: CountryCode=US

--
username: Simple Http Requester
password: 123456
--
```

![POST Request](https://raw.githubusercontent.com/wiki/gaohuia/SimpleHttpRequester/images/header.png)

### Add Query String

```
POST https://api.myip.com
action=show

--
username: Simple Http Requester
password: 123456
--
```

![Query String Request](https://raw.githubusercontent.com/wiki/gaohuia/SimpleHttpRequester/images/add_query_string.png)


