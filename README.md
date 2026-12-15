# Student Task Manager

A study planner for capturing assignments, tracking progress and recovering a task marked complete by mistake.

**[Download the interactive demo](https://github.com/LONER238/Student_Task_Manager/raw/refs/heads/main/study-demo.html)** · [React frontend](project/frontend/src/App.jsx) · [Express API](project/backend/routes/taskRoutes.js) · [Original walkthrough](Fullstack_IsratOrpi.mp4)

![Study list showing the Undo action immediately after a task is completed](study-preview.png)

## Try the recovery flow

Download [study-demo.html](study-demo.html) and open the saved file in a browser. It includes five sample tasks and saves changes in browser storage when available. It runs independently of the MERN application.

1. Select the circle beside **Review vector analysis notes**. The task leaves the Open list and the completed count increases.
2. Select **Undo** in the confirmation message. The same task returns with its original notes.
3. Complete it again and refresh the page. Select **Completed**, then **Reopen**. The Open list should show the original task once.

## Design decisions

The original React app keeps open and completed tasks together. Its Undo button remains beside the completed task. Filtering out finished work makes it easier to scan a long list, but it also hides the control that reverses a mistake.

| Decision in the demo | Reason |
| --- | --- |
| Open, Completed and All filters with counts | Focus on remaining work while keeping the full list available. |
| Undo with the task title | Identify exactly which action will be reversed. |
| Reopen in Completed | Recover an older task after the immediate message disappears. |
| A confirmation before deletion | Distinguish permanent removal from reversible completion. |

**Next usability test.** Ask students to restore a mistakenly completed task immediately and again after reloading. Record the time to recovery, requests for help and duplicate tasks. Compare with the original single-list interface before deciding whether to integrate the filters into React. No user study results are claimed.

## Run the original MERN app

Use Node.js 22.12+ with npm and a running local MongoDB instance. Run the following from the repository root in two terminals.

**Terminal 1 — backend**

```sh
cd project/backend
npm ci
```

Create a local file named `.env` in `project/backend` with these settings. Keep it out of version control.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/student_task_manager
PORT=5000
```

Run `npm start` in that terminal. The API at `http://localhost:5000/api/tasks` supports listing and creating tasks, plus updating and deleting individual tasks by ID.

**Terminal 2 — frontend**

```sh
cd project/frontend
npm ci
npm run dev
```

Open the local address printed by Vite. The React app connects to port 5000 and stores its tasks in MongoDB. This coursework app has a shared task list without user accounts. Run it locally.

## Project history

**Israt Farabi Orpi** · LUT University · Software Development Skills, Full-Stack module, 2025–2026

The original MERN coursework is in [project](project/). The standalone HTML, CSS and JavaScript demo is a later AI-assisted design exploration using a separate data store.

[Coursework notes](coursework.md) · [Learning diary](IsratOrpi_learning_diary.pdf) · [Original screenshots](screenshots/)
