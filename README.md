# AquaWatch — Run Guide

## Folder Structure
```
aquawatch_final/
├── backend/
│   ├── main.py          ← Flask server (run this)
│   ├── prediction.py    ← Risk engine
│   ├── geo.py           ← Location checker
│   └── Data/
│       └── water_bodies.geojson
├── bridge/
│   └── bridge.py        ← MCU connector
├── frontend/
│   └── index.html       ← Open this in browser
└── requirements.txt
```

---

## Step 1 — Install dependencies
```
pip install -r requirements.txt
```

---

## Step 2 — Start Backend
```
cd backend
python main.py
```
Backend runs at: http://127.0.0.1:5000

---

## Step 3 — Connect MCU

### With real Arduino (auto-detect port):
```
cd bridge
python bridge.py
```

### With real Arduino (specify port):
```
python bridge.py --port COM3        # Windows
python bridge.py --port /dev/ttyUSB0  # Linux
```

### Without hardware (simulator mode):
```
python bridge.py --simulate
```

---

## Step 4 — Open Frontend
Just double-click `frontend/index.html` in your browser.
OR open: file:///path/to/aquawatch_final/frontend/index.html

---

## Arduino Serial Format
Your Arduino should print JSON like this:
```json
{"level":65,"flow":12,"turbidity":80,"ph":7.2}
```

---

## API Endpoints
| Method | URL | Description |
|--------|-----|-------------|
| POST | /data | MCU sends sensor readings |
| GET | /latest | Frontend polls latest data |
| GET | /predict | Get prediction only |
| POST | /check-location | Map click geo check |
| GET | /history | Last 20 readings |
