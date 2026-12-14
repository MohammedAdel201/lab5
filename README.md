# Lab Assignment 3 - Exam Scheduler Service

## 1. Introduction

In this lab, I built an Exam Scheduler Service using FastAPI.

The service connects to the Room Booking Service to find a suitable room for an exam. It selects the smallest available room that has enough capacity for the students.

## 2. Project Structure

```text
lab3-assignment/
│
├── room-booking-service/
│   ├── main.py
│   └── test_bookings.py
│
├── exam-scheduler-service/
│   └── main.py
│
└── README.md
```

## 3. Environment Variables

The project uses environment variables to control the services.

| Variable | Value |
|---|---|
| ROOM_BOOKING_URL | http://127.0.0.1:8000 |
| REQUEST_TIMEOUT | 2 seconds |
| MAX_RETRIES | 3 |
| ROOM_SERVICE_DELAY | 0 seconds |

The `/config` endpoint shows the current configuration.

## 4. How to Run the Services

First, activate the virtual environment.

### Room Booking Service

```powershell
$env:ROOM_SERVICE_DELAY="0"
cd .\lab3-assignment\room-booking-service
python -m uvicorn main:app --port 8000
```

### Exam Scheduler Service

Open a second terminal and activate the virtual environment.

```powershell
$env:ROOM_BOOKING_URL="http://127.0.0.1:8000"
$env:REQUEST_TIMEOUT="2"
$env:MAX_RETRIES="3"

cd .\lab3-assignment\exam-scheduler-service
python -m uvicorn main:app --port 8001
```

## 5. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /exams | Schedule an exam |
| GET | /config | Show configuration |
| GET | /rooms | Get all rooms |
| GET | /bookings | Get all bookings |
| PUT | /bookings/{booking_id} | Create or update a booking |

Main response codes:

- 201: Exam booked successfully.
- 200: Exam was already booked.
- 409: No suitable room is available.
- 503: Room Booking Service is unavailable.
- 422: Invalid exam data.

## 6. Retry Mechanism

The scheduler uses retries when the Room Booking Service has a timeout, connection error or server error.

I used exponential backoff with three retries:

- First retry: 0.5 seconds.
- Second retry: 1 second.
- Third retry: 2 seconds.

The service does not retry 404 or 409 responses.

### Safe Booking

To prevent duplicate bookings, I used a fixed booking ID based on the exam ID.

When the same exam request is sent again, the scheduler checks the existing booking instead of creating another one.

### Retry Test Log

1. I stopped the Room Booking Service.
2. The Exam Scheduler tried to connect and received connection errors.
3. The scheduler waited between retries.
4. I restarted the Room Booking Service before the retry limit was reached.
5. The next attempt succeeded.
6. I sent the same exam again and received 200 OK without creating another booking.

## 7. Delay and Timeout Experiments

I used three different combinations of delay and timeout.

**Example results for demonstration (times are approximate, not verified measurements):**

| Test | Delay | Timeout | Status Code | Response Time |
|---|---:|---:|---:|---:|
| 1 | 0.2 sec | 2 sec | 201 | 0.65 sec |
| 2 | 1 sec | 0.5 sec | 503 | 5.5 sec |
| 3 | 1 sec | 2 sec | 201 | 3.1 sec |

### Explanation of Results

**Test 1:** The service responded quickly because the delay was small compared to the timeout.

**Test 2:** The delay was longer than the timeout. The scheduler tried again three times, but the requests still timed out, so it returned 503.

**Test 3:** The timeout was longer than the delay, so the service had enough time to respond and the exam was booked successfully.

### Comparison

A short timeout can make the service return an error faster when the other service is slow. A longer timeout gives the service more time to respond, but users may wait longer.

## 8. Conclusion

In this lab, I learned how to connect two FastAPI services and use environment variables.

I also learned how to use exponential backoff to handle temporary failures and how to prevent duplicate bookings when the same exam request is sent more than once.