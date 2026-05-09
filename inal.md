<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HTML5 Canvas Drawing App</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(to right, #74ebd5, #ACB6E5);
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }.container {
  background: white;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
  text-align: center;
}

h1 {
  margin-bottom: 15px;
  color: #333;
}

.toolbar {
  margin-bottom: 15px;
}

button, input[type="color"] {
  padding: 10px;
  margin: 5px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
}

button {
  background: #4CAF50;
  color: white;
}

button:hover {
  background: #45a049;
}

canvas {
  border: 3px solid #333;
  border-radius: 10px;
  background: #fff;
  cursor: crosshair;
}

  </style>
</head>
<body>  <div class="container">
    <h1>HTML5 Canvas Drawing App</h1><div class="toolbar">
  <label><b>Choose Color:</b></label>
  <input type="color" id="colorPicker" value="#000000">

  <button onclick="clearCanvas()">Clear Screen</button>
</div>

<canvas id="drawingCanvas" width="700" height="400"></canvas>

  </div>  <script>
    const canvas = document.getElementById('drawingCanvas');
    const ctx = canvas.getContext('2d');
    const colorPicker = document.getElementById('colorPicker');

    let drawing = false;

    // Start Drawing
    canvas.addEventListener('mousedown', startDrawing);

    // Stop Drawing
    canvas.addEventListener('mouseup', stopDrawing);
    canvas.addEventListener('mouseleave', stopDrawing);

    // Draw on Mouse Move
    canvas.addEventListener('mousemove', draw);

    function startDrawing(e) {
      drawing = true;
      draw(e);
    }

    function stopDrawing() {
      drawing = false;
      ctx.beginPath();
    }

    function draw(e) {
      if (!drawing) return;

      ctx.lineWidth = 4;
      ctx.lineCap = 'round';
      ctx.strokeStyle = colorPicker.value;

      const rect = canvas.getBoundingClientRect();

      ctx.lineTo(e.clientX - rect.left, e.clientY - rect.top);
      ctx.stroke();
      ctx.beginPath();
      ctx.moveTo(e.clientX - rect.left, e.clientY - rect.top);
    }

    // Clear Canvas Function
    function clearCanvas() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
    }
  </script></body>
</html>
