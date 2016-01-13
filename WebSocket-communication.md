### How server push job to agent?

* BuildAssignmentServer#onTimer triggers job plans refresh, then start to find matching job for idling agents that is registered by websocket. 
* Assign work to agent message will be sent asynchronously, thus it won't block #onTimer method.
* Server won't push blank work (NoWork) to agent (PRC behavior).

### How unregistered and disabled agents are handled on server?

Server always accepts agent websocket session no matter what agent status is when agent pings server. 
Server will send reregister message to agent if it found agent was not registered during the process of matching agents with jobs (similar with current behavior). We don't handle it when websocket session is opened, because agent may become unregistered status if user deleted agent from agent list.
It is more robust way to handle unregistered agents.
However, we won't do anything to disabled agents.

### Why Server sends message to Agent in asynchronous mode?

This is designed for speed up all of processing with agent, especially we don't want to block and fail the process of matching agents with jobs. We rely on the way we handle websocket connection and rescheduling hanging jobs to handle sending message IO failures, which may need more test to find out how likely it will happen. The sending message failure will be logged by WebSocket onError method.

### When server found an agent lost connection

Server will mark this agent as lost contact and remove it from the agent list for matching agents and jobs.
This may cause server shows agent status "lost contact" temporary if the agent reconnects to server immediately.

### What happened when agent lost websocket connection and is building something?

* Server(AgentRemoteSocket) will receive connection close event and remove websocket session, then mark agent lost contact
* ScheduleService#rescheduleHungJobs (about 5 mins) will reschedule job if agent didn't reconnect.
* Agent reconnect to server building status, and it is still building the original job, if agent didn't restart.
* If Agent restarted, agent will connect to server with idle status, which will update server side agent status.

### What we do for handling websocket error?

* log error
* Not sure what else we can do, seems we should not do anything.

### How we convert BuildRepositoryRemote#isIgnored(JobIdentifier jobIdentifier)?

* Is ignored will check given job status, if it is canceled or rescheduled then return true.
* So, new implementation will change to monitor JobRunner isCancelled status.
* Then server will push Cancel message to agent if job is cancelled or rescheduled.

### Multiple agents at same machine

* No extra configuration needed, tested

### Toggle for turn on agent websocket communication

There is no toggle on Go server, always available.
Go Agent: add GO_AGENT_SYSTEM_PROPERTIES: -Dgo.agent.websocket.enabled=Y

### Other system environment variables:

Server and Agent should use same configuration:
* go.websocket.max.idle.time, default 60 seconds
* go.websocket.max.text.message.size, default 128K

### Server behind an http proxy 

Not test yet.
