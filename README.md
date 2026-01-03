# ⏰ Analog Clock Web App

This is a simple and elegant **Analog Clock** built using **HTML, CSS, and JavaScript**.  
The clock displays real-time hours, minutes, and seconds with smooth hand rotation.

---

## 🚀 Features

- Real-time analog clock
- Hour, minute, and second hands
- Smooth second-by-second updates
- Modern dark UI design
- Pure HTML, CSS, and JavaScript (no libraries)

---

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript (Vanilla JS)

---

## 📂 Project Structure

- Clock.html – Clock structure
- style.css – Clock styling
- clock.js – Time logic
- README.md – Project documentation

---

## ▶️ How to Run

1. Download or clone the repository
2. Open the project folder
3. Open `Clock.html` in any web browser

---

## ⚙️ How It Works

- JavaScript gets the current system time using `Date()`
- Clock hands rotate based on:
  - Hour → `30 × hour + minutes / 2`
  - Minute → `6 × minutes`
  - Second → `6 × seconds`
- The clock updates every second using `setInterval()`

---

## 📌 Future Improvements

- Digital time display
- Date & day display
- Light/Dark mode toggle
- Smooth animation using CSS transitions

---

## 👤 Author

Rahul Rameshwar Nachan  
Front-Stack Developer

---

⭐ If you like this project, give it a star on GitHub!
