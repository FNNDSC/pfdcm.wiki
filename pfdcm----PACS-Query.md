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

First, it might be necessary to set the internal parameters for the remote PACS host and associate this information with a specific text name. So, let's confirm a service called <tt>orthanc</tt> as follows:

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/service",
                "set":     {
                             "orthanc" : {
                                  "IP": "%HOST_IP",
                                  "aet": "CHIPS",
                                  "aec": "ORTHANC",
                                  "port": "4242"
                               }
                           }
            }
}'
```

Here, the <tt>%HOST_UP</tt> string will be parsed to set to the corresponding value in the environment. This of course assumes that the PACS server is running on the same host as the `pfdcm` service itself.

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "%HOST_IP",
                "valueReplace": "test"
            }
}'
```


## ``msg`` summary

The ``msg`` payload of the REST interaction with ``pfcon`` is:

```json
'{  "action": "internalctl",
    "meta": {
                "var":          "storeAddress",
                "get":          "value"
            }
}'
```

## ``get``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, let's get some data in the internal tree dictionary of the process

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/service",
                "get":      "value"
            }
}'
```

## ``set``

### ``pfurl`` calling syntax

Assuming satisfied preconditions, we can set an entire dictionary of values

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse --jsonwrapper 'payload' --msg \
'{  "action": "internalctl",
    "meta": {
                "var":     "/service/test2",
                "set":     {
                              "IP": "192.168.1.2",
                              "aetitle": "aetitle",
                              "callaetitle": "callaetitle",
                              "port": "104"
                           }
            }
}'
```


# return payload

_--30--_


