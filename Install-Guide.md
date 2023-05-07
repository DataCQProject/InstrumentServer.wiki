Instrument Server was developed on MS Windows, so Windows is the only supported OS at this time. It is a Python Flask & QT application that uses lots of Python packages (like `pyMeasure`). 

### 1. Installing Python `3.11.0`+
* Instrument Server was developed on Python `3.11.0`, so any version of 3.11+ should work. 
* [Python 3.11.0 Windows installer (64-bit)](https://www.python.org/ftp/python/3.11.0/python-3.11.0-amd64.exe)

### 2. Install NI VISA Backend
* Since Instrument Server uses `pyVISA` to connect to Instrument, a suitable host VISA backend is necessary. Since `pyVISA` was tested to worked with National Instrument's (NI) `NI-VISA`, it to recommended to install this one.
* [NI-VISA](https://www.ni.com/en-us/support/downloads/drivers/download.ni-visa.html#460225)
 
### 3. Install Docker Desktop
* Instrument Server uses `PostgreSQL` DB for persistence. In order to easily facilitate easy deployment of DB with minimal effort, Instrument Server will connect to a containerized instance of `PostgreSQL` running inside of a Docker container. To enable running on Docker containers, `Docker Desktop` is needed. 
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### 3. Setting up a Python Virtual Environment 
* Instrument Server uses various Python packages, these packages need to be installed prior to running Instrument Server. This project uses the Python `pip` package-management system to facilitate this. 