# 🐾 Paw Sense – Intelligent Pet Health & Care Management System

[🌐 LIVE PROJECT DEMO – CLICK HERE](https://deeplearningfinal-project-main.vercel.app/)
## 📌 1. Project Overview

**Paw Sense** is an intelligent pet health and care management system that helps pet owners manage their pets' health, nutrition, grooming, medical records, and everyday wellness through a single digital platform.

Pet owners often depend on different applications, physical documents, and manual methods to manage daily care. Keeping track of vaccinations, medical reports, feeding schedules, nutritional requirements, appointments, and grooming can become difficult and time-consuming.

Paw Sense solves this by bringing essential pet care services together in one centralized platform and adding Artificial Intelligence (AI) features to support smarter pet care decisions. The platform offers a personalized experience using information such as breed, age, weight, activity level, and health records.

## 🎯 2. Project Objective

The primary objective of **Paw Sense** is to build an intelligent, user-friendly platform that simplifies monitoring and maintaining pet wellness.

- **Centralize Pet Information:** Maintain pet profiles with breed, age, weight, gender, medical history, and other details.
- **AI-Based Pet Identification:** Provide image-based dog breed identification.
- **Improve Nutritional Management:** Analyze food images and provide nutritional information, calorie estimates, and personalized dietary guidance.
- **Organize Medical Records:** Upload, store, and manage veterinary reports, vaccination certificates, and medical documents.
- **Monitor Pet Wellness:** View health indicators, activity information, weight records, and wellness logs in one place.
- **Simplify Daily Pet Care:** Manage feeding schedules, grooming appointments, vet visits, and health reminders.
- **Provide AI Assistance:** Integrate an AI chatbot for pet care, nutrition, and general wellness questions.

## 💡 3. Problem Statement

Pet owners frequently struggle to keep their pets' health and daily care organized. Common problems include:

- Difficulty maintaining vaccination and medical records
- Lack of personalized dietary and nutritional guidance
- Challenges in tracking feeding schedules and calorie intake
- Difficulty remembering vet appointments and grooming schedules
- Scattered pet-related documents and health information
- No centralized system for everyday pet care management

**Paw Sense proposes an integrated solution that combines pet management, AI-assisted features, health tracking, and digital record management in a single platform.**

## ✨ 4. Key Features

### 🐶 4.1 Pet Profile Management
- Create and manage individual pet profiles
- Store breed, age, weight, gender, and other details
- Maintain important health and medical information
- Access all registered pets from a centralized dashboard

### 🔍 4.2 AI-Based Dog Breed Identification
- Upload a dog image for breed identification
- Image-based breed classification interface
- Based on the Kaggle Dog Breed Identification dataset
- Displays breed-related information to support pet profiles

### 🍖 4.3 AI Food & Bowl Scanner
- Upload images of pet food or food bowls
- Analyze food-related visual information
- Estimate nutritional values, calories, and food density
- Dietary recommendations based on the pet's profile

### 🩺 4.4 Veterinary Reports & Diagnostics
- Upload veterinary reports in PDF or image formats
- Maintain organized medical documentation
- View and manage clinical reports
- Support health observation and record tracking

### ❤️ 4.5 Health & Wellness Monitoring
- Centralized dashboard for pet health information
- Weight and activity records
- Wellness indicators and health observations
- Overview of important health data

### 📅 4.6 Appointment Management
- Manage veterinary appointments
- Schedule health checkups and vaccination visits
- Organize upcoming appointments and reminders

### 🥗 4.7 Diet Management
- Maintain daily feeding schedules
- Track dietary intake and calorie information
- Generate personalized feeding guidance
- Manage nutritional requirements

### ✂️ 4.8 Pet Grooming
- Explore grooming services
- Manage grooming appointments
- Organize regular grooming activities

### 🔐 4.9 Pet Locker
- Store important pet-related documents
- Manage vaccination certificates and medical records
- Keep travel documents, pet passports, and insurance information
- Digital organization of all essential documents

### 💊 4.10 Pet Pharmacy
- Explore pet medications and healthcare products
- Access clinical supplies and dietary products

### 👥 4.11 Pet Parent Community
- Connect with other pet owners
- Share experiences and information
- Encourage interaction between pet parents and veterinary professionals

### 🤖 4.12 PawsAI – AI Pet Assistant
- Conversational assistant for pet-related queries
- Supports questions on nutrition, general wellness, and pet care
- Uses local Ollama-based LLM integration
- Interactive text-based assistance

## 🛠️ 5. Technologies Used

| Technology        | Purpose                                                |
| ----------------- | ------------------------------------------------------ |
| HTML5             | Webpage structure                                      |
| CSS3              | Styling and responsive interface                       |
| JavaScript        | Frontend functionality and interactions                |
| Python            | Backend server functionality                           |
| Ollama            | Local AI model execution                               |
| Qwen 2.5 Coder 7B | Local language model for the AI assistant              |
| Git & GitHub      | Version control and project management                 |
| Vercel            | Web application deployment                             |

## 🧠 6. AI & Dataset References

**Dog Breed Identification**
- Kaggle Dog Breed Identification dataset
- Stanford Dogs dataset
- Covers 120 dog breed categories

**AI Pet Assistant**
- Ollama for running a local language model
- Qwen 2.5 Coder 7B for conversational assistance

## ⚙️ 7. System Architecture

1. **Frontend:** HTML, CSS, and JavaScript provide the user interface and pet management features.
2. **Backend:** Python handles server-side logic and communication between the frontend and AI services.
3. **AI Integration:** Ollama runs the local language model and processes chatbot requests.
4. **Deployment:** The web application is deployed on Vercel.

## 🚀 8. Live Application

**🌐 Live Website:** [https://deeplearningfinal-project-main.vercel.app/](https://deeplearningfinal-project-main.vercel.app/)

Explore the pet management dashboard, AI-oriented features, health records, diet management, and other pet care modules.

## 💻 9. Running the Project Locally

### Prerequisites
- Python installed
- Git installed
- Ollama installed
- Qwen 2.5 Coder 7B model downloaded

### Step 1: Clone the Repository
```bash
git clone https://github.com/sahithithotakura4-max/paw-sense.git
```

### Step 2: Navigate to the Project Folder
```bash
cd paw-sense
```

### Step 3: Install Ollama
Download Ollama from [https://ollama.com/](https://ollama.com/)

### Step 4: Download the AI Model
```bash
ollama pull qwen2.5-coder:7b
```

### Step 5: Start Ollama
```bash
ollama serve
```
If Ollama is already running in the background, you do not need to start it again.

### Step 6: Start the Python Backend
Go to the directory containing `server.py` and run:
```bash
python server.py
```

### Step 7: Access the Application
Open the local application at the address and port configured by the backend.

> **Note:** Make sure the frontend directory and backend configuration paths are set correctly before running.

## 🔮 10. Future Enhancements

- Improved AI-based disease detection and health risk prediction
- Integration with real-time wearable pet monitoring devices
- Enhanced nutritional analysis using advanced computer vision models
- Personalized recommendations based on long-term health data
- Integration with veterinary clinics for online consultations
- Mobile application support
- Improved multilingual AI chatbot capabilities

## ⚠️ 11. Disclaimer

Paw Sense is an academic project developed for educational and demonstration purposes. AI-generated nutritional suggestions and health-related information should not replace professional veterinary diagnosis, prescriptions, or treatment. Always consult a qualified veterinarian for medical decisions concerning pets.

## 🎓 12. Project Information

- **Project Name:** Paw Sense – Intelligent Pet Health & Care Management System
- **Project Domain:** Deep Learning / Artificial Intelligence / Web Development
- **Project Type:** Academic Final-Year / Course Project
- **Live Deployment:** [https://deeplearningfinal-project-main.vercel.app/](https://deeplearningfinal-project-main.vercel.app/)
- **GitHub Repository:** [https://github.com/sahithithotakura4-max/paw-sense](https://github.com/sahithithotakura4-max/paw-sense)

