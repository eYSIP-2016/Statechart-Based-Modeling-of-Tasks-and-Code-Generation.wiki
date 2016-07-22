WORK DONE ON 6/7/2016

1. We have generated code from the state chart which which i have discussed earlier
2. But this code is not able to compile in arduino, and hence the it is not possible to upload in arduino
3. After that we found one blog in which they have programmed by using yakidu , that link is given down
    https://blogs.itemis.com/en/developing-software-for-arduino-with-yakindu-statechart-tools
4. In this blog the main part was missing (like how to use the generated code to run the arduino)
5. Then we find 
    http://scholtyssek.blogspot.in/2013/10/yakindu-statechart-tools-arduino.html
6. Here we found that, we need to install arduino p1. lugin ,avr plugin and eclise, we have done with that,but still its not     
    1. working


WORK DONE ON 7/7/2016

1. We were looking for some other tool to do the same
2. we found QM modeling tool to do the same 
3. By using the example code provided in the software  we were able to run the blinking 
   code and also to change the blinking speed, by using the video tutorial  given in the link below;
   https://www.youtube.com/watch?v=OdX_-6f6-OY&index=3&list=PLPW8O6W-1chwmZOBsJF2dbGeE6gCSlWv6
4. Now we are going through the  documentation pdf

WORK DONE ON 8/7/2016 TO 9/7/2016

1. After going through the documentation pdf and video tutorial we are not getting the proper idea about:
 a)How to initialize the variable and pin number of the arduino board.
 b)And what to write in the property editor column  
 c)In the given examples which is provided in QM modeling tool ,they have not given a proper explanation how to write in                                                 
     the state editing column

WORK DONE ON 10/7/2016 TO 13/7/2016
 
1. Now we have started to make the state chart of Project (AUTOMATIC SHOPPING BOT) which was done in e-YIC symposium 2016
2. In the process of building this state chart we are facing some problems:
a. We are not able to catch the generated event at the required state. 
  
WORK DONE FROM 14/7/2016 TO 16/7/2016

1. After doing  some research and experiments we have find the solution of the those problems 
  T1. he problem was generated event was not able to catch by the respective state ,And the solution is
                                                        
 It is not possible to generate an event in one region composite state and then again catch it in the same region
   of the composite state. But we can generate event in one region and catch it in the other region.
 This  thing is possible in Orthogonal state ,as it can have to or more region .And it can run all the region
  simultaneously.
 but the event raising and event capturing work only one specific flow(i.e: from left to right ).
 The event will be captured only when it have rise from the left side of the region,It will not be able to catch the 
  generated if it has been raise from the left side of the region.

WORK DONE ON 17/7/2016

1. Completed with the (AUTOMATIC SHOPPING BOT) statechart model 
2. Now starting with the next topic (Hazardous_Waste_Disposal) which was in e_yrc(2016) 

WORK DONE FROM 18/7/2016 TO 19/7/2016

1. Second statechart model (Hazardous_Waste_Disposal) has been completed.
2. Now we are starting to analyse the generated code.  

WORK DONE ON 20/7/2016 AND 21/7/2016

1.Done with the Hazardous_Waste_Disposal state chart model.
2.Started with report work