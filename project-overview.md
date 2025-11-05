# 🏎️ Formula 1 x AWS Data Analytics Project

## 🎯 Objective
Research and analyze how **Formula 1 uses AWS Cloud Services** to process and analyze **real-time telemetry data** from F1 cars — turning raw sensor data into insights that power **race strategy**, **broadcast storytelling**, and **fan engagement**.

You will:
1. Investigate the **AWS architecture** supporting F1’s analytics.
2. Conduct a **mini data analysis** using **open F1 telemetry data**.
3. Present both the **technical** and **business** impacts in a 10–15 minute presentation.

---

## 🧩 Project Overview

| Section | Description | Deliverable |
|----------|--------------|--------------|
| **Case Study Summary** | Background on Formula 1’s data challenges and partnership with AWS. | 1–2 page written summary |
| **Cloud & Technical Analysis** | Explain AWS services and the real-time data pipeline. | Diagram + technical explanation |
| **Mini Data Demo** | Use open telemetry data (e.g. FastF1) to run a small analysis. | Code / graphs / insights |
| **Business Impact** | Explain how AWS improved F1’s performance & fan engagement. | Slide section + commentary |
| **Presentation** | Combine everything into a stakeholder-style talk. | 10–15 minute presentation |

---

## 🪶 Step-by-Step Plan

### 🥇 Step 1 — Choose & Define Case Study
**Case:** Formula 1 + AWS partnership  
**Key Question:**  
> How did AWS cloud technologies enable Formula 1 to transform race analytics and fan experience through real-time telemetry data?

**Focus Areas:**
- Business problem: real-time race insights & engagement  
- Data sources: car sensors, GPS, weather, tire data  
- Cloud solution: AWS Kinesis, Lambda, S3, SageMaker, QuickSight  
- Business results: faster analytics, predictive insights, fan engagement growth  

---

### ⚙️ Step 2 — Research & Gather Information
**Tasks:**
- Review AWS official case study pages:  
  - [AWS F1 Overview](https://aws.amazon.com/sports/f1/)  
  - [AWS Media Blog: Real-Time Data Storytelling](https://aws.amazon.com/blogs/media/f1-revs-up-race-day-broadcasts-with-real-time-data-storytelling/)
- Collect facts: number of sensors, data volume, latency, AWS services used.
- Sketch the pipeline (from car → cloud → insights).

**Guiding Questions:**
1. What business problem was F1 solving with AWS?  
2. Which AWS services process telemetry data in real time?  
3. How does the data move from trackside sensors to dashboards and broadcasts?  
4. What ML models or analytics are applied (e.g. pit stop, battle forecast)?  
5. What measurable improvements resulted?

---

### 🧮 Step 3 — Technical Demo (Your Own Analysis)
Use **open data** to simulate what F1 does with AWS at smaller scale.

**Option A – Driver Performance Comparison**
- Compare two drivers’ fastest laps using `FastF1`.
- Plot speed, throttle, brake, and gear vs. distance.

**Option B – Tyre Strategy Insight**
- Correlate lap times with tire compounds (soft / medium / hard).
- Visualize tire degradation trends.

**Tools:**
- [`FastF1`](https://github.com/theOehrly/Fast-F1) (Python)
- [`OpenF1 API`](https://openf1.org)
- `matplotlib` / `plotly` for visuals

**Guiding Questions:**
1. What story does the telemetry data tell about driver performance or race dynamics?  
2. How could AWS’s ML tools (like SageMaker) scale this kind of analysis in real time?  

---

### ☁️ Step 4 — Explain the AWS Cloud Architecture
**Architecture Flow:**
F1 Car Sensors<br>
↓<br>
AWS Edge Gateway / Trackside Data Center<br>
↓<br>
Amazon Kinesis – real-time data ingestion<br>
↓<br>
AWS Lambda / AWS Glue – data processing & transformation<br>
↓<br>
Amazon S3 – raw & processed data lake<br>
↓<br>
Amazon SageMaker – ML model training & prediction<br>
↓<br>
Amazon QuickSight – visualization for broadcasters & apps

**Deliverable:**  
A diagram showing this flow (to include in slides).

**Guiding Questions:**
1. Why is streaming data architecture necessary for F1?  
2. How do AWS services ensure scalability and low latency?  
3. What role does each service play in the pipeline?

---

### 💼 Step 5 — Business Impact
Summarize *why it matters*.

**Key Points:**
- Real-time graphics improved broadcast storytelling.  
- Teams gained faster strategy insights.  
- AWS analytics reduced data-processing time and enhanced scalability.  
- F1 strengthened fan engagement and commercial value.

**Guiding Questions:**
1. What measurable or qualitative benefits did AWS deliver?  
2. How do fans, teams, and F1 management each benefit?  
3. What lessons can other industries learn from this?

---

### 🎤 Step 6 — Presentation Prep
**Structure:**
1. Intro & background  
2. The challenge (why F1 needed AWS)  
3. The AWS solution (architecture diagram)  
4. Your demo (data analysis results)  
5. Business impact & conclusion  

**Tips:**
- Keep it under 15 minutes.  
- Use clear visuals and explain AWS terms simply.  
- Speak as if you’re an *AWS engineer presenting to F1 executives.*

---

## 🧠 Deliverables Checklist
- [ ] 1–2 page written case summary (PDF/DOCX)  
- [ ] Cloud architecture diagram  
- [ ] Telemetry data analysis (code + plots)  
- [ ] Presentation slides (10–15 min)  
- [ ] References list (AWS blogs, FastF1, OpenF1, Kaggle)

---

## 📚 References & Data Sources
- **AWS Sports & F1:** [https://aws.amazon.com/sports/f1/](https://aws.amazon.com/sports/f1/)  
- **AWS Media Blog:** [https://aws.amazon.com/blogs/media/f1-revs-up-race-day-broadcasts-with-real-time-data-storytelling/](https://aws.amazon.com/blogs/media/f1-revs-up-race-day-broadcasts-with-real-time-data-storytelling/)  
- **FastF1 Library:** [https://github.com/theOehrly/Fast-F1](https://github.com/theOehrly/Fast-F1)  
- **OpenF1 API:** [https://openf1.org](https://openf1.org)  
- **Kaggle F1 Datasets:** [https://www.kaggle.com/datasets?q=formula+1](https://www.kaggle.com/datasets?q=formula+1)

---

## 🏁 Outcome
By the end of the project, you will have:
- Demonstrated understanding of **data analytics on the cloud (AWS)**.  
- Showcased **a real business impact** through F1’s case.  
- Presented a mini-analysis proving your grasp of **telemetry-driven insights**.

---


*Created for the Data Analytics Mini-Project – Formula 1 × AWS Case Study.*
