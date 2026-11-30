# 💪 FitLife AI – Personal Fitness and Diet Planner

An AI-powered fitness and nutrition chatbot built using **Python, LangChain, and Groq LLM**. It provides personalized workout recommendations, affordable diet plans, BMI calculations, and daily protein estimates based on individual fitness goals and budgets.

## 📌 Problem Statement

Many people struggle to maintain consistent fitness routines and affordable healthy diets. They often lack proper guidance regarding nutrition, exercise selection, calorie requirements, and protein intake.

## 💡 Proposed Solution

FitLife AI is an intelligent personal fitness and diet planning assistant that uses Large Language Models (LLMs) to provide personalized fitness guidance.

Users can interact with the chatbot to receive workout routines, diet recommendations, BMI calculations, and protein requirements based on their personal details, fitness goals, and food preferences.

## ✨ Key Features

- **AI Fitness Chatbot:** Answers fitness and nutrition-related questions.
- **Personalized Diet Plans:** Generates affordable Indian diet plans.
- **Workout Recommendations:** Creates weekly workout schedules based on fitness goals.
- **BMI Calculator:** Calculates Body Mass Index using height and weight.
- **Protein Calculator:** Estimates daily protein requirements based on weight and fitness goals.
- **Budget-Friendly Nutrition:** Suggests affordable food options according to daily budgets.
- **Food Preferences:** Supports vegetarian and non-vegetarian diets.
- **Conversation Memory:** Maintains previous user messages and responses during the session.
- **CSV Testing:** Tests chatbot responses against predefined expected keywords.
- **LangChain Agent:** Uses BMI and protein calculator tools through agent-based tool calling.
- **Safety Guidelines:** Avoids extreme diets and unsafe workout recommendations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | LLM application framework |
| LangChain Groq | Connects Groq models with LangChain |
| Groq API | AI model inference |
| GPT-OSS-20B | Generates fitness recommendations |
| ChatPromptTemplate | Structures AI prompts |
| MessagesPlaceholder | Maintains conversation history |
| StrOutputParser | Converts model responses into text |
| LangChain Agent | Executes calculator tools |
| CSV | Chatbot response testing |
| Google Colab | Development environment |

## 🏗️ System Architecture

```text
                 USER
                   |
                   v
          FITNESS INFORMATION
                   |
                   v
             LANGCHAIN
                   |
          +--------+--------+
          |                 |
          v                 v
    SYSTEM PROMPT     CHAT HISTORY
          |                 |
          +--------+--------+
                   |
                   v
                GROQ LLM
              GPT-OSS-20B
                   |
                   v
           LANGCHAIN AGENT
                   |
          +--------+--------+
          |                 |
          v                 v
      BMI TOOL         PROTEIN TOOL
          |                 |
          +--------+--------+
                   |
                   v
          PERSONALIZED OUTPUT
                   |
          +--------+--------+
          |                 |
          v                 v
       DIET PLAN       WORKOUT PLAN
```

## 📋 User Information

The chatbot can collect the following information:

1. Name
2. Age
3. Gender (optional)
4. Height
5. Weight
6. Fitness Goal
   - Weight Loss
   - Muscle Gain
   - Fat Loss + Muscle Gain
   - Weight Maintenance
7. Food Preference
   - Vegetarian
   - Non-Vegetarian
8. Daily Food Budget
9. Workout Preference (Gym/Home)
10. Workout Days Per Week
11. Injuries or Exercise Restrictions

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/FitLife-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd FitLife-AI
```

### 3. Install Dependencies

```bash
pip install langchain langchain-groq langchain-core langchain-classic
```

### 4. Configure Groq API Key

1. Visit https://console.groq.com/
2. Create a Groq account.
3. Generate an API key.
4. Open Google Colab.
5. Navigate to the Secrets section.
6. Create a secret named `GROQ_API_KEY`.
7. Paste your API key and enable notebook access.

The code accesses the key using:

```python
from google.colab import userdata
import os

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

### 5. Run the Project

Open `FitLife_AI.ipynb` in Google Colab and execute the notebook cells in order.

## 🧮 BMI Calculation

The project calculates BMI using:

**Formula:**

```text
BMI = Weight (kg) / Height (m)²
```

The result is classified into:

| BMI Range | Category |
|---|---|
| Below 18.5 | Underweight |
| 18.5 – 24.9 | Normal Weight |
| 25 – 29.9 | Overweight |
| 30 and above | Obesity Range |

## 💪 Protein Calculation

The project estimates daily protein requirements using body weight and fitness goals.

| Fitness Goal | Protein Estimate |
|---|---|
| Muscle Gain | 1.6 g/kg |
| Fat Loss | 1.6 g/kg |
| Weight Maintenance | 1.2 g/kg |

**Example:**

For a person weighing 80 kg with a muscle-gain goal:

```text
Protein = 80 × 1.6

Daily Protein Target = 128 grams
```

These are simplified starting estimates, not universal medical or nutritional prescriptions.

## 🧪 CSV Testing

The project includes a CSV-based testing function to check whether chatbot responses contain expected keywords.

Example `test.csv`:

```csv
question,must_include
"What is your name?","FitLife AI"
"Can you create a diet plan?","diet"
"What information do you need?","weight"
"Can you suggest a workout routine?","workout"
"Can you calculate BMI?","BMI"
```

Run the testing function:

```python
run_tests("/content/test.csv")
```

The function displays PASS or FAIL for each test case and calculates the overall pass percentage.

## 🤖 LangChain Agent

The project uses LangChain's `create_agent` functionality to provide access to two calculator tools:

**1. BMI Tool**

- Accepts weight in kilograms.
- Accepts height in meters.
- Calculates BMI.
- Returns the corresponding BMI category.

**2. Protein Tool**

- Accepts body weight.
- Accepts fitness goal.
- Estimates daily protein requirements.

These tools allow the AI agent to perform calculations instead of relying only on generated text.

## 📂 Project Structure

```text
FitLife-AI/
│
├── FitLife_AI.ipynb
│
├── test.csv
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

## 🔮 Future Enhancements

- Develop a Streamlit-based user interface.
- Add user registration and login.
- Store user profiles using a database.
- Add calorie requirement calculations.
- Implement seven-day diet plan generation.
- Add workout progress tracking.
- Integrate food image recognition.
- Add weight progress charts.
- Provide regional Indian diet recommendations.
- Add daily water intake tracking.
- Implement persistent user memory.
- Add personalized fitness reminders.

## 🔐 Security

- Store Groq API keys securely using Colab Secrets or environment variables.
- Never upload API keys to GitHub.
- Validate user inputs before calculations.
- Avoid storing sensitive user information unnecessarily.
- Apply appropriate safety checks to fitness recommendations.

## ⚠️ Disclaimer

FitLife AI provides general fitness and nutrition information for educational purposes only.

It does not replace professional medical advice, diagnosis, or treatment. Users with medical conditions, injuries, or special nutritional requirements should consult qualified healthcare professionals before following any workout or diet plan.

## 🎯 Project Objective

The main objective of FitLife AI is to make personalized fitness guidance affordable and accessible by combining Artificial Intelligence, natural language processing, and basic fitness calculations.

## 👨‍💻 Project Information

**Project Name:** FitLife AI

**Domain:** Artificial Intelligence / Health and Fitness

**Programming Language:** Python

**AI Framework:** LangChain

**LLM Provider:** Groq

**Model:** GPT-OSS-20B

**Development Platform:** Google Colab

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub!

---

**FitLife AI – Your Fitness Journey, Powered by Artificial Intelligence! 💪**