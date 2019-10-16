The Different Parts of a React Native App
First, we need to understand what goes into a React Native app. There are two things:

The native code
The JavaScript code

The native code manages, well, the native stuff. It’s written in Objective-C (iOS) or Java (Android), and you’ll rarely have to work with it and even when you do it will likely be minor work.
Though you as an app developer rarely touch it that doesn’t mean it’s a minor piece of a React Native app — it’s a large piece of the puzzle. What React Native does is take your JavaScript and use that logic to interact with the native code. In short: React Native exposes many native APIs to us.
The JavaScript code, on the other hand, is where you’ll spend most of your time. You use different APIs (be them core React Native or from a third party package) to interact with the underlying native implementations.


Further: 

https://medium.com/react-native-training/understanding-react-native-deployments-6e54157920b7
https://medium.com/the-react-native-log/checklist-to-deploy-react-native-to-production-47157f8f85ed
https://facebook.github.io/react-native/docs/platform-specific-code