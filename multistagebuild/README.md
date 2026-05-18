## What is a Multi-Stage Docker Build?

A multi-stage Docker build is a technique where multiple FROM instructions are used in a single Dockerfile to separate the build process from the runtime environment.
Build tools like compilers, package managers, and test libraries are not needed in production
### advantages 
Removing unnecessary build tools
Reducing image size
Improving container startup time
Following production best practices