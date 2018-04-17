# Generating Convex Hulls
1. Open the mesh object in Blender
2. Delete unnecessary objects by right-clicking and selecting "Delete"
3. Merge all objects together by shift-selecting two objects in Object Mode, then use ctrl+J in the window to merge them
4. Switch to Edit Mode by selecting the merged object, and typing tab in the window
5. Select all the vertices using A
6. Go to Mesh->Vertices->Convex Hull in the bottom left
7. Delete vertices and repeat until happy

# Collision Response
See impulse based method presented in Chapter 3:
https://people.eecs.berkeley.edu/~jfc/mirtich/thesis/mirtichThesis.pdf

Wikipedia article with simple model:
https://en.wikipedia.org/wiki/Collision_response#Impulse-Based_Reaction_Model

* Need to compute velocity of contact points: v_c = v_{cm} + \omega \cross r_{c,cm}
* Only apply collision impulse if bodies are moving towards each other, i.e. when the inner product of v_c and the surface normal is negative
* Apply impulse to point that penetrates most severely
* Offset the aircraft position by the amount of penetration to keep objects separated
* Goal is to compute collision impulse p, then back out \delta v = p / m, \delta \omega = I^{-1} r \cross p