```
   Generate 1000 point at random and project it to a chessboard
   while retry < 40:
   retry+=1
   repeat = 0
   Pick any cell at random
   while repeat < 32:  
      repeat+=1
      if threshold number of points in the cell:
        if(energy(cell) better than neighbor):
          accept it
        else:
          fill neighboring cells
          if(interpolation == false and extrapolation == false):
            "Many points in the cell but in the middle of the desert"
            break
      else:
        look for neighboring cells with threshold number of points
        if no cells have threshold number of points:
           interpolation and extrapolation
           if(interpolation == false and extrapolation == false):
             In middle of a desert
             break
           else:
             move to the best place

```
Options used: 

*    Number of retries = 40
*    Number of repeat = 32
*    Threshold =3 
*    Maximum # points created by extrapolation/interpolation = 20

Interpolate formula: 

>       probEx = fmin +(fmax-fmin)*random.random()
        new = trim(min(x,y)+probEx*abs(x-y))

Extrapolate formula: 

>       x from one cell and  (y and z) from adjacent cell
       probEx = fmin + (fmax-fmin)*random.random()
       new = trim(x + probEx*(y-z))
      fmin=0.9 and fmax=2

Results: http://goo.gl/znouWs
 