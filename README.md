# Robotics-Project
Files for all the robotics project 

Work on v5.
After each work:
- save it as v5_XX (XX = Clear name of main modification)
- short description of the work done

- sim_main_v5_ALL_PICK_AND_PLACE: all the pick and place mouvements 
- sim_main_v5: current working file
   
- what is left: Meshing
      - a ghost_tank is available under the table A if needed
      - all the sequnce is good however we can't use wait so we need to do with signals. That's why you'll have to implement signal since the R1 robot can't release the part directly, it needs to wait the R2 to mesh a first point.
     - so there are 2 meshing points to do ( 1 for inpipe, 1 for outpipe) and 2 complete mesh (1 for inpipe, 1 for outpipe)
     - plus the video 
