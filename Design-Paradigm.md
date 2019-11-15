## Adding Functionality
Adding additional functionality to this application should be relatively straightforward due to its highly modular design.

### Menu Control
Each editing menu (right menu pane) follows the same design pattern and includes a menu object and a worker object. The menu object provides the interface for the user to the worker object. The worker object runs in its own thread that is created or destroyed when the menu object's visibility is toggled as needed. This keeps the memory footprint of the application at a minimum. The overhead associated with starting and stopping worker threads is negligable to its use case which is why the worker object is destroyed when the menu is not visible. The worker should be encapsulated entirely by the menu and not available to the menu's parent object, the mainwindow. There will eventually be a virtual class provided as a template for the menu and worker objects.

### Viewer Painting
Currently, there is only one utility (image crop) in one menu that uses the image viewer widget to edit an image. This object expands the image viewer through inheriting the image viewer base class. If additional controls need to be implemented then a modular design paradigm for the image viewer must also be established. Either the additional widgets should be created through inheriting the image viewer base class and swapped out in the mainwindow ui layout, or the image viewer will need a state-select feature which would enable or disable particular features, each feature added on through inheriting the class that came before it to layer the image viewer. Great care must be taken if the latter is selected as the design paradigm due to the increased risk of breaking children objects at each additional layer. 


Note: This wiki page was thrown together quickly and requires further expansion and refinement.