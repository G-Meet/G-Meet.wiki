## Combine OpenCV with WebRTC

OpenCV operates on Python, and WebRTC operates on javascript. Therefore, we need to find a way to run Python on javascript.
And below is one of the way to achieve that method.

### Import model

To execute python code at javascript runtime, we should use `child_process` model

```javascript
const spawn = require('child_process').spawn;
```

### Run python model

After importing `child_process` model, just run the code below to execute python code

```javascript
result = spawn('python', ['./opencv/model.py']); // execute python from javascript
result.stdout.on('data', function (data) { console.log(data.toString()); });
result.stderr.on('data', function (data) { console.log(data.toString()); });
```

Then the python code will be executed, and the result value will be saved at `result` variable. ( `returned value` or `error exit code` )