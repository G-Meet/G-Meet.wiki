## Load custom model objects

```python
# Load names of classes
classesFile = "obj.names"
classes = None
with open(classesFile, 'rt') as f:
    classes = f.read().rstrip('\n').split('\n')
```

“Obj.names” is a .txt file that having objects of your custom model. Open the file and read the object’s number and type.

## Adjust custom model cfg file and trained weights

```python
# Give the configuration and weight files for the model and load the network using them.
modelConfiguration = "C:\yolo_n.cfg"
modelWeights = "C:\yolo_n_10000.weights"
net = cv.dnn.readNetFromDarknet(modelConfiguration, modelWeights)
```

Model Configuration is the .cfg file that used by custom model training.
ModelWeights is trained custom model.

## Draw boxes of the detected objects

```python
def drawPred(classId, conf, left, top, right, bottom):
    # Draw a bounding box.
    cv.rectangle(frame, (left, top), (right, bottom), (255, 178, 50), 3)

    label = '%.2f' % conf

    # Get the label for the class name and its confidence
    if classes:
        assert (classId < len(classes))
        label = '%s:%s' % (classes[classId], label)

    # Display the label at the top of the bounding box
    labelSize, baseLine = cv.getTextSize(label, cv.FONT_HERSHEY_SIMPLEX, 0.5, 1)
    top = max(top, labelSize[1])
    cv.rectangle(frame, (left, top - round(1.5 * labelSize[1])), (left + round(1.5 * labelSize[0]), top + baseLine),
                 (255, 255, 255), cv.FILLED)
    cv.putText(frame, label, (left, top), cv.FONT_HERSHEY_SIMPLEX, 0.75, (0, 0, 0), 1)
```

Draw where the objects are in the python program. ( When the objects are detected, left / top / right / bottom coordinates provided to this function. )

## Remove redundantly detected objects

```python
# Remove the bounding boxes with low confidence using non-maxima suppression
def postprocess(frame, outs):
    frameHeight = frame.shape[0]
    frameWidth = frame.shape[1]

    # Scan through all the bounding boxes output from the network and keep only the
    # ones with high confidence scores. Assign the box's class label as the class with the highest score.
    classIds = []
    confidences = []
    boxes = []
    for out in outs:
        for detection in out:
            scores = detection[5:]
            classId = np.argmax(scores)
            confidence = scores[classId]
            if confidence > confThreshold:
                center_x = int(detection[0] * frameWidth)
                center_y = int(detection[1] * frameHeight)
                width = int(detection[2] * frameWidth)
                height = int(detection[3] * frameHeight)
                left = int(center_x - width / 2)
                top = int(center_y - height / 2)
                classIds.append(classId)
                confidences.append(float(confidence))
                boxes.append([left, top, width, height])
```

After the objects are detected, this function removes redundant overlapping boxes.

## Detect Time measure - By Class numbers

```python
if len(classIds) < 4:
    y_values.append(1)
    if detectedFrame:
        detectedTime += 1
    else:
        detectedFrame = True
        detectedTime = 0
else:
    y_values.append(0)
    if detectedFrame:
        detectedFrame = False
        totalDetectionTime += (detectedTime * inferenceTime)
        detectedTime = 0
```

While program is running, if detected objects are under 4 (Even one class is not detected) plus the `detectedTime * inferenceTime`. -> To measure accurate time.

## Draw the detecting graph using total detecting time

```python
# Perform non maximum suppression to eliminate redundant overlapping boxes with
# lower confidences.
indices = cv.dnn.NMSBoxes(boxes, confidences, confThreshold, nmsThreshold)
for i in indices:
    i = i[0]
    box = boxes[i]
    left = box[0]
    top = box[1]
    width = box[2]
    height = box[3]
    drawPred(classIds[i], confidences[i], left, top, left + width, top + height)
if recoredFrame % 10 == 0:
    plt.plot(x_values, y_values)  # line 그래프를 그립니다
    plt.title("Detecting Graph")
    plt.xlabel("Time")
    plt.ylabel("Detect or not")
    plt.show()  # 그래프를 화면에 보여줍니다
    print("Total Time : %.2f second" % (totalDetectionTime / 1000))
```

And every 10 seconds, draw the detection graph and update continuously.

## Combine WebRTC part & YOLO part

After combining the model and python code, combine javascript code of webrtc again