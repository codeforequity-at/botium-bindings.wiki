As is it very hard to compose your test cases from a combination of bot.hears / bot.says instructions to the test runner, TestMyBot is able to run your test cases from previously recorded conversations. The conversations are loaded from simple text files. The conversation files should be included in your project and added to your source code control, just as with other test specs (usually to folder ./spec/convo/*.convo.txt).

## Convo Files
We made a strong decision to not use any standard file format like JSON or XML for writing the test cases, as they should be kept extremly simple. It should be so simple that everyone could compose the conversation files manually. Here is an example for a simple test conversation:

    Call Me Captain
    A simple Test Case 

    #me
    hello

    #bot
    Try: `what is my name` or `structured` or `call me captain`

    #me
    call me captain

    #bot
    Got it. I will call you captain from now on.

    #me
    who am i

    #bot
    Your name is captain

The semantics are simple:
* The first line is the name of the test case
* The second line up to the first line starting with # is an optional description text
* A line starting with #me will send the following text to your Chatbot
  * Anything following will be the channel to send to - for example: #me #private will send the message to the private channel (Slack only)
* A line starting with #bot will expect your Chatbot to answer accordingly
  * Anything following will be the channel to listen to - for example: #bot #general will wait for a message on the #general-channel (Slack only)
  
That's it. 

## Structured Messages
Actually, for sending structured messages, you can include the message content in this conversation files as well:

    #bot
    {
        "message": {
            "attachment": {
                "type": "template",
                "payload": {
                    ....
                }
            }
        }
    }

    #me
    {
        "postback": {
            "payload": "White T-Shirt"
        }
    }


## Capture & Replay Tools
Especially with structured messages, it can become uncomfortable to write those conversation files manually. TestMyBot contains two emulators to support you with writing your conversation files:

### Browser Emulator
The TestMyBot Browser Emulator provides a simple browser interface to record and organize your test cases, and to interact with your Chatbot.

![TestMyBot IDE](docs/screenshots/ide_demo.png)

Running it is simple:

    $ node node_modules/testmybot/emulator-browser.js

It will show all test cases from the ./spec/convo/-Folder and will write new conversations to this directory as well.

### Console Emulator
The TestMyBot Console Emulator is a basic command line interface to your Chatbot running within TestMyBot. You can record and save your conversation files.

![TestMyBot Chat](docs/screenshots/chat.png)

Installation and running it is simple:

    $ node node_modules/testmybot/emulator-console.js

## Running the conversation files

You have to advice the TestMyBot library within your test specification how to add test cases to your test runner. In the following example, you advice it to add the test cases to Jasmine - just place this code in the file spec/testmybot.spec.js:

	const bot = require('testmybot');
	bot.helper.jasmine().setupJasmineTestSuite(60000);

There are helpers available for Jasmine and Mocha (see [samples](https://github.com/codeforequity-at/testmybot/tree/master/samples)), but TestMyBot actually is agnostic about the actual test runner you are using. The example above can be adapted to other test runners easily.
