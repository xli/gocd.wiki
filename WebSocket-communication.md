### How server push job to agent?

* BuildAssignmentServer#onTimer triggers job plans refresh, then start to find matching job for idling agents that is registered by websocket. 
* Assign work to agent message will be sent asynchronously, thus it won't block #onTimer method.
* Server won't push blank work (NoWork) to agent (PRC behavior).

### How unregistered and disabled agents are handled on server?

1. Server always accepts agent websocket session no matter what agent status is when agent pings server. Hence an unregistered agent will be accepted. This is same logic with RPC version that will accept "getWork" call.
2. Server will send reregister message to agent if it found agent was not registered during the process of matching agents with jobs (similar with current RPC behavior). We don't handle it when websocket session is opened, because agent may become unregistered status if user deleted agent from agent list. So handle it in one place is robust enough and simpler.
3. However, we won't do anything to disabled agents. (agent will get NoWork in current RPC version)
4. Do we really need the complicated SSL certificate management we do today?
  * I try to avoid this discussion by implementing almost exactly same behavior, because of my lag knowledge of these code

### Why Server sends message to Agent in asynchronous mode? And how we'll handle asynchronous sending error?

This is designed for speed up all of processing with agent, especially we don't want to block and fail the process of matching agents with jobs. 

We rely on the way we handle websocket connection and rescheduling hanging jobs to handle sending message IO failures, which may need more test to find out how likely it will happen. 

The sending message failure will be logged by WebSocket onError method.

See question of ["What we do for handling websocket error?"](#what-we-do-for-handling-websocket-error-on-server) for more details of why we can ignore asynch sending message failure.

### When server found an agent lost connection

Server will mark this agent as lost contact and remove it from the agent list for matching agents and jobs.
This may cause server shows agent status "lost contact" temporary if the agent reconnects to server immediately.

### What happened when agent lost websocket connection and is building something?

* Server(AgentRemoteSocket) will receive connection close event and remove websocket session, then mark agent lost contact
* ScheduleService#rescheduleHungJobs (about 5 mins) will reschedule job if agent didn't reconnect.
* Agent reconnect to server building status, and it is still building the original job, if agent didn't restart. The running job should be rescheduled by ScheduleService#rescheduleHungJobs
* If Agent restarted, agent will connect to server with idle status, which will update server side agent status. The running job should be rescheduled when reconnected agent is assigned with a new job.

### What we do for handling websocket error on Server?

We log error and do nothing else. Our other parts of system will handle cases caused by these errors.
We'll go through all possible errors and verify it.

* There are 3 cases for sending messages:
   1. send "cancel", "setCookie": these 2 actions are triggered when agent pings server. Agent pings server periodically, hence these action will be triggered again and safe to ignore error.
   2. send "reregister": server does match agent with jobs periodically, hence this action will be triggered again.
   3. send "assignWork": when this message failed, agent status on server is changed to building and agent status on client is still idle. Hence when agent pings server, agent will be updated to idle status, which is similar case with "when agent is restarted (reconnected to server) just after assigned a new work" (see question [What happened when agent lost websocket connection and is building something?](#what-happened-when-agent-lost-websocket-connection-and-is-building-something) for details).
* Connection idle timeout:
   1. This error will cause connection closed, and mark agent lost contact. And it is same case with Agent stopped if this agent never connected again, or restarted if this agent reconnected later.
   2. Default connection timeout is 1 minute, and it can be changed by system property "go.websocket.max.idle.time".
   3. Agent should ping server within 1 minute. It is 10 seconds right now due to RPC getWork periodical interval setting, we can discuss it later to find a better interval.
* Receive message error: this is agent/client problem, it should not cause any problem as ping failed. And ping is a periodical task, hence it will be recovered if it was temp problem, and it's fine to ignore this error.
* Decode message error: this is server side bug, or mismatch encoding problem between agent and server. It causes agent is never added into waiting new job list (because ping failed), hence nothing we can do to recover, log error.
* Process message error: server runtime error, nothing we can do to recover, log error.

### What we do for handling websocket error on Client (Agent)?

* We do synch sending message, hence any error when sending message will cause error and stop current thread.
* It basically should be similar behavior with RPC version
* log error
* when ping failed, it's fine to ignore it, because ping itself is a periodical task
* when reportCurrentStatus, reportCompleted, or reportCompleting failed during running job, it will fail the job running thread and agent will be set to idle status

### How we convert BuildRepositoryRemote#isIgnored(JobIdentifier jobIdentifier)?

* Is ignored will check given job status, if it is canceled or rescheduled then return true.
* So, new implementation will change to monitor JobRunner isCancelled status.
* Then server will push Cancel message to agent if job is cancelled or rescheduled.
* The worst case is agent run job finished because cancel failed or before agent received cancel message, which in theory also happens in RPC mode.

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