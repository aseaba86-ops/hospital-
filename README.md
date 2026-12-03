<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Hospital</title>
  <style>
    body { background:#f0f8ff; font-family:Arial; margin:0; text-align:center; }
    h1 { background:#0077b6; color:white; padding:20px; margin:0; }
    h2, h3 { color:#0077b6; }
    nav { background:#023e8a; padding:10px; }
    nav a { color:white; margin:6px; text-decoration:none; }
    section { padding:15px; }
    .card { background:white; margin:10px; padding:15px; border-radius:10px; }
    input, select, button { padding:10px; margin:5px; }
    table { margin:auto; border-collapse:collapse; background:white; }
    th, td { border:1px solid #ccc; padding:8px; }
    footer { background:#023e8a; color:white; padding:15px; }
  </style>
</head>
<body>

<h1>Welcome to My Hospital</h1>
<nav>
  <a href="#home">Home</a>
  <a href="#services">Services</a>
  <a href="#doctors">Doctors</a>
  <a href="#registration">Register</a>
  <a href="#login">Login</a>
  <a href="#contact">Contact</a>
</nav>

<section id="home">
  <h2>Your Health is Our Priority</h2>
  <p>We provide quality healthcare.</p>
</section>

<section id="dashboard">
  <h2>Hospital Dashboard</h2>
  <div class="card">Patients: <b id="patientCount">0</b></div>
  <div class="card">Doctors: <b>15</b></div>
  <div class="card">Appointments: <b>35</b></div>
  <div class="card">Departments: <b>8</b></div>
</section>

<section id="services">
  <h2>Our Medical Services</h2>
  <div class="card"><h3>Emergency Service</h3><p>24 Hours Emergency Care</p></div>
  <div class="card"><h3>Laboratory Service</h3><p>Blood and Medical Testing</p></div>
  <div class="card"><h3>Pharmacy Service</h3><p>Medicine and Drug Services</p></div>
  <div class="card"><h3>Outpatient Service</h3><p>Medical Consultation and Treatment</p></div>
</section>

<section id="doctors">
  <h2>Our Doctors</h2>
  <div class="card"><h3>Dr. Amanul Eramisa</h3><p>Specialty: Cardiologist</p><p>Experience: 10 Years</p></div>
  <div class="card"><h3>Dr. Berket Zagayo</h3><p>Specialty: Pediatrician</p><p>Experience: 8 Years</p></div>
  <div class="card"><h3>Dr. Aselefow Abebe</h3><p>Specialty: (add here)</p><p>Experience: (add here)</p></div>
</section>

<section id="registration">
  <h2>Patient Registration</h2>
  <form id="patientForm">
    <input type="text" id="fullName" placeholder="Full Name" required>
    <input type="number" id="age" placeholder="Age" min="1" max="120" required>
    <select id="gender" required>
      <option value="">Select Gender</option>
      <option value="Male">Male</option>
      <option value="Female">Female</option>
    </select>
    <input type="tel" id="patientPhone" placeholder="Phone Number" required>
    <button type="submit">Register Patient</button>
  </form>
  <p id="registrationMessage"></p>

  <input type="text" id="searchPatient" placeholder="Search patient by name...">
  <h3>Registered Patients</h3>
  <table>
    <thead>
      <tr><th>Name</th><th>Age</th><th>Gender</th><th>Phone</th></tr>
    </thead>
    <tbody id="patientTable"></tbody>
  </table>
</section>

<section id="login">
  <h2>Hospital Login</h2>
  <form id="loginForm">
    <input type="text" id="username" placeholder="Enter Username" required>
    <input type="password" id="password" placeholder="Enter Password" required>
    <button type="submit">Login</button>
  </form>
  <p id="loginMessage"></p>
</section>

<section id="contact">
  <h2>Contact Us</h2>
  <p>Phone: 0931205157</p>
  <p>Email: Aseaba@86gmail.com</p>
  <p>Address: Hossana, Ethiopia</p>
  <p>Monday - Sunday, 24 Hours Emergency Service</p>
  <a href="tel:0931205157">Call Our Hospital</a>
</section>

<footer><p>My Hospital</p></footer>

<script>
  alert("Welcome to Our Hospital!");

  var patients = [];

  function showPatients() {
    var search = document.getElementById("searchPatient").value.toLowerCase();
    var table = document.getElementById("patientTable");
    table.innerHTML = "";
    patients.forEach(function (p) {
      if (p.name.toLowerCase().indexOf(search) === -1) return;
      var row = table.insertRow();
      [p.name, p.age, p.gender, p.phone].forEach(function (value) {
        row.insertCell().textContent = value;
      });
    });
    document.getElementById("patientCount").textContent = patients.length;
  }

  document.getElementById("patientForm").addEventListener("submit", function (e) {
    e.preventDefault();
    patients.push({
      name: document.getElementById("fullName").value,
      age: document.getElementById("age").value,
      gender: document.getElementById("gender").value,
      phone: document.getElementById("patientPhone").value
    });
    this.reset();
    document.getElementById("registrationMessage").textContent = "Patient registered!";
    showPatients();
  });

  document.getElementById("searchPatient").addEventListener("input", showPatients);

  document.getElementById("loginForm").addEventListener("submit", function (e) {
    e.preventDefault();
    document.getElementById("loginMessage").textContent = "Login form works (demo only).";
  });
</script>

</body>
</html>
