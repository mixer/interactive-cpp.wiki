1. Go to [Interactive Studio](https://mixer.com/i/studio)
2. Create a new project. In the new project dialog, name it "Test" and click Save.

Running the sample:
1. Go to the root of this repro under \Samples\Xbox and open Interactivity.sln. The sample supports Visual Studio 2015 and 2017.
2. Right click on the project called Interactivity.
3. In the project properties, under Configuration Properties > Xbox One, ensure your console IP address is specified in the Remote IP Address field.
4. Press F5 to run the sample.

This sample demonstrates the major features of Mixer. We will go through them in this article.

Creating a health button:
1. In the interactive editor, create a new scene and name it "default".
2. Create a new button. Name the button "giveHealth" and set the Text property to "Give Health".
3. Click save.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-locate-prefab.png)

* Open the **Mixer** menu and select **Interactive Studio**.
* Create a new project and name it "HelloWorld". Then click **Save**.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

* Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below:

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

* Add a new control. Make sure the control type is set to button (this is the default). Name the button "GiveHealth". This is the string is referenced in the game code.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-give-health-button.png)

* Drop the button on the grid.
* Click **Save**.

## Link your game to the Mixer service

* Go to the **Code** tab at the top of the **Interactive Studio Editor**.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-code-tag.png)

* Copy the **Project Version ID** to your clipboard.
* Open the **Mixer** menu and select **Open Mixer Editor**.
* Paste the **Version ID** from the earlier step into the **Version ID** field of the Mixer Editor.
* Go back to the **Code** tab at the top of the **Interactive Studio Editor** and click on the go to **Developer Lab** link.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-get-client-id-value.png)

* In Developer Lab, click on the **Manage OAuth** button to go to the OAuth Clients page.
* On the OAuth Clients page, create a new OAuth client with the following information:
    * Name: MyOAuthClient
    * Website: http://mixer.com
    * Hosts: *.mixer.com
* Copy the **OAuth Client ID** of the newly created client.
* Go back to the Unity editor and open the Mixer Editor. Paste the **OAuth Client ID** into the **OAuth Client ID** field.
* Click on the **Save project information** button to save the settings.


3. Now, go back to the Sample.

3. Create a new button. Name the button "btnVoteNo".
2. Create another new button, name it spark.

