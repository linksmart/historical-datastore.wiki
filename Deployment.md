Historical datastore can be deployed as a docker container or a standalone application built from  [source](https://github.com/linksmart/historical-datastore).

To run the HDS as a docker container:
```bash
docker run -p 8085:8085 -v $(pwd)/hdsdata:/data linksmart/hds
```
where the flag option -v $(pwd)/hdsdata:/data is optional. The flag -v mounts a /data volume to the host folder $pwd/hdsdata to support persistency. If you want the data to be non persistent across different docker runs, please remove the option "-v $(pwd)/hdsdata:/data" from the command line.

  

For a [configuration](https://docs.linksmart.eu/display/HDS/Configuration) file located at 
```bash
docker run -p 8085:8085 -v $(pwd)/hdsconf:/data:/conf -v $(pwd)/hdsdata:/data linksmart/hds -conf /conf/config-file.json
```
# Deploy from the Source

Please follow the instructions from [README.md](https://github.com/linksmart/historical-datastore/blob/master/README.md) of the source code.