# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

1. Open Autodesk Fusion, start a new design file, and set the document units to millimetres (mm). 

<img width="727" height="276" alt="image" src="https://github.com/user-attachments/assets/62aafa44-adec-4088-b988-cdfa228e071c" />

2. Create a sketch on the XY plane for the base mounting plate, dimensioning the outer profile and pivot pin holes.


<img width="822" height="622" alt="image" src="https://github.com/user-attachments/assets/ce3f3df6-8197-4365-8fa4-f888ec4cd9cd" />

3. Extrude the base plate profile to the required thickness and save it as a separate component. 


<img width="803" height="678" alt="image" src="https://github.com/user-attachments/assets/99588376-d556-4d1b-b134-dd5ef8e85aa8" />

4. Use the built-in Spur Gear generator (under Utilities > AddIns) to create two identical spur gears with matching module and tooth counts. 

5. Sketch and extrude the inner white parallel connecting links with accurate center-to-center hole distances. 

6. Sketch and extrude the outer gripper arms and angled jaws to match the linkage geometry. 
7. Apply small Fillets and Chamfers to all sharp outer edges and pin holes for smooth mechanical clearance. 

8. Insert all individual components (base plate, two gears, two inner links, and two gripper jaws) into a main assembly file. 

9. Apply a Rigid joint or Ground the base plate so it stays fixed in the workspace. 

10. Use Revolute joints to attach the two spur gears to their respective pivot pins on the base plate


<img width="675" height="461" alt="image" src="https://github.com/user-attachments/assets/0c1b1072-29a6-4ec2-bba3-143c663efef4" />

11. Adjust the rotation angle of one gear slightly so its teeth mesh cleanly into the valleys of the second gear without interference. 

12. Create a Motion Link between the two gear revolute joints with a -1 ratio so they rotate in opposite directions at equal speeds. 

13. Connect the inner white links and outer gripper jaws to the base and gears using Revolute joints to complete the four-bar parallel linkage.
 
14. Enable Contact Sets or test the range of motion by dragging one gear to verify that the jaws open and close smoothly without colliding
. 
15. Save the completed assembly and generate a 2D engineering drawing with exploded and assembled views if required for documentation.





## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:


<img width="727" height="557" alt="image" src="https://github.com/user-attachments/assets/521d4e07-fe11-4f5b-a4f3-17aaafa65baf" />


<img width="723" height="520" alt="image" src="https://github.com/user-attachments/assets/57f8c047-4391-4ca3-ba95-a4c3af3cc300" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
