The simple-text-html server is preconfigured to run only through the "Tor" network.

If you want to use this server through the clear web or in a local network you should do the following:

1) In `Main.purs` change the line 

`import Node.Express.App (App, listenHostHttp, get, post, useOnError, useAt)` 

to 

`import Node.Express.App (App, listenHttp, get, post, useOnError, useAt)`

2) Also in `Main.purs` change the line 

`listenHostHttp (app db) port "127.0.0.1" \_ ->` 

to 

`listenHttp (app db) port \_ ->`

3) Rebuild the program.
