# G-Meet

> on-line non-face-to-face test platform using WebRTC & Custom YOLO



## Abstract

As face-to-face classes have recently become difficult due to COVID-19, most tests are conducted non-face-to-face. all students taking exams on video conferencing platforms such as Zoom and Webex, which are popular today, adjust their cameras so that their face and monitor hands are visible on camera and take the exam.

However, there are many difficulties in actually conducting non-face-to-face test supervision using the above platform.

To address many issues, we devised an easy way to supervise cheating while going off-line. we have implemented a platform that helps you easily manage a large number of students when taking non-face-to-face exams by combining AI differently from existing general video meeting platforms. Online meeting platform is built using WebRTC, a real-time communication method that provides a video stream so that students can check their webcams or monitor screens.

Added the ability to monitor for cheating.



## Motivation

With the arrival of the untact era due to COVID-19, face-to-face classes have become difficult, and tests have also become more and more non-face-to-face. As a result of this trend, not only our professors but also other non-face-to-face tests have often supervised the test through the cam screen.

So we planned this project because we thought that there would be a function that could help us supervise the prevention of cheating on our own within the meeting platform.



## Demo

#### Overview

- Main browser
  ![loginScreen](https://github.com/G-Meet/G-Meet/blob/master/img/mainScreen.png)

- Test taker's browser
  ![testtaker](https://github.com/G-Meet/G-Meet/blob/master/img/testTakerBrowser.png)

- Supervisor's browser
  ![supervisor](https://github.com/G-Meet/G-Meet/blob/master/img/supervisorBrowser.png)

- YOLO custom model  

  ![model1](https://github.com/G-Meet/G-Meet/blob/master/img/model1.png)

  ![model2](https://github.com/G-Meet/G-Meet/blob/master/img/model2.png)

#### Presentation

[![Pre1](https://img.youtube.com/vi/_wrZxJ93-rs/0.jpg)](https://www.youtube.com/watch?v=_wrZxJ93-rs)

[![Pre2](https://img.youtube.com/vi/X1lW24KkNXI/0.jpg)](https://www.youtube.com/watch?v=X1lW24KkNXI)

## Architecture & Diagram

![Architecture](https://github.com/G-Meet/G-Meet/blob/master/img/system_architecture.png)

![diagram](https://github.com/G-Meet/G-Meet/blob/master/img/diagram.png)

## Features

- On-line testing platform using his own web browser without any plugins
- Share his own media stream to other peers without intermediate server
- Object detection model that determines whether user is cheating and plots detection result graph



## How to use

#### Signaling server side

1. Download the whole project file or Clone this repository
2. Open terminal in the project folder
3. Run index.js file using `node index.js`

#### Supervisor side

1. Visit https://server-ip:port/ via Web browser
2. Log-in to the web server using their Admin ID & Password
3. Make sure you have successfully connected to your web page

#### Client side

1. Visit https://server-ip:port/ via Web browser
2. Log-in to the web server using their ID & Password
3. Make sure you have successfully connected to your web page

#### Test process

1. Supervisor can start the test by clicking "Start" button
2. When the test begins, Timer and Concentration rate graph start automatically
3. Client can take the test, and supervisor can monitor the clients
4. When the Timer ends, supervisor can stop the test by clicking "End" button
5. The whole progress ( test result, concentration rate ) will be saved to supervisor side



## Marketing

- [Marketing](https://github.com/G-Meet/G-Meet/wiki/Home-%7C-Marketing)



## Technical Note

> Connect users without servers + Detect the false act while taking the test

- [WebRTC](https://github.com/G-Meet/G-Meet/wiki/WebRTC-%7C-Getting-Start)
- [YOLOv3 + OpenCV](https://github.com/G-Meet/G-Meet/wiki/YOLOv3-%7C-Getting-Start)



## Author

- Jang Keon ( [@JangKeon](https://github.com/JangKeon) )
- Jeong Jaewon ( [@Joe2357](https://github.com/Joe2357) )
- Cho Suhyun ( [@suhyunie](https://github.com/suhyunie) )