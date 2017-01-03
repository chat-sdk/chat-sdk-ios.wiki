##Installing Modules

Modules are discrete pieces of functionality which can be used to extend the Chat SDK. Modules can add features such as:

+ Additional message types
+ Different authentication methods
+ Features like typing indicators or read receipts
+ New handlers to handle push notifications or file upload

Each feature is stored in a Cocoapod. Features can also be grouped so that each feature represents a subspec.  

When you download a module, first you should unzip the archive. Inside there will be a folder containing a ```.podspec``` file. 

![Folder structure](http://img.chatcatapp.com/chatsdk/module_install_1.png)

In this case, the audio messages module is a submodule of the Chat SDK Firebase module. 

To install the module, navigate to the folder where the Chat SDK is installed. 

If the folder for the pod already exists, add the sub-pod to this folder. Otherwise, paste the pod folder into the ChatSDK folder. 

You should end with a structure like this:

    ChatSDK/
        Core
        ChatUI
        ...
        [Module]        
        or
        [Module]/[Submodule folder]

Next you need to add the pod to the ```Podfile```. 

    pod "[Module Name]", :path => "[Path to module]"

For a submodule:

    pod "[Module Name]/[Sub module name]", :path => "[Path to module]"

###Module Example

For example, the two factor authentication module would look like this:

    ChatSDK/
        TwoFactorAuth/TwoFactorAuth.podspec
        
With the following being added to the ```Podfile```. 

    pod "TwoFactorAuth", :path => "../TwoFactorAuth"

###Submodule Example

For example, the audio messages submodule would look like this:

    ChatSDK/
        ChatSDKFirebase/ChatSDKFirebase.podspec
        AudioMessages/
        
With the following being added to the ```Podfile```. 

    pod "ChatSDKFirebase/AudioMessages", :path => "../ChatSDKFirebase"

###Enabling the module

Next you need to install the module by running this command in the command line. 

    pod install

Once the module is installed, you need to enable it. 

Open the ```BModules.h``` file and uncomment the line associated with the module. 

    // Pods/Development Pods/ChatSDK/Core/Core/Classes/BModules.h
    
    #import <ChatSDKFirebase/AudioMessages.h>
    
This will enable the module. 

### Extra instructions

For some modules extra steps may be required so please read the README.md file that is included with each module. 





