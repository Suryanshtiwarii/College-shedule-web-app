# College-shedule-web-app
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>College Schedule - Netflix Style</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background-color: #141414; /* Netflix dark */
      color: #fff;
    }

    header {
      background-color: #e50914; /* Netflix red */
      padding: 1rem;
      text-align: center;
      font-size: 1.8rem;
      font-weight: bold;
      letter-spacing: 1px;
    }

    main {
      max-width: 900px;
      margin: 2rem auto;
      background: #1f1f1f;
      padding: 2rem;
      border-radius: 10px;
      box-shadow: 0 0 15px rgba(0,0,0,0.5);
    }

    form {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr 1fr auto;
      gap: 0.5rem;
      margin-bottom: 2rem;
    }

    input, select, button {
      padding: 0.6rem;
      border-radius: 5px;
      border: none;
      outline: none;
      font-size: 1rem;
    }

    input, select {
      background: #2a2a2a;
      color: #fff;
    }

    button {
      background-color: #e50914;
      color: white;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background-color: #f40612;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    th, td {
      padding: 0.8rem;
      text-align: center;
      border-bottom: 1px solid #333;
    }

    th {
      background-color: #e50914;
    }

    tr:hover {
      background-color: #2a2a2a;
    }

    .footer {
      text-align: center;
      margin-top: 2rem;
      color: #888;
      font-size: 0.9rem;
    }
  </style>
</head>
<body>
  <header>🎓 College Time Schedule</header>
  <main>
    <form id="scheduleForm">
      <input type="text" id="subject" placeholder="Subject" required />
      <input type="text" id="time" placeholder="Time (e.g. 9:00 AM)" required />
      <select id="day" required>
        <option value="">Day</option>
        <option>Monday</option>
        <option>Tuesday</option>
        <option>Wednesday</option>
        <option>Thursday</option>
        <option>Friday</option>
        <option>Saturday</option>
      </select>
      <input type="text" id="room" placeholder="Room No." />
      <button type="submit">Add</button>
    </form>

    <table id="scheduleTable">
      <thead>
        <tr>
          <th>Subject</th>
          <th>Time</th>
          <th>Day</th>
          <th>Room</th>
        </tr>
      </thead>
      <tbody></tbody>
    </table>
  </main>

  <div class="footer">Designed in Netflix Theme 🎬</div>

  <script>
    const form = document.getElementById("scheduleForm");
    const tableBody = document.querySelector("#scheduleTable tbody");

    form.addEventListener("submit", (e) => {
      e.preventDefault();

      const subject = document.getElementById("subject").value;
      const time = document.getElementById("time").value;
      const day = document.getElementById("day").value;
      const room = document.getElementById("room").value;

      if (!subject || !time || !day) {
        alert("Please fill in all required fields!");
        return;
      }

      const row = document.createElement("tr");
      row.innerHTML = `
        <td>${subject}</td>
        <td>${time}</td>
        <td>${day}</td>
        <td>${room || "-"}</td>
      `;
      tableBody.appendChild(row);

      form.reset();
    });
  </script>
</body>
</html>
