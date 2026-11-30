# FitLife AI -- Personal Fitness and Diet Planner

An AI-powered fitness assistant that helps users create personalized
workout and diet plans based on their fitness goals, body measurements,
food preferences, workout location, available days, and daily budget.

## Problem Statement

Many people struggle to maintain consistent fitness routines and
affordable healthy diets.

## Proposed Solution

FitLife AI is a conversational fitness platform built with LangChain,
Groq, LangGraph, ChromaDB, and Google Sheets. It can estimate basic
fitness metrics, provide goal-oriented food and workout guidance, answer
common fitness questions, and optionally save a user's fitness profile
with their permission.

## Key Features

-   **Personalized fitness guidance:** Generates workout and diet
    suggestions based on the user's profile and goals.
-   **BMI calculation:** Calculates BMI from height and weight and
    explains the result using standard adult BMI categories.
-   **Calorie estimation:** Estimates basal metabolic rate and daily
    energy needs using the Mifflin--St Jeor equation and an activity
    multiplier.
-   **Protein estimation:** Provides an approximate daily protein range
    based on body weight and fitness goal.
-   **Diet planning:** Considers food preference and daily budget when
    suggesting meals.
-   **Workout planning:** Considers whether the user works out at home
    or in a gym, and how many days are available.
-   **Fitness FAQ assistant:** Retrieves relevant information from a
    ChromaDB knowledge collection.
-   **Conversation routing:** Uses LangGraph to route requests to the
    fitness assistant, FAQ assistant, or a general response.
-   **Optional profile storage:** Saves selected profile information to
    Google Sheets only after the user gives permission.
-   **Conversation memory:** Uses LangGraph's in-memory checkpointer to
    retain conversation state during the active runtime.

## Technology Stack

  Technology      Purpose
  --------------- ---------------------------------------
  Python          Main programming language
  Google Colab    Development and execution environment
  Groq            LLM inference
  LangChain       Agent and tool orchestration
  LangGraph       Workflow and intent routing
  ChromaDB        Fitness FAQ retrieval
  Google Sheets   Optional fitness profile storage
  Pydantic        Profile data validation

## System Architecture

``` text
                 User
                  |
                  v
           FitLife AI Chat
                  |
                  v
          LangGraph Workflow
                  |
            Intent Classifier
                  |
       +----------+----------+
       |          |          |
       v          v          v
   Fitness      FAQ       General
   Assistant  Assistant   Response
       |          |
       v          v
  Fitness Tools  ChromaDB
       |
  +----+-------------------+
  |        |       |       |
  v        v       v       v
 BMI   Calories  Protein  Save Profile
                           |
                           v
                      Google Sheets
```

## Fitness Calculations

### 1. BMI

BMI is calculated as:

``` text
BMI = weight in kilograms / (height in metres × height in metres)
```

The result is an estimate and is interpreted using standard adult BMI
categories.

### 2. Daily Calorie Estimate

The project uses the Mifflin--St Jeor equation to estimate basal
metabolic rate (BMR).

**Male:**

``` text
BMR = 10 × weight(kg) + 6.25 × height(cm) - 5 × age + 5
```

**Female:**

``` text
BMR = 10 × weight(kg) + 6.25 × height(cm) - 5 × age - 161
```

Estimated daily energy expenditure is calculated by multiplying BMR by
an activity factor:

  Activity level        Multiplier
  ------------------- ------------
  Sedentary                   1.20
  Lightly active             1.375
  Moderately active           1.55
  Very active                1.725

The application then adjusts the estimate according to the selected
goal. These are estimates, not medical prescriptions.

### 3. Protein Estimate

The application provides an approximate protein range based on body
weight and the selected goal. Individual requirements can vary depending
on training, age, health, and other factors.

## Project Workflow

1.  The user enters a message describing a fitness goal or asks a
    fitness question.
2.  LangGraph's intent classifier identifies the request type.
3.  The workflow routes the request to the relevant assistant.
4.  The fitness assistant can call calculation tools and create guidance
    based on the user's information.
