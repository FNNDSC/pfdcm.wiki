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

## Call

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

## Receive

A typical call returns the following (not that only DICOM tags that are type string are returned):

```javascript
{
    "status": true,
    "DICOMtagsGet": {
        "status": true,
        "d_dicom": {
            "AccessionNumber": "22268454",
            "AcquisitionDate": "20111206",
            "AcquisitionTime": "080058.565000",
            "AngioFlag": "N",
            "ContentDate": "20111206",
            "ContentTime": "080429.457000",
            "DeviceSerialNumber": "35235",
            "EthnicGroup": "W",
            "FrameOfReferenceUID": "1.3.12.2.1107.5.2.32.35235.1.20111206075024031.0.0.0",
            "ImagedNucleus": "1H",
            "InPlanePhaseEncodingDirection": "ROW",
            "InstanceCreationDate": "20111206",
            "InstanceCreationTime": "080429.457000",
            "InstitutionAddress": "Longwood Ave 300,Boston,Boston,US,02115",
            "InstitutionName": "CH",
            "InstitutionalDepartmentName": "Department",
            "MRAcquisitionType": "2D",
            "Manufacturer": "SIEMENS",
            "ManufacturerModelName": "TrioTim",
            "Modality": "MR",
            "PatientAge": "017M",
            "PatientBirthDate": "19000101",
            "PatientID": "LILLA-9731",
            "PatientPosition": "HFS",
            "PatientSex": "M",
            "PerformedProcedureStepDescription": "MR Brain",
            "PerformedProcedureStepID": "4101374",
            "PerformedProcedureStepStartDate": "20111206",
            "PerformedProcedureStepStartTime": "073043.791000",
            "PhotometricInterpretation": "MONOCHROME2",
            "PositionReferenceIndicator": "",
            "ProtocolName": "AX FSE T2",
            "ReasonForStudy": "anonymized",
            "RequestedProcedureDescription": "anonymized",
            "RequestingService": "CHLD_MA",
            "SOPClassUID": "1.2.840.10008.5.1.4.1.1.4",
            "SOPInstanceUID": "1.3.12.2.1107.5.2.32.35235.2011120608041263266330247",
            "ScanOptions": "",
            "ScanningSequence": "SE",
            "SequenceName": "*tse2d1_19",
            "SeriesDate": "20111206",
            "SeriesDescription": "AX FSE T2",
            "SeriesInstanceUID": "1.3.12.2.1107.5.2.32.35235.2011120608041225195630230.0.0.0",
            "SeriesTime": "080429.426000",
            "SoftwareVersions": "syngo MR B17",
            "StationName": "MRC35235",
            "StudyDate": "20111206",
            "StudyDescription": "anonymized",
            "StudyID": "4101374",
            "StudyInstanceUID": "1.2.840.113845.11.1000000001785349915.20111206061530.5737676",
            "StudyTime": "073043",
            "TransmitCoilName": "Body",
            "VariableFlipAngleFlag": "N",
            "WindowCenterWidthExplanation": "Algo1"
        }
    }
}
```


_--30--_


