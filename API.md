* testmybot.beforeAll(config) - builds Docker networking and containers from your configuration
  * config (optional) - you can pass an optional configuration argument (merged into other configuration)
  * returns a bluebird Promise
* testmybot.afterAll() - removes Docker networking and containers
  * returns a bluebird Promise
* testmybot.beforeEach() - starts Docker containers and waits until online
  * returns a bluebird Promise
* testmybot.afterEach() - stops Docker containers
  * returns a bluebird Promise
* testmybot.hears({ messageText, sourceData, sender, channel, sourceData }) - send a text (or structured content) to your chatbot
  * messageText - text
  * sourceData - structured content
  * sender (optional) - sender of the message
  * channel (optional) - the channel to send your message to (Slack only). You can mock parallel conversations with multiple users
* testmybot.says(channel, timeoutMillis) - receive a text (or structured content) from your chatbot
  * channel (optional) - receive for this channel (Slack only)
  * timeoutMillis (optional) - timeout when not receiving anything (default: 5000)
  * returns a Promise, which resolves to the the received message. 