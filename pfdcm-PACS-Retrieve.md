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
 --jsonwrapper 'payload' --msg '{  "action": "PACSinteract",
    "meta": {
                "do":  "retrieve",
                "on" : {
                   "SeriesInstanceUID": "1.3.12.2.1107.5.2.32.35235.2011120608335936039431226.0.0.0"
                         },
                "PACS" : "orthanc"
            }
}'

```


_--30--_


