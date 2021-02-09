Welcome to the 13_p2p_messenger_gui wiki!

For fear of jumping the gun or walking into a chicken/egg situation this page will outline the initial thoughts and steps for the project. I believe that is important to hash out a some kind of design before getting too carried away with putting code together.

# **Overview**
Main project scope is to produce a point to point messenger, without a centralised server (that would host the actual chat session).

_I am unsure whether this rules out some form of centralised user repository that could host client records; this would be updated by the clients and make reconnection much simpler. I think this will become part of the project for practical reasons. To keep within the P2P scope, it could be made so that other than storing users and network configs the server did not play a part in the actual chat session functionality. To reinforce this, users would need to coordinate with each other to allow subsequent communication sessions to be initiated._

## **Roadmap**
Initial steps are to flesh out the concept and put together a design based on the objective.

Immediate constraints that need to be considered are as follows:
GUI - The application will need to have an interface that incorporates client configuration (user/network), chat interaction (chat feed/submit message), address book (manage contacts, active contacts). 
P2P - Being point to point in nature, the application itself will need to be able to play the role of client/server. Thus it will need to be able to dial out to other clients and be actively listening to incoming connections.

From the above I came up with a an initial three pane window design:

**Left pane** - Would contains local configuration options/variables (username/email, network config, logging settings)
**Middle pane** - Would contain the chat window, with the new message area and submit/send button with it.
**Right pane** - Would contain details of the active chat participants, known participants (i.e address book) and the functionality to invite clients / dial them on opening a new session.


# **Features**

## **Basic feature set**
My target base level for this project would be implementation of the following features.
- LAN level (Lateral communication between two clients on separate hosts within the same LAN.)
- GUI (A form based user interface that is both usable and functional.)
- Auto-detect Network Config (An )
- chat functionality

## **Potential Features**
The following are nice roadmap features 
- WAN level
- Encryption (messages/logs)
- Group chat
- User login (To protect a users local client records/sessions/identity, and their centralised network data.)
- Multiple concurrent chat sessions (perhaps a tabbed chat window.)
- Centralised Address Repository (A server element that stores the client contact configs. Would also be updated by the client application on login with their most recent network config.)

# **Problems/Obstacles**
The following are conceptual obstacles that will need to be overcome, these are just initial thoughts and I am sure they will grow over time.

**Problem:** Without a centralised server, how do clients find each other? (Even at LAN level where they could potentially communicate in person).

**Possible Solution:** Immediate thought would be to use email, include a button to Invite target to chat using current sender configuration.

***

**Problem:** No central/dedicated server host.

**Solution:** The application will have to be able to act as both client/server depending on who initiates the session.

***

**Problem:** In a group chat situation, who can invite/allow additional clients?

**Possible Solution:** In 1 to 1/A to B situation, B will have A's details, so can invite new clients. However it seems sensible that A, being the host should have control over new connections.

***

**Problem:** Over time the network details of each client will change (LAN/WAN DHCP) and there is easy no way to preserve these or update them. Thus the stored client details are only good for a short period of time.

**Possible Solution:** ???? / Current workaround is that the users exchanging network configs prior to each session. Would need a centralised 
