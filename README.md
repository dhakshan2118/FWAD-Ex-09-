Ex-09- Event Registration using Figma

AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Event Registration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <form class="card" onsubmit="alert('Registration Successful!'); return false;">
    <h1>Event Registration</h1>
    <input type="text" placeholder="Full Name" required>
    <input type="email" placeholder="Email Address" required>
    <input type="tel" placeholder="Phone Number" required>
    <select>
      <option>Web Development Workshop</option>
      <option>UI/UX Design Bootcamp</option>
      <option>AI & Cloud Conference</option>
    </select>
    <button type="submit">Register</button>
  </form>
</body>
</html>
```
```
body {
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg, #4f46e5, #06b6d4);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}
.card {
  background: #fff;
  padding: 25px;
  border-radius: 12px;
  width: 340px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}
h1 { margin: 0 0 6px; text-align: center; font-size: 22px; }
input, select, button {
  padding: 10px;
  border-radius: 6px;
  border: 1px solid #cbd5e1;
  font-size: 14px;
}
button {
  background: #4f46e5;
  color: #fff;
  border: none;
  font-weight: bold;
  cursor: pointer;
}
```

OUTPUT:

<img width="1152" height="864" alt="image" src="https://github.com/user-attachments/assets/1f22a845-712a-4689-8478-8ddcc371cf15" />


RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
