# Star-Fitness-GYM
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Star Fitness Gym - Fitness Center</title>

    <script
      type="text/javascript"
      src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"
    ></script>
    <script type="text/javascript">
      (function () {
        emailjs.init({
          publicKey: "JxdpHOwUN2MISI3HU",
        });
      })();
    </script>

    <style>
      :root {
        --primary-color: #e53935; /* Gym Red */
        --secondary-color: #ffebee;
        --text-color: #e0e0e0; /* Light text for dark theme */
        --bg-color: #121212; /* Dark background */
        --card-bg: #1e1e1e;
        --input-bg: #2c2c2c;
      }

      html {
        scroll-behavior: smooth;
      }

      body {
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        margin: 0;
        background-color: var(--bg-color);
        color: var(--text-color);
        line-height: 1.6;
        overflow-x: hidden;
      }

      /* --- NEW ANIMATIONS --- */
      @keyframes fadeInUp {
        from {
          opacity: 0;
          transform: translateY(40px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      @keyframes popIn {
        0% {
          opacity: 0;
          transform: scale(0.8);
        }
        100% {
          opacity: 1;
          transform: scale(1);
        }
      }

      .fade-in-section {
        opacity: 0;
        transform: translateY(30px);
        transition:
          opacity 0.8s ease-out,
          transform 0.8s ease-out;
        will-change: opacity, visibility;
      }

      .fade-in-section.is-visible {
        opacity: 1;
        transform: none;
      }
      /* ---------------------- */

      /* --- NEW VIDEO HEADER --- */
      .video-header {
        position: relative;
        min-height: 60vh;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        text-align: center;
        padding: 60px 20px;
        box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
        border-bottom: 4px solid var(--primary-color);
        overflow: hidden;
      }

      .bg-video {
        position: absolute;
        top: 50%;
        left: 50%;
        min-width: 100%;
        min-height: 100%;
        width: auto;
        height: auto;
        transform: translateX(-50%) translateY(-50%);
        z-index: 0;
        opacity: 0.3; /* Darkened so text remains readable */
        object-fit: cover;
      }

      .header-content {
        position: relative;
        z-index: 1;
      }
      /* ------------------------ */

      header h1 {
        margin: 0 0 10px 0;
        font-size: 3.5em;
        text-transform: uppercase;
        letter-spacing: 2px;
        color: var(--primary-color);
        text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.8);
        animation: fadeInUp 0.8s ease-out forwards;
      }

      header p {
        font-size: 1.2em;
        font-weight: 500;
        text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.8);
        opacity: 0;
        animation: fadeInUp 0.8s ease-out 0.3s forwards;
      }

      nav {
        background-color: #000;
        position: sticky;
        top: 0;
        z-index: 1000;
        display: flex;
        justify-content: center;
        flex-wrap: wrap;
        padding: 15px;
        box-shadow: 0 2px 5px rgba(0, 0, 0, 0.5);
      }

      nav a {
        color: white;
        margin: 0 15px;
        text-decoration: none;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 1px;
        transition:
          color 0.3s,
          transform 0.3s;
        display: inline-block;
      }

      nav a:hover {
        color: var(--primary-color);
        transform: translateY(-2px);
      }

      .container {
        max-width: 1000px;
        margin: 0 auto;
        padding: 30px 20px;
      }

      .card {
        background: var(--card-bg);
        padding: 30px;
        margin-bottom: 30px;
        border-radius: 8px;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        transition:
          transform 0.3s,
          box-shadow 0.3s;
        border: 1px solid #333;
      }

      .card:hover {
        transform: translateY(-5px);
        box-shadow: 0 6px 20px rgba(229, 57, 53, 0.15);
      }

      h2 {
        color: var(--primary-color);
        border-bottom: 2px solid #333;
        padding-bottom: 10px;
        margin-top: 0;
        text-transform: uppercase;
      }

      .form-group {
        margin-bottom: 15px;
      }
      .form-group label {
        display: block;
        font-weight: bold;
        margin-bottom: 5px;
        color: #bbb;
      }
      .form-group input,
      .form-group select {
        width: 100%;
        padding: 12px;
        border: 1px solid #444;
        background-color: var(--input-bg);
        color: white;
        border-radius: 4px;
        box-sizing: border-box;
        font-size: 16px;
        transition:
          border-color 0.3s,
          box-shadow 0.3s;
      }

      .form-group input:focus,
      .form-group select:focus {
        outline: none;
        border-color: var(--primary-color);
        box-shadow: 0 0 8px rgba(229, 57, 53, 0.3);
      }

      button {
        background-color: var(--primary-color);
        color: white;
        padding: 14px 20px;
        border: none;
        border-radius: 4px;
        cursor: pointer;
        font-size: 16px;
        font-weight: bold;
        text-transform: uppercase;
        letter-spacing: 1px;
        width: 100%;
        transition:
          background-color 0.3s,
          transform 0.1s,
          box-shadow 0.3s;
      }

      button:hover {
        background-color: #b71c1c;
        box-shadow: 0 4px 12px rgba(229, 57, 53, 0.4);
      }

      button:active {
        transform: scale(0.98);
      }

      button:disabled {
        background-color: #555;
        cursor: not-allowed;
        box-shadow: none;
      }

      #bmi-result,
      #session-result,
      #bill-result {
        margin-top: 20px;
        display: none;
      }

      .booking-ticket {
        background-color: #2c2c2c;
        border: 2px dashed var(--primary-color);
        border-radius: 8px;
        padding: 20px;
        text-align: left;
        color: var(--text-color);
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
        position: relative;
      }

      .ticket-header {
        text-align: center;
        border-bottom: 1px dashed #555;
        padding-bottom: 15px;
        margin-bottom: 15px;
      }

      .ticket-header h3 {
        margin: 0 0 5px 0;
        color: var(--primary-color);
        font-size: 1.5em;
      }

      .ticket-detail {
        margin-bottom: 10px;
        font-size: 16px;
        display: flex;
        justify-content: space-between;
        border-bottom: 1px solid #444;
        padding-bottom: 5px;
      }

      .ticket-detail:last-child {
        border-bottom: none;
      }

      .ticket-detail span {
        font-weight: bold;
        color: #fff;
      }

      .ticket-footer {
        text-align: center;
        margin-top: 15px;
        font-style: italic;
        color: #999;
        font-size: 0.9em;
      }

      .gallery-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
      }

      .gallery-grid div {
        background: #000;
        height: 250px;
        border-radius: 4px;
        display: flex;
        align-items: center;
        justify-content: center;
        overflow: hidden;
      }

      .gallery-grid img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        opacity: 0.8;
        transition:
          transform 0.5s ease,
          opacity 0.5s ease;
      }

      .gallery-grid img:hover {
        transform: scale(1.1);
        opacity: 1;
      }

      footer {
        background-color: #000;
        color: #777;
        text-align: center;
        padding: 30px 20px;
        margin-top: 40px;
        border-top: 2px solid var(--primary-color);
      }
    </style>
  </head>

  <body>
    <header class="video-header">
      <video autoplay loop muted playsinline class="bg-video">
        <source
          src="https://assets.mixkit.co/videos/preview/mixkit-man-training-with-a-kettlebell-in-the-gym-23058-large.mp4"
          type="video/mp4"
        />
        Your browser does not support HTML5 video.
      </video>
      <div class="header-content">
        <h1>Star Fitness Gym</h1>
        <p>Unleash Your Inner Strength & Build Your Best Self</p>
      </div>
    </header>

    <nav>
      <a href="#introduction">Welcome</a>
      <a href="#about">About Us</a>
      <a href="#features">Facilities</a>
      <a href="#bmi-calculator">BMI Checker</a>
      <a href="#bill-calculator">Pricing</a>
      <a href="#book-session">Free Trial</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Location</a>
    </nav>

    <div class="container">
      <section id="introduction" class="fade-in-section">
        <div class="card">
          <h2>Welcome to Star Fitness GYM</h2>
          <p>
            Hello future athletes! I'm the founder of
            <strong>Star Fitness GYM</strong>. We built this space to combine
            cutting-edge fitness technology with raw, unapologetic hard work.
            Whether you are taking your first steps into fitness or are a
            seasoned bodybuilder, welcome to your new home. 💪🔥
          </p>
        </div>
      </section>

      <section id="about" class="fade-in-section">
        <div class="card">
          <h2>About the Gym</h2>
          <p>
            Star Fitness GYM is designed to help you crush your fitness goals
            using state-of-the-art equipment and expert guidance. We believe
            that true strength is built through discipline, consistency, and a
            supportive community.
          </p>
          <p>
            From High-Intensity Interval Training (HIIT) and powerlifting
            platforms to dedicated cardio zones and recovery rooms, we provide
            everything you need to push past your limits and forge a healthier,
            stronger body.
          </p>
        </div>
      </section>

      <section id="features" class="fade-in-section">
        <div class="card">
          <h2>Premium Facilities</h2>
          <ul style="color: #ccc">
            <li>
              <strong style="color: #fff">Free Weights & Machines:</strong>
              Top-tier Olympic bars, dumbbells up to 100kg, and modern
              resistance machines.
            </li>
            <li>
              <strong style="color: #fff">Cardio Deck:</strong> Treadmills,
              stair climbers, and rowers with immersive digital screens.
            </li>
            <li>
              <strong style="color: #fff">Personal Training:</strong> Certified
              coaches to build custom programs and fix your form.
            </li>
            <li>
              <strong style="color: #fff">BMI & Body Comp Tracking:</strong>
              In-house technology to measure your progress accurately.
            </li>
          </ul>
        </div>
      </section>

      <section id="bmi-calculator" class="fade-in-section">
        <div class="card">
          <h2>Interactive BMI Calculator</h2>
          <p>
            Track your baseline. Enter your details below to calculate your Body
            Mass Index (BMI).
          </p>

          <div class="form-group">
            <label for="name">Name:</label>
            <input type="text" id="name" placeholder="Enter your name" />
          </div>
          <div class="form-group">
            <label for="age">Age:</label>
            <input type="number" id="age" placeholder="Enter your age" />
          </div>
          <div class="form-group">
            <label for="height">Height (in cm):</label>
            <input type="number" id="height" placeholder="e.g., 175" />
          </div>
          <div class="form-group">
            <label for="weight">Weight (in kg):</label>
            <input type="number" id="weight" placeholder="e.g., 70" />
          </div>

          <button onclick="calculateBMI()">Calculate My BMI</button>

          <div
            id="bmi-result"
            style="
              padding: 15px;
              border-radius: 4px;
              text-align: center;
              font-weight: bold;
              font-size: 1.2em;
            "
          ></div>
        </div>
      </section>

      <section id="bill-calculator" class="fade-in-section">
        <div class="card">
          <h2>Membership & PT Calculator</h2>
          <p>Estimate your monthly investment in your health.</p>

          <div class="form-group">
            <label for="membership-months"
              >Standard Gym Membership (₹1500/month):</label
            >
            <input
              type="number"
              id="membership-months"
              placeholder="e.g., 3 months"
              min="0"
            />
          </div>
          <div class="form-group">
            <label for="pt-sessions"
              >Personal Training Sessions (₹800/session):</label
            >
            <input
              type="number"
              id="pt-sessions"
              placeholder="e.g., 10 sessions"
              min="0"
            />
          </div>

          <button onclick="calculateBill()">Calculate Total Price</button>

          <div
            id="bill-result"
            style="
              padding: 15px;
              border-radius: 4px;
              text-align: center;
              font-weight: bold;
              font-size: 1.2em;
            "
          ></div>
        </div>
      </section>

      <section id="book-session" class="fade-in-section">
        <div class="card">
          <h2>Book a Session / Free Trial</h2>
          <p>
            Ready to hit the iron? Book a free trial, group class, or a 1-on-1
            personal training session today.
          </p>

          <div class="form-group">
            <label for="session-name">Full Name:</label>
            <input
              type="text"
              id="session-name"
              placeholder="Enter your name"
            />
          </div>
          <div class="form-group">
            <label for="session-type">Session Type:</label>
            <select id="session-type">
              <option value="" disabled selected>Select an option...</option>
              <option value="1-Day Free Trial">1-Day Free Trial</option>
              <option value="1-on-1 Personal Training">
                1-on-1 Personal Training
              </option>
              <option value="CrossFit Group Class">CrossFit Group Class</option>
              <option value="Nutrition & Diet Consult">
                Nutrition & Diet Consult
              </option>
            </select>
          </div>
          <div class="form-group">
            <label for="session-date">Preferred Date:</label>
            <input type="date" id="session-date" />
          </div>
          <div class="form-group">
            <label for="session-time">Preferred Time:</label>
            <input type="time" id="session-time" />
          </div>

          <button id="submitBookingBtn" onclick="bookSession()">
            Confirm Booking
          </button>

          <div id="session-result"></div>
        </div>
      </section>

      <section id="gallery" class="fade-in-section">
        <div class="card">
          <h2>Gym Floor Gallery</h2>
          <p>Take a look at where the magic happens.</p>
          <div class="gallery-grid">
            <div>
              <a href="https://unsplash.com/s/photos/gym" target="_blank">
                <img
                  src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?auto=format&fit=crop&w=500&q=80"
                  alt="Free Weights"
                />
              </a>
            </div>

            <div>
              <a href="https://unsplash.com/s/photos/workout" target="_blank">
                <img
                  src="https://images.unsplash.com/photo-1517836357463-d25dfe09ce14?auto=format&fit=crop&w=500&q=80"
                  alt="Workout Space"
                />
              </a>
            </div>

            <div>
              <a href="https://unsplash.com/s/photos/cardio" target="_blank">
                <img
                  src="https://images.unsplash.com/photo-1534258936925-c58bed479fcb?auto=format&fit=crop&w=500&q=80"
                  alt="Cardio Equipment"
                />
              </a>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="fade-in-section">
        <div class="card">
          <h2>Find Us</h2>
          <p><strong>Manager:</strong> Monu Manikant</p>
          <p><strong>Trainer:</strong> Monu Manikant</p>
          <p>
            <strong>Email:</strong>
            <a
              href="mailto:monu2026@gmail.com"
              style="color: var(--primary-color)"
              >monu2026@gmail.com</a
            >
          </p>

          <p><strong>Phone:</strong> +91 8709713621</p>
          <p>
            <strong>Address:</strong> First Floor Kavi Chowk, Shahpur Patori,
            Bihar. India - 848504
          </p>
          <br />
          <button
            onclick="
              alert(
                'Thanks for reaching out! A coach will be in touch with you shortly to get you started.',
              )
            "
          >
            Contact Gym Staff
          </button>
        </div>
      </section>
    </div>

    <footer>
      <p>© 2026 Star Fitness Gym.</p>
    </footer>

    <script>
      // Scroll Reveal Logic
      document.addEventListener("DOMContentLoaded", function () {
        const observer = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                entry.target.classList.add("is-visible");
                observer.unobserve(entry.target);
              }
            });
          },
          { threshold: 0.1 },
        );

        document.querySelectorAll(".fade-in-section").forEach((section) => {
          observer.observe(section);
        });
      });

      function calculateBMI() {
        let name = document.getElementById("name").value;
        let heightCm = document.getElementById("height").value;
        let weightKg = document.getElementById("weight").value;
        let resultDiv = document.getElementById("bmi-result");

        if (
          heightCm === "" ||
          weightKg === "" ||
          heightCm <= 0 ||
          weightKg <= 0
        ) {
          resultDiv.style.display = "block";
          resultDiv.style.animation =
            "popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards";
          resultDiv.style.backgroundColor = "#ffebee";
          resultDiv.style.color = "#c62828";
          resultDiv.innerHTML = "Please enter valid height and weight values.";
          return;
        }

        let heightM = heightCm / 100;
        let bmi = (weightKg / (heightM * heightM)).toFixed(1);

        let category = "";
        let bgColor = "";
        let textColor = "#fff";

        if (bmi < 18.5) {
          category = "Underweight (Time to bulk up!)";
          bgColor = "#ffb74d";
        } else if (bmi >= 18.5 && bmi <= 24.9) {
          category = "Normal weight (Keep crushing it!)";
          bgColor = "#4caf50";
        } else if (bmi >= 25 && bmi <= 29.9) {
          category = "Overweight (Let's cut some body fat!)";
          bgColor = "#ff9800";
        } else {
          category = "Obese (Time to get to work!)";
          bgColor = "#e53935";
        }

        let greeting = name ? `Hey ${name}, ` : "";

        resultDiv.style.animation = "none";
        resultDiv.offsetHeight;
        resultDiv.style.animation = null;

        resultDiv.style.display = "block";
        resultDiv.style.animation =
          "popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards";
        resultDiv.style.backgroundColor = bgColor;
        resultDiv.style.color = textColor;
        resultDiv.innerHTML = `${greeting}Your BMI is <strong>${bmi}</strong>.<br> This is considered: <strong>${category}</strong>.`;
      }

      function calculateBill() {
        let monthsQty =
          parseInt(document.getElementById("membership-months").value) || 0;
        let ptQty = parseInt(document.getElementById("pt-sessions").value) || 0;
        let resultDiv = document.getElementById("bill-result");

        if (monthsQty <= 0 && ptQty <= 0) {
          resultDiv.style.display = "block";
          resultDiv.style.animation =
            "popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards";
          resultDiv.style.backgroundColor = "#ffebee";
          resultDiv.style.color = "#c62828";
          resultDiv.innerHTML =
            "Please enter at least 1 month or 1 session to calculate.";
          return;
        }

        let subtotal = monthsQty * 1500 + ptQty * 800;
        let gst = subtotal * 0.18;
        let grandTotal = subtotal + gst;

        resultDiv.style.animation = "none";
        resultDiv.offsetHeight;
        resultDiv.style.animation = null;

        resultDiv.style.display = "block";
        resultDiv.style.animation =
          "popIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards";
        resultDiv.style.backgroundColor = "#2c2c2c";
        resultDiv.style.color = "#fff";

        resultDiv.innerHTML = `
          <div style="text-align: left; max-width: 300px; margin: 0 auto;">
            <p style="margin: 5px 0; display: flex; justify-content: space-between;">
              <span style="color: #bbb;">Subtotal:</span> <span>₹${subtotal.toFixed(2)}</span>
            </p>
            <p style="margin: 5px 0; display: flex; justify-content: space-between;">
              <span style="color: #bbb;">GST (18%):</span> <span>₹${gst.toFixed(2)}</span>
            </p>
            <hr style="border: 0.5px solid #555;">
            <p style="margin: 5px 0; display: flex; justify-content: space-between; font-size: 1.2em; color: var(--primary-color);">
              <strong>Grand Total:</strong> <strong>₹${grandTotal.toFixed(2)}</strong>
            </p>
          </div>
        `;
      }

      function bookSession() {
        let name = document.getElementById("session-name").value;
        let type = document.getElementById("session-type").value;
        let date = document.getElementById("session-date").value;
        let time = document.getElementById("session-time").value;
        let resultDiv = document.getElementById("session-result");
        let btn = document.getElementById("submitBookingBtn");

        if (name === "" || type === "" || date === "" || time === "") {
          resultDiv.style.display = "block";
          resultDiv.style.animation =
            "popIn 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards";
          resultDiv.innerHTML = `
            <div style="background-color: #ffebee; color: #c62828; padding: 15px; border-radius: 4px; text-align: center; font-weight: bold;">
              ⚠️ Please fill in all the details to secure your spot.
            </div>`;
          return;
        }

        let sessionId = "GYM-" + Math.floor(Math.random() * 10000) + 90000;

        btn.innerText = "Securing Spot...";
        btn.disabled = true;

        let templateParams = {
          patient_name: name,
          session_type: type,
          session_date: date,
          session_time: time,
          session_id: sessionId,
          to_email: "mr.jerry1925@gmail.com",
        };

        emailjs
          .send("service_ngrycoo", "template_fmuqbeb", templateParams)
          .then(
            function (response) {
              console.log("SUCCESS!", response.status, response.text);

              resultDiv.style.display = "block";
              resultDiv.style.animation =
                "popIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards";
              resultDiv.innerHTML = `
                  <div class="booking-ticket">
                    <div class="ticket-header">
                      <h3>🏋️ Booking Confirmed!</h3>
                      <p style="margin:0; color: #bbb;">Booking ID: <strong style="color:#fff;">${sessionId}</strong></p>
                    </div>
                    <div class="ticket-body">
                      <div class="ticket-detail"><span>Athlete Name:</span> ${name}</div>
                      <div class="ticket-detail"><span>Session:</span> ${type}</div>
                      <div class="ticket-detail"><span>Date:</span> ${date}</div>
                      <div class="ticket-detail"><span>Time:</span> ${time}</div>
                    </div>
                    <div class="ticket-footer">
                      Time to grind! Check your email for details and arrive 10 minutes early. 👟
                    </div>
                  </div>
                `;

              document.getElementById("session-name").value = "";
              document.getElementById("session-type").value = "";
              document.getElementById("session-date").value = "";
              document.getElementById("session-time").value = "";
              btn.innerText = "Confirm Booking";
              btn.disabled = false;
            },
            function (error) {
              console.log("FAILED...", error);
              alert(
                "Failed to send the booking email. Please check your Console for errors or verify your EmailJS keys.",
              );
              btn.innerText = "Confirm Booking";
              btn.disabled = false;
            },
          );
      }
    </script>
  </body>
</html>
