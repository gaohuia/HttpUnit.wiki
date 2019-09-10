
* [Get Request](#get-request)
* [Post Request](#post-request)
* [Customer Header](#add-customer-header)
* [Query String](#add-query-string)
* [Upload Files](#upload-files)
* [Comments](#comment)
* [Options](#options)


### GET Request

```
GET https://api.myip.com
```

Just one request line is enough. And every requests need at least one request line.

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

If need to send raw data, we can do it like this:

```
POST https://api.myip.com

--raw
{"data": 123}
--
```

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

### Upload Files

We just need to add a leading '@' to the post value, Simple Http Requester will recognize the value as a path

```
POST https://api.myip.com
Cookie: CountryCode=US

--
username: Simple Http Requester
password: 123456
file: @/Users/tom/images/9.jpg
--
```

![Query String Request](https://raw.githubusercontent.com/wiki/gaohuia/SimpleHttpRequester/images/upload.png)

### Comment

You can add comments almost anywhere. Lines start with // will be recognized as comment. 

```
// Get My IP
POST https://api.myip.com

// Add custom headers
Cookie: CountryCode=US

--
// Required String
username: Simple Http Requester
// Required String
password: 123456
// Required File
file: @/Users/tom/images/9.jpg
--

```

### Options

We can specific options between request line and body. Each option starts with an (@).

```
// Get My IP
POST https://api.myip.com

@auth=basic
@userpwd=gaohuia:123456

// Add custom headers
Cookie: CountryCode=US

--
// Required String
username: Simple Http Requester
// Required String
password: 123456
// Required File
file: @/Users/tom/images/9.jpg
--

```

![Query String Request](https://raw.githubusercontent.com/wiki/gaohuia/SimpleHttpRequester/images/options.png)

