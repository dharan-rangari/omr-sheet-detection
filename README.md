
---

# OMR Reader Application

An interactive **OMR (Optical Mark Recognition) Reader** built using **Python, OpenCV, and Tkinter**.
This application detects marked answers from OMR sheets using a webcam or image input, evaluates them against correct answers, and displays results in real time.

---

## Features

*  **Real-time OMR detection** using webcam
*  **Automatic answer recognition** using image processing
*  **Instant grading system**
*  **Score calculation (percentage-based)**
*  **User-friendly GUI (Tkinter)**
*  **Visual feedback**

  * Correct answers → Green
  * Incorrect answers → Red + correct option highlighted
*  **Customizable settings**

  * Show rectangle detection
  * Display score
  * Enable analysis mode
  * Record mode
  * Webcam preview


---

##  How It Works

### 1. Image Processing Pipeline

* Capture frame from webcam
* Convert to grayscale & apply blur
* Edge detection using Canny
* Detect contours and find OMR sheet
* Apply **perspective transformation** to get top-down view

### 2. Answer Detection

* Divide sheet into grid (questions × choices)
* Count non-zero pixels in each bubble
* Detect the most filled option per question

### 3. Evaluation

* Compare detected answers with correct answers
* Compute score:

  ```
  Score = (Correct Answers / Total Questions) × 100
  ```

### 4. Visualization

* Overlay results on original image
* Highlight:

  * Selected answer
  * Correct answer (if wrong)

---

##  Installation

1. Clone the repository:

```bash
git clone https://github.com/Rajat17y/OMR_Reader.git
cd OMR_Reader
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

---

##  How to Run

Run the GUI application:

```bash
python RunGUI.py
```

---

##  Usage Guide

1. Enter:

   * Number of questions
   * Number of choices per question

2. Input correct answers via GUI

3. Click **Scan**

4. Select options:

   * Rectangle (show detected OMR area)
   * Score (display result)
   * Analysis (overlay processed output)
   * Record (record mode)
   * Webcam (raw feed)

5. Click **RUN**

6. Press **`q`** to exit the camera

---

##  Requirements

* Python 3.x
* OpenCV
* NumPy
* Tkinter (comes with Python)

(See `requirements.txt` for exact versions)

---

##  Example Use Cases

* Automated exam evaluation
* Classroom quiz checking
* Survey form processing
* Prototype for OMR-based systems

---
