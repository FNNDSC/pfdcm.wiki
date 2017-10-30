# `pfdcm` PACS Retrieve

## Abstract

This page describes how to directly perform a PACS retrieve using `pfdcm`.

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

* Set the internal values specifying the remote PACS host according to [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm----initial-setup---specifying-internal-vars).

* Make sure you have a series UID from a previous call to PACS query [here](https://github.com/FNNDSC/pfdcm/wiki/pfdcm----PACS-Query).

 
# Running an actual PACS Retrieve

Now we are ready to perform an actual PACS retrieve. 

It might first be necessary to set the internal ``findscu`` variable. The default is ``/usr/local/bin/findscu`` however on non-containerized systems it might be ``/usr/bin/findscu``.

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
 --jsonwrapper 'payload' --msg '{  "action": "PACSinteract",
    "meta": {
                "do":  "retrieve",
                "on" : {
                   "series_uid": "1.3.12.2.1107.5.2.32.35235.2011120608335936039431226.0.0.0"
                         },
                "PACS" : "orthanc"
            }
}'

```

# Checking on the status of a PACS Retrieve

The PACS retrieve is an asynchronous process. First, the remote PACS is asked to push DICOM data to a destination service running on a host that has been preconfigured in the PACS. Then, on this host, a separate listener service intercepts transmission and unpacks the data according to some schema.

In our system, the listener system is part of ``pypx`` and a specific subcomponent unpacks the data on the listener file system. 

All of this is not directly relevant, however, to an end user, who merely interrogates ``pfdcm`` for the status of a retrieve:

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
 --jsonwrapper 'payload' --msg '{  "action": "PACSinteract",
    "meta": {
                "do":  "retrieveStatus",
                "on" : {
                   "series_uid": "1.3.12.2.1107.5.2.32.35235.2011120608041225195630230.0.0.0.json"
                         },
                "PACS" : "orthanc"
            }
}'

```


_--30--_


