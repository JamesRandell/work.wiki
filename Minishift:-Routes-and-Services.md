This is one that confused me for a while, but so far along my journey of discovery:

Services expose you application past the container they run in. A Route can then connect with said service to allow external access to your application via TCP/HTTP/HTTPS etc.

#Service
I use a service to tell everyone what ports are available to connect via. I also use it to say what's inside the container (like exposed ports). For example, when you spin up an application it typically auto creates a service for you. If you take a look a the YAML config file you'll see the internal port (spec -> ports -> targetport) paired with it's external port (spec -> ports -> port)

#Route
I use Routes to expose my application to the wider network. The route connects to a service, which in turn is linked with an application/pod (or deployment which is kind of the combination of the two).