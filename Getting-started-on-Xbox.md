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

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-click-code-tag.png)

2. Copy the **Project Version ID** to your clipboard.
3. Go back to the **Code** tab at the top of the **Interactive Studio Editor** and click on the go to **Developer Lab** link.

![](https://github.com/mixer/interactive-unity-plugin/raw/master/documentation/media/images/getting-started-get-client-id-value.png)

4. In Developer Lab, click on the **Manage OAuth** button to go to the OAuth Clients page.
5. On the OAuth Clients page, create a new OAuth client with the following information:
    * Name: MyOAuthClient
    * Website: http://mixer.com
    * Hosts: *.mixer.com
6. Copy the **OAuth Client ID** of the newly created client.
7. Go back to the Unity editor and open the Mixer Editor. Paste the **OAuth Client ID** into the **OAuth Client ID** field.
8. Click on the **Save project information** button to save the settings.
9. Go to the root of this repro under \Samples\Xbox and open Interactivity.sln. The sample supports Visual Studio 2015 and 2017.
10. Go back to the sample project and in the Interactivity project, open the file InteractivitySample.cpp.
11. On line 36, change s_interactiveVersion to your **Project Version ID** from step #2. The Project Version is what
links the SDK to your Interactive Studio project.

### Running the Sample
1. In Visual Studio, right click on the project called Interactivity.
2. In the project properties, under Configuration Properties > Xbox One, ensure your console IP address is specified in the Remote IP Address field.
4. Make sure you are in the XDKS.1 sandbox and have a user signed in.
5. Press F5 to run the sample.
6. Press the Go Interactive button. This will connect the SDK to the Mixer service.
7. Now open a browser and navigate to your channel. It will be http
6. Press the Give Health button and watch the health counter increment.

### Button input

There are two ways to get button input: polling and event based.

#### Polling

To see an example of polling for button state, open InteractivitySample.cpp and go to line 843, you can see examples of getting the current state of a button:

```
        isDown = yesButton->is_up();
        isPressed = yesButton->is_pressed();
        isUp = yesButton->is_down();
```

You can also find an example of getting input by participant:

```
        isUpByMixerID = yesButton->is_up(mixerId);
        isPressedByMixerID = yesButton->is_pressed(mixerId);
        isDownByMixerID = yesButton->is_down(mixerId);
```

#### Events

The SDK does not raise true events. Instead, it returns a list of events that the game engine can raise or do something else with. To see an example of this, you can look at line 288:

```
    std::vector<interactive_event> events = m_interactivityManager->do_work();
```

To see an example of processing those events, you can look at the function HandleButtonEvents on line 762:

```
void Sample::HandleButtonEvents(std::shared_ptr<interactive_button_event_args> buttonEventArgs)
```

### Joystick input

Like buttons, you can get joystick input either through polling for state or through an event-based model.

#### Polling

To see an example of polling for joystick state, open InteractivitySample.cpp and go to line 851:

```
        auto joystick = defaultScene->joystick(L"Joystick");
        m_joystickXReadingLabel->SetText(joystick->x().ToString()->Data());
        m_joystickYReadingLabel->SetText(joystick->y().ToString()->Data());
```

Right below, you can also find an example of reading joystick input by participant:

```
        m_joystickXByParticipantReadingLabel->SetText(joystick->x(mixerId).ToString()->Data());
        m_joystickYByParticipantReadingLabel->SetText(joystick->y(mixerId).ToString()->Data());
```

#### Events

The SDK does not raise true events. Instead, it returns a list of events that the game engine can raise or do something else with. To see an example of this, you can look at line 288:

```
    std::vector<interactive_event> events = m_interactivityManager->do_work();
```

For an example of processing those events, you can look at the function HandleJoystickEvents on line 802:

```
void Sample::HandleJoystickEvents(std::shared_ptr<interactive_joystick_event_args> joystickEventArgs)
```
