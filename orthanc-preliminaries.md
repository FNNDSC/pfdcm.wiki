# `orthanc` preliminaries

## Abstract

This page describes how to setup/run the ``orthanc-fnndsc`` docker image to act as a PACS server for `pfdcm`.

## Preconditions

* DICOM data on the local machine

* Some service for pushing DICOM data -- here we will use the FNNDSC `dicom_dirSend.bash` script.

* ``dcmtk`` packages


# Setup the `orthanc` service

## Download the fnndsc `orthanc-fnndsc` repo

```bash
git clone https://github.com/FNNDSC/orthanc-fnndsc.git
```

## Switch to the `persistent-db` branch

```bash
cd orthanc-fnndsc
git checkout persistent-db
```

# Start `orthanc`

```bash
docker-compose up
```

# Push DICOM data to `orthanc`

## Pre



_--30--_


