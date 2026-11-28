
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Campus Assistant</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f0f4ff;
      color: #172554;
    }
    header {
      background: #1e3a8a;
      color: white;
      padding: 24px;
      text-align: center;
    }
    header p { margin-bottom: 0; }
    main {
      max-width: 900px;
      margin: 30px auto;
      padding: 20px;
    }
    .welcome, .card {
      background: white;
      padding: 22px;
      border-radius: 14px;
      margin-bottom: 20px;
      box-shadow: 0 4px 14px #0000000d;
    }
    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 18px;
    }
    button {
      background: #2563eb;
      color: white;
      border: 0;
      border-radius: 8px;
      padding: 12px 18px;
      cursor: pointer;
      font-size: 15px;
    }
    input {
      padding: 12px;
      width: 100%;
      margin: 10px 0;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
    }
    #answer { margin-top: 15px; line-height: 1.6; }
    footer {
      text-align: center;
      padding: 20px;
      color: #64748b;
    }
  </style>
</head>
<body>
  <header>
    <h1>Smart Campus Assistant</h1>
    <p>Your campus information, all in one place</p>
  </header>

  <main>
    <section class="welcome">
      <h2>Welcome, Student!</h2>
      <p>Find campus information, academic resources, and student services.</p>
    </section>

    <section class="cards">
      <div class="card">
        <h3>📚 Academic Resources</h3>
        <p>Access your learning resources and study information.</p>
        <button onclick="showInfo('academic')">Explore</button>
      </div>

      <div class="card">
        <h3>🗓️ Timetable</h3>
        <p>Keep track of your classes and daily schedule.</p>
        <button onclick="showInfo('timetable')">View</button>
      </div>

      <div class="card">
        <h3>🏫 Campus Services</h3>
        <p>Find information about facilities and student services.</p>
        <button onclick="showInfo('services')">Explore</button>
      </div>
    </section>

    <section class="card">
      <h2>Campus Help Assistant</h2>
      <p>Ask a question about your campus.</p>
      <input id="question" type="text"
        placeholder="Example: Where can I find my timetable?">
      <button onclick="askAssistant()">Ask</button>
      <p id="answer"></p>
    </section>
  </main>

  <footer>
    Smart Campus Assistant | Student Support Portal
  </footer>

  <script>
    function showInfo(topic) {
      const messages = {
        academic: "Please check your college's official academic portal for learning resources.",
        timetable: "Please check your college's official timetable or student portal for class timings.",
        services: "Please contact your college office for verified campus facility information."
      };
      document.getElementById("answer").textContent = messages[topic];
    }

    function askAssistant() {
      const question = document.getElementById("question").value.toLowerCase();
      const answer = document.getElementById("answer");

      if (question.includes("timetable") || question.includes("class")) {
        answer.textContent = "For accurate class timings, please check your college's official timetable.";
      } else if (question.includes("library")) {
        answer.textContent = "Please check your college's official campus directory for library details.";
      } else if (question.includes("office") || question.includes("contact")) {
        answer.textContent = "Please refer to your college's official website for office contact details.";
      } else if (question.trim() === "") {
        answer.textContent = "Please enter a question first.";
      } else {
        answer.textContent = "I don't have that campus information yet. Please check your college's official website or contact the campus office.";
      }
    }
  </script>
</body>
</html>
