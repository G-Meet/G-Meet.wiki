## Making Yolo Custom Model

**1. Prepare dataset to train**

**2. Get Yolo_mark.exe**

**3. Tag the objects of your model** ( one by one in dataset )

  <img src="https://github.com/G-Meet/G-Meet/blob/master/img/YOLO_Imgs/YOLO1.png" width="60%" height="60%">

  <img src="https://github.com/G-Meet/G-Meet/blob/master/img/YOLO_Imgs/YOLO2.png" width="60%" height="60%">

  You can see image num & object id above

**4. After tagging all the dataset, start the training by using darknet** ( you should download darknet.sln execution file )

  <img src="https://github.com/G-Meet/G-Meet/blob/master/img/YOLO_Imgs/YOLO3.png" width="100%" height="100%">
  <img src="https://github.com/G-Meet/G-Meet/blob/master/img/YOLO_Imgs/YOLO4.png" width="60%" height="60%">

   You can see loss graph above according to the train epoch

**5. Check whether the training goes well** ( prediction with the test data )

  ![Yolo5](https://github.com/G-Meet/G-Meet/blob/master/img/YOLO_Imgs/YOLO5.png)

   We got 94% average accuracy at Person, 83% average accuracy at Hand, and 87% average accuracy at Monitor ( In 200 test dataset )

**6. After made your custom model, you need to combine that model with python code that detect all objects using additional webcam**