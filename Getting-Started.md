This article explains how to use the plugin to create an interactive game project. An interactive game enables viewers to directly control the environment in and around streamers' broadcasts by interacting with the UI controls displayed.

* Open the **Mixer** menu and select **Interactive Studio**.
* Create a new project and name it "HelloWorld". Then click **Save**.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

* Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below:

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

* Add a new control. Make sure the control type is set to button (this is the default). Name the button "GiveHealth". This is the string is referenced in the game code.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-give-health-button.png)

* Drop the button on the grid.
* Click **Save**.

## Adding the SDK to Your Project

Clone the `interactive-cpp` repository.

```
$ git clone https://github.com/mixer/interactive-cpp.git interactive-cpp
```

### Running the Sample

Open the [InteractiveSample](https://github.com/mixer/interactive-cpp/tree/master/samples/InteractiveSample) solution.

Update your `CLIENT_ID` and `INTERACTIVE_ID` in [InteractiveSample.cpp](https://github.com/mixer/interactive-cpp/blob/master/samples/InteractiveSample/InteractiveSample.cpp).  You can obtain your `CLIENT_ID` [here](https://mixer.com/lab/oauth) and your `INTERACTIVE_ID` on the CODE tab of your interactive project [here](http://mixer.com/lab).

Run the project. It will launch a command window that will give you provide output of the input provided from your channel.

### Adding to Your Game

Copy the `source` directory into your C++ game project (you will likely want to rename it). Add `interactivity.cpp` to your compilation list and include `interactivity.h` to get started.

## Connecting to interactive

See the [Connecting to Interactive](https://github.com/mixer/interactive-cpp/wiki/Connecting-to-Interactive) page for details on how you can use the C++ API to create an interactive session.

