# 💪 FitLife AI – Personal Fitness and Diet Planner

An AI-powered personal fitness and diet planning assistant that generates customized workout routines and affordable diet plans based on an individual's fitness goals, body measurements, food preferences, and daily budget.

## 📌 Problem Statement

Many people struggle to maintain consistent fitness routines and affordable healthy diets. They often find it difficult to calculate their calorie requirements, understand their protein needs, choose suitable foods, and follow effective workout schedules.

## 💡 Proposed Solution

**FitLife AI** is an intelligent fitness assistant that uses Large Language Models (LLMs) and AI tools to provide personalized fitness guidance.

Users can enter their personal fitness details and receive customized diet and workout recommendations according to their goals, food preferences, budget, and workout availability.

The platform also provides BMI, protein, and calorie calculations, answers common fitness questions, and stores user profiles in Google Sheets with permission.

---

## ✨ Key Features

- **Personalized Diet Plans:** Generates diet plans according to fitness goals and food preferences.
- **Workout Planning:** Creates gym and home workout routines.
- **BMI Calculator:** Calculates Body Mass Index using height and weight.
- **Protein Calculator:** Estimates daily protein requirements.
- **Calorie Calculator:** Estimates Basal Metabolic Rate (BMR) and Total Daily Energy Expenditure (TDEE).
- **Budget-Friendly Recommendations:** Suggests affordable food options according to the user's daily budget.
- **Fitness FAQ Assistant:** Answers common fitness and nutrition questions using ChromaDB.
- **Conversation Memory:** Remembers user details during the conversation using LangGraph.
- **Google Sheets Integration:** Saves fitness profiles after explicit user permission.
- **Multilingual Interaction:** Supports friendly English or Telugu responses.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | AI agent and tool integration |
| LangGraph | Conversation memory |
| Groq API | Large Language Model |
| GPT-OSS-20B | AI language model |
| ChromaDB | Vector database for FAQ retrieval |
| Google Colab | Development environment |
| Google Sheets | Fitness profile storage |
| Pydantic | Data validation |

---

## 🏗️ System Architecture

```text
                  USER
                    |
                    v
          Personal Fitness Details
                    |
                    v
          FITLIFE AI AGENT
          (LangChain + Groq)
                    |
          +---------+---------+
          |         |         |
          v         v         v
       BMI Tool  Protein   Calorie
                 Tool      Tool
          |         |         |
          +---------+---------+
                    |
          +---------+---------+
          |                   |
          v                   v
      ChromaDB            LangGraph
      Fitness FAQ         Conversation
      Retrieval           Memory
          |                   |
          +---------+---------+
                    |
                    v
          Personalized AI Output
                    |
          +---------+---------+
          |                   |
          v                   v
       Diet Plan         Workout Plan
                    |
                    v
             Google Sheets
           (With User Consent)
```

---

## 📋 User Information Collected

FitLife AI collects the following information to generate personalized recommendations:

| Information | Description |
|---|---|
| Name | User's name |
| Age | Age in years |
| Gender | Male or Female |
| Height | Height in centimeters |
| Weight | Weight in kilograms |
| Fitness Goal | Fat loss, muscle gain, body recomposition, or maintenance |
| Food Preference | Vegetarian, Non-vegetarian, Eggetarian, or Vegan |
| Daily Budget | Available food budget in rupees |
| Workout Location | Gym or Home |
| Workout Days | Number of workout days per week |

Users can also mention injuries or exercise restrictions so the assistant can avoid unsuitable exercise recommendations.

---

## 🧮 AI Fitness Tools

### 1. BMI Calculator

Calculates Body Mass Index using:

**Formula:**

```text
BMI = Weight (kg) / Height (m)²
```

BMI categories used for adults:

| BMI Range | Category |
|---|---|
| Below 18.5 | Underweight |
| 18.5 – 24.9 | Normal weight |
| 25 – 29.9 | Overweight |
| 30 and above | Obesity range |

### 2. Protein Calculator

Estimates daily protein requirements according to body weight and fitness goals.

| Fitness Goal | Protein Estimate |
|---|---|
| Fat Loss | 1.2–1.6 g/kg |
| Muscle Gain | 1.4–1.8 g/kg |
| Fat Loss + Muscle Gain | 1.4–1.8 g/kg |
| Weight Maintenance | 1.2–1.6 g/kg |

### 3. Calorie Calculator

Uses the Mifflin-St Jeor equation to estimate Basal Metabolic Rate (BMR).

**Male:**

```text
BMR = (10 × Weight) + (6.25 × Height)
      - (5 × Age) + 5
```

**Female:**

```text
BMR = (10 × Weight) + (6.25 × Height)
      - (5 × Age) - 161
```

Total Daily Energy Expenditure:

```text
TDEE = BMR × Activity Multiplier
```

Activity multipliers:

| Activity Level | Multiplier |
|---|---:|
| Sedentary | 1.2 |
| Light | 1.375 |
| Moderate | 1.55 |
| Very Active | 1.725 |

The application uses estimated calorie adjustments according to the user's fitness goal. These are general estimates, not medical prescriptions.

---

## 🧠 Fitness FAQ System – ChromaDB

ChromaDB stores fitness-related knowledge and retrieves relevant information based on user questions.

### FAQ Categories

- Protein sources
- Hydration
- Fat loss
- Muscle gain
- Warm-up exercises
- Sleep and recovery
- Vegetarian nutrition
- Non-vegetarian nutrition
- Home workouts
- Gym workouts
- Budget-friendly diets
- Injury precautions
- Supplements

The `search_faq` tool retrieves relevant information and provides it to the AI agent.

---

## 💾 Google Sheets Integration

Google Sheets is used to store user fitness profiles.

### Stored Information

```text
name
age
gender
height_cm
weight_kg
fitness_goal
food_preference
daily_budget
workout_place
workout_days
date
```

**Privacy:** User profiles are saved only after explicit user permission. Injury details and other medical information are not stored by this tool.

---

## ⚙️ Installation and Setup

### Step 1: Open Google Colab

Visit:

https://colab.research.google.com/

Create a new Python notebook.

### Step 2: Install Required Libraries

```python
!pip install -q langchain langchain-groq langgraph gspread chromadb
```

### Step 3: Configure Groq API Key

1. Create an API key from https://console.groq.com/
2. Open Google Colab Secrets.
3. Add a secret named `GROQ_API_KEY`.
4. Paste your API key.
5. Enable notebook access to the secret.

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

### Step 4: Initialize the Groq Model

```python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0.3,
    max_retries=3
)
```

### Step 5: Connect Google Sheets

Authenticate your Google account and create or open the fitness profile spreadsheet using the Google Sheets integration code in the notebook.

### Step 6: Run the Application

Execute the notebook cells in order:

1. Install libraries.
2. Configure the Groq API.
3. Connect Google Sheets.
4. Define Pydantic models and tools.
5. Initialize ChromaDB.
6. Create the FAQ search tool.
7. Initialize the LangChain agent.
8. Test the chatbot.

---

## 💬 Example Usage

### Example 1: Enter Fitness Details

**User:**

```text
Hi, my name is Charan.
I am 19 years old.
My height is 170 cm.
My weight is 80 kg.
My goal is fat loss and muscle gain.
I eat non-vegetarian food.
My daily budget is Rs 150.
I go to the gym 6 days a week.
```

**FitLife AI:**

```text
Welcome to FitLife AI!

I can help you calculate your BMI,
protein requirements and calorie needs.

I can also create an affordable diet plan
and a personalized gym workout schedule.
```

### Example 2: Calculate BMI

**User:**

```text
Calculate my BMI.
```

**FitLife AI:**

```text
BMI = Weight / Height²

Your BMI is calculated using
your provided height and weight.

Here is your BMI result and category.
```

### Example 3: Generate Diet Plan

**User:**

```text
Create a 7-day Andhra-style diet plan
within my Rs 150 daily budget.
```

**FitLife AI:**

```text
FitLife AI generates a personalized
7-day diet plan based on:

- Food preference
- Daily budget
- Fitness goal
- Calorie requirements
- Protein requirements
```

### Example 4: Generate Workout Plan

**User:**

```text
Create a 6-day gym workout plan
for fat loss and muscle gain.
```

**FitLife AI:**

```text
FitLife AI generates a weekly workout
schedule with exercises, sets,
repetitions and rest days.
```

---

## 📂 Project Structure

```text
FitLife-AI/
│
├── FitLife_AI.ipynb
│
├── README.md
│
└── Google_Sheets/
    └── Fitness_Profiles
```

**Note:** Google Sheets is created and maintained in your Google account. It is not a local project folder.

---

## 🚀 Future Enhancements

- Develop a React-based user interface.
- Add user registration and login.
- Integrate a reliable food nutrition database.
- Add real-time food price information.
- Generate downloadable PDF diet and workout plans.
- Add progress tracking and weight history.
- Build interactive fitness dashboards.
- Add an exercise video recommendation system.
- Add multilingual voice interaction.
- Add persistent user profile retrieval.
- Integrate wearable fitness data where supported.

---

## 🔐 Safety and Privacy

- The Groq API key should be stored securely using Google Colab Secrets.
- Fitness profiles are saved only with explicit user consent.
- BMI and calorie calculations are estimates.
- The application does not diagnose medical conditions.
- Users with injuries or medical restrictions should follow qualified healthcare advice.
- Avoid extreme dieting and unsafe workout practices.

---

## 🎯 Expected Outcome

FitLife AI provides an accessible and budget-conscious AI fitness assistant that helps users:

- Understand their basic fitness measurements.
- Estimate their calorie and protein requirements.
- Follow personalized workout schedules.
- Discover affordable healthy food options.
- Maintain consistency in their fitness journey.

**FitLife AI – Your Personal AI Fitness Partner! 💪**

---

## 👨‍💻 Author

**Project:** FitLife AI – Personal Fitness and Diet Planner

**Domain:** Artificial Intelligence | Health & Fitness | Generative AI

**Development Environment:** Google Colab

**Language:** Python

---

## 📜 Disclaimer

FitLife AI is an educational AI project that provides general fitness and nutrition information. It is not a substitute for professional medical, dietary or fitness advice. All nutritional, calorie and exercise recommendations should be evaluated according to individual needs.