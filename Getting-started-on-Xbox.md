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
    // TODO: Replace the Project Version ID with your Project Version ID from Interactive Studio
    const string_t s_interactiveVersion     = L"12345";
```

### Running the Sample
1. In Visual Studio, right click on the project called Interactivity.
2. In the project properties, under Configuration Properties > Xbox One, ensure your console IP address is specified in the Remote IP Address field.
4. Make sure you are in the XDKS.1 sandbox and have a user signed in.
5. Press F5 to run the sample.

### Connecting to interactive
1. Press the Go Interactive button. This will connect the SDK to the Mixer service.
2. Now open a browser and navigate to your channel. It will be https://mixer.com/<your Mixer user name>
3. Press the Give Health button and watch the health counter increment.

To connect to Mixer, you need to:
1. Set the method of authentication. For platforms that support Xbox Live, like Xbox One, this is done with the following code:

```
        m_interactivityManager->set_local_user(user);
```

Where user is an Windows::Xbox::System::User.

2. The next steps is to initialize the InteractivityManager. The InteractivityManager is the primary class you will use for your interactive experience:

```
        m_interactivityManager->initialize(s_interactiveVersion, true);
```

Note: The 2nd parameter indicated whether you also want to connect to the Mixer interactivity service. If you only want to initialize the InteractivityManager, but do not want to connect to Mixer, you can pass false for the 2nd parameter. To connect to Mixer, you can call m_interactivityManager->go_interactive() when you are ready to connect to Mixer.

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

### Disabling buttons, setting cooldowns and progress

There are many ways to limit button input from your viewers. The sample demonstrates each one.

#### Disabling buttons

Buttons can be enabled and disabled. There is a Toggle Enabled button in the sample. This button will toggle the enabled state of all the buttons in the scene. 

The code for this is in the ToggleButtonsEnabledState function in InteractivitySample.cpp:

You can disable a button by getting a reference to the button instance and toggle it's disabled state by calling the set_disabled method.

```
                button->set_disabled(true);
```

#### Cooldowns

Cooldowns cause buttons to be disabled for the specified period of time. The sample demonstrates this with the button labeled Cooldown 5s. Clicking this button will show a 5 second countdown timer to viewers on mixer.com.

The code for this is in the TriggerCooldownOnButtons function in InteractivitySample.cpp:

```
            std::chrono::milliseconds cooldownTimer(5 * 1000);
            button->trigger_cooldown(cooldownTimer);
```

Note: The cooldown time is in milliseconds, not seconds.

#### Progress

You can render a progress visual on the buttons. This is useful if you want to do something like trigger a button after a certain number of clicks from the audience. For each click you can update the progress on the button and when it reaches 100%, trigger an action.

You can see an example of setting progress by clicking the *50% Progress* button in the Sample. This will cause all the buttons on your channel page to show 50% progress.

To see the code that does this, look at the SetProgress function in InteractivitySample.cpp.

```
void Sample::SetProgress(string_t groupId)
```

The sample sets the progress to 50% with the following code:

```
    button->set_progress(0.5);
```

### Scenes

Scenes allow you to change what controls you are showing to your viewers.

1. Go to back to *Interactive Studio*, and the *Build* tab.
2. Create a new scene, call it Scene1.
3. Add a button to the scene. Name it Scene1Button and place it on the canvas. This will help us visually see that a scene change has happened.
4. Click save.
5. Quit and re-launch the sample.
6. Click the Go Interactive button.
7. In the browser, navigate to your channel https://mixer.com/<your channel name>.
8. Click the Change Scenes button. Note: You can't press right, you have to keep pressing down to get to it.
9. Observe the interactive controls change.

### Groups

Mixer allows you to display different controls to different viewers. This is accomplished by putting player in groups and then switching their scenes.

To see an example of how to add a participant to a group, look at the void AddParticipantToGroup function in InteractivitySample.cpp.

The first step is to create a new group. By default, participants in the group will be shown the default screen. An example of group creation is can be found in the InitializeGroupsAndScenes method:

The line that creates the new group is:

```
     std::shared_ptr<interactive_group> group1 = std::make_shared<interactive_group>(s_group1, scene1);
```

In this case, we create a new group and set it's scene to scene1. This means, viewers in that group will see scene1. When you make a new group, the SDK sends a request to the Mixer service to create the group.

```
void Sample::AddParticipantToGroup()
```

Below is the line in the function that puts a viewer in a group:

```
    participant->set_group(smallestGroup);
```

### Sparks

You can assign a spark cost to buttons. Sparks are a site-wide currency that viewers earn by interacting with broadcasters and broadcasting.

1. Go to Interactive Studio.
2. Select the default scene.
3. Show the properties for the GiveHealth button.
4. Set the Spark Cost to 1.
5. Click save.
6. Run the sample and click the Go Interactive button.
7. Navigate to your channel in the browser and press the Give Health button.
8. You will see your Spark count go down by 1.

To see an example of the code that handles the Spark transaction, go to the HandleButtonEvents method in InteractivitySample.cpp.

To deduct Sparks from the viewer, you call the capture_transaction method and pass in the transaction ID from the button event arguments.

```
    m_interactivityManager->capture_transaction(buttonEventArgs->transaction_id());
```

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