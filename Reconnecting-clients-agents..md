# Reconnecting clients

Sometimes the need arises to reconnect clients into running sessions (e.g. when a computer/iPad crashes or the participant inadvertently closes the experiment.

This can be achieved via the text field on the client interface when it is started up. Instead of clicking on __BEGIN, just enter the desired client "id"  and hit enter (Note: this is a unique id for each client which is different from the agent id, which starts from 0 is only unique within a session). 

Also worth noteing is that the makeup of the startup page of the client can be altered by modifying the main.html file provided with the client.

## WARNING

Be very carful with this functionality, as it can "steal" other active clients sessions and transfer them to this instance, there are no additional safeguards!
