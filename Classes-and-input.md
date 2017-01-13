Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:

* type of data used
* data (structure) requirements
* input/output format
* functions created for data handling
* other packages and functions used for data handling (if any)

***


##Sources and type of data
The data necessary for this SDSS can be split into 2 types: static and dynamic. The first one can be also called geographic data, because there are no 

Most of the dynamic data will be simulated, based on the needs that are described in the section about the UML scheme. The reason for this is that the emergency services in the Netherlands do not have protocols involving volunteers and overlaying their response matrix with the framework was beyond the scope of the course(e.g. [Red Cross](http://www.ifrc.org/PageFiles/91936/1207900_Volunteering-in-emergency.pdf), California). Due to this, the 'provided'event information is only tailored to the needs of the current plugin functionality. Consequently, events added by the user are also given in the same form.

This lead to a conclusion, that we mainly focus on the functionality of the SDSS rather than the accuracy and realism of the situation.  

##Data structure
![UML Diagram]("")

##Input/output format
The input data is provided with this plugin is given in the form of ESRI shapefiles