# Ex07 Smiley Drawing using HTML5 Canvas
## Date:8/12/2026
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
```
<html>
    <head>
        <title>Smiley Face</title>
    </head>
    <body bgcolor="black">
        <center style="color:white"> M.K. JEEVITH -26018300</center>
        <center>
            <canvas id="smileyCanvas" width="450" height="400"></canvas>
            <script>
                const canvas = document.getElementById('smileyCanvas');
                const ctx = canvas.getContext('2d');
                ctx.beginPath();
                ctx.arc(200, 250, 140, 0, Math.PI * 2, true);
                ctx.fillStyle = 'gold';
                ctx.fill();
                ctx.lineWidth = 6;
                ctx.strokeStyle = 'orange';
                ctx.stroke();
                ctx.beginPath();
                ctx.arc(150, 155, 15, 0, Math.PI * 2, true);
                ctx.fillStyle = 'white';
                ctx.fill();
                ctx.beginPath();
                ctx.arc(250, 155, 15, 0, Math.PI * 2, true);
                ctx.fill();
                ctx.beginPath();
                ctx.arc(205, 250, 45, 0.15 * Math.PI, 0.85 * Math.PI, false);
                ctx.lineWidth = 6;
                ctx.lineCap = 'round';
                ctx.strokeStyle = 'white';
                ctx.stroke();
            </script>
        </center>
    </body>
</html>


```
## OUTPUT
webpage
![alt text](<Screenshot (187).png>)
webserver
![alt text](<Screenshot (188).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
