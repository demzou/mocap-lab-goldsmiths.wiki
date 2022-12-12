# When to do a new camera calibration?
Calibration is usually only necessary when "something goes wrong" in the capture or with the camera setup. 

### What to look for to make sure the previous calibration is still good to use:
* The cameras displayed in the `Perspective View` seem in the right location. No cameras on the ground or misplaced, good spatial distribution, cameras aligned with the ground plane.
* When there are no markers in the space, no additional light sources are visible in the `Camera Preview`. This can happen when there are shiny objects in the room or light coming from the window.
* When tracking an object or a human, the tracking seems to be fairly smooth.  



![Capture7-withcomments](https://user-images.githubusercontent.com/51993947/207135391-e61dd356-682d-415e-a4b8-9beb4b8fb921.PNG)

**If any of the above doesn't seem right, you should be doing a new calibration as follow**

_If the calibration pan is not visible, go to `View > Camera Calibration`_



# 1. Mask

Masks allow you to tell Motive to ignore any light spills or shiny objects that the cameras can see in the room. As a best practice, you always want to start by hiding as many of those light sources as possible. But when impossible, you can draw masks to ignore areas of capture.

### Automated masking

1. Make sure that no markers are visible in the room (eg close the box full of markers and hide any of the suits)
2. Check what is visible in the `Camera Preview` pan
3. In the Calibration tab, click on `Mask Visible`

<img width="1186" alt="image" src="https://user-images.githubusercontent.com/51993947/207137283-7ef499e5-48e2-4dcf-8270-d9ee1b7d57d9.png">

### Manual masking

With this method, you can manually 'draw' on the camera preview to hide some of the light sources. This is useful when you are not able to fully hide mobile markers, for example when a performer is already in the suit and cannot go to a different room.

To do so, use the `Circle`, `Square` or `Pen` tools to draw masks directly on the Camera Preview.

<img width="955" alt="image" src="https://user-images.githubusercontent.com/51993947/207138006-f16fc191-4fa2-4dbc-9d25-55c0310a43b9.png">


# 2. Wanding

The action of 'wanding' allows calibration of the cameras. The 'wand' is made of 3 markers positioned at a known distance which will allow Motive to identify where the cameras are positioned in the space.

1. Grab the wand 
(it's the wooden item that is usually stored next to the suits)

<img width="1329" alt="image" src="https://user-images.githubusercontent.com/51993947/207141921-1ea62ceb-a897-47c1-8282-4bbc85fc97fb.png">

2. Click on `Start wanding`

<img width="257" alt="image" src="https://user-images.githubusercontent.com/51993947/207142051-fcb5b065-b802-4e9a-a518-30db2d0f9b5c.png">

3. Move the wand around the room by slowly drawing infinite signs in the air. The objective is to cover as much space as possible, like you are trying to paint the space with the wand. The Camera Preview will show you which areas have been covered and indicate where you need to spend more time. You can identify which camera number needs some attention.

You also want to pay attention to the panel on the bottom left, until it turns green and shows at least `High`

<img width="1047" alt="image" src="https://user-images.githubusercontent.com/51993947/207142785-0d9a8da2-052b-4285-b488-713d22d1f89c.png">


4. Once finished, click on `Calculate` and then `Apply Calibration`

<img width="259" alt="image" src="https://user-images.githubusercontent.com/51993947/207143897-f20793c9-5fc1-4bad-8601-ec3d1769cdf5.png">   


A demonstration of the Wanding process can be seen in this tutorial by Optitrak. Please note that the UI looks slightly different but you can see how the operator goes around the room.

<iframe width="200" height="112" src="https://www.youtube.com/embed/cNZaFEghTBU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



# 3. Setting the ground floor

This step sets the ground level and the right orientation for the room. It also uses a set of 3 markers at a known distance.

1. Grab the metal object that has 3 markers at an angle and place it in the middle of the room.
Pay attention to the position of the Z axis, this will become the reference for the Z axis in the perspective room and for the measured data.

<img width="1158" alt="image" src="https://user-images.githubusercontent.com/51993947/207144371-01489440-6aeb-4047-9384-d85429883904.png">


2. In the `Ground Plane` tab, click on `Set Ground Plane`

<img width="249" alt="image" src="https://user-images.githubusercontent.com/51993947/207144535-0dd94547-b41d-4745-b1a8-e5dcf17fdd7c.png">


