
## Usage manager

An usage example can be found here: https://r4ulcl.com/posts/using-ntask-to-distributed-tasks/

I recommend the following configuration:
- Manager:
  - Execute the manager in a docker compose in the manager sever.
- Worker:
  - Create a new Dockerfile installing the needed tools in the docker for the workers.
  - Create a VPS, install all the tools and nTask and execute it there.
  - If you want to execute external tools in docker you cant share the docker.sock with this docker and execute any docker from the nTask docker. 

### Manager flags 

  - `-c`, `--configFile` string      Path to the config file (default: manager.conf)
  - `-f`, `--configSSHFile` string   Path to the config SSH file (default empty)
  - `-s`, `--swagger`: Enables the Swagger endpoint (/swagger) to access API documentation and interact with the API using its UI.


### Docker compose

Once the configuration files have been modified. To run nTask in manager mode the easiest way is to run the docker compose manager as follows. 

``` bash
docker compose up manager -d
```

### Binary 

To start the manager, run the executable:

``` bash
$ ./nTask manager
```

The manager will read the configuration file, connect to the database, and start listening for incoming connections on the specified port.

## Usage worker

The best way to deploy workers is to close a base image and duplicate it as needed. The easiest option to modify later is to install nTask and the tools directly on the VPS. 

### Worker flags 

  - `-c`, `--configFile` string      Path to the config file (default: worker.conf)

### Docker compose

Once the manager is up, we can run the following docker compose on each worker instance

``` bash
docker compose up worker -d
```

### Binary 

``` bash
$ ./nTask worker
```

### Custom Dockerfile

Edit the `./worker/Dockerfile` file adding the needed tools for the modules. You can also modify the docker image, the default one is Kali. 
