# ActionLib: Server and Clients

## Overview

An ActionServer and Client architecture is in itself a State Machine. This State machine has states such as `waiting`, `executing`, `success`, `timed_out` etc.

When the server is started, and the client has given a goal to the server, the server starts executing the goal.

Throughout the execution of the goal, the server keeps returning feedback to the client.

This feedback is interpreted using a callback function which is declared when the client sends a goal to the server. This feedback keeps the client updated regarding the status of the execution of the goal.

[ActionLib Overview](http://wiki.ros.org/actionlib#Overview)

[Client-Server Interaction](http://wiki.ros.org/actionlib#Client-Server_Interaction)

There are three components of the action specification:
1. Goal
2. Feedback
3. Result
[Components](http://wiki.ros.org/actionlib#Action_Specification:_Goal.2C_Feedback.2C_.26_Result)

## `SimpleActionServer`

The server will always have atleast two functions `execute` and `main`.

- `execute` function

This function takes the goal as the parameter. This function also houses the code for executing this goal and returning the feedback to the client.

- `main` function

The main function simply declares the ROSNode, the server and starts the server.

- Lifecycle

1. Server receives goal
2. Server starts executing goal
3. Server keeps sending feedback to client
4. If server completes goal before timeout, the status of the goal will be set to `success`. It returns a final result and stops executing the goal. (**Note:** The server still keeps running and is ready for new goals to be sent to it)
5. If server can't complete the goal within the timeout, the server will stop executing the goal. And set the status of the task as "timed_out" and send a result to the client.

## `SimpleActionClient`

The client has one function, the `main` function.

In this function, the `SimpleActionClient` is declared.

The goal is sent to the `SimpleActionServer`. And a feedback callback is also declared.

Whenever the feedback is returned from the server, this feedback callback is called with the feedback returned as a parameter.

This feedback maybe appropriately interpreted.

Also, we declare the actions to be done in case the status of the goal is set as `succeeded` or `timed_out`.

## Tutorials

- [Writing the action server](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionServer%28ExecuteCallbackMethod%29)
- [Writing the action client](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient)
- [Running the action server and client](http://wiki.ros.org/actionlib_tutorials/Tutorials/RunningServerAndClient)