# `pfdcm` PACS DICOM tags

## Abstract

* The series to be asked for DICOM tags must have been pulled a priori.

This page describes how to return a JSON object of DICOM tags for a given series.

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

 
# DICOM tags based on SeriesUID

Data is typically retrieved on SeriesInstanceUID, and this is also used to determine the tags for a given series.

```bash
./pfurl --verb POST --raw --http ${HOST_IP}:5015/api/v1/cmd --httpResponseBodyParse \
 --jsonwrapper 'payload' --msg '{  "action": "internalDB",
    "meta": {
                "do":  "DICOMtagsGet",
                "on" : {
                   "series_uid": "1.3.12.2.1107.5.2.32.35235.2011120608041225195630230.0.0.0"
                         }
            }
}'

```



_--30--_


