Open shift can be deployed on your own computer, though don't believe the marketing around "Run OpenShift on your own laptop"! completely,- there are caveats:

* If you run it normally, you need Hyper-V. This means you need Windows Pro.
* If you run it non-normally, you need VirtualBox, and then it runs like dog shit. I haven't tested the performance, so take my statement with a pinch of salt. however, when developing, I want generally want to know if the issues I face are with the code I deploy, rather than with the environment.

On top of that, there are two current versions of OpenShift for your 'at home laptop'

* MiniShift - this is OS version 3. You need to configure a VM for it first (Hyper-V), download and install it on said VM
* Code Ready Containers (CRC) - this is OS version 4. It's the newest version and runs slightly differently, though still expects Hyper-V to run.

In either case, depending on what you want to run make sure you download the right version.