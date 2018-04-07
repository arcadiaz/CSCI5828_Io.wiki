We aim to create a web based IRC chat client designed specifically for Twitch users. In addition to a basic chat box, the web application will provide statistics about the chat designed to enrich the user experience. We plan to have statistics like the # of emotes (Twitch emojis) for a certain number of messages, as well as commonly used words in recent messages. 

Our initial prototype (without statistics) looks like this:

![](https://github.com/arcadiaz/CSCI5828_Io/blob/master/iochat.png)

Users will be able to login to a specific channel and interact with the chat while receiving realtime updates about the status of the chat.

We are using node as middleware and HTML and CSS with some Twitter Bootstrap for the frontend interface. We plan to use D3.js for creating real-time graphs.

Our system will be deployed on an Amazon EC2 instance.

We plan to communicate primarily over slack and also in person. 

At the moment, we have not made definitive decisions on roles over the course of the project. For this past iteration, Arcadia worked on establishing the connection with the Twitch IRC and adding a basic frontend chat UI. Bu Sun worked on refining the CSS and deploying the system to the EC2 instance.