# `pfdcm` PACS Query

## Abstract

This page describes how to directly perform a PACS query using `pfdcm`.

## Preconditions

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

# Set the internal values for the PACS host

First, it might be necessary to set the internal parameters for the remote PACS host and associate this information with a specific <tt>service</tt> name. So, let's configure a service called <tt>orthanc</tt> as follows:

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
--jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/service",
                "set":     {
                             "orthanc" : {
                                  "server_ip": "%HOST_IP",
                                  "aet": "CHIPS",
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
In the above, the ``valueReplace`` directive indicates we want to replace the value of some key in the internal settings. the variable to replace is ``%HOST_IP``.  All keys in the settings are searched and each that has value ``%HOST_IP`` is flagged for replacement. This replacement is specified with the ``ENV`` string. In this instance the ``%`` is interpreted to indicate an environment variable. Thus, any key that currently contains ``%HOST_IP`` has this replaced with the value from the environment variable ``HOST_IP``.

We can verify with a quick get call:

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
--jsonwrapper 'payload' --msg '{  "action": "internalctl",
    "meta": {
                "var":     "/",
                "get":      "value"
            }
}'
```
 
# Running an actual PACS Query

Now we are ready to perform an actual PACS Query. 

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg '{  "action": "PACSquery",
    "meta": {
                "query" : {
                   "PatientID": "LILLA-9731"
                         },
                "service" : "orthanc"
            }
}'

```


_--30--_


