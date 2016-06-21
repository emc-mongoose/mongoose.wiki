# Environment
* JRE 7+
* OS open files limit is higher than the specified concurrency level

# Download
The latest stable build may be obtained from the GitHub Releases:

https://github.com/akurilov/mongoose/releases

# Deployment
Copy the tar-file to a proper directory and untar the file:
```bash
tar xvf mongoose-<VERSION>.tar
```
This command extracts the contents of the distribution into the directory ./mongoose-<VERSION> which will contain several directories and files. One of the files must be mongoose.jar.

## Docker
* Get the latest version
```bash
docker pull mongoose
```
* Launch the load server
```bash
docker run -d --name mongoose-server --net host mongoose server
```
* Launch the load client
```bash
docker run -d --name mongoose-client --env 'JAVA_TOOL_OPTIONS=-Dstorage.addrs=10.249.249.235,10.249.249.236,10.249.249.237,10.249.249.238 -Dload.servers=10.249.248.235,10.249.248.236,10.249.248.237,10.249.248.238 -Dload.threads=40 -Ditem.data.size=10KB -Dauth.id=wuser1@sanity.local -Dauth.secret=r+prABmbCjMQLvRh4JwHE9Ua2j4ktwKT49dZeVp4 -Drun.mode=client' mongoose
```

* Look for the launched containers
```bash
docker ps
CONTAINER ID        IMAGE                                       COMMAND                CREATED             STATUS                 PORTS             NAMES
780f6384eb6e        mongoose        "java -jar /opt/mong   10 days ago         Up 4 weeks                               mongoose-client    
2ed4f3778960        mongoose        "java -jar /opt/mong   4 weeks ago  
```

* Stop/resume
```bash
docker stop mongoose-client
docker start mongoose-client
```

* Take a look into the logs
```bash
docker logs --tail 100 -f mongoose-client
```

* Remove the container
```bash
docker rm mongoose-client
```

* Use with Mongoose high-level CLI
```bash
docker run --rm 10.247.101.20:5000/mongoose --ip 10.77.33.110 --user wuser1@sanity.local --secret g9yWv/uuso+YpPYRYmB2mwwBbyftmE1Rn2IRWZf+ --write --count 10000
```

# Test Execution


# Metrics

# Standard Output

# Logs
