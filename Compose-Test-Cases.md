As is it very hard to compose your test cases from a combination of bot.hears / bot.says instructions to the test runner, TestMyBot is able to run your test cases from previously recorded conversations. The conversations are loaded from simple text files. The conversation files should be included in your project and added to your source code control, just as with other test specs (usually to folder ./spec/convo/*.convo.txt).

## Convo files
See [Botium Wiki](https://github.com/codeforequity-at/botium-core/wiki/Botium-Scripting) for instructions how to compose the convo files.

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
