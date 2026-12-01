# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:03-11-2026

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Launch Fusion 360, start a New Design and click Create Sketch on the toolbar.

2. Pick the Front (XZ) plane to sketch on.

3. From Circle → Center Diameter Circle, draw a Ø32 mm circle with its centre on the origin, then a smaller Ø16 mm circle with the same centre for the hole.
<img width="673" height="963" alt="WhatsApp Image 2026-11-30 at 7 35 17 PM" src="https://github.com/user-attachments/assets/4e5876df-515c-4975-9902-5b9da6c5a27e" />

4. Choose Rectangle → 2-Point Rectangle and draw a 36 mm × 32 mm rectangle that starts at the vertical centre line of the circles. Total length = 16 + 36 = 52 mm.

5. Press T for Trim. Click the circle arc lying inside the rectangle and the rectangle's left edge to delete them, so the profile has one rounded end and one flat end.
<img width="617" height="656" alt="screenshot23" src="https://github.com/user-attachments/assets/d0f53772-0996-457d-9bb0-3c97b0108984" />

6. Press D and enter the dimensions 52 and 32. Add Tangent and Concentric constraints where needed, until the sketch is fully defined and every line is black.
<img width="583" height="874" alt="WhatsApp Image 2026-11-30 " src="https://github.com/user-attachments/assets/2ebdb2d1-83b6-4133-9094-1c4a4fd0aca2" />

7. Click Finish Sketch to close the sketch.
<img width="585" height="413" alt="WhatsApp " src="https://github.com/user-attachments/assets/aeba57ee-7ec5-4e47-906e-b63665b8af61" />

8. Press E (Create → Extrude). Select the outer profile only, so that the Ø16 hole stays empty. Set the direction to Symmetric and the distance to 40 mm (20 mm each side).
<img width="442" height="471" alt="Screenshot 2026-11-30 211916" src="https://github.com/user-attachments/assets/421b86e7-1285-45ae-a3db-f9c6e7116065" />

9. Open a second sketch on the TOP (XY) plane to cut the fork slot.

10. Beginning at the round end and centred on the length axis, draw an 18 mm × 41 mm rectangle (18 mm wide, 41 mm long). This leaves two prongs of 11 mm each and a back wall of 11 mm (52 − 41). Finish the sketch.

11. Extrude the rectangle with Operation: Cut and Extent: All in both directions, so the slot goes through the whole 32 mm height.

12. Start a new sketch on the flat end face of the block, the face opposite the round end.

13. Draw a Ø18 mm circle at the centre of that face and finish the sketch.

14. Extrude the circle outward by 32 mm with Operation: Join to make the round rod.

15. With Inspect → Measure, verify 52, 40, 32, 18, 16, 11 and Ø16 against the given orthographic projection.

16. Switch to the isometric view, compare it with the given drawing, and save the design.

17. Open File → New Drawing → From Design. Select Standard: ISO, Units: mm, Sheet: A4, Scale: 1:1 and press OK.

18. Insert the Front view as the base view, then project the Top and Right views and add an Isometric view.

19. Annotate the views using Dimension and Center Mark, and complete the title block with the name LIHASHINI S, the date and the experiment number EX 3.1.

20. Export the finished drawing as a PDF file.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198551872-276f8b80-bea8-4d4a-b2e8-bfdcd1e9d3cc.png)

## OUTPUT:
<img width="1077" height="763" alt="Screenshot 2026-12-01 202533" src="https://github.com/user-attachments/assets/81d555cb-4d6d-450d-8206-d0e4696e46e4" />
<img width="667" height="550" alt="Screenshot 2026-12-01 202559" src="https://github.com/user-attachments/assets/02c4f97e-f830-4027-9aef-c3b887c7d108" />


## RESULT:
Thus, 3D model is created from orthographic projection.
