# Vyūh – Drug Inventory & Supply Chain Tracking System

Vyūh is a robust, AI-powered Drug Inventory and Supply Chain Tracking System developed to streamline pharmaceutical logistics, improve medicine availability, combat counterfeiting, and enhance national healthcare distribution efficiency.

---

## 🚀 Features

### 🔐 End-to-End Product Tracking
- Every drug batch is tagged with a unique QR code and holographic anti-tampering seal.
- Enables full traceability across the supply chain — from manufacturer to patient.
- Users (distributors, hospitals, pharmacies) can scan and verify product authenticity instantly.

### 🧠 Smart Inventory Management
- Real-time tracking of stock levels at warehouses, pharmacies, and hospitals.
- AI-powered auto-ordering system calculates depletion rates and places refill orders to avoid shortages.
- Warehouse tools help organize stock, avoid overstocking, and eliminate expired or duplicate items.

### 📄 Automated Documentation Processing
- Uses Google Vision AI to read and verify documents attached to each batch.
- Prevents unauthorized movement — products cannot leave facilities unless validated.
- Auto-updates digital records on both sender and receiver systems.

### 📦 Order Management System
- Tracks full order lifecycle: creation, approval, shipment, delivery, and returns.
- Enables quoting, negotiation, billing, invoicing, and payment status updates.
- Maintains transparency between suppliers and buyers.

### 🔄 Smart Contracts (Blockchain Ready)
- Supports automated, tamper-proof agreements between supply chain actors.
- Smart contracts trigger auto-payments, shipment releases, and updates when conditions are met.
- Reduces third-party dependency and improves trust.

### 🧾 Billing & Invoicing
- Integrated billing and invoicing system for seamless transactions.
- Tracks payment status and flags discrepancies like overbilling or duplication.
- Supports manual and auto-invoicing based on configurations.

### 📊 Demand Forecasting & Analytics
- Gathers real-time supply chain data from all nodes.
- Applies machine learning models to predict future drug demand patterns.
- Helps manufacturers and distributors make informed stocking decisions.

### 📉 Consumption Analysis
- Analyzes medicine usage patterns at hospitals and medical institutions.
- Helps prepare for seasonal demand spikes and avoid overstock/wastage.
- Identifies underused or misused inventory.

### 🔁 Return & Feedback Handling
- Allows recipients to return damaged or counterfeit goods securely.
- Photo evidence, reason tagging, and OTP verification for return logging.
- LLM-based feedback analysis using models like LLaMA for continuous improvement.

### 🧬 Anti-Counterfeit Mechanisms
- Triple-layered security: QR codes, holograms, and scratch-seals.
- OTP verification during delivery to ensure secure handover.
- Real-time authenticity checks via mobile scanning or dashboard tools.

### 🌍 Multilingual & Inclusive Interface
- Supports vernacular Indian languages for regional inclusivity.
- Empowers rural health workers, pharmacists, and non-English speakers.
- Mobile-optimized for accessibility in low-tech environments.

### 🌐 Online Monitoring Dashboard
- Live dashboards for hospitals, regulators, and manufacturers.
- Tracks procurement, delivery, vendor performance, and inventory flow.
- Enables centralized, data-driven policy decisions at state and national levels.

---

## 🧩 Tech Stack

Frontend: React, Tailwind CSS, Material UI  
Backend (Collaborative): Node.js, Express.js, MongoDB  
ML Components: Python, Pandas, Scikit-learn (used by backend team)  
AI Services: Google Vision API, LLaMA integration for feedback processing  
Security Tools: OTP system, QR verification, Hologram validation  
Cloud: AWS (basics in use), scalable deployment planning  
Dev Tools: Git, VS Code, Figma (UI Prototyping)

---

## ⚙️ Installation (Frontend Only)

```bash
git clone https://github.com/01pritam/AyuTrack.git
cd AyuTrack
npm install
npm start
```

Access the app at: https://ayutrack.vercel.app/

---

## 🛠️ Contributing

Contributions are welcome!

```bash
# Fork this repository
git checkout -b feature/your-feature
git commit -m "Add your feature"
git push origin feature/your-feature
# Then open a Pull Request
```

---

## 📌 Roadmap

- Blockchain integration for medical contract verification  
- Offline scanning capabilities with local sync  
- QR code-based product lookup via SMS gateway  
- Doctor-side prescription tracking integration  
- Real-time stock alert API for emergency response

---

## 📄 License

This project is licensed under the MIT License. See the LICENSE file for more information.

---
