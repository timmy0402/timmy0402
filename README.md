# Hello, I'm Tim Huynh

I do coding and Rubik's cube !

[Portfolio](https://www.timhmn.com) · [Email](mailto:timhmn04@gmail.com) · Grand Prairie, TX

---

### `GET /me`

```http
HTTP/1.1 200 OK

{
  "name": "Tim Huynh",
  "location": "Grand Prairie, TX",
  "now": [
    "Writing Go and Python at Koddi",
    "Starting an MS in CS at Georgia Tech",
    "Keeping CubeCrafter alive across 100+ Discord servers"
  ]
}
```

### `GET /experience`

```http
HTTP/1.1 200 OK

[
  {
    "title": "Jr. Software Engineer",
    "company": "Koddi",
    "location": "Fort Worth, TX",
    "dates": "Jun 2026 – Present"
  },
  {
    "title": "AI Engineer Intern",
    "company": "FPT Retail",
    "location": "Ho Chi Minh City, VN",
    "dates": "Oct 2025 – Jan 2026"
  },
  {
    "title": "Student Technology Consultant",
    "company": "UW Library",
    "dates": "Jun 2023 – Aug 2025"
  }
]
```

### `GET /education`

```http
HTTP/1.1 206 Partial Content

[
  {
    "degree": "MS Computer Science",
    "school": "Georgia Tech",
    "expected": "Dec 2028"
  },
  {
    "degree": "BS Computer Science & Software Engineering",
    "school": "University of Washington",
    "graduated": "Aug 2025"
  }
]
```

---

## Projects from school

### [`GET /projects/yeast-analysis-tools`](https://github.com/BrentLagesse/CytoCV)

```http
HTTP/1.1 200 OK

{
  "role": "Capstone research student",
  "problem": "A lab full of researchers was counting dots on yeast samples by hand",
  "solution": "An OpenCV pipeline that does it for them, wrapped in a Django platform",
  "runs_on": "Azure, with PostgreSQL and a private network",
  "impact": "Hours a week, gone",
  "stack": ["Django", "OpenCV", "Azure", "PostgreSQL"]
}
```

<!-- One line on what actually broke — the detection edge case, the threshold tuning, whatever ate your weekend. -->

### [`GET /projects/hand-gesture-movement`](https://github.com/timmy0402/CSS427Project)

```http
HTTP/1.1 200 OK

{
  "input": "An Arduino strapped to your hand",
  "stream": "Accelerometer and gyro data over Bluetooth",
  "output": "Your hand, in a 3D plot",
  "latency": "under 200ms",
  "note": "Wave at your laptop and it waves back, more or less",
  "stack": ["Arduino", "C", "Python", "Bluetooth"]
}
```

<!-- One line on the hard part. Bluetooth buffering? Sensor drift? Say what it was. -->

---

## My endless cubing projects

### [`GET /projects/cubecrafter`](https://cubecrafter.app/)

```http
HTTP/1.1 200 OK

{
  "what": "A Discord bot for the speedcubing community",
  "servers": "100+",
  "how_did_that_happen": null,
  "storage": "Solve times in SQL",
  "deploys": "GitHub Actions and containers, so nobody notices one",
  "stack": ["Go", "SQL", "Docker", "GitHub Actions"]
}
```

Source: [Go bot](https://github.com/timmy0402/cube-crafter-golang) · [the Python original](https://github.com/timmy0402/cube-crafter)

### [`GET /projects/cubecrafter-api`](https://api.cubecrafter.app/docs)

```http
HTTP/1.1 200 OK

{
  "what": "A public API for 18 WCA events. Yes, this one is an actual API",
  "returns": ["scrambles", "pictures", "solutions", "algorithm practice"],
  "built_on": "TNoodle, the WCA's own scramble library",
  "auth": "No key needed",
  "rate_limit": "60 requests a minute, so be nice",
  "stack": ["Kotlin", "Spring Boot", "Docker", "GitHub Actions"]
}
```

Source: [cube-crafter-api](https://github.com/timmy0402/cube-crafter-api)

Go on, scramble a 2x2:

```sh
curl https://api.cubecrafter.app/v1/puzzles/222/scrambles
```

### `GET /projects/neural-network-library`

```http
HTTP/1.1 200 OK

{
  "what": "A neural net from scratch in NumPy. No PyTorch, no Keras",
  "how": "Forward passes, backward passes and a lot of debugging",
  "mnist_accuracy": "98%",
  "and_then": "Obviously, I taught it to solve a 2x2 cube",
  "cube_solve_rate": "90%",
  "stack": ["Python", "NumPy", "Machine Learning"]
}
```

### `DELETE /hobbies/cubing`

```http
HTTP/1.1 403 Forbidden

{
  "error": "I'm a speedcuber",
  "reason": "Three of these projects are just that hobby getting out of hand"
}
```

---

### `GET /skills`

```http
HTTP/1.1 200 OK

{
  "most_days": ["Go", "Python"],
  "when_speed_matters": ["C++"],
  "on_the_jvm": ["Kotlin", "Spring Boot"],
  "backend": ["Django", "FastAPI"],
  "models": ["PyTorch", "scikit-learn"],
  "when_theres_a_camera": ["OpenCV"],
  "out_the_door": ["Azure", "Docker"],
  "underneath_it_all": ["PostgreSQL"],
  "wont_pretend_theyre_sharp": ["Java", "C"],
  "certifications": ["Azure AZ-900", "Azure DP-900"]
}
```

### [`POST /messages`](mailto:timhmn04@gmail.com)

```http
HTTP/1.1 202 Accepted

{
  "to": "timhmn04@gmail.com"
}
```
