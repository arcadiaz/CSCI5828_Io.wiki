We aim to create a web-based IRC chat client designed specifically for [Twitch](https://www.twitch.tv/) users. In addition to a basic chat box, the web application will provide statistics about the chat designed to enrich the user experience. We plan to have statistics like the # of emotes (Twitch emojis) for a certain number of messages, as well as commonly used words in recent messages. 

We first envisioned that it will look something like this:
![](https://github.com/arcadiaz/CSCI5828_Io/blob/master/iochat.png)

However, we later changed the design to this:
![](https://github.com/arcadiaz/CSCI5828_Io/blob/master/Login.png)
![](https://github.com/arcadiaz/CSCI5828_Io/blob/master/chat.png)

Users will be able to login to a specific channel and interact with the chat while receiving real-time updates about the status of the chat.

We are using Node.js for the server and Express as our web framework. On the frontend, we are using HTML and CSS with some Twitter Bootstrap. We plan to use D3.js for creating real-time graphs.

Our system will be deployed on an Amazon EC2 instance.

We plan to communicate primarily over slack and also in person. 

At the moment, we have not made definitive decisions on roles over the course of the project. 