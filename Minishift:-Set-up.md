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
