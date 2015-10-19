NodeBB stores data using different structures based on redis. These are `hashes`, `sets`, `sortedsets` and `lists`.

A hash is comparable to a javascript object, sets are collections of unique values, sorted sets are same as sets but they have an extra score field that lets the values be sorted and lists are just values with no ordering and they can have duplicates.

For example each user's data is stored in a hash/document with a unique key in the form `user:<uid>` where uid is the unique id of the user.

To grab the data of user 100 you can run `hgetall user:100` in redis or `db.objects.find({_key: "user:100"})` in mongodb.

Here is the output from mongodb.

```
> db.objects.find({_key:"user:100"}).pretty()
{
        "_id" : ObjectId("555b9afa65190fe2123df8de"),
        "_key" : "user:100",
        "username" : "KwVLmsBU",
        "userslug" : "kwvlmsbu",
        "email" : "KwVLmsBU@nodebb.org",
        "joindate" : 1432066810034,
        "picture" : "https://secure.gravatar.com/avatar/8e43da62c77de95de0a91b306fb9d658?size=128&default=identicon&rating=pg",
        "gravatarpicture" : "https://secure.gravatar.com/avatar/8e43da62c77de95de0a91b306fb9d658?size=128&default=identicon&rating=pg",
        "fullname" : "",
        "location" : "",
        "birthday" : "",
        "website" : "",
        "signature" : "",
        "uploadedpicture" : "",
        "profileviews" : 0,
        "reputation" : 0,
        "postcount" : 0,
        "topiccount" : 0,
        "lastposttime" : 0,
        "banned" : 0,
        "status" : "online",
        "uid" : 100
}
```

The same applies to posts, topics, categories below are example outputs for each respectively.

```
> db.objects.find({_key:"post:20000"}).pretty()
{
        "_id" : ObjectId("5547af3f65190fe2122d0b3c"),
        "_key" : "post:20000",
        "edited" : 0,
        "pid" : 20000,
        "content" : "content of this post",
        "tid" : 2543,
        "timestamp" : 1412304172707,
        "deleted" : 0,
        "editor" : "",
        "uid" : 747,
        "toPid" : 19999,
        "votes" : 0,
        "reputation" : 0
}
```

```
> db.objects.find({_key:"topic:2000"}).pretty()
{
        "_id" : ObjectId("5547ae9d65190fe21227622c"),
        "_key" : "topic:2000",
        "tid" : 2000,
        "uid" : 668,
        "cid" : 2,
        "mainPid" : 15257,
        "title" : "Host Nodebb Free",
        "slug" : "2000/host-nodebb-free",
        "timestamp" : 1405433121145,
        "lastposttime" : 1421334586258,
        "postcount" : 34,
        "viewcount" : 1691,
        "locked" : 0,
        "deleted" : 0,
        "pinned" : 0,
        "teaserPid" : 25995
}
```

```
> db.objects.find({_key:"category:25"}).pretty()
{
        "_id" : ObjectId("55d2c27ed03b9afd5af5e854"),
        "_key" : "category:25",
        "cid" : 25,
        "name" : "sub1",
        "description" : "",
        "icon" : "fa-comments",
        "bgColor" : "#AB4642",
        "color" : "#fff",
        "slug" : "25/sub1",
        "parentCid" : 23,
        "topic_count" : 0,
        "post_count" : 0,
        "disabled" : 0,
        "order" : 1,
        "link" : "",
        "numRecentReplies" : 1,
        "class" : "col-md-3 col-xs-6",
        "imageClass" : "auto"
}
```

Other keys include 

* `global` - contains counts for users, posts, topics and so on
* `config` - contains forum wide config settings
* `settings:<pluginid>` - plugin settings are saved here
* `message:<mid>` - chat messages are saved in these objects
* `notification:<nid>` - notifications are saved in these objects


