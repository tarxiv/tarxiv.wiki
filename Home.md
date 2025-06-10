## :busts_in_silhouette:  TarXiv Team

- **Heloise Stevance**: PM, Science Lead, extra coding hands | :telescope: ATLAS 
- **Kyle Hart**: DB Engineer, RSE | :telescope: ASSA-SN
- **Julien Peloton**: Dev Ops, RSE | :telescope:  ZTF
- **Jack Leland**: Dev Ops, RSE
- **Fabian Schneider**: AstroColibri
 
## :dart: Our First Target - TarXiv 0.1

It should:

* Ingest new TNS object routinely
* Grab and concatenate relevant Lightcurve and Metadata from ASAS-SN, ZTF, ATLAS (and TNS)
* Have robust suite of tests
* Have a basic API
* Have a basic front-end
* Have an autonomous email client (remove gmail)
* Have a couple of scripts/notebooks showing scientific use (grabbing data, plotting lightcurves, basic queries)

---

## Dev Notes

### Accessing the Notebook example on the VM

Julien opened the connection between the VM and the world for notebook - this means you can launch and try notebooks directly from the VM

1. First connect to the VM by using port forward. Pick up a port of your choice and run: 

``ssh -L PORT:IPADDRESS:PORT -Y user@IPADDRESS`` (add your ssh key if need be)

2. alk to the notebook folder, and launch: 
``jupyter-notebook --no-browser --port=PORT``

3. Open the URL on your laptop browser: ``localhost:PORT``

### Front End considerations
2025-06: HFS Asked on astrocolibry/tarxiv slack if [SkyPortal](https://skyportal.io/) is something we should be looking into for front end. Unanimous reaction from Fabian, Julien and Kyle was no - it's too complex for what we need. Fabian made the sound remark to **build an API first** tool.  

