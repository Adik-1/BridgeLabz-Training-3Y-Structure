# Assignment 10 - APIs and Endpoints

Six standalone browser exercises built against JSON Server. Each question has its own dataset and port, so requests never cross between questions.

## Run

```bash
npm install
npm run server:q1   # separate terminal; repeat for the question you are viewing
npm run serve
```

Open `http://127.0.0.1:8080`, choose an exercise, and start its matching JSON Server command. Ports: Q1 3001, Q2 3002, Q3 3003, Q4 3004, Q5 3005, Q6 3006.

## API methods demonstrated

| Question | Endpoint | Client / method |
| --- | --- | --- |
| Q1 | `/products?q=value` | jQuery AJAX GET |
| Q2 | `/employees/:id` | XMLHttpRequest GET + PATCH |
| Q3 | `/tasks` | jQuery AJAX GET + PATCH |
| Q4 | `/users`, `/orders`, `/products` | Fetch + Promise.all |
| Q5 | `/timetable?day=Monday` | Fetch + dynamic rendering |
| Q6 | `/users?email=value`, `/users` | Axios GET + POST |
