So I made this page after actually setting up, but I don't recall any gotchas really. The instructions on the official site helped me through: [preparing to install](https://docs.okd.io/3.11/minishift/getting-started/preparing-to-install.html). Just follow each one and you'll get it done. The only thing that surprised me was setting up the external network switch in Hyper-V. My network bombed out for a few minutes, which was longer than I expected.

There are a couple of changes you need to make to your PATH too (on Windows). One for the minishift environment, another for the oc command line tools. 
By the way, 'oc' is the abbreviation for the command line tool you'll be using, as well as the web UI that gets installed.

Some sample commands to get started once the command line tools are installed:

`oc login -u system:admin`

The `new-app` adds an application to what ever project you have selected. When you login it'll default you to the one you create first, but you can change it with 

oc project 'project name'

You can find a list of projects by using `oc projects`

Thankfully, OS allows you to import from dockerhub directly, for instance:

`oc new-app zabbix/zabbix-web-nginx-mysql:alpine-5.2-latest`

# Minishift options
The last couple of days I managed to break my instance of Minishfit, and whilst I type this out I still haven't fixed it. However I have learnt a boat load of new commands that may help others:

Output your environment variables that Minishift uses to access your Docker daemon:

`minishift docker-env`


This one adds the `--profile` flag that allows you to switch... profile. It comes with a default profile called 'profile-demo' (which does work as I type this!):

`minishift start --profile minishift`


Another flag that can be used for debugging is `--show-libmachine-logs`:

`minishift start --profile minishift --show-libmachine-logs -v 5`


Add network options to your start command (note that there is a backtick operater at the end of all the lines but may not show up below. I'm using Powershell to run these, backtick allows me to run a multi-line command):

`minishift start 
  --network-ipaddress 172.27.121.101 
  --network-gateway 172.27.121.0 
  --network-nameserver 8.8.8.8 
  --show-libmachine-logs -v 5 `


If you want to access the VM itself, you can login to it using the following default credentials:

login: docker
pass: tcuser
then 'sudo su' to switch to root


To delete your VM:

`minishift delete --force --clear-cache`


To make sure Minishift uses the correct VM, which it should do by default. I think this only applies if you have VMWare and Hyper-V active:

`minishift config set vm-driver hyperv`


Tell Minishift to use a specific Virtual Switch:

`minishift config set hyperv-virtual-switch "Default Switch"`


#Console Access
You can also access the console from another machine on the local network. 
Don't do what I did and try to access it over http - it doesn't work with the default configuration. Instead I went on a goose chase to add in firewall rules and netsh commands to add rules which doesn't work.

In the end, make sure you use https:// to access it along with the port number - it should work. 
Also, use the Ip address of the VM directly from the networked computer, the external Hyper V Network witch you create seems to expose this directly on the local network (which blew my mind).

Finally, I'll add the netsh commands here just in case, as it took me a while to figure out which ones worked

Add a rule to grant access from to the VM Ip and port:
`netsh interface portproxy add v4tov4 listenport=8443 connectaddress=10.0.0.13 connectport=8443

These just reset all rules, and show them to you
`netsh interface portproxy show all
`netsh interface portproxy reset