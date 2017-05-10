When adding the Chat SDK to your project you need to ensure that it has been correctly added to your podfile. This will depend on where and how you add it to your project so this tutorial will be explaining how to do it.
 
Chat SDK structure:
This is the best place to start for this explanation as it is worth understanding how Chat SDK fits together. You will see a number of different files:

**ChatSDK:** This folder contains the complete Chat SDK code. If you look inside you will see a number of folders. These folders are the separate chat modules. Each contains a specific type of code which has been split apart for simplicity.
**ChatSDKFirebase:** This folder probably only contains a podspec. It is used for if you want to add additional features to the Chat SDK. You would then add the typingIndicator feature to this folder to quickly enable the functionality
**ChatSDKModules:** This folder is used for adding specific functional modules to the Chat SDK

The most important folder to be aware of is the ChatSDK folder as this contains all the standard code for the chat. This folder contains module folders for each area of the code and you will see each folder contains an individual podspec.

Linking the podfile and the pod spec

I will give you a brief overview here.

The Chat SDK is changing slightly as we make improvements, the basic structure stays the same although the folders might change slightly, this means although a video might not be identical to what your are reading it still have the same idea.
Download and add the Chat SDK to your project as normal - I have updated the tutorial. I would recommend just changing the folder name to ChatSDK and adding the entire project
Now you need to create a direct link from your project podfile to the podspecs. They are contained in the ChatSDK folder and then in each of the ChatSDKCore, ChatSDKCoreData etc. See below image:

screen shot 2017-05-09 at 15 53 30

Remember to use ../ to go out of a folder and the folder name to go into one.

For example check out the example project below:

screen shot 2017-05-09 at 15 54 45

We want to do the following:

Go out of our project folder: ../
Go into our ChatSDK folder: ChatSDK/
Go into the next ChatSDK folder: ChatSDK/
Go into the appropriate module folder: ChatSDKCore/
We have now found our podspec
This means the podfile should look like this:

  pod "ChatSDKCore", :path => "../ChatSDK/ChatSDK/ChatSDKCore"
  pod "ChatSDKUI", :path => "../ChatSDK/ChatSDK/ChatSDKUI"
  pod "ChatSDKCoreData", :path => "../ChatSDK/ChatSDK/ChatSDKCoreData"
  pod "ChatSDKFirebaseAdapter", :path => "../ChatSDK/ChatSDK/ChatSDKFirebaseAdapter"
You can see the path is showing the podfile the correct directions to the podspec.

I will be putting together a video to show this but hopefully this should give you a better idea.

We recommend using the master version of the code even if it takes a bit more time to get your head round.

Let me know if you have any further questions/issues and I'll do my best to help you out,

Simon