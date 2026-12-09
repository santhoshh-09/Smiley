# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08.12.26
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
~~~
draw.html
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing Canvas</title>

    <style>
        body {
            background-color: #eaf2f8;
            font-family: Arial;
            text-align: center;
        }

        h1 {
            color: #263746;
        }

        .toolbar {
            margin: 15px;
        }

        button, input {
            padding: 8px;
            margin: 5px;
            cursor: pointer;
        }

        canvas {
            background-color: white;
            border: 3px solid #263746;
            cursor: crosshair;
        }
    </style>
</head>

<body>

    <h1>Smiley Drawing Canvas</h1>

    <div class="toolbar">
        Choose Color:
        <input type="color" id="color" value="#000000">

        Brush Size:
        <input type="range" id="size" min="1" max="20" value="4">

        <button onclick="clearCanvas()">Clear</button>
    </div>

    <canvas id="canvas" width="600" height="400"></canvas>

    <script>
        var canvas = document.getElementById("canvas");
        var ctx = canvas.getContext("2d");

        var drawing = false;

        canvas.addEventListener("mousedown", function(e) {
            drawing = true;
            ctx.beginPath();
            ctx.moveTo(e.offsetX, e.offsetY);
        });

        canvas.addEventListener("mousemove", function(e) {
            if (drawing) {
                ctx.lineTo(e.offsetX, e.offsetY);
                ctx.strokeStyle = document.getElementById("color").value;
                ctx.lineWidth = document.getElementById("size").value;
                ctx.lineCap = "round";
                ctx.lineJoin = "round";
                ctx.stroke();
            }
        });

        canvas.addEventListener("mouseup", function() {
            drawing = false;
        });

        canvas.addEventListener("mouseleave", function() {
            drawing = false;
        });

        function clearCanvas() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>

</body>
</html>
~~~


## OUTPUT
![alt text](<Screenshot 2026-12-09 133739.png>)
![alt text](<Screenshot 2026-12-09 134428.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
