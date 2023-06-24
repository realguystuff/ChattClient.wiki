# Errors
## Key
Frequency:\
1 - Rare; update your client.\
2 - Happens randomly/Happens when user does glitch.\
3 - User error.\
4 - Requires workaround.

## Error CL1
Thrown from: Client.java:44-48\
Frequency: 1\
Description: Attempted to initialize.\
Fixes: Please update your ChattClient, otherwise make an issue if it didn't work.
## Error CL2
Thrown from: Client.java:57-94\
Frequency: 1-2\
Description: Attempted to send a message.\
Fixes: Please seldom use Unicode characters/Update your ChattClient, otherwise make an issue if it didn't work.
## Error CL3
Thrown from: Client.java:106-108\
Frequency: 1-2\
Description: Attempted to read a message.\
Fixes: Ask friends to seldom use Unicode characters/Update your ChattClient, otherwise make an issue if it didn't work.
## Error CL4
Thrown from: Client.java:119-128\
Frequency: 1\
Description: Attempted to close connection from server.\
Fixes: Update your ChattClient, otherwise make an issue if it didn't work.\
Context: ChattClient closes connection from server when ChattClient encounters an error while it is connected to a server. To get more info, please scroll up when you encounter this error.
## Error CL5
Thrown from: Client.java:127-190\
Frequency: 3\
Description: Attempted to connect to a server.\
Fixes: Type the IP correctly, and make sure you didn't type :5000 as it automatically does this.
## Error CL6
Thrown from: Client.java:190-191\
Frequency: 3\
Description: Attempted to authenticate.\
Fixes: If you didn't make an account yet, make one! Otherwise, you might've typed the username or password wrong.
## Error CL7
Thrown from: Client.java:139-140\
Frequency: 1-3\
Description: No console available.\
Fixes: Do not start ChattClient without a console (headless), do not start ChattClient using an IDE console.
## Error D1
Thrown from: Database.java:53-58 (you won't find Database.java here)\
Frequency: 1, 4\
Description: Attempted to end connection of the database.\
Fixes: Mod ChattClient yourself and use your own database/Update your ChattClient, otherwise make an issue if it didn't work.\