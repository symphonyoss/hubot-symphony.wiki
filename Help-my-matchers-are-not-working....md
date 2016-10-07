The Symphony UI seems to be rather liberal with it's injection of spaces and unicode characters into messages.  Let's say you want to write a url shortener:

```
module.exports = (robot) ->
  robot.respond /shorten (http[s]?://[^\s]+).*/, (msg) ->
    shorten msg.match[1]
```

This would work fine if you always receive what your users type into the UI...  However back in the real world, you want something like this:

```
module.exports = (robot) ->
  robot.respond /shorten[\s\u00C2]+(?:<a href=")?(http[s]?://[^\s\u00C2]+)(?:"\/>)?.*/, (msg) ->
    shorten msg.match[1]
```

Here we are matching whitespace or the unicode &#194; character and allowing for the url to be either plaintext or part of a messageML hyperlink.