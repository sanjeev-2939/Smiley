# Ex07 Smiley Drawing using HTML5 Canvas
## Date: 05-12-2026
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
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ex07 Smiley Drawing using HTML5 Canvas</title>
  <style>
    :root {
      --bg-start: #0f172a;
      --bg-end: #1e293b;
      --card-bg: rgba(255, 255, 255, 0.96);
      --text-main: #0f172a;
      --text-muted: #475569;
      --accent: #f59e0b;
      --accent-hover: #d97706;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      min-height: 100vh;
      background: linear-gradient(135deg, var(--bg-start), var(--bg-end));
      color: var(--text-main);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }

    .app-card {
      width: 100%;
      max-width: 760px;
      background: var(--card-bg);
      border-radius: 20px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.35);
      padding: 28px;
      display: flex;
      flex-direction: column;
      gap: 22px;
    }

    .header {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      justify-content: space-between;
      gap: 8px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 14px;
    }

    .header h1 {
      font-size: 1.35rem;
      font-weight: 700;
      letter-spacing: -0.02em;
    }

    .badge {
      font-size: 0.78rem;
      font-weight: 600;
      color: #92400e;
      background: #fef3c7;
      padding: 4px 10px;
      border-radius: 999px;
    }

    .workspace {
      display: grid;
      grid-template-columns: 1fr;
      gap: 24px;
      align-items: center;
    }

    @media (min-width: 680px) {
      .workspace {
        grid-template-columns: auto 1fr;
      }
    }

    .canvas-frame {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #f8fafc;
      border: 2px solid var(--border);
      border-radius: 16px;
      padding: 16px;
    }

    canvas {
      display: block;
      max-width: 100%;
      height: auto;
      border-radius: 12px;
      background: #ffffff;
      box-shadow: inset 0 0 0 1px #e2e8f0;
    }

    .controls {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .control-group {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .control-label {
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .btn-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    button {
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 600;
      border: 1px solid var(--border);
      background: #ffffff;
      color: var(--text-main);
      padding: 9px 14px;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.16s ease;
    }

    button:hover {
      background: #f1f5f9;
      border-color: #cbd5e1;
    }

    button.active {
      background: var(--accent);
      color: #ffffff;
      border-color: var(--accent);
    }

    button.primary {
      background: #0f172a;
      color: #ffffff;
      border-color: #0f172a;
    }

    button.primary:hover {
      background: #1e293b;
    }

    .color-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .swatch {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      border: 2px solid #ffffff;
      box-shadow: 0 0 0 1px #cbd5e1;
      padding: 0;
    }

    .swatch.active {
      box-shadow: 0 0 0 2px #0f172a;
      transform: scale(1.08);
    }

    .toggle-row {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.9rem;
      color: var(--text-main);
      cursor: pointer;
      user-select: none;
    }

    .toggle-row input {
      width: 17px;
      height: 17px;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .status-note {
      font-size: 0.82rem;
      color: var(--text-muted);
      background: #f8fafc;
      border-left: 3px solid var(--accent);
      padding: 10px 12px;
      border-radius: 6px;
      line-height: 1.45;
    }
  </style>
</head>
<body>
  <main class="app-card">
    <header class="header">
      <h1>Ex07: Smiley Drawing using HTML5 Canvas</h1>
      <span class="badge">HTML5 Canvas 2D</span>
    </header>

    <section class="workspace">
      <div class="canvas-frame">
        <canvas id="smileyCanvas" width="360" height="360" aria-label="HTML5 Canvas Smiley Face"></canvas>
      </div>

      <div class="controls">
        <div class="control-group">
          <span class="control-label">Expression</span>
          <div class="btn-row" id="moodButtons">
            <button type="button" data-mood="happy" class="active">Happy</button>
            <button type="button" data-mood="wink">Wink</button>
            <button type="button" data-mood="excited">Big Smile</button>
            <button type="button" data-mood="cool">Cool</button>
          </div>
        </div>

        <div class="control-group">
          <span class="control-label">Face Color</span>
          <div class="color-row" id="colorSwatches">
            <button type="button" class="swatch active" data-color="#FFD93D" style="background: #FFD93D;" aria-label="Classic Yellow"></button>
            <button type="button" class="swatch" data-color="#FDBA74" style="background: #FDBA74;" aria-label="Warm Peach"></button>
            <button type="button" class="swatch" data-color="#86EFAC" style="background: #86EFAC;" aria-label="Mint Green"></button>
            <button type="button" class="swatch" data-color="#93C5FD" style="background: #93C5FD;" aria-label="Sky Blue"></button>
          </div>
        </div>

        <label class="toggle-row">
          <input type="checkbox" id="gridToggle" />
          <span>Show coordinate grid &amp; center axes</span>
        </label>

        <div class="btn-row">
          <button type="button" id="downloadBtn" class="primary">Download PNG</button>
          <button type="button" id="resetBtn">Reset</button>
        </div>

        <p class="status-note" id="statusNote">
          Drawn with <code>arc()</code>, radial gradients, and 2D path methods on a 360&times;360 HTML5 Canvas.
        </p>
      </div>
    </section>
  </main>

  <script>
    const canvas = document.getElementById("smileyCanvas");
    const ctx = canvas.getContext("2d");

    const state = {
      mood: "happy",
      faceColor: "#FFD93D",
      showGrid: false
    };

    function shadeHex(hex, percent) {
      const num = parseInt(hex.replace("#", ""), 16);
      const r = Math.min(255, Math.max(0, (num >> 16) + percent));
      const g = Math.min(255, Math.max(0, ((num >> 8) & 0x00ff) + percent));
      const b = Math.min(255, Math.max(0, (num & 0x0000ff) + percent));
      return "#" + ((1 << 24) + (r << 16) + (g << 8) + b).toString(16).slice(1);
    }

    function drawGrid() {
      const step = 30;
      ctx.save();
      ctx.strokeStyle = "#e2e8f0";
      ctx.lineWidth = 1;
      for (let x = step; x < canvas.width; x += step) {
        ctx.beginPath();
        ctx.moveTo(x, 0);
        ctx.lineTo(x, canvas.height);
        ctx.stroke();
      }
      for (let y = step; y < canvas.height; y += step) {
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(canvas.width, y);
        ctx.stroke();
      }
      ctx.strokeStyle = "#94a3b8";
      ctx.setLineDash([4, 4]);
      ctx.beginPath();
      ctx.moveTo(canvas.width / 2, 0);
      ctx.lineTo(canvas.width / 2, canvas.height);
      ctx.moveTo(0, canvas.height / 2);
      ctx.lineTo(canvas.width, canvas.height / 2);
      ctx.stroke();
      ctx.restore();
    }

    function drawEye(x, y, isWink) {
      ctx.save();
      if (isWink) {
        ctx.beginPath();
        ctx.arc(x, y + 4, 16, Math.PI * 1.15, Math.PI * 1.85, false);
        ctx.lineWidth = 5;
        ctx.lineCap = "round";
        ctx.strokeStyle = "#1e293b";
        ctx.stroke();
      } else {
        ctx.beginPath();
        ctx.arc(x, y, 16, 0, Math.PI * 2);
        ctx.fillStyle = "#1e293b";
        ctx.fill();

        ctx.beginPath();
        ctx.arc(x - 5, y - 5, 5, 0, Math.PI * 2);
        ctx.fillStyle = "#ffffff";
        ctx.fill();
      }
      ctx.restore();
    }

    function drawSunglasses(cx, eyeY) {
      ctx.save();
      ctx.fillStyle = "#0f172a";
      ctx.strokeStyle = "#0f172a";
      ctx.lineWidth = 5;

      ctx.beginPath();
      ctx.roundRect(cx - 82, eyeY - 22, 66, 44, 12);
      ctx.fill();

      ctx.beginPath();
      ctx.roundRect(cx + 16, eyeY - 22, 66, 44, 12);
      ctx.fill();

      ctx.beginPath();
      ctx.moveTo(cx - 16, eyeY - 6);
      ctx.lineTo(cx + 16, eyeY - 6);
      ctx.moveTo(cx - 114, eyeY - 12);
      ctx.lineTo(cx - 82, eyeY - 10);
      ctx.moveTo(cx + 82, eyeY - 10);
      ctx.lineTo(cx + 114, eyeY - 12);
      ctx.stroke();

      ctx.strokeStyle = "rgba(255,255,255,0.45)";
      ctx.lineWidth = 3;
      ctx.lineCap = "round";
      ctx.beginPath();
      ctx.moveTo(cx - 70, eyeY - 12);
      ctx.lineTo(cx - 56, eyeY - 2);
      ctx.moveTo(cx + 28, eyeY - 12);
      ctx.lineTo(cx + 42, eyeY - 2);
      ctx.stroke();
      ctx.restore();
    }

    function drawSmiley() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      if (state.showGrid) {
        drawGrid();
      }

      const cx = canvas.width / 2;
      const cy = canvas.height / 2;
      const radius = 128;

      ctx.save();
      ctx.beginPath();
      ctx.arc(cx, cy + 8, radius, 0, Math.PI * 2);
      ctx.fillStyle = "rgba(15, 23, 42, 0.12)";
      ctx.fill();
      ctx.restore();

      const grad = ctx.createRadialGradient(cx - 38, cy - 42, 16, cx, cy, radius);
      grad.addColorStop(0, shadeHex(state.faceColor, 28));
      grad.addColorStop(0.75, state.faceColor);
      grad.addColorStop(1, shadeHex(state.faceColor, -26));

      ctx.beginPath();
      ctx.arc(cx, cy, radius, 0, Math.PI * 2);
      ctx.fillStyle = grad;
      ctx.fill();
      ctx.lineWidth = 4;
      ctx.strokeStyle = "#b45309";
      ctx.stroke();

      ctx.save();
      ctx.fillStyle = "rgba(244, 63, 94, 0.25)";
      ctx.beginPath();
      ctx.arc(cx - 72, cy + 16, 18, 0, Math.PI * 2);
      ctx.arc(cx + 72, cy + 16, 18, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();

      const eyeY = cy - 34;
      if (state.mood === "cool") {
        drawSunglasses(cx, eyeY);
      } else {
        drawEye(cx - 46, eyeY, false);
        drawEye(cx + 46, eyeY, state.mood === "wink");
      }

      ctx.beginPath();
      ctx.arc(cx, cy + 4, 10, 0, Math.PI * 2);
      ctx.fillStyle = "#ea580c";
      ctx.fill();
      ctx.lineWidth = 2;
      ctx.strokeStyle = "#9a3412";
      ctx.stroke();

      ctx.save();
      ctx.strokeStyle = "#1e293b";
      ctx.lineWidth = 6;
      ctx.lineCap = "round";

      if (state.mood === "excited") {
        ctx.beginPath();
        ctx.arc(cx, cy + 20, 62, 0.12 * Math.PI, 0.88 * Math.PI, false);
        ctx.closePath();
        ctx.fillStyle = "#991b1b";
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(cx, cy + 68, 22, Math.PI, 0, false);
        ctx.fillStyle = "#fb7185";
        ctx.fill();
      } else {
        ctx.beginPath();
        ctx.arc(cx, cy + 18, 60, 0.18 * Math.PI, 0.82 * Math.PI, false);
        ctx.stroke();
      }
      ctx.restore();
    }

    document.getElementById("moodButtons").addEventListener("click", (e) => {
      const btn = e.target.closest("button[data-mood]");
      if (!btn) return;
      state.mood = btn.dataset.mood;
      document.querySelectorAll("#moodButtons button").forEach((b) => {
        b.classList.toggle("active", b === btn);
      });
      drawSmiley();
    });

    document.getElementById("colorSwatches").addEventListener("click", (e) => {
      const btn = e.target.closest("button[data-color]");
      if (!btn) return;
      state.faceColor = btn.dataset.color;
      document.querySelectorAll("#colorSwatches .swatch").forEach((b) => {
        b.classList.toggle("active", b === btn);
      });
      drawSmiley();
    });

    document.getElementById("gridToggle").addEventListener("change", (e) => {
      state.showGrid = e.target.checked;
      drawSmiley();
    });

    document.getElementById("downloadBtn").addEventListener("click", () => {
      const link = document.createElement("a");
      link.download = "smiley-canvas.png";
      link.href = canvas.toDataURL("image/png");
      link.click();
      document.getElementById("statusNote").textContent = "Exported smiley-canvas.png from the HTML5 Canvas.";
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      state.mood = "happy";
      state.faceColor = "#FFD93D";
      state.showGrid = false;
      document.getElementById("gridToggle").checked = false;
      document.querySelectorAll("#moodButtons button").forEach((b) => {
        b.classList.toggle("active", b.dataset.mood === "happy");
      });
      document.querySelectorAll("#colorSwatches .swatch").forEach((b) => {
        b.classList.toggle("active", b.dataset.color === "#FFD93D");
      });
      document.getElementById("statusNote").innerHTML =
        "Drawn with <code>arc()</code>, radial gradients, and 2D path methods on a 360&times;360 HTML5 Canvas.";
      drawSmiley();
    });

    window.addEventListener("load", drawSmiley);
    drawSmiley();
  </script>
</body>
</html>
```
## OUTPUT
![alt text](<Screenshot (213).png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
