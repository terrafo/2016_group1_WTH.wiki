This chapter will handle the rationalle behind the data used for the WTH. At first we will discuss the sources and logic behind the data, then focus on the input/output formats, supported by the UML diagram. For the last we will explain how we imported, handled and shown the results, by referring to the python script "wth_clockwidget".
##Sources and type of data
The data necessary for this SDSS can be split into 2 types: static and dynamic. Static data in our case refers to predefined skill and tool lists, and all the geographic data. Most of the dynamic data will be simulated, based on the needs that are described in the sections about analysis and visualization. In other words, all of this data we base on the necessity to calculate or show specific aspects of the simulated situation. The reason for this is that the emergency services in the Netherlands do not have protocols involving volunteers and overlaying their response matrix with the framework was beyond the scope of the course(e.g. [Red Cross](http://www.ifrc.org/PageFiles/91936/1207900_Volunteering-in-emergency.pdf)). Due to this, the 'provided'event information is only tailored to the needs of the current plugin functionality. Consequently, events added by the user are also given in the same form.

This lead to a conclusion, that we mainly focus on the functionality of the SDSS rather than the accuracy and realism of the situation. However, when it comes to the static data, the reality must be there to ensure the basic functionality: the base road network that is used to calculate the user path was provided as the course material, while the visual representation is retrieved from the Open Street Map (OSM) and then modified to look like GoogleMaps. This is all done by .qml files which will be further discussed in the section "Visual Component".

##Input/output format
Most of the input data provided with this plugin is given in the form of ESRI shapefiles. The generated data are stored in files named "user" and "Tasks" (both of point type), which both are connected to lists that define tools and skills. They define whether the user will be able to see the events on his screens and join them. The "Tasks" layer is the only layer the user is able to manipulate by adding events. However, it is important to note that all of this is stored in a temporary file and the changes will be deleted if you close the session. Furthermore, the base road network is also given in the Shapefile format, however the geometry is exploded. To simplify the snapping functions, all of the polylines had to be separated into single line segments. The preference for this format is that it allowed to use built in QGIS functions to simplify the coding process and also store the necessary attribute information. However, not all of the input was in .shp format: the shapefiles made from the OSM data (reliability discussed by [Hentschel](http://ieeexplore.ieee.org/document/5625092/), [Neis et al.](http://www.mdpi.com/1999-5903/4/1/1/htm)) have proven to be too slow and had to be translated into raster format. As user experience was a primary concern during the design process, this was also the reason we chose not to connect to PDOK rasters online: they were also too slow. 

![UML Diagram](https://s23.postimg.org/fv4ky38zd/UML.png)
## Custom events

## How to code it?
Out of 43 functions described in the code, the following X help us handle the data:
Load the system information (skills/tools): _line 868_ def load_system_data(self)
Load the Shapefiles: _line 557_ def load_shapefiles(self):
Take a layer and return a task dictionary task_d: _line 765_  def task_parser(self, layer)
Take a list of strings and return a list of integers: _line 980_ def list_str2int(self, str_list)

