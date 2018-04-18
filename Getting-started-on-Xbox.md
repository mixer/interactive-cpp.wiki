### Clone this repo   
1. To get the SDK and sample, clone this repo.

### Creating a new project in Interactive Studio
1. Open the **Mixer** menu and select **Interactive Studio**.
2. Create a new project and name it "HelloWorld". Then click **Save**.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

3. Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below:

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

4. Add a new control. Make sure the control type is set to button (this is the default). Name the button "GiveHealth". This is the string is referenced in the game code.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-give-health-button.png)

5. Drop the button on the grid.
6. Click **Save**.

## Link your game to the Mixer service

1. Go to the **Code** tab at the top of the **Interactive Studio Editor**.
2. Copy the **Project Version ID** to your clipboard.

![](https://github.com/mixer/interactive-unity-plugin/blob/master/documentation/media/images/getting-started-get-project-version.PNG)

3. Go back to the **Code** tab at the top of the **Interactive Studio Editor** and click on the go to **Developer Lab** link.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-get-client-id-value.png)

4. In Developer Lab, click on the **Manage OAuth** button to go to the OAuth Clients page.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-studio-new-oauth.PNG)

5. On the OAuth Clients page, create a new OAuth client with the following information:
    * Name: MyOAuthClient
    * Website: http://mixer.com
    * Hosts: *.mixer.com

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/unreal-studio-new-oauth-2.PNG)

6. Copy the **OAuth Client ID** of the newly created client.
7. Go to the root of this repro under \Samples\Xbox and open Interactivity.sln. The sample supports Visual Studio 2015 and 2017.
8. Go back to the sample project and in the Interactivity project, open the file InteractivitySample.cpp.
9. On line 36, change s_interactiveVersion to your **Project Version ID** from step #2. The Project Version is what
links the SDK to your Interactive Studio project.

```
    #define CLIENT_ID		"<your client id>"
```

### Running the Sample
1. In Visual Studio, right click on the project called Interactivity.
2. In the project properties, under Configuration Properties > Xbox One, ensure your console IP address is specified in the Remote IP Address field.
4. Make sure you are in the XDKS.1 sandbox and have a user signed in.
5. Press F5 to run the sample.

## Next Steps

### Connecting to interactive
### Button input
### Joystick input
### Disabling buttons, setting cooldowns and progress
### Scenes
### Groups
### Sparks

## Additional common next steps
If you are shipping an Xbox One game, we encourage you to take the following steps.

### Share Codes
If you want to share a build of your game with others. For example, you want to give a demo of your Mixer integration to a publisher, we recommend using share codes. Learn how to use share codes [here](https://github.com/mixer/interactive-cpp/wiki/Using-Share-Codes)    

### Test streams
If you are shipping your game on Xbox One and want to test your Mixer integration without others seeing your game, you can use the test streams feature. To get access to Test Streams, send an email with to mixerdevinfo@microsoft.com with the following information:
* Your Xbox Live sandbox
* The mixer channel names of the accounts you will be broadcasting from

Once you have access, you can read more about the feature [here](https://watchbeam.zendesk.com/hc/en-us/articles/115005120666).

### Mixer and Xbox One
If you are shipping a game for Xbox One and doing Mixer, we strongly encourage you to read the [Mixer and Xbox Live](https://github.com/mixer/interactive-cpp/wiki/Mixer-and-Xbox-Live) article. It covers common questions developers run into when trying to develop Mixer integration for an Xbox One game.