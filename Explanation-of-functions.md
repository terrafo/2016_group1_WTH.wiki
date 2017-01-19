Statisticts: 1358 lines of code, 43 self-defined functions, 13 used for data loading, 27 for visualization, 3 for analysis. The imports:
* from PyQt4 import QtCore, uic 
* from PyQt4.QtGui import QWidget, QLabel, QHBoxLayout, QVBoxLayout, QDockWidget, QPixmap, QPushButton, QListWidgetItem,    QGridLayout  
* from qgis.core import *  
* from qgis.networkanalysis import *  
* from qgis.gui import *  
* import processing  
* from datetime import datetime, timedelta  
* import os  

##Data loading
**New event location placement on the shapefile, translates the cursor coordinates to geographic coordinates, distance to nearest hub (processing library)**  
def place_new_event(self, args):  
**clear the point of event registration**  
def clear_last_new_event(self):  
**joining event, update user info and event info, opens and generates Team Screen**  
def join_event_started(self, event_id):  
**load shapefile layers**  
def load_shapefiles(self):  
**make a dict to handle the tasks, self_task_dict in the protected_init**  
def task_parser(self, layer):  
**load tools and skills, makes a dict**  
def load_system_data(self):  
**Gets a list of strings and returns a list of integers**  
def list_str2int(self, str_list):  
**Update the corresponding list based on the chosen id of the object**  
def update_list(self, list_type, sid, state):  
**changing the user skills**  
def update_user_skills(self):  
**generates the group layer**  
def generate_group_layer(self):  
**find which people are participating**  
def get_group_members(self):  
**finishing an event**  
def joined_event_done(self):  

##Visualization
**first function that calls protected_init dependent on the user id:**  
def login_correct(self):  
**after logging in (show user specific information):**  
def protected_init(self):  
**activate the view after protected_init**  
def will_to_help(self):  
**handles the layer of QT, initiates place_new_event**  
def event_registration(self):  
**fragment the route of the user to points for timed display**  
def draw_route(self, path, ref_lay):  
**load event list, refresh it**  
def refresh_event_list(self):  
**adding new event to the event list**  
def event_button_generator(self, task_id, attr):  
**go to the description**  
def check_about_event(self, task_id, attr):  
**refresh the map canvas with user position**  
def refresh_extent(self, layer_to_load):  
**time refresher: time related information refreshing**  
def refresher(self):  
**call refreshed event list and show it**  
def check_events(self):  
**closing and opening different screens**  
def close_check_events(self):  
def close_check_events(self):  
def close_about_event(self):  
def hide_skills_panel(self):  
def hide_tools_panel(self):  
def show_skills_panel(self):  
def show_tools_panel(self):  
def show_group_panel(self):  
def show_user_panel(self):  
**allow group button to be pressed**  
def toggle_show_group(self):  
**specifies which screens to show/hide**  
def layers_to_keep(self, keep_layers):  
**after pressing add in the event list**  
def register_event_init(self):  
**load the tool view**  
def tools_list_loader(self):  
**tool buttons generation**  
def tools_checkbutton_generator(self, tool_id):  
**update group menu bottom**  
def prepare_about_joined_task(self):  
**finishing an event**  
def joined_event_done(self):  

##Analysis
**calculate closest point (from point) to line segment (used for snapping)**  
def point_segment_intersect(self, seg, p):  
**finding the closest path, using Dijkstra alg., also makes use of QgsGraphBuilder to make the graph for the analysis**  
def find_nearest_path(self):  
**using qgis.networkanalysis library to find the shortest path, based on predifined network**  
def calculateRouteDijkstra(self, graph, from_point, to_point, impedance=0):  
