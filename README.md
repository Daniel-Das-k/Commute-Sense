# Commute Sense

Helps a city bus service plan its day. It predicts demand, shows buses on a live map and sends alerts to drivers.

## What it does

- **Demand forecast:** an LSTM model estimates how many people will travel.
- **Live map:** shows buses, stops and routes as they change.
- **Schedule simulation:** steps through a timetable and decides whether another bus is needed.
- **Driver alerts:** sends an SMS when a driver's route overlaps with another.
- **Passenger count:** counts people in camera footage with YOLO.
- **Planning tools:** manages buses, drivers, routes, stops and schedules.
- **Ask a question:** answers questions about transport documents.

## Built with

| Part | Tools |
|---|---|
| Admin dashboard | React, Vite, Tailwind CSS |
| Main server | TypeScript, Express, Socket.IO, MongoDB |
| AI services | Python, Flask, TensorFlow, YOLO, LangChain, Google Gemini |
| Alerts | Twilio |

## Run it locally

You need Node.js, Python and a MongoDB database.

```bash
# Admin dashboard
cd admin
npm install
npm run dev
```

```bash
# Main server
cd server
npm install
npm start
```

```bash
# AI service, on http://localhost:5000
pip install -r requirements.txt
cd backend
python app.py
```

Use your own keys. The main server reads `MONGO_URI`, `JWT_KEY`, `JWT_EXPIRATION`, `PORT` and the `CLOUDINARY_*` settings.

## Find your way around

| Path | What's there |
|---|---|
| `admin/` | The dashboard for planners |
| `server/` | Accounts, buses, drivers, routes and live tracking |
| `backend/schedule.py` | Simulates a day of buses |
| `backend/notification.py` | Sends SMS alerts |
| `backend/ml_train.py` | Trains the demand model |
| `backend/personcount.py` | Counts passengers |
| `backend/app.py` | Answers questions from documents |

## Status

A prototype. The schedule simulation uses a sample timetable and random passenger numbers, not data from a live service.

## Credits

Built for a problem statement from [Tech Society](https://github.com/sectechsociety/machine-learning-problem-statement-2) by [Daniel Das K](https://github.com/Daniel-Das-k), [Ronick2005](https://github.com/Ronick2005) and [SanjayRagavendar](https://github.com/SanjayRagavendar). See [`LICENSE`](LICENSE) for the terms.
