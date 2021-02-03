My journey into containers has been a rocky one. From a cursory glance the container ecosphere makes since. You have Docker containers which functions to bundle up a small piece of functionality from maybe multiple applications into one, convenient package. This package can be distributed on to multiple platforms via Windows or Linux containers (which is something different and not something I've yet to delve into).

Next we have orchestration which is where the haze sets in. Again on the outside it's simple - orchestration is a mechanism to control how containers are deployed. In steps Kubernetes.

On top of that, we have Minishift. This is the management layer that controls Kubernetes. It allows you to automate deployments in Kubernetes, but more importantly it wraps up a whole bunch of other features into the system like pipeline builds etc.

So now that's all out of the way, I've got a few commands below which I've been running to sort out my Minishift problems.

Config related commands:
``
--Check out the config file. I used this to figure out what clusters I have that Minishift created
kubectl config view

--Not sure exactly what this shows, but it returns a record of something
kubectl get all

--Just returns the host connection. I don't use this information anywhere that I know off
kubectl cluster-info

--How to delete a cluster!
kubectl config unset clusters.<name of cluster>
`
