# 📝 Sign-Up Form

A sign-up form page built with HTML5 and CSS3 as part of The Odin Project curriculum, featuring a split layout, custom typography, form input validation states, and interactive focus styling.

## 🛠️ Technologies

- **Frontend:** HTML5, CSS3 (Flexbox, `@font-face`, Pseudo-classes)
- **Tools:** VS Code, Browser DevTools
- **Version Control:** Git and GitHub

## ✨ Features

- **📐 Split-Screen Layout:** Two-column layout with a visual sidebar on the left and a structured sign-up workflow on the right.
- **🏷️ Custom Logo Banner:** Semi-transparent overlay banner featuring the Odin logo and custom **Norse Bold** typography.
- **📋 Organized Form Fields:** Clean grouping for First Name, Last Name, Email, Phone Number, Password, and Confirm Password with linked labels.
- **🎯 Focus State Styling:** Highlights active input fields with a distinct border and subtle shadow using `:focus`.
- **🚨 Invalid Input Feedback:** Highlights invalid password entries using `:user-invalid` and field validation attributes.
- **✅ Submit & Login Prompt:** Connected submit button (`Create Account`) and a login link prompt below the form card.

## ⚙️ Development Process

The project was structured around HTML and CSS:

- `index.html` – Defines the split-screen containers, introductory text, sign-up form inputs, and action section.
- `style.css` – Handles Flexbox layout, custom font loading (`@font-face`), spacing, button styling, and `:focus` / `:user-invalid` states.
- `fonts/` & `images/` – Stores custom font assets and visual media (logo and background imagery).

## 📚 What I Learned

- Scaffolding page sections before styling individual components.
- Using Flexbox (`display: flex`, `gap`, alignment) to structure multi-part layouts cleanly.
- Loading custom fonts with `@font-face` and matching font-family names accurately.
- Applying CSS pseudo-classes (`:focus`, `:user-invalid`) alongside HTML form validation attributes (`required`, `minlength`).
- Linking a submit button outside or separate from a form using the `form` attribute.

## ⚙️ Running the Project

**Prerequisites**

A modern web browser (Chrome, Firefox, Edge, etc.) and a code editor.

**Setup**

Clone the repository:

```bash
git clone [https://github.com/favoureudoh/odin-sign-up.git](https://github.com/favoureudoh/odin-sign-up.git)
```

Navigate into the project folder:
```
cd sign-up-form
```

**Start the application**

Open `index.html` in your browser or launch it using the VS Code Live Server extension.