
# Schedulr Low-Level Design (LLD)

## 1. View Design

### 1.1. Login View
- Username form
- Password form
- Login button

### 1.2. Common Layout
- **Sidebar**: Task Management, Goal Management, Support

### 1.3. Task Management
1. Click **Task Management** in Sidebar (navigator)
2. Load Task Management View (list)
3. Load Task Management Form (Create/Update/Delete)
	- Click a record in the task list to auto-fill the form (Update)
	- Click **Add New** to show an empty form (Create)
	- In update form, show **Delete** button to delete the record

### 1.4. Goal Management
1. Click **Goal Management** in Sidebar (navigator)
2. Load Goal Management View (list)
3. Load Goal Management Form (Create/Update/Delete)
	- Click a record in the goal list to auto-fill the form (Update)
	- Click **Add New** to show an empty form (Create)
	- In update form, show **Delete** button to delete the record

### 1.5. Demo
- [Demo Link](https://v0-task-management-app-tau-rosy.vercel.app/)


## 2. Navigation Flow

Schedulr uses a centric design with a unified layout, minimizing window reloads to optimize performance on resource-limited VPS environments.

### 2.1. General Navigation Flow

#### Startup Phase
- The application opens the **Login View**.
- If authentication is successful → Navigate to the **Main Dashboard**.
- If authentication fails → Show error message and remain on the Login page.

#### Main Layout Phase
- The user interacts with the **Sidebar** to switch the content displayed in the **Main Content Area**.
- Uses a **visibility toggle** or `Frame.Navigate` mechanism to switch between **Task Management** and **Goal Management**.

### 2.2. Module-Specific Navigation Details

#### A. Task Management Flow
1. Click **Task Management** on the Sidebar.
2. The system loads the **Task List** on the left and an **empty Form** on the right.
3. **View/Edit**: Click a row in the Task List → The form is auto-filled with data (Auto-fill) → The **Save** button switches to Update mode, and the **Delete** button appears.
4. **Add New**: Click the **Add New** button (or plus icon) → The form resets to empty → The **Save** button is in Create mode, and the **Delete** button is hidden.

#### B. Goal Management Flow
1. Click **Goal Management** on the Sidebar.
2. The system loads the current **Goal List**.
3. **Interaction**: Selecting a Goal in the list displays its details in the form on the right for Update or Delete (similar to Task Management).

### 2.3. UI States

- **Active State**: The Sidebar button (Task/Goal) changes color or shows an indicator to let the user know which module is active.
- **Form State**:
	- **Create Mode**: The form title is "Create New", only the Save button is shown.
	- **Update Mode**: The form title is "Edit", both Save and Delete buttons are shown.
- **Timer Alert**: When a Task is due, a notification (Pop-up/Toast) appears regardless of the current view.

### 2.4. Backward Navigation

Schedulr does not use the browser's "Back" button. Clicking the Sidebar menu again acts as a **Refresh** command or returns the module to its default state.

---

## 3. Context Diagram

### 3.1 Component Diagram
#### Mermaid Component Diagram

```mermaid
graph LR
    subgraph UI_Layer [View Layer]
        V[XAML View] <--> CB[Code-Behind .xaml.cs]
    end

    subgraph Logic_Layer [Service Layer]
        CB <--> S[Services]
    end

    subgraph Data_Layer [Data & Model Layer]
        S <--> M[Models/Entities]
        S <--> DB[(Database - EF Core)]
    end

    style UI_Layer fill:#1e293b,stroke:#38bdf8,color:#fff
    style Logic_Layer fill:#0f172a,stroke:#38bdf8,color:#fff
    style Data_Layer fill:#1e293b,stroke:#38bdf8,color:#fff
```

### 3.2 Folder Structure
```text
Schedulr Project
├── 📁 AppData               # Contains the database file (if using SQLite)
├── 📁 Models                # Entity classes
│   ├── User.cs
│   ├── Goal.cs
│   └── Task.cs
├── 📁 Services              # Logic & Database Access Layer
│   ├── DatabaseContext.cs   # EF Core configuration
│   ├── TaskService.cs       # Task CRUD & notification logic
│   └── GoalService.cs       # Goal CRUD logic
├── 📁 Views                 # UI Layer (XAML + Code-behind)
│   ├── 📁 Controls          # UserControls for each module
│   │   ├── TaskManagementView.xaml
│   │   ├── GoalManagementView.xaml
│   │   └── SupportView.xaml
│   ├── LoginWindow.xaml     # Login window
│   └── MainWindow.xaml      # Main layout (Sidebar + Content Area)
├── 📁 Resources             # Styles, Icons, Images
│   └── Styles.xaml          # Additional Material Design customizations
├── App.xaml                 # Material Design Toolkit declaration
└── App.xaml.cs              # Global timer initialization
```


### 3.3 How it Works (Runtime Flow)

1. **Navigation Flow**
     - In `MainWindow.xaml`, the right content area is a `<ContentControl x:Name="MainContent"/>`.
     - When a Sidebar button is clicked, the code-behind assigns a new UserControl instance to this area:

         `MainContent.Content = new TaskManagementView();`

     - This swaps the main content to Task Management, Goal Management, or Support as needed.

2. **CRUD Flow (Create/Update/Delete)**
     - **Create:**
         - The form is empty.
         - User enters data and clicks Save.
         - Code-behind calls: `TaskService.Create(newTask)`.

     - **Update:**
         - User selects an item in the list.
         - Data is loaded into the form via `SelectionChanged` event.
         - User edits and clicks Save.
         - Code-behind calls: `TaskService.Update(existingTask)`.

     - **Delete:**
         - User clicks Delete in the Update form.
         - Code-behind calls: `TaskService.Delete(taskId)`.

3. **Timer Flow (Automatic Reminders)**
     - A `DispatcherTimer` runs in the background (in `App.xaml.cs`).
     - Every 60 seconds, it calls: `TaskService.GetUpcomingTasks()`.
     - If there are upcoming tasks, a pop-up window is shown to remind the user.


---


## 4. Database Design

### 4.1 ERD
```mermaid
erDiagram
    USER ||--o{ GOAL : creates
    GOAL ||--o{ TASK : contains

    USER {
        int id PK
        string username
        string password_hash
        datetime created_at
    }

    GOAL {
        int id PK
        int user_id FK
        string title
        string description
        datetime start_date
        datetime end_date
    }

    TASK {
        int id PK
        int goal_id FK
        string title
        string description
        datetime start_time
        datetime end_time
        boolean is_completed
        boolean is_start_notified
        boolean is_end_notified
    }
```

### 4.2 Table Detail

#### User
| Column         | Data Type      | Constraints             | Description                                  |
|--------------- |---------------|-------------------------|----------------------------------------------|
| id             | INT           | PK, Identity(1,1)       | Unique identifier for the user               |
| username       | NVARCHAR(50)  | UNIQUE, NOT NULL        | Login username                               |
| password_hash  | NVARCHAR(MAX) | NOT NULL                | Hashed password for security                 |
| created_at     | DATETIME      | DEFAULT GETDATE()       | Account creation timestamp                   |

#### Goals
| Column         | Data Type      | Constraints             | Description                                  |
|--------------- |---------------|-------------------------|----------------------------------------------|
| id             | INT           | PK, Identity(1,1)       | Unique identifier for the goal               |
| user_id        | INT           | FK (Users.id)           | Linked user who owns the goal                |
| title          | NVARCHAR(200) | NOT NULL                | Goal title (e.g., "Learn advanced .NET")     |
| description    | NVARCHAR(MAX) | NULL                    | Detailed description of the goal             |
| start_date     | DATETIME      | NOT NULL                | Start date                                   |
| end_date       | DATETIME      | NOT NULL                | Deadline to complete the goal                |
| progress       | FLOAT         | DEFAULT 0               | Completion percentage (done tasks / total)   |

#### Tasks
| Column             | Data Type      | Constraints             | Description                                  |
|--------------------|---------------|-------------------------|----------------------------------------------|
| id                 | INT           | PK, Identity(1,1)       | Unique identifier for the task               |
| goal_id            | INT           | FK (Goals.id)           | Belongs to a specific goal (Cascade Delete)  |
| title              | NVARCHAR(200) | NOT NULL                | Task name (shown in Task List)               |
| description        | NVARCHAR(MAX) | NULL                    | Task details (textarea/editor)               |
| start_time         | DATETIME      | NOT NULL                | Start time (for Start notification)          |
| end_time           | DATETIME      | NOT NULL                | End time/Deadline (for End notification)     |
| is_completed       | BIT           | DEFAULT 0               | Completion status (0: Not done, 1: Done)     |
| is_start_notified  | BIT           | DEFAULT 0               | 1: Start notified; 0: Not notified           |
| is_end_notified    | BIT           | DEFAULT 0               | 1: End notified; 0: Not notified             |

---


## 5. Sequence Diagram


### 5.1. Create Goal
#### 5.1.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as GoalManagementControl (View)
    participant S as GoalService (Service)
    participant DB as Database (EF Core)

    U->>V: Click "Add New"
    V->>V: Reset Form (empty) & Hide Delete button
    U->>V: Enter info & Click "Save"
    V->>S: CreateGoal(newGoalData)
    S->>S: Validate: start_date <= end_date
    S->>DB: INSERT INTO Goals
    DB-->>S: Return Success & New ID
    S-->>V: Notify success
    V->>V: Refresh GoalListBox
```
#### 5.1.2 Validation Rule
- The `progress` value defaults to 0 when creating a new goal.
- The `title` field is required and cannot be empty.

---

### 5.2. Update Goal
#### 5.2.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as GoalManagementControl (View)
    participant S as GoalService (Service)
    participant DB as Database (EF Core)

    U->>V: Edit info in Form
    U->>V: Click "Save"
    V->>S: UpdateGoal(goalId, updatedData)
    S->>S: Check timeline logic (Goal vs Tasks)
    S->>DB: UPDATE Goals SET ... WHERE id = @id
    DB-->>S: OK
    S-->>V: Notify UI Success
    V->>V: Update item in ListBox
```
#### 5.2.2 Validation Rule
- If the goal's dates are changed, the system must ensure all child tasks remain within the goal's time range.

---

### 5.3. Delete Goal
#### 5.3.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as GoalManagementControl (View)
    participant S as GoalService (Service)
    participant DB as Database (EF Core)

    U->>V: Click "Delete"
    V->>V: Show confirmation dialog
    U->>V: Confirm "Yes"
    V->>S: DeleteGoal(goalId)
    S->>DB: DELETE FROM Goals WHERE id = @id
    Note over DB: System automatically deletes child Tasks (Cascade)
    DB-->>S: Success
    S-->>V: Remove item from ListBox & Reset Form
```
#### 5.3.2 Validation Rule
- Always require confirmation to prevent accidental deletion.
- Use **Cascade Delete** to clean up all tasks belonging to the deleted goal, avoiding foreign key errors.

---

### 5.4. List Goals
#### 5.4.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as MainWindow (Sidebar)
    participant C as GoalManagementControl (View)
    participant S as GoalService (Service)
    participant DB as Database (EF Core)

    U->>V: Click "Goal Management"
    V->>C: Initialize / Load View
    C->>S: GetAllGoals(currentUserId)
    S->>DB: SELECT * FROM Goals WHERE user_id = @id
    DB-->>S: Return List<Goal>
    S-->>C: Return list of Goals
    C->>C: Bind data to GoalListBox (left column)
```
#### 5.4.2 Validation Rule
- Only display goals belonging to the currently logged-in user.

---

### 5.5. View Goal Detail (Auto-fill)
#### 5.5.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as GoalManagementControl (View)

    U->>V: Click a row in GoalListBox
    V->>V: Get SelectedGoal object
    V->>V: Fill data into Form (Title, Description, Dates)
    V->>V: Switch Form to Update Mode
    V->>V: Show "Delete" button
```
#### 5.5.2 Validation Rule
- Selecting a record must auto-fill all information into the right-side form immediately.
- The "Delete" button only appears when an existing record is selected.

---

### 5.6. Create Task
#### 5.6.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as TaskManagementControl (View)
    participant S as TaskService (Service)
    participant DB as Database (EF Core)

    U->>V: Click "Add New"
    V->>V: Reset Form (empty) & Hide Delete button
    U->>V: Enter info & Select linked Goal
    U->>V: Click "Save"
    V->>S: CreateTask(newTaskData)
    S->>S: Validate: start_time < end_time & within Goal timeline
    S->>DB: INSERT INTO Tasks (is_start_notified=0, is_end_notified=0)
    DB-->>S: Success
    S->>S: Trigger: Recalculate Goal Progress
    S-->>V: Notify Success & Refresh List
```
#### 5.6.2 Validation Rule
- Task `start_time` and `end_time` must be within the parent goal's time range.
- By default, `is_start_notified` and `is_end_notified` must be `0` so the system can start notification checks.

---

### 5.7. Update Task
#### 5.7.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as TaskManagementControl (View)
    participant S as TaskService (Service)
    participant DB as Database (EF Core)

    U->>V: Edit Task info in Form
    U->>V: Click "Save"
    V->>S: UpdateTask(taskId, updatedData)
    S->>S: If time changed -> Reset notification flags
    S->>DB: UPDATE Tasks SET ... WHERE id = @id
    DB-->>S: OK
    S-->>V: Update UI List Item
```
#### 5.7.2 Validation Rule
- If the user changes the time, the corresponding `is_start_notified` and `is_end_notified` flags must be reset to `0` to ensure new notifications are sent.
- If `is_completed` is changed, the related goal's progress must be recalculated immediately.

---

### 5.8. Delete Task
#### 5.8.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as TaskManagementControl (View)
    participant S as TaskService (Service)
    participant DB as Database (EF Core)

    U->>V: Click "Delete"
    V->>V: Show confirmation dialog
    U->>V: Confirm "Yes"
    V->>S: DeleteTask(taskId)
    S->>DB: DELETE FROM Tasks WHERE id = @id
    DB-->>S: Success
    S->>S: Trigger: Recalculate Goal Progress
    S-->>V: Remove item from List & Reset Form
```
#### 5.8.2 Validation Rule
- Always require confirmation before deletion to prevent accidental data loss.
- After deleting a task, the system must update the completion percentage of the goal that the task belonged to.

---

### 5.9. List Tasks
#### 5.9.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as MainWindow
    participant C as TaskManagementControl (View)
    participant S as TaskService (Service)
    participant DB as Database (EF Core)

    U->>V: Click "Task Management"
    V->>C: Initialize / Load View
    C->>S: GetAllTasks(currentUserId)
    S->>DB: SELECT * FROM Tasks JOIN Goals ON Tasks.goal_id = Goals.id WHERE Goals.user_id = @id
    DB-->>S: Return List<Task>
    S-->>C: Return list of Tasks
    C->>C: Bind data to TaskListBox (left column)
```
#### 5.9.2 Validation Rule
- Only display tasks belonging to goals owned by the current user.
- Tasks should be displayed in order of `start_time` to help users track their schedule.

---

### 5.10. View Task Detail (Auto-fill)
#### 5.10.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant U as User
    participant V as TaskManagementControl (View)

    U->>V: Click a row in TaskListBox
    V->>V: Get SelectedTask object
    V->>V: Auto-fill data into Form (Title, Description, Times, GoalSelection)
    V->>V: Show "Delete" button
    V->>V: Set Form Mode = Update
```
#### 5.10.2 Validation Rule
- When a task is selected, all information (including Start/End times) must be filled into the corresponding textareas and inputs on the right column.
- The form must clearly show the "Delete" button to indicate edit mode.

---

## 6. Function Definition

This section is divided into three main service layers: AuthService, GoalService, and TaskService.

### 6.1. AuthService (Authentication)
Manages user access and authentication.

| Function Name   | Parameters                  | Returns      | Logic Description                                                                 |
|-----------------|----------------------------|--------------|----------------------------------------------------------------------------------|
| Login           | string user, string pass   | UserEntity   | Hash the input password and compare with password_hash in DB. Return User if match.|
| HashPassword    | string password            | string       | Use BCrypt or SHA256 to hash the password before storing.                        |

---

### 6.2. GoalService (Goal Management)
Handles business logic related to the Goals table.

| Function Name    | Parameters         | Returns      | Logic Description                                                                 |
|------------------|-------------------|--------------|----------------------------------------------------------------------------------|
| GetAllGoals      | int userId        | List<Goal>   | Query all goals for a specific user.                                             |
| CreateGoal       | GoalEntity goal   | int          | Check start_date <= end_date. Insert and return new ID.                          |
| UpdateGoal       | GoalEntity goal   | bool         | Update goal info. If dates change, warn if any Task is out of timeline.          |
| DeleteGoal       | int goalId        | bool         | Delete goal and trigger Cascade Delete for all related Tasks in DB.              |
| CalculateProgress| int goalId        | void         | Count total and completed Tasks for Goal, update progress column (0-100%).       |

---

### 6.3. TaskService (Task & Timer Management)
Handles task CRUD and notification logic.

| Function Name     | Parameters                  | Returns      | Logic Description                                                                 |
|-------------------|----------------------------|--------------|----------------------------------------------------------------------------------|
| GetTasksByGoal    | int goalId                 | List<Task>   | Load all tasks belonging to a specific goal.                                      |
| CreateTask        | TaskEntity task            | bool         | Set is_start_notified = 0, is_end_notified = 0 by default. Call CalculateProgress.|
| UpdateTask        | TaskEntity task            | bool         | Update Task. If start_time or end_time changes, reset notification flags to 0.    |
| CheckAndNotify    | DateTime now               | List<Task>   | Find tasks with is_completed = 0 and (now >= start_time and is_start_notified = 0 or now >= end_time and is_end_notified = 0). |
| MarkNotified      | int id, bool isStart       | void         | Update is_start_notified or is_end_notified to 1 after showing pop-up.            |

---
