What is Redux?

The official documentation for Redux reads:
"Redux is a predictable state container for JavaScript apps."

Why use Redux?
As you already know, questions like “Why should you use A over B?” boil down to your personal preferences.

I have built apps in production that don’t use Redux. I’m sure that many have done the same.

For me, I was worried about introducing an extra layer of complexity for my team members. In case you’re wondering, I don’t regret the decision at all.

Redux’s author, Dan Abamov, also warns about the danger of introducing Redux too early into your application. You may not like Redux, and that is fair enough. I have friends who don’t.

That being said, there are still some very decent reasons to learn Redux.

Further: https://www.freecodecamp.org/news/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6/

Test React Reducers with Jest:

points loved about Jest:
- I wanted some framework which could be easily setup and start testing. i.e spend minimum time to setup the framework for my project.
- Ability to run tests in parallel. This is where Mocha loses the battle for me. Well for this example running the tests in parallel is trivial. But for a huge app with lot of tests, it will be quick if the tests could run in parallel.
- Snapshot testing. This is a really cool feature I like. This helps me in reducing the number of tests I have to write as I just create a snapshot and if anything changes in my component, I will get an error when the snapshot is generated the next time.
- Jest uses Jasmine for assertion and since I have used Jasmine earlier, it was easy to write tests for me.
- Code coverage is available right out of the box.
- In-built Manual mocking (Haven’t tried yet)

Further: 
- https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9
- https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1