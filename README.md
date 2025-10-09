<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Teks Rumpang - Perkenalan</title>
  <style>
    body {
      background-color: #001f3f; /* biru tua */
      font-family: Arial, sans-serif;
      color: #000;
      display: flex;
      justify-content: center;
      padding: 50px;
    }

    .container {
      background-color: #add8e6; /* biru muda */
      padding: 30px;
      border-radius: 10px;
      max-width: 700px;
      width: 100%;
    }

    .container h2 {
      text-align: center;
    }

    .audio-player {
      text-align: center;
      margin-bottom: 20px;
    }

    .gap-fill {
      margin: 20px 0;
      font-size: 18px;
      line-height: 1.8;
    }

    input[type="text"] {
      width: 100px;
      background-color: #ffffff; /* putih */
      border: 1px solid #ccc;
      padding: 5px;
      border-radius: 5px;
    }

    .buttons {
      text-align: center;
      margin-top: 20px;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      margin: 5px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    #checkBtn {
      background-color: #28a745;
      color: white;
    }

    #resetBtn {
      background-color: #dc3545;
      color: white;
    }

    #feedback {
      text-align: center;
      margin-top: 20px;
      font-weight: bold;
      font-size: 18px;
    }
  </style>
</head>
<body>

  <div class="container">
    <h2>Isi Teks Rumpang Setelah Mendengarkan Rekaman</h2>

    <div class="audio-player">
      <audio controls>
        <source src="https://juna-arjuna.github.io/Media-Pembelajaran/perkenalan.mp3" type="audio/mpeg">
        Your browser does not support the audio element.
      </audio>
    </div>

    <div class="gap-fill">
      My name is Junaidi, and I was 
      <input type="text" id="input1" placeholder=""> 
      in Kudus in 
      <input type="text" id="input2" placeholder="">.
      I live in a small 
      <input type="text" id="input3" placeholder=""> 
      called Kaliwungu, Kudus Regency. I'm 
      <input type="text" id="input4" placeholder=""> 
      and have 
      <input type="text" id="input5" placeholder=""> 
      children. I work as a 
      <input type="text" id="input6" placeholder=""> 
      at MTs NU Nurul Huda. My 
      <input type="text" id="input7" placeholder=""> 
      is website development.
    </div>

    <div class="buttons">
      <button id="checkBtn" onclick="checkAnswers()">Hasil</button>
      <button id="resetBtn" onclick="resetFields()">Reset</button>
    </div>

    <div id="feedback"></div>
  </div>

  <script>
    function checkAnswers() {
      const answers = [
        document.getElementById('input1').value.trim().toLowerCase(),
        document.getElementById('input2').value.trim().toLowerCase(),
        document.getElementById('input3').value.trim().toLowerCase(),
        document.getElementById('input4').value.trim().toLowerCase(),
        document.getElementById('input5').value.trim().toLowerCase(),
        document.getElementById('input6').value.trim().toLowerCase(),
        document.getElementById('input7').value.trim().toLowerCase()
      ];

      const correctAnswers = ['born', '1984', 'village', 'married', 'three', 'teacher', 'passion'];

      let isCorrect = true;
      for (let i = 0; i < answers.length; i++) {
        if (answers[i] !== correctAnswers[i]) {
          isCorrect = false;
          break;
        }
      }

      const feedback = document.getElementById('feedback');
      if (isCorrect) {
        feedback.textContent = "Hebat. Jawaban anda benar";
        feedback.style.color = "green";
      } else {
        feedback.textContent = "Maaf. Jawaban anda salah, ulangi lagi";
        feedback.style.color = "red";
      }
    }

    function resetFields() {
      for (let i = 1; i <= 7; i++) {
        document.getElementById(`input${i}`).value = '';
      }
      document.getElementById('feedback').textContent = '';
    }
  </script>

</body>
</html>
