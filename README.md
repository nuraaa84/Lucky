<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Определение площади многоугольников</title>
  <script async src="https://docs.opencv.org/4.x/opencv.js"></script>
  <style>
    body {
      font-family: "Segoe UI", sans-serif;
      background: #f3f6fa;
      text-align: center;
      padding: 30px;
      color: #222;
    }
    h1 { color: #0078d7; }
    input[type="file"] {
      margin-top: 20px;
      padding: 10px;
    }
    canvas {
      display: block;
      margin: 20px auto;
      border: 2px dashed #0078d7;
      border-radius: 10px;
      background: white;
      max-width: 90%;
    }
    .result-box {
      margin-top: 20px;
      padding: 15px;
      background: #fff;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      max-width: 500px;
      margin-left: auto;
      margin-right: auto;
    }
    .formula {
      font-family: monospace;
      color: #0078d7;
    }
  </style>
</head>
<body>
  <h1>Определение площади многоугольников</h1>
  <p>Загрузите изображение фигуры, и сайт подберёт формулу для её площади.</p>
  <input type="file" id="imageInput" accept="image/*" />
  <canvas id="canvas"></canvas>

  <div class="result-box" id="result"></div>

  <script>
    const input = document.getElementById('imageInput');
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    const resultDiv = document.getElementById('result');

    input.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const img = new Image();
      img.onload = () => {
        canvas.width = img.width;
        canvas.height = img.height;
        ctx.drawImage(img, 0, 0);
        detectShape();
      };
      img.src = URL.createObjectURL(file);
    });

    function shapeInfo(sides) {
      switch (sides) {
        case 3:
          return {
            name: "Треугольник",
            formula: "S = ½ · a · h",
            desc: "Площадь равна половине произведения основания на высоту."
          };
        case 4:
          return {
            name: "Четырёхугольник (возможно квадрат или прямоугольник)",
            formula: "S = a · b или S = a²",
            desc: "Для прямоугольника: произведение сторон, для квадрата: квадрат стороны."
          };
        case 5:
          return {
            name: "Пятиугольник",
            formula: "S = (5/4)·a²·ctg(π/5)",
            desc: "Площадь правильного пятиугольника через сторону a."
          };
        case 6:
          return {
            name: "Шестиугольник",
            formula: "S = (3√3 / 2)·a²",
            desc: "Формула правильного шестиугольника."
          };
        default:
          return {
            name: sides + "-угольник",
            formula: "S = по общей формуле многоугольника",
            desc: "Используется формула Гаусса (shoelace formula) для координат вершин."
          };
      }
    }

    function detectShape() {
      let src = cv.imread(canvas);
      let gray = new cv.Mat();
      cv.cvtColor(src, gray, cv.COLOR_RGBA2GRAY, 0);
      cv.GaussianBlur(gray, gray, new cv.Size(5, 5), 0);
      let edges = new cv.Mat();
      cv.Canny(gray, edges, 50, 150);
      let contours = new cv.MatVector();
      let hierarchy = new cv.Mat();
      cv.findContours(edges, contours, hierarchy, cv.RETR_EXTERNAL, cv.CHAIN_APPROX_SIMPLE);

      let maxContour = null;
      let maxArea = 0;
      for (let i = 0; i < contours.size(); i++) {
        let cnt = contours.get(i);
        let area = cv.contourArea(cnt);
        if (area > maxArea) {
          maxArea = area;
          maxContour = cnt;
        }
      }

      if (!maxContour) {
        resultDiv.innerHTML = "Фигура не найдена. Попробуйте другое изображение.";
        return;
      }

      let peri = cv.arcLength(maxContour, true);
      let approx = new cv.Mat();
      cv.approxPolyDP(maxContour, approx, 0.02 * peri, true);

      let sides = approx.rows;
      let info = shapeInfo(sides);

      resultDiv.innerHTML = `
        <h3>✅ Обнаружена фигура: ${info.name}</h3>
        <p><b>Количество сторон:</b> ${sides}</p>
        <p><b>Формула площади:</b> <span class="formula">${info.formula}</span></p>
        <p>${info.desc}</p>
        <p><b>Приблизительная площадь по пикселям:</b> ${maxArea.toFixed(0)} px²</p>
      `;

      // нарисовать контур
      ctx.drawImage(canvas, 0, 0);
      let color = new cv.Scalar(0, 0, 255, 255);
      cv.drawContours(src, contours, -1, color, 2);
      cv.imshow(canvas, src);

      src.delete(); gray.delete(); edges.delete();
      contours.delete(); hierarchy.delete(); approx.delete();
    }
  </script>
</body>
</html>
