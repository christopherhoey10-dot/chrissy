<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Arsenal & WWII Quiz</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f4;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    #quiz-container {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.2);
      width: 420px;
    }
    h2 {
      margin-bottom: 10px;
    }
    button {
      display: block;
      width: 100%;
      margin: 5px 0;
      padding: 10px;
      border: none;
      border-radius: 5px;
      background: #c00000;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover {
      background: #900000;
    }
  </style>
</head>
<body>
  <div id="quiz-container">
    <h2 id="question">Question text</h2>
    <div id="answer-buttons"></div>
    <button id="next-btn" style="display:none;">Next</button>
  </div>

  <script>
    const questions = [
      {
        question: "Which Arsenal player is nicknamed 'Starboy'?",
        answers: [
          { text: "Bukayo Saka", correct: true },
          { text: "Martin Ødegaard", correct: false },
          { text: "Gabriel Martinelli", correct: false },
          { text: "Thierry Henry", correct: false }
        ]
      },
      {
        question: "Who was Arsenal’s manager during the Invincibles season (2003/04)?",
        answers: [
          { text: "Arsène Wenger", correct: true },
          { text: "George Graham", correct: false },
          { text: "Mikel Arteta", correct: false },
          { text: "Unai Emery", correct: false }
        ]
      },
      {
        question: "Which stadium did Arsenal move into in 2006?",
        answers: [
          { text: "Highbury", correct: false },
          { text: "Emirates Stadium", correct: true },
          { text: "White Hart Lane", correct: false },
          { text: "Wembley", correct: false }
        ]
      },
      {
        question: "Who is Arsenal’s all-time top scorer?",
        answers: [
          { text: "Thierry Henry", correct: true },
          { text: "Ian Wright", correct: false },
          { text: "Robin van Persie", correct: false },
          { text: "Dennis Bergkamp", correct: false }
        ]
      },
      {
        question: "In which year did World War II begin?",
        answers: [
          { text: "1939", correct: true },
          { text: "1941", correct: false },
          { text: "1945", correct: false },
          { text: "1936", correct: false }
        ]
      },
      {
        question: "What was the codename for the Allied invasion of Normandy in 1944?",
        answers: [
          { text: "Operation Barbarossa", correct: false },
          { text: "Operation Torch", correct: false },
          { text: "Operation Overlord", correct: true },
          { text: "Operation Market Garden", correct: false }
        ]
      },
      {
        question: "Which country did Germany invade to start WWII?",
        answers: [
          { text: "France", correct
