Authentication to Mixer is different depending on where your game is running. The table below will help you understand how authentication works on each platform.

The C++ SDK takes an authentication token as a parameter to the Initialize method. You are free to supply either of these tokens:
* An Xbox Live token
* A Mixer OAuth token

We recommend using an Xbox Live token if your game is already integrating with Xbox Live and would have the token conveniently available.