5.  The FAQ assistant searches the ChromaDB collection for relevant
    information.
6.  If the user explicitly agrees, selected profile details can be saved
    to Google Sheets.
7.  The assistant returns a response to the user.

## Setup and Installation

The project is designed to run in Google Colab.

### 1. Install dependencies

Run this in a Colab cell:

``` python
!pip install -q langchain langchain-groq langgraph gspread chromadb
```

### 2. Configure the Groq API key

Add your Groq API key to Google Colab Secrets using the name
`GROQ_API_KEY`.

``` python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

### 3. Initialize the language model

``` python
from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-20b",
    temperature=0.3,
    max_retries=3
)
```

### 4. Configure Google Sheets (optional)

To enable profile storage:

-   Enable Google Sheets access for the Google account used in Colab.
-   Authenticate the account in the notebook.
-   Create or use the spreadsheet named `FitLife AI Fitness Profiles`.
-   Ensure the notebook has permission to access that spreadsheet.

The application can create the spreadsheet if it does not already exist,
provided the authenticated account has permission.

### 5. Run the notebook

Run the notebook cells in order: 1. Install and import dependencies. 2.
Configure the Groq API key. 3. Initialize Google Sheets if profile
storage is required. 4. Define the Pydantic profile model and fitness
calculation tools. 5. Create and populate the ChromaDB FAQ collection.
6. Create the fitness and FAQ agents. 7. Build and compile the LangGraph
workflow. 8. Start chatting with FitLife AI.

## Example Prompts

Try asking:

``` text
I want to lose fat and build muscle. Help me make a plan.
Create a 7-day vegetarian diet plan within my daily budget.
I weigh 75 kg. Estimate my daily protein requirement for muscle gain.
Explain BMI and calculate it using my height and weight.
Create a 5-day gym workout plan for a beginner.
What are some affordable high-protein foods?
How much water should I drink during the day?
```

For personalized results, provide relevant details such as age, sex,
height, weight, activity level, goal, food preference, daily budget,
workout location, and available workout days.

## Data and Privacy

-   Profile storage is optional.
-   The application should ask for explicit permission before saving
    profile information.
-   Do not enter passwords, API keys, or other secrets into chat
    messages.
-   Avoid storing unnecessary personal or sensitive information.
-   Google Sheets data is accessible to accounts that have permission to
    the spreadsheet; configure its sharing settings carefully.
-   The in-memory conversation checkpointer is temporary. Conversation
    state may be lost when the Python runtime is restarted.

## Limitations

-   BMI, calorie, and protein values are estimates and do not replace
    professional assessment.
-   Generated diet and workout plans are suggestions, not medical
    treatment.
-   Food prices and nutritional values are not verified against a live
    product or nutrition database.
-   ChromaDB FAQ results depend on the information added to the
    collection.
-   The in-memory checkpointer does not provide permanent conversation
    storage.
-   The project should not diagnose medical conditions or prescribe
    supplements or treatment.

## Future Enhancements

-   Build a web or mobile interface.
-   Add a verified food nutrition and price database.
-   Add progress tracking for weight, workouts, and nutrition.
-   Generate downloadable weekly plans.
-   Add regional meal options and more dietary preferences.
-   Add user authentication and secure long-term storage.
-   Improve recommendations using feedback and progress history.

## Expected Outcome

FitLife AI demonstrates how large language models, tool calling,
retrieval-augmented generation, and workflow orchestration can be
combined to create a conversational fitness planning assistant. It aims
to make basic fitness guidance easier to access while considering
individual goals and budgets.

## Disclaimer

FitLife AI is an educational project. Its calculations and
recommendations are general estimates and are not a substitute for
advice from a qualified doctor, registered dietitian, or certified
fitness professional. Users with injuries, chronic conditions,
pregnancy, or other health concerns should consult an appropriate
professional before changing diet or exercise routines.

## Author

**Project:** FitLife AI -- Personal Fitness and Diet Planner
