> This is in the planning state.

Web based Remote Desktop Client for Linux desktops

Basic idea:

- Any JavaScript capable browser
- `python3`
- `x11vcn`
- `Browser -> http://linux:port/ -> Authentication -> Remote Desktop`
- Or (`12345` is just an example):  
  `ssh -L 12345:127.0.0.1:port user@linux`  
  `Browser -> http://127.0.0.1:12345/ -> Remote Desktop`


# It's Corona Time

With Remote work some of the people face following problem:

- They only have a Windows 10S laptop with VPN
- They have no Admin rights to install additional software
- And they need to access a Linux desktop

Well, actually it's not their problem.  It's mine.  As I am the Linux Admin who needs to give them access.

An additonal problem is, that I could install some RDP compatible thingie to give them access with the Microsoft protocol.
However this adds another problem:  The Linux install is in a secured environment and it is about testing.
So it is not a good thing to change the test parameters of an install by installing additional software into the test subject.

You can fix this by hopping.  But this is clumsy.

The most easy thing would be:

- A WebService running in Python 3
- NoVNC.js which is served by this WebService
- The WebService also provides WebSocket
- Client Certificate or token based authentication

This way only a Web Browser is needed to access the Remote Desktop.


## SSL problem

SSL needs a certificate.  Something I cannot provide as self signed certs are not a solution, they are the problem.

Hence it must be done on plain HTTP.  But it also should be encrypted.  Sigh.


## What I probably do

### Leave encryption away

This is probably what I do first.  Just get it running.

### Do encryption myself

There are encryption libraries out there which can be used to enable an encrypted connection on top of WebSockets.

### AsmJS

A VM served by the WebService, talking to the WebService and running the VNC client.  Wohoo, this has potential.

