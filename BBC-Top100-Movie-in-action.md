BBC top 100 movie slide

![An Glimpse](api.cocoding.top:9080/interest/static/images/movie100/004.jpeg)

We'd like to show the info of such slide with Rank 99, mark 83, percent 92, point 7.6, display name in the format of "title originTitle(year)" and possible description text.

We noticed that douban could provide base info of an movie such as actors, description, title info, ..., etc via query http://api.douban.com/v2/movie/subject/1301279 if we know the id of the movie. If we know nothing about the id, it could be search from http://api.douban.com//v2/movie/search?q={text} (replace {text} with keyword text)