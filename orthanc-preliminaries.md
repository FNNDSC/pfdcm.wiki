# `orthanc` preliminaries

## Abstract

This page describes how to setup/run the ``orthanc-fnndsc`` docker image to act as a PACS server for `pfdcm`.

## Preconditions

* DICOM data on the local machine

* Some service for pushing DICOM data -- here we will use the FNNDSC `dicom_dirSend.bash` script.

* ``dcmtk`` packages

```bash
sudo apt install dcmtk
```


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

## Preliminaries

Make sure the ``orthanc-fnndsc`` container is instantiated

## PUSH

Navigate to a directory containing a set of subdirectories, each with DICOM data ending in ``dcm``. 

```
dicom_dirSend.bash -v 10 -a ORTHANC -c CHIPS -h localhost -p 4242 -E dcm *
```
# View data

Check on the pushed data by navigating (in a browser) to

```
[http://localhost:4242](http://localhost:4242)
```

using ``orthanc`` as the username and password.

_--30--_


