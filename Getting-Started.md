This article explains how to use the plugin to create an interactive game project in Unity. An interactive game enables viewers to directly control the environment in and around streamers' broadcasts by interacting with the UI controls displayed.

* Open the **Mixer** menu and select **Interactive Studio**.
* Create a new project and name it "HelloWorld". Then click **Save**.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-new-project.png)

* Click the **Build** tab at the top of the **Interactive Studio Editor** as shown in the screenshot below:

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-build-tab.png)

* Add a new control. Make sure the control type is set to button (this is the default). Name the button "GiveHealth". This is the string is referenced in the game code.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-create-give-health-button.png)

* Drop the button on the grid.
* Click **Save**.

## Import the SDK to Your Project

Clone the `interactive-cpp` repository.

```
$ git clone https://github.com/mixer/interactive-cpp.git interactive-cpp
```

Copy the `source` directory into your C++ game project (you will likely want to rename it). Add `interactivity.cpp` to your compilation list and include `interactivity.h` to get started.

See the [InteractiveSample](https://github.com/mixer/interactive-cpp/tree/master/samples/InteractiveSample) for an example of how you might handle authorization and connect to an interactive session.