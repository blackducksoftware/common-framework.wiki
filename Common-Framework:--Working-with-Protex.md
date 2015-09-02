## Overview

Working with the ProtexServerWrapper enables the developer to short-cut some commonly used methods to make development easier.  New functionality is being added often and more is always welcomed.

## Examples
Assuming you have a working connection and the user that you are using has at least 'Manager' set for their user within Protex, here are a few examples to get you started:

### Get projects

    List<ProtexProjectPojo> projectList = protexWrapper
					.getProjects(ProtexProjectPojo.class);
This return a list of projects, where each project is represented by a ProtexProjectPojo object.  You can extend the Pojo to add custom methods if you wish.  

