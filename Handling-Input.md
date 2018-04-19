A handler callback function for the `on_input` callback might look something like this:
```cpp
void handle_interactive_input(void* context, interactive_session session, const interactive_input* input)
{
    ...
}
```
The first parameter, `context` is a pass-through parameter that your code may set in order to retain context between calls since [C++ lambda functions](http://en.cppreference.com/w/cpp/language/lambda) may not be used with this C-style interface that uses function pointers. The second parameter is the current session that you may use to make subsequent calls and the final parameter is a pointer to an `interactive_input` struct.

### Input types
There are currently 4 input types.
* `input_type_key` - When a keyboard shortcut key is used to send a button action.
* `input_type_click` - When a mouse or other pointer (perhaps touch input) is used to send a button action.
* `input_type_move` - When a mouse or other pointer moves within a control such as a joystick.
* `input_type_custom` - Any other type of input.

### Handling joystick input
You might handle joystick input like this:
```cpp
if (input_type_move == input->type)
{
	// Show which user moved the joystick.
	float x = input->coordinateData.x;
	float y = input->coordinateData.y;
	std::cout << participantName << " moved joystick to x: " + std::to_string(x) << " y: " << std::to_string(y) << std::endl;
}
```