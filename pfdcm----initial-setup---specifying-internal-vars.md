# 1. `pfdcm` initial setup / specifying internal vars

## Abstract

This page describes how to use configure some aspects of the `pfdcm` service. Specifically, it describes how to setup the parameters for a remote PACS host, how to specify location of certain executables, and how to write/configure the `xinetd` service file.

## Preconditions

* `xinetd` on the system running ``pfdcm`` -- be it a container or "on the metal".

* A <tt>HOST_IP</tt> environment variable that denotes the IP of the host housing the service. In Linux, you can do:

```bash
export HOST_IP=$(ip route | grep -v docker | awk '{if(NF==11) print $9}')
```

* Make sure that ``pfdcm`` has been started (see [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm-startup) for more info)

```bash
pfcon --forever --httpResponse
```

* Have the following information pertaining to the remote PACS server:
  * IP
  * port
  * AETITLE
  * CALLED AETITLE

# Set the internal values specifying the remote PACS host

First, it might be necessary to set the internal parameters for the remote PACS host and associate this information with a specific <tt>service</tt> name. So, let's configure a service called <tt>orthanc</tt> as follows:

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
--jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/PACS",
                "set":     {
                             "orthanc" : {
                                  "server_ip": "%HOST_IP",
                                  "aet": "CHIPS",
                                  "aet_listener": "CHIPS",
                                  "aec": "ORTHANC",
                                  "server_port": "4242"
                               }
                           }
            }
}'
```

Here, the <tt>%HOST_UP</tt> string will be parsed to set to the corresponding value in the environment. This of course assumes that the PACS server is running on the same host as the `pfdcm` service itself.

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
--jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "%HOST_IP",
                "valueReplace": "ENV"
            }
}'
```
In the above, the ``valueReplace`` directive indicates we want to replace the value of some key in the internal settings. In this case, we examine all the key *values* for hits of ``%HOST_IP``.  All keys that contain this string are flagged for replacement. This replacement is specified with the ``ENV`` string, which means search the space of environment variables for a variable called <tt>HOST_IP</tt> and use this value in each of the flagged keys.

# Set a remote PACS directly from the command line

The above calls can be instantiated directly at run time by starting the server with

```bash
./pfdcm --forever --httpResponse --startlistener --setPACS \
'{
    "orthanc" : {
        "server_ip": "%HOST_IP",
        "aet": "CHIPS",
        "aet_listener": "CHIPS",
        "aec": "ORTHANC",
        "server_port": "4242"
    }
}'
```

Multiple PACS targets can be set concurrently from the command line, for example:

```bash
./pfdcm --forever --httpResponse --startlistener --setPACS \
'{
    "orthanc" : {
        "server_ip": "%HOST_IP",
        "aet": "CHIPS",
        "aet_listener": "CHIPS",
        "aec": "ORTHANC",
        "server_port": "4242"
    },
    "orthanc2" : {
        "server_ip": "%HOST_IP",
        "aet": "CHIPS2",
        "aet_listener": "CHIPS2",
        "aec": "ORTHANC",
        "server_port": "4343"
    }
}'
```



# Get internal variable tree state

The internal variable tree state can be verified with a quick get call:

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
--jsonwrapper 'payload' --msg '{  "action": "internalctl",
    "meta": {
                "var":     "/",
                "get":      "value"
            }
}'
```
 
# Setting a simple internal variable.

It might be necessary to set some more simple internal variables, too. For example, the ``findscu`` variable. The default is ``/usr/local/bin/findscu`` however on non-containerized systems it might ``/usr/bin/findscu``.

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
--jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/bin/findscu",
                "set":     "/usr/bin/findscu"
            }
}'
```

_--30--_


