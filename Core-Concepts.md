* Creating custom namespace and assign a pod to it
* Create all types of run
* Describe with multiple types
* Create a pod and describe + logs + env
* Hit a running pod
* Logs of previous pod
* Create a pod with remove and without remove
* 

Because you’re not supposed to group multiple processes into a single container, it’s
obvious you need another higher-level construct that will allow you to bind containers
together and manage them as a single unit. This is the reasoning behind pods.

`kubectl explain pods`
`kubectl explain pod.spec`