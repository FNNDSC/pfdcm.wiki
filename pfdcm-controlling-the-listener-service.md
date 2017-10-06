# `pfdcm` controllling the listener service

## Abstract

This page describes how to use `pfdcm` to control a DICOM listener service. This service is managed by `xinetd`, which manages a listener that intercepts communication sent from a remote PACS host. In the context of this system, the listener is a separate python app called ``px-listen``.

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
In the above, the ``valueReplace`` directive indicates we want to replace the value of some key in the internal settings. In this case, we examine all the key *values* for hits of ``%HOST_IP``.  All keys that contain this string are flagged for replacement. This replacement is specified with the ``ENV`` string, which means search the space of environment variables for a variable called <tt>HOST_IP</tt> and use this value in each of the flagged keys.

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

It might first be necessary to set the internal ``findscu`` variable. The default is ``/usr/local/bin/findscu`` however on non-containerized systems it might ``/usr/bin/findscu``.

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



```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
 --jsonwrapper 'payload' --msg '{  "action": "PACSquery",
    "meta": {
                "query" : {
                   "PatientID": "LILLA-9731"
                         },
                "service" : "orthanc"
            }
}'

```


_--30--_


