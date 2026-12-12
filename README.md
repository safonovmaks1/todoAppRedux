# Todo App — Redux

**A task manager demonstrating Redux state management and asynchronous task operations.**

## Features

- Load and display tasks from a JSON Server API.
- Add, edit, and delete tasks.
- Search tasks and sort them alphabetically.
- Separate action creators, reducers, selectors, and store configuration.
- Async action flows using Redux Thunk.

## Technology

- React 19
- Redux 5
- React Redux 9
- Redux Thunk
- React Router 7 (dependency)
- JSON Server (external local API)
- CSS Modules

## Run locally

Requirements: Node.js and npm.

Install and start the frontend:

```bash
npm install
npm start
```

Start JSON Server in a separate terminal:

```bash
npx json-server@0.17.4 --watch src/db.json --port 3005
```

The app uses the local API at `http://localhost:3005/todos`.

Build:

```bash
npm run build
```

## Project status

A learning project for Redux state management and asynchronous CRUD operations. JSON Server is an external development dependency and must be started separately.

## Русская версия

<details>
<summary>Описание на русском</summary>

Менеджер задач на React и Redux. Реализованы загрузка задач из JSON Server, добавление, редактирование, удаление, поиск и сортировка. Логика разделена на actions, reducers, selectors и store; для асинхронных операций используется Redux Thunk.

Запуск frontend:

```bash
npm install
npm start
```

Запуск API во втором терминале:

```bash
npx json-server@0.17.4 --watch src/db.json --port 3005
```

Проект предназначен для практики Redux и асинхронного взаимодействия с REST API.

</details>
