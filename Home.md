## :busts_in_silhouette:  TarXiv Team

- **Heloise Stevance**: PM, Science Lead, extra coding hands | :telescope: ATLAS 
- **Kyle Hart**: DB Engineer, RSE | :telescope: ASSA-SN
- **Julien Peloton**: Dev Ops, RSE | :telescope:  ZTF
 

---

### Dev Notes: Accessing the Notebook example on the VM

Julien opened the connection between the VM and the world for notebook - this means you can launch and try notebooks directly from the VM

1. First connect to the VM by using port forward. Pick up a port of your choice and run: 

``ssh -L PORT:IPADDRESS:PORT -Y user@IPADDRESS`` (add your ssh key if need be)

2. alk to the notebook folder, and launch: 
``jupyter-notebook --no-browser --port=PORT``

3. Open the URL on your laptop browser: ``localhost:PORT``

