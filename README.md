Smart Exam Desk | Comfort & Focus 🎓🌡️

An inclusive design concept for equitable testing environments.

The Smart Exam Desk is a web-based prototype and 3D simulation of a specialized exam desk designed to support students—particularly female students—experiencing period cramps or cold classroom environments. It features an integrated, safe, and discreet heating system to improve physical comfort and academic focus.

🧠 The Problem

Traditional exam furniture ignores physiological barriers to academic success:

Period Pain: Severe cramps can significantly reduce concentration and cognitive performance.

Winter Exams: Cold exam halls lead to physical discomfort and shivering.

Distraction: Students often have to choose between suffering in silence or risking disruption.

💡 The Solution

A standard-looking exam desk with a hidden radiant heating pad, a silent comfort button, and automated safety features. This repository hosts the interactive web presentation and 3D digital twin of the product.

✨ Key Features

🖥️ Interactive 3D Simulation

Real-time Rendering: Fully rotatable 3D model of the desk built with Three.js.

Heat Visualization: Toggling "Comfort Mode" activates particle systems (heat waves) and lighting effects.

Exploded View: "Inside View" toggles the desk layers to reveal the hidden heating pad and control box.

Component Labels: Interactive 3D labels pointing to specific hardware parts.

⚙️ System Logic Simulation

One-Touch Activation: Simulates the physical button press behavior.

Safety Timer: Includes a functional 10-minute countdown timer that auto-shuts off the heating system (mimicking the physical safety constraint).

State Management: React handles the state between the 3D model visuals and the UI overlays.

🌐 Modern UI/UX

Responsive Design: Fully fluid layout using Tailwind CSS.

Educational Content: Sections for Use Cases (Period Comfort, Winter Exams), Safety Compliance, and User Flow.

Single-File Architecture: The entire application (Logic, Styles, 3D Assets) is contained within a single HTML file for easy portability.

🛠️ Tech Stack

This project is built using a No-Build architecture for maximum accessibility and ease of testing. It uses CDN-hosted libraries directly in the browser.

Core: HTML5

Logic: React 18 & ReactDOM (via Babel Standalone)

Styling: Tailwind CSS (via CDN)

3D Graphics: Three.js

Icons: Inline SVG Components

🚀 Quick Start

Since this project uses a single-file architecture with CDN links, there is no npm install or build process required.

Clone the repository:

git clone [https://github.com/vaibhavi0085-source/smart-exam-desk.git](https://github.com/vaibhavi0086-source/smart-exam-desk.git)


Navigate to the folder:

cd smart-exam-desk


Run the App:
Simply double-click smart_exam_desk.html to open it in your default web browser (Chrome, Firefox, Edge, or Safari).

Note: An internet connection is required to load the React, Tailwind, and Three.js libraries from the CDNs.

📂 Project Structure

smart-exam-desk/
├── README.md               # Project documentation
└── smart_exam_desk.html    # The complete application (Code, Styles, Assets)


🤝 Contribution

This is a concept prototype. Contributions regarding the following are welcome:

Improving the Three.js textures/materials.

Adding accessibility features (ARIA labels) to the UI.

Refining the mobile touch controls for the 3D model.

Designed for social innovation and academic well-being.
