/*  
 Author: 7erra  
 Description:  
 Get the absolute bounding box real of an object  
 Params:  
 1 - OBJECT: Object of which the bounding box should be returned  
 or  
 1 - ARRAY: Bounding box of an object in format [[x1,y1,z1],[x2,y2,z2]]  
 Returns: ARRAY  
*/  

The bounding box is the box that "surrounds" an object. It uses coordinates relative to the center of the object therefore you can use this function to get the size of the object in x, y and z direction.  
The function is based upon the example from the [boundingBoxReal](https://community.bistudio.com/wiki/boundingBoxReal) BIKI entry.