# EXPERIMENT 7: DEVELOP A PROMPT-BASED PERSONAL PRODUCTIVITY ASSISTANT
# Name: INDHU V
# Reg Number: 212225040132
## 1. AIM

To develop a prompt-based personal productivity assistant using a Large Language Model (LLM) such as ChatGPT. The application helps users manage daily tasks, schedule reminders, generate wellness tips, answer general queries, and adapt responses according to user preferences.

## 2. OBJECTIVES

1. To understand prompt-based application development.
2. To design effective prompts using Large Language Models.
3. To develop a personal productivity assistant.
4. To manage daily tasks and priorities.
5. To schedule events and reminders.
6. To generate personalized wellness suggestions.
7. To collect user feedback and adapt responses.
8. To implement basic memory for storing user preferences.

## 3. INTRODUCTION

A prompt-based application is an application that uses natural language instructions to interact with an Artificial Intelligence model.

Large Language Models (LLMs), such as ChatGPT, understand user queries and generate appropriate responses.

A Personal Productivity Assistant is an AI-based application designed to help users organize their daily activities, manage time, set reminders, and maintain healthy habits.

It uses prompts to understand user requirements and provide personalized suggestions.

## 4. TOOLS AND TECHNOLOGIES REQUIRED

| S.No | Tool | Purpose |
| --- | --- | --- |
| 1 | ChatGPT | AI response generation |
| 2 | Python | Application development |
| 3 | VS Code | Code editing |
| 4 | Command Prompt | Program execution |
| 5 | LLM Prompts | Natural language interaction |

## 5. PROPOSED APPLICATION

Application Name: Smart Personal Productivity Assistant

The proposed application helps users manage their daily activities through natural language interaction.

### Main Features

10 Time Management Tools and Techniques for Better Work Performance

1. Daily Task Manager

- Add daily tasks.
- Organize tasks by priority.
- View pending tasks.
- Generate daily summaries.

아산탕정자이 센트럴시티 - 평형안내

2. Smart Scheduler

- Schedule events.
- Set reminders.
- Identify overlapping appointments.
- Suggest free time slots.

Siya Health | When Focus, Energy, or Weight Won't Budge

3. Wellness Tips Generator

- Suggest hydration habits.
- Recommend exercise breaks.
- Encourage healthy routines.
- Provide screen-time reminders.

Artificial Intelligence Media Assets – Seagate Stories | Seagate US

4. General Query Assistant

- Answer general questions.
- Explain concepts.
- Suggest productivity methods.
- Understand natural language.

## 6. SYSTEM ARCHITECTURE

User

Enters natural language query

Prompt Processing

Understands user instructions

Large Language Model (LLM)

Generates intelligent responses

Task Manager

Smart Scheduler

Wellness Tips

General Queries

Memory and Feedback

Stores preferences and adapts responses

Personalized Output

## 7. PROCEDURE

1. Define the core requirements of the personal productivity assistant.
2. Identify the tasks that the application should perform.
3. Construct suitable prompts for each task.
4. Use ChatGPT or another LLM to generate responses.
5. Develop a simple Python-based command-line interface.
6. Simulate natural language interaction with the application.
7. Collect feedback from users.
8. Store user preferences using basic memory.
9. Test the application with different inputs.
10. Evaluate the generated responses.

## 8. PROMPT DESIGN

Different prompts are designed for different application features.

### Prompt 1: Daily Task Manager

Writing

Act as a personal productivity assistant. Help me manage my daily tasks. Accept tasks in natural language, organize them according to priority and deadlines, and provide a summary of pending and completed tasks. Give simple and clear suggestions.

### Prompt 2: Smart Scheduler

Writing

Act as a smart scheduling assistant. Help me organize my daily schedule, set reminders, identify overlapping appointments, and suggest suitable free time slots. Ask for missing date or time information when necessary.

### Prompt 3: Wellness Tips Generator

Writing

Act as a wellness assistant. Suggest simple daily wellness tips related to hydration, physical activity, screen-time breaks, and healthy routines. Adapt your suggestions according to my preferences and feedback.

### Prompt 4: General Query Assistant

Writing

Act as an intelligent personal assistant. Answer my general questions in simple language. Provide useful explanations, practical suggestions, and step-by-step guidance whenever required.

### Prompt 5: Personalized Memory

Writing

Remember my productivity preferences during this session. Adapt your responses according to my preferred working hours, task priorities, wellness interests, and feedback. Use these preferences when suggesting schedules and daily activities.

## 9. IMPLEMENTATION USING PYTHON

The following program simulates a personal productivity assistant using a command-line interface. It includes task management, scheduling, wellness tips, general responses, and basic preference memory.

Python Program:

python

```python

# Personal Productivity Assistant

tasks = []
schedule = []
preferences = {
    "name": "User",
    "wellness": "general",
    "work_time": "morning"
}

def add_task():
    task = input("Enter your task: ")
    priority = input("Enter priority (High/Medium/Low): ")

    tasks.append({
        "task": task,
        "priority": priority,
        "status": "Pending"
    })

    print("Task added successfully!")

def view_tasks():
    print("\n--- Daily Tasks ---")

    if not tasks:
        print("No tasks available.")
    else:
        for i, task in enumerate(tasks, 1):
            print(i, task["task"],
                  "| Priority:", task["priority"],
                  "| Status:", task["status"])

def complete_task():
    view_tasks()

    if tasks:
        try:
            number = int(input("Enter task number: "))
            if 1 <= number <= len(tasks):
                tasks[number - 1]["status"] = "Completed"
                print("Task marked as completed!")
            else:
                print("Invalid task number.")
        except ValueError:
            print("Enter a valid number.")

def add_schedule():
    event = input("Enter event name: ")
    time = input("Enter event time: ")

    schedule.append({
        "event": event,
        "time": time
    })

    print("Event scheduled successfully!")

def view_schedule():
    print("\n--- My Schedule ---")

    if not schedule:
        print("No scheduled events.")
    else:
        for item in schedule:
            print(item["event"], "-", item["time"])

def wellness_tips():
    print("\n--- Daily Wellness Tips ---")
    print("1. Drink sufficient water.")
    print("2. Take regular screen breaks.")
    print("3. Exercise regularly.")
    print("4. Maintain a healthy sleep routine.")
    print("5. Take short breaks between tasks.")

def update_preferences():
    print("\n--- Update Preferences ---")

    preferences["name"] = input("Enter your name: ")
    preferences["wellness"] = input(
        "Preferred wellness interest: "
    )
    preferences["work_time"] = input(
        "Preferred working time: "
    )

    print("Preferences updated successfully!")

def assistant():
    print("\nWelcome to Personal Productivity Assistant!")

    while True:
        print("\n1. Add Task")
        print("2. View Tasks")
        print("3. Complete Task")
        print("4. Add Schedule")
        print("5. View Schedule")
        print("6. Wellness Tips")
        print("7. Update Preferences")
        print("8. View Preferences")
        print("9. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_task()
        elif choice == "2":
            view_tasks()
        elif choice == "3":
            complete_task()
        elif choice == "4":
            add_schedule()
        elif choice == "5":
            view_schedule()
        elif choice == "6":
            wellness_tips()
        elif choice == "7":
            update_preferences()
        elif choice == "8":
            print(preferences)
        elif choice == "9":
            print("Thank you for using the assistant!")
            break
        else:
            print("Invalid choice. Try again.")

assistant()
```

Note: This is a standalone rule-based prototype demonstrating the application workflow. Actual LLM-generated natural language responses require an LLM API integration. The schedule stores event details but does not send real-time notifications.

## 10. SAMPLE OUTPUT

Program Execution:

text

```text
Welcome to Personal Productivity Assistant!

1. Add Task
2. View Tasks
3. Complete Task
4. Add Schedule
5. View Schedule
6. Wellness Tips
7. Update Preferences
8. View Preferences
9. Exit

Enter your choice: 1

Enter your task: Complete Python assignment
Enter priority (High/Medium/Low): High

Task added successfully!
```

Task Manager Output:

text

```text
--- Daily Tasks ---

1 Complete Python assignment
  Priority: High
  Status: Pending
```

Scheduler Output:

text

```text
Enter your choice: 4

Enter event name: Project Meeting
Enter event time: 4:00 PM

Event scheduled successfully!
```

Wellness Tips Output:

text

```text
--- Daily Wellness Tips ---

1. Drink sufficient water.
2. Take regular screen breaks.
3. Exercise regularly.
4. Maintain a healthy sleep routine.
5. Take short breaks between tasks.
```

Preference Memory Output:

text

```text
--- Update Preferences ---

Enter your name: Student
Preferred wellness interest: Fitness
Preferred working time: Morning

Preferences updated successfully!
```

## 11. EXAMPLE RESPONSE BY LLM

Personal Productivity Assistant Features:

### 1. Daily Task Manager

- Accept tasks through natural language.
- Organize tasks by priority and deadline.
- Provide daily summaries.
- Display pending and completed tasks.

### 2. Smart Scheduler

- Schedule events and reminders.
- Identify overlapping appointments.
- Suggest free time slots.
- Help organize daily activities.

### 3. Wellness Tips Generator

- Suggest daily hydration habits.
- Recommend physical activity.
- Encourage screen-time breaks.
- Adapt suggestions based on user preferences.

### 4. General Query Assistant

- Answer general questions.
- Provide educational explanations.
- Suggest productivity techniques.
- Offer practical problem-solving guidance.

### 5. Preference Adaptation

- Remember user preferences.
- Understand feedback.
- Customize future suggestions.
- Improve the user experience.

## 12. SAMPLE INTERACTION WITH THE ASSISTANT

<img width="1045" height="706" alt="image" src="https://github.com/user-attachments/assets/11c1f714-a399-4fa4-bc46-16c19188422c" />


## 13. USER FEEDBACK AND ADAPTATION

User feedback helps the assistant improve its responses according to individual requirements.

Example:

| User Feedback | Assistant Adaptation |
| --- | --- |
| I prefer morning work | Suggest morning schedules |
| Give shorter wellness tips | Provide concise suggestions |
| I prefer exercise | Suggest fitness activities |
| Prioritize assignments | Mark assignments as high priority |
| I like daily summaries | Provide daily task summaries |

### Feedback Processing Flowchart

Collect User Feedback

Analyze Preferences

Update Basic Memory

Modify Prompts

Generate Personalized Responses

## 14. TEST CASES

| Test Case | Input | Expected Output |
| --- | --- | --- |
| TC01 | Add a task | Task added |
| TC02 | View tasks | Display pending tasks |
| TC03 | Complete a task | Status changed |
| TC04 | Add an event | Event scheduled |
| TC05 | View schedule | Display events |
| TC06 | Wellness tips | Display wellness suggestions |
| TC07 | Update preferences | Preferences updated |
| TC08 | Invalid menu choice | Error message |


# Personal Productivity Assistant (Short Demo)

<img width="1048" height="617" alt="Screenshot 2026-12-07 222022" src="https://github.com/user-attachments/assets/7ff24bda-1381-40e6-bb6c-ddba069fb4d0" />

## 17. RESULT

The prompt-based Personal Productivity Assistant was successfully designed and implemented using Python and AI prompt-engineering techniques. The application demonstrates daily task management, event scheduling, wellness tips generation, general query assistance, and basic preference memory. Sample user interactions and test cases were also performed to evaluate its functionality.

