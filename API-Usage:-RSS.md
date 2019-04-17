## Get a summary feed
    URL = "http://localhost/rss/summary"
    Content-Type = "application/json"
    Method = "GET"

## Get a feed of a full article posts
    URL = "http://localhost/rss/full"
    Content-Type = "application/json"
    Method = "GET"
   
## Get a feed of a certain article's comments
    URL = "http://localhost/rss/comments/<article_number>" eg:http://localhost/rss/comments/5
    Content-Type = "application/json"
    Method = "GET"