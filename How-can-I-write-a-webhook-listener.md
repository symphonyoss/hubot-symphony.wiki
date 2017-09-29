Hubot natively supports [listening to webhooks](https://hubot.github.com/docs/scripting/#http-listener) and extending this to work with hubot-symphony is trivial.  The simplest way to do this is to get the room id from the desktop client as described [here](https://rest-api.symphony.com/docs/room-id).

You can then use the following code:
```javascript
robot.messageRoom 'lX1hwfmQ-AK_k_a_BB0y2n___q2-0KfbdA', {
    format: 'MESSAGEML'
    text: "<messageML><b>ALERT</b> - called from a webhook!</messageML>"
}
```

There are other useful methods which can be accessed via robot.adapter e.g.
* `robot.adapter.sendDirectMessageToEmail(email, message)`
* `robot.adapter.sendDirectMessageToUsername(email, message)`