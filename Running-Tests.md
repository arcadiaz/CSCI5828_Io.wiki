We are using mocha and chai for testing. Our tests reside in the `test/` directory. 

To run tests:
1. `npm install --global mocha`
2. `npm test`

Tests currently check that the database functions work correctly.

```
C:\Users\Bu Sun\Documents\GitHub\hanbok\CSCI5828_Io\IOchat>npm test

> io-chat@0.0.1 test C:\Users\Bu Sun\Documents\GitHub\hanbok\CSCI5828_Io\IOchat
> mocha --reporter list


  √ #establish_db_connection should be able to establish db connection: 112ms
    #insert message should insert message succesfully: successfully connected
  √ #insert message should insert message succesfully: 400ms
    #retrieve messages should get 0 messages for nonexistent user: SELECT * FROM `messages` WHERE username='doesNotExistUser1' AND channel='testChannel1' AND time_stamp >= NOW() - INTERVAL 5 MINUTE;
successfully connected
  √ #retrieve messages should get 0 messages for nonexistent user: 298ms
    #retrieve messages should get 0 messages for nonexistent channel: SELECT * FROM `messages` WHERE username='user1' AND channel='doesNotExistChannel1' AND time_stamp >= NOW() - INTERVAL 5 MINUTE;
successfully connected
  √ #retrieve messages should get 0 messages for nonexistent channel: 348ms
    #retrieve messages should get inserted message: successfully connected
SELECT * FROM `messages` WHERE username='testUser1524282730214' AND channel='testChannel11524282730214' AND time_stamp >= NOW() - INTERVAL 1 MINUTE;
successfully connected
  √ #retrieve messages should get inserted message: 478ms

  5 passing (2s)

```