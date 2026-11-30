# 💪 FitLife AI – Personal Fitness and Diet Planner

An AI-powered personal fitness and diet planning assistant built using **Python, LangChain, Groq LLM, and Google Sheets**.

FitLife AI helps users achieve their fitness goals by generating personalized workout routines, affordable diet plans, BMI calculations, protein requirements, and calorie estimates based on their body measurements, food preferences, and daily budgets.

---

## 📌 Problem Statement

Many people struggle to maintain consistent fitness routines and affordable healthy diets. They often lack proper knowledge about nutrition, workout schedules, calorie requirements, and protein intake.

Following generic fitness plans may not meet individual requirements because everyone has different body measurements, fitness goals, food preferences, and financial budgets.

## 💡 Proposed Solution

FitLife AI provides an intelligent fitness assistant that uses Large Language Models (LLMs) to generate personalized fitness and nutrition recommendations.

Users can interact with the chatbot and provide their personal details, fitness goals, food preferences, workout availability, and daily food budget.

The AI agent uses specialized calculation tools and stores user fitness profiles in Google Sheets with user permission.

---

## ✨ Key Features

- **AI Fitness Chatbot:** Answers fitness, workout, and nutrition-related questions.
- **Personalized Diet Planner:** Generates affordable Indian diet plans.
- **Workout Planner:** Creates weekly workout schedules based on individual fitness goals.
- **BMI Calculator:** Calculates Body Mass Index using height and weight.
- **Protein Calculator:** Estimates daily protein requirements based on fitness goals.
- **Calorie Calculator:** Estimates BMR and daily maintenance calories using the Mifflin-St Jeor equation.
- **Budget-Friendly Nutrition:** Recommends affordable foods based on daily budgets.
- **Food Preferences:** Supports vegetarian, non-vegetarian, eggetarian, and vegan diets.
- **Conversation Memory:** Maintains user information during the current chatbot session.
- **Google Sheets Integration:** Stores fitness profiles with user permission.
- **Pydantic Validation:** Validates user fitness information before saving.
- **LangChain Agent:** Uses tool calling to perform calculations and save profiles.
- **Fitness Safety Guidelines:** Avoids extreme diets and unsafe workout recommendations.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | AI application framework |
| LangChain Groq | Integration with Groq models |
| Groq API | LLM inference |
| GPT-OSS-20B | AI fitness assistant |
| Google Colab | Development environment |
| Google Sheets | Fitness profile storage |
| gspread | Google Sheets API integration |
| Pydantic | Data validation |
| LangChain Tools | BMI, protein, calorie and profile-saving tools |
| Google Authentication | Secure Google account authorization |

---

## 🏗️ System Architecture

```text
                   USER
                     |
                     v
          PERSONAL FITNESS DETAILS
                     |
                     v
              LANGCHAIN AGENT
                     |
              GROQ GPT-OSS-20B
                     |
          +----------+----------+
          |          |           |
          v          v           v
      BMI TOOL   PROTEIN TOOL  CALORIE TOOL
          |          |           |
          +----------+-----------+
                     |
                     v
             FITNESS RECOMMENDATIONS
                     |
           +---------+---------+
           |                   |
           v                   v
       DIET PLAN          WORKOUT PLAN
           |
           v
      BUDGET ANALYSIS
                     |
                     v
          GOOGLE SHEETS INTEGRATION
                     |
                     v
           SAVE FITNESS PROFILE
```

---

## 📋 User Information Required

FitLife AI collects the following information to generate personalized recommendations:

| Information | Description |
|---|---|
| Name | User's name |
| Age | Age in years |
| Gender | Male, female or optional |
| Height | Height in centimeters |
| Weight | Weight in kilograms |
| Fitness Goal | Fat loss, muscle gain, maintenance or recomposition |
| Food Preference | Vegetarian, non-vegetarian, eggetarian or vegan |
| Daily Budget | Food budget in Indian Rupees |
| Workout Place | Gym or Home |
| Workout Days | Number of workout days per week |

Users should also mention any injuries or exercise restrictions before receiving workout recommendations.

---

## 🧮 Fitness Calculation Tools

### 1. BMI Calculator

Calculates Body Mass Index using:

**Formula:**

```text
BMI = Weight (kg) / Height (m)²
```

BMI classification:

| BMI Range | Category |
|---|---|
| Below 18.5 | Underweight |
| 18.5 – 24.9 | Normal Weight |
| 25 – 29.9 | Overweight |
| 30 and above | Obesity Range |

BMI is a screening measure and does not independently diagnose health conditions.

### 2. Protein Calculator

Estimates daily protein requirements according to body weight and fitness goals.

| Fitness Goal | Protein Estimate |
|---|---|
| Muscle Gain | 1.4–1.8 g/kg |
| Fat Loss | 1.2–1.6 g/kg |
| Fat Loss + Muscle Gain | 1.4–1.8 g/kg |
| Weight Maintenance | 1.2–1.6 g/kg |

**Example:**

For an individual weighing 80 kg with a muscle-gain goal:

```text
Protein = 80 × 1.4 to 1.8

Estimated Protein = 112–144 grams/day
```

These are general estimates and may require individual adjustment.

### 3. Calorie Calculator

Uses the Mifflin-St Jeor equation to estimate:

- Basal Metabolic Rate (BMR)
- Total Daily Energy Expenditure (TDEE)
- Estimated maintenance calories

Activity levels supported:

- Sedentary
- Lightly Active
- Moderately Active
- Very Active

The result is an estimate, not an automatic calorie prescription.

---

## 🤖 LangChain Agent Tools

The project includes four custom tools.

| Tool | Function |
|---|---|
| `calculate_bmi` | Calculates BMI and its screening category |
| `calculate_protein` | Estimates daily protein requirements |
| `calculate_calories` | Estimates BMR and maintenance calories |
| `save_fitness_profile` | Saves validated fitness profiles to Google Sheets |

The LangChain agent decides when to invoke these tools based on the user's request.

---

## 📊 Google Sheets Integration

FitLife AI integrates with Google Sheets to maintain user fitness profiles.

**Google Sheet Name:** `FitLife AI Fitness Profiles`

The following information is stored:

| Column | Description |
|---|---|
| name | User's name |
| age | User's age |
| gender | Gender |
| height_cm | Height in centimeters |
| weight_kg | Weight in kilograms |
| fitness_goal | Fitness objective |
| food_preference | Food preference |
| daily_budget | Daily food budget |
| workout_place | Gym or Home |
| workout_days | Workout days per week |
| date | Profile creation date |

**Important:** The chatbot requests user permission before saving profile details. Only the specified fitness profile fields are saved.

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/FitLife-AI.git
```

### Step 2: Navigate to the Project

```bash
cd FitLife-AI
```

### Step 3: Install Required Libraries

```bash
pip install langchain langchain-groq gspread pydantic
```

### Step 4: Configure Groq API Key

1. Visit https://console.groq.com/
2. Create a Groq account.
3. Generate your API key.
4. Open Google Colab.
5. Navigate to the Secrets section.
6. Add a secret named `GROQ_API_KEY`.
7. Paste your API key.
8. Enable notebook access.

The project accesses the key using:

```python
from google.colab import userdata
import os

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

### Step 5: Configure Google Sheets

1. Open your notebook in Google Colab.
2. Run the Google authentication code.
3. Grant the required Google account permissions.
4. The application creates or opens the `FitLife AI Fitness Profiles` spreadsheet.
5. The spreadsheet URL is displayed after initialization.

### Step 6: Run the Project

Open `FitLife_AI.ipynb` in Google Colab and execute all cells in order.

---

## 💬 Example Usage

### Example 1: BMI and Protein Calculation

**User:**

```text
My name is Charan.
I am 19 years old.
My weight is 80 kg.
My height is 168 cm.
My fitness goal is muscle gain.

Calculate my BMI and protein requirements.
```

**Expected Output:**

- BMI calculation
- BMI category
- Estimated daily protein requirement
- Personalized fitness guidance

### Example 2: Affordable Diet Plan

**User:**

```text
I eat non-vegetarian food.
My daily food budget is ₹150.
I want fat loss and muscle gain.
Generate an affordable Andhra-style diet plan.
```

**Expected Output:**

- Breakfast recommendations
- Lunch recommendations
- Evening snacks
- Dinner recommendations
- Estimated calories and protein
- Approximate daily food cost

### Example 3: Workout Plan

**User:**

```text
I go to the gym 6 days a week.
Create a weekly workout schedule for muscle gain.
```

**Expected Output:**

- Weekly workout schedule
- Exercise names
- Sets and repetitions
- Rest periods
- Warm-up and cool-down
- Recovery recommendations

### Example 4: Save Fitness Profile

**User:**

```text
Please save my fitness profile to Google Sheets.
I give permission to save the profile details
I have provided.
```

**Expected Output:**

The fitness profile is validated and saved to the connected Google spreadsheet.

---

## 📂 Project Structure

```text
FitLife-AI/
│
├── FitLife_AI.ipynb
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

---

## 🔮 Future Enhancements

- Develop a Streamlit or React-based user interface.
- Add user registration and login.
- Implement automatic fitness profile retrieval.
- Add persistent memory across sessions.
- Create interactive diet and workout dashboards.
- Integrate food image recognition.
- Add daily calorie and protein tracking.
- Implement weight progress visualization.
- Add personalized reminders.
- Integrate regional Indian food nutrition databases.
- Add exercise demonstration videos.
- Implement advanced meal-budget optimization.

---

## 🔐 Security

- Store API keys securely using Google Colab Secrets.
- Never upload API keys to GitHub.
- Use Google authentication for spreadsheet access.
- Validate profile information using Pydantic.
- Request user permission before saving profile details.
- Avoid storing unnecessary sensitive personal information.
- Do not store detailed medical or injury information in the fitness profile spreadsheet.

---

## ⚠️ Disclaimer

FitLife AI provides general fitness and nutrition information for educational and informational purposes only.

It is not a substitute for professional medical advice, diagnosis, or treatment.

Users with medical conditions, injuries, or special dietary requirements should consult qualified healthcare professionals before following workout or diet recommendations.

---

## 🎯 Project Objective

The primary objective of FitLife AI is to make personalized fitness guidance accessible and affordable by combining Artificial Intelligence, Large Language Models, natural language processing, fitness calculation tools, and cloud-based data storage.

## 👨‍💻 Project Details

| Category | Details |
|---|---|
| Project Name | FitLife AI |
| Domain | Artificial Intelligence / Health and Fitness |
| Language | Python |
| AI Framework | LangChain |
| LLM Provider | Groq |
| AI Model | GPT-OSS-20B |
| Database / Storage | Google Sheets |
| Development Platform | Google Colab |

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub!

---

**FitLife AI – Your Fitness Journey, Powered by Artificial Intelligence! 💪**