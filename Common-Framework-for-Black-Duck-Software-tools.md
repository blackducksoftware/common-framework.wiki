## Summary

The Common Framework (CF) makes development against the Black Duck SDK for Protex and Code Center easier and faster.  Common functionality is made available through simple calls for routine tasks like authentication, project retrieval, reporting and others.  In addition other common command line driven utility functionality is done for you so that tasks like configuration files, password encryption, writing reports, etc are easy and repeatable.  

## Design

The CF has two primary components.  The base and the connectors.  

**Base**

The base contains all non-sdk related code and houses the common functionality one would need for utility development.  The base contains no dependencies directly to our SDK, but instead is used by the connectors to combine the configuration portion of the utility and the SDK connectivity.

**Connectors**

Connectors contain actual SDK connectivity and have dependencies on the Protex and Code Center SDK client/utility jars.  Connectors are currently broken down by major versions of our products.  Currently the 6.x and 7.x versions are separated due to significant differences between the two SDK versions.

## Usage

As a user you specify which connector you wish to use, they are broken down by major version of our SDK, and the connectors themselves bring in the remaining transitive dependencies.  Please see below for actual examples.
