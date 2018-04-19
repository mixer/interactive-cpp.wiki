### Exception in PPL Tasks when paused in the debugger  
You may see PPL Task related exceptions while paused on a breakpoint in the debugger. The Mixer connection will disconnect after a period of inactivity. We will address this in future versions of the SDK. For now, we want you to be aware in case you see the behavior.

### Exception in PPL Tasks after clicking the Go Interactive button in the samples    
If you see and exception in PPL Task code after clicking the Go Interactive button that is likely because you have an invalid Project Version ID. You can change the Project Version ID in InteractivitySample.cpp on line 37. You can get your Project Version ID in Interactive Studio, on the Code tab.

### Can't Broadcast from Xbox One
If you cannot broadcast from Xbox One, make sure:
* You are signed in.
* Your game has a Title ID and Service Configuration that you have access to.

**Incidents**    
If you are noticing something that isn't covered by this guide, it's possible there is a site incident. You can check for incidents here: https://status.mixer.com/. Examples include slow response times for APIs or not being able to broadcast.