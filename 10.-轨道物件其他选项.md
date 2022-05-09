## 插值整个轨道曲线(父物件)
![image](https://user-images.githubusercontent.com/7549173/167483702-c00b455c-029c-406d-9bec-eae6b4075ce4.png)<br/>
![1](https://user-images.githubusercontent.com/7549173/167484301-aff17f5f-beac-48d5-9386-1c19860df2b9.gif)<br/>
生成新的轨道并删除原来的轨道，原来的轨道的曲线部分在新轨道对应的是一段段直线组成的，如果遇到非法线段则会额外生成新的轨道。<br>
可以通过改变CurveInterpolaterFactory参数来变更轨道生成的实现。

## 插值这段曲线(子物件)
![image](https://user-images.githubusercontent.com/7549173/167484439-10af83a9-e5af-478a-818a-e9984a2974b8.png)<br/>
![1](https://user-images.githubusercontent.com/7549173/167484601-abc7dbd5-acbe-4d52-a1cd-3dcc8bb2ac63.gif)<br/>
**非法线段不支持此功能**,与`插值整个轨道曲线`类似，只不过只插值此子物件所属的线段。

## 按轨道刷已复制的物件
![image](https://user-images.githubusercontent.com/7549173/167482402-055bcfe3-7dc9-4ae9-8c18-35db7aff1454.png)
![1](https://user-images.githubusercontent.com/7549173/167482972-f482d3dd-d79c-4893-8250-e66bad89292e.gif)
1. ctrl-c 复制一个你想批量生成的物件
2. 点击你想批量刷的轨道起始物件
3. 调整好你要批量刷频率,即调整节奏线
4. 点击那个按钮
5. 钦定好起始时间和中止时间
6. 确认！