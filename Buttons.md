Buttons are the most commonly used control.  You can use these for various actions.

```
	// Register a callback for completed transactions.
	err = interactive_register_transaction_complete_handler(session, [](void* context, interactive_session session, const char* transactionId, size_t transactionIdLength, unsigned int errorCode, const char* errorMessage, size_t errorMessageLength)
	{
		if (!errorCode)
		{
			// Transaction was captured, now execute the most super awesome interactive functionality!
			std::string controlId = controlsByTransaction[std::string(transactionId, transactionIdLength)];
			if (0 == strcmp("GiveHealth", controlId.c_str()))
			{
				std::cout << "Giving health to the player!" << std::endl;
			}
		}
		else
		{
			std::cerr << errorMessage << "(" << std::to_string(errorCode) << ")" << std::endl;
		}

		controlsByTransaction.erase(transactionId);
	});
```