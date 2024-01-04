## Interpolate the entire lane curve (lane Start object)
![image](https://user-images.githubusercontent.com/7549173/167483702-c00b455c-029c-406d-9bec-eae6b4075ce4.png)<br/>
![1](https://user-images.githubusercontent.com/7549173/167484301-aff17f5f-beac-48d5-9386-1c19860df2b9.gif)<br/>
Generate a new lane and delete the original lane. The curved part of the original lane is composed of straight segments in the new lane. If an illegal line segment is encountered, an additional new lane will be generated. <br>
The implementation of lane generation can be changed by changing the CurveInterpolaterFactory parameters.

## Interpolate this curve (lane Next object)
![image](https://user-images.githubusercontent.com/7549173/167484439-10af83a9-e5af-478a-818a-e9984a2974b8.png)<br/>
![1](https://user-images.githubusercontent.com/7549173/167484601-abc7dbd5-acbe-4d52-a1cd-3dcc8bb2ac63.gif)<br/>
**Illegal line segments do not support**. It is similar to `Interpolate the entire lane curve`, except that only the line segment to which this sub-object belongs is interpolated.

## Brush copied objects by lane
![image](https://user-images.githubusercontent.com/7549173/167482402-055bcfe3-7dc9-4ae9-8c18-35db7aff1454.png)
![1](https://user-images.githubusercontent.com/7549173/167482972-f482d3dd-d79c-4893-8250-e66bad89292e.gif)
1. Use ctrl-c to copy an object you want to batch generate
2. Click on the starting object of the lane you want to batch brush
3. Adjust the frequency of batch brushing you want, that is, adjust the meter lines
4. Click that button
5. Set the start TGrid and stop TGrid
6. Confirm!