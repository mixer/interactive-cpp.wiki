## Authorization
In order to connect to interactive and create a session you must first get authorization from the user. 
```cpp
// Get an authorization token for the user to pass to the connect function.
std::string authorization;
int error = authorize(authorization);
if (error) return error;
```
See the [Authorization](https://github.com/mixer/interactive-cpp/wiki/Authorization) page for more details.

## Create a session
Create a session by calling `interactive_open_session` with the previously obtained authorization string.
```cpp
// Connect to the user's interactive channel, using the interactive project specified by the version ID.
interactive_session session;
int error = interactive_open_session(authorization.c_str(), INTERACTIVE_ID, SHARE_CODE, true, &session);
if (error) return error;
```
## Register callbacks that you want to handle
You will almost certainly want to handle `on_input` and perhaps some other callbacks such as `on_error` or `on_state_changed`.
```cpp
err = interactive_register_input_handler(session, handle_interactive_input);
if (err) return err;
```
See [Handling Input](https://github.com/mixer/interactive-cpp/wiki/Handling-Input) for more details about how you might handle input from the interactive service.

## Pump interactive
Continuously call `interactive_run` to update state and handle messages from the interactive service. 
```cpp
// Simulate game update loop. All previously registered session callbacks will be called from this thread.
for (;;)
{
	// This call processes any waiting messages from the interactive service. If there are no messages this returns immediately.
	err = interactive_run(session, 1);
	if (err) break;
	std::this_thread::sleep_for(std::chrono::milliseconds(16));
}
```
`interactive_run` takes an `interactive_session` and an `int` as a parameter. The `int` is the maximum number of interactive messages the call should process. This "pumping" design is meant to allow all registered callback handlers to be executed on the thread that calls interactive_run so that you may safely update UI or interact with the rest of your game without worrying about synchronization. Generally we recommend calling interactive_run at least once per frame in order to have input be responsive however you may want to process more than one message per frame if your game design expects to handle lots of input from interactive.
