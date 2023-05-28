# Life data cycle

The life data cycle can be broken down into four stages: initialization, active state, maintenance, and termination. During initialization, the app is started up and resources are loaded. The active state is when the app receives and sends data in real-time. Maintenance involves updating the app and improving its performance. Finally, when the app reaches the end of its life cycle, it is terminated and all resources and data are released.

# First life data cycle of my app 

For the first deadline, this was my first life data cycle of the app:

[[/images/life.png]]

# Final life data cycle of my app

For the re-sit, I added in a e few things, such as a spinner and this is how the final life data cycle of my app looks like: 

| Event name | Description | Emit | Listen |
| --- | --- | --- | --- |
| history | Sends chat history to joining user | Server | Client |
| message | Sends message | Both | Both |
| get-page | Get recipe | Both | Both |
| next-page | Shows next recipe | Both | Both |
| previous-page | Shows previous recipe | Both | Both |
| spin-request | Sends spin to all users | Client | Server |
| spin-result  | Shows spinning | Server | Client |
