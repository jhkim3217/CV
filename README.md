# Curriculum Vitae

## **Jong-hyun Kim, Ph.D.**

**Educator & CTO & AI Specialist**
*Busan, South Korea*

---

### **PROFESSIONAL SUMMARY**

Accomplished **Professor and CTO** with over 30 years of extensive experience in computer science education and software development. Currently serving as a Professor at Dong-Eui Institute of Technology mentoring students and overseeing technical strategy at D&I Solution Co., Ltd.

Recognized as an **NVIDIA DLI University Ambassador** and a **2025 Silver Tier Instructor**, specializing in Edge AI, ML, and Deep Learning. Proven track record of leading award-winning AI projects, including the Minister of Science and ICT Award-winning "Deep Mask" system .

---

### **TECHNICAL SKILLS**

* **AI & Deep Learning:** Anomaly Detection (XGboost, AutoEncoders, GANs), Computer Vision, Object Detection, Face Recognition, Thermal Imaging Analysis.
* **Multimodal & Vision AI:** Vision-Language Models (Qwen2.5-VL, VLM Fine-Tuning), Object Detection (YOLO11 DET / OBB), Visual Embeddings (DINOv2), Multimodal Search & Matching, Engineering Drawing Analysis.
* **LLM & Agentic AI:** LLM API Integration (OpenAI GPT, Anthropic Claude), Prompt Engineering, Retrieval-Augmented Generation (RAG), Embeddings & Vector Search, AI Chatbot Development, Agentic Workflows (Tool Use / Function Calling, Model Context Protocol (MCP)), LLM Frameworks (LangChain).
* **Frameworks & Tools:** PyTorch, TensorFlow, NVIDIA TAO Toolkit, Jupyter.
* **Hardware & Edge AI:** NVIDIA Jetson Series (Nano, Xavier), NVIDIA DGX Systems, IoT Sensors (NodeMCU).
* **Development:** Python, C++, Docker, Linux (Ubuntu).

---

### **KEY PROJECTS & RESEARCH**

**D&I Drawing AI: Multimodal Engineering Drawing Identity Verification & Part Number Management Solution** | *Project Leader, D&I Solution Co., Ltd.*
* **Program:** 2026 Manufacturing AI Convergence Foundation Project (제조업 AI융합 기반 조성 사업), supported by **Busan Metropolitan City, the Ministry of Science and ICT (MSIT), and NIPA**
* **Period:** *2026*
* **Focus:** **Multimodal Search & Matching-based Drawing Identity Verification and Part Number Integration (Development & Field Demonstration)**
* **Problem:** In manufacturing, the same physical part often carries different drawing numbers across customers ("one part, many drawings"), fragmenting inventory, purchasing, and ERP data and forcing reliance on manual inspection by skilled workers, where conventional OCR falls short.
* **Solution:** Developed an AI solution that identifies identical parts regardless of drawing number and links inventory, purchasing, and ERP/BOM into a single view.
    * **Multimodal AI Pipeline:** Layout detection with **YOLO DET / YOLO OBB** → dimension, tolerance, GD&T, and material extraction with a **Fine-Tuned VLM** → visual embedding (**DINOv2**) and cross-verification, difference analysis, and report generation with **Qwen2.5-VL** → Top-K candidate retrieval and 1:1 comparison.
    * **Human-In-The-Loop (HITL) & Explainable AI:** Skilled workers review AI reports with evidence and make the final decision (approve / revise / hold); review results feed back into retraining.
    * **Gold-Set Evaluation:** Built a fixed evaluation set capturing skilled workers' tacit knowledge to measure and continuously improve end-to-end performance.
    * **On-Premise AI:** Drawings and analysis stay on in-house servers with no external cloud transfer, integrated with ERP and BOM to prevent duplicate registration and ordering.
* **Results:** Detection mAP50 of **99.4% (YOLO11-L DET)** and **98.4% (YOLO11-L OBB)**; annotation reading accuracy of **96.5%** (Fine-Tuned VLM, gold crops); overall annotation reading accuracy improved from 87.0% to **91.5%** and field F1 from 90.4% to **95.3%** on the same evaluation set.
* **Field Validation:** Demonstrated with two manufacturers (TAEWOONG, KADINEC) using real production drawings, and showcased live at an industry exhibition.

**Busan Youth Policy AI Chatbot (부산청년정책 AI 챗봇)** | *Code for Busan · Civic Tech Project*
* **Period:** *2023* (Completed)
* **Focus:** **Generative AI (LLM) Chatbot for Public Policy Access**
* **Description:** Developed an LLM-based AI chatbot that lets young citizens of Busan easily search for the youth support policies available to them using natural-language prompts, built with **Retrieval-Augmented Generation (RAG)** as a civic tech project of Code for Busan, a local community of Code for Korea.
* **Key Features:**
    * **Conversational Policy Search:** Retrieves relevant Busan youth support policies from natural-language questions via LLM prompts.
    * **Evidence-Grounded Answers:** Provides the source policy information behind each answer to ensure reliability and reduce hallucination.
    * **Direct Service Links:** Links users to the official policy and application services for each recommended policy.
* **Tech Stack:** LLMs (OpenAI GPT, Anthropic Claude), Retrieval-Augmented Generation (RAG), LangChain.
* **Recognition:** Presented at **Code for Korea 2023** (Seoul); listed as a completed civic tech project on [Code for Korea](https://codefor.kr/posts/1RtJJw3).

**Deep Mask: AI-Based Unmanned Access Control System** | *Project Leader*
* **Description:** Developed a contactless access control system utilizing AI to detect face mask usage and measure body temperature in real-time during the COVID-19 pandemic.
* **Achievement:** Won the **Grand Prize (Minister of Science and ICT Award)** at the 8th K-Hackathon Challenge (Nov 2020) .

**Smart Urban Safety Systems**
* **Busan Public Crime Prevention System:** Conducted research on building a crime prevention system using Big Data; received the **Prime Minister’s Award** (2013) .
* **Fire Prevention IoT Smart Hood System:** Developed an IoT-based smart hood for fire safety; won **Gold Prize** at the 6th Busan Mobile App Competition (Sep 2015) .

**Motion Gesture Framework**
* **Research:** Designed and implemented a motion gesture framework using smartphone accelerometer sensors.
* **Recognition:** Received the **Best Paper Award** from the Korea Society of Computer Information (2012) .

---

### **PROFESSIONAL EXPERIENCE**

**D&I Solution Co., Ltd.** | *Busan, South Korea*
**Chief Technology Officer (CTO)** | *Mar 2023 – Present* 
* Overseeing company-wide technology roadmap and R&D strategy.
* Leading the development of AI-driven solutions and digital transformation initiatives.

**Dong-Eui Institute of Technology (DIT)** | *Busan, South Korea*
**Professor (Professor Emeritus)** | *Mar 1991 – Mar Present* 
* **Director, AI Convergence Center** (Mar 2021 – Mar 2023): Spearheaded the university's AI curriculum and industry partnerships .
* **Director, University Mobile AI Center** (Mar 2011 – Dec 2021): Led mobile computing and AI research initiatives .

**Game Rating and Administration Committee**
**Member, Technical Deliberation Special Committee** | *Jan 2014 – Present* 
* Providing technical expertise for game rating and classification standards.

---

### **AI LEADERSHIP & TEACHING ACTIVITIES**

**NVIDIA Deep Learning Institute (DLI)**
**NVIDIA Jetson AI Ambassador & Certified Instructor** | *Jan 2022 – Present* 
* **Achievement:** Recognized as a **2025 Silver Tier Instructor** for outstanding contribution to AI education and community engagement.
* **Certification:** Certified instructor for "Fundamentals of Deep Learning" and "Getting Started with AI on Jetson Nano."
* **Impact:** Delivering certified workshops to students and developers, bridging the gap between theoretical AI and practical edge computing deployment.

**ICT Innovation Square (NIPA/Busan City)**
**Technical Instructor** | *2021 – 2023* 
* **AIoT Application Service Development:** Taught integration of AI with IoT devices (Jan 2023 – Aug 2023).
* **Unmanned Vehicle Development:** Led courses on AI for drones and autonomous driving systems (Mar 2022 – Aug 2022).
* **AI Convergence Education:** Instructed on building AI-powered drones and autonomous cars (Mar 2021 – Aug 2021).

**Busan Techno Park**
**Technical Mentor, DX Challenger** | *Mar 2023 – Nov 2023* 
* Mentored participants in the Busan Big Data Innovation Center, guiding them through digital transformation projects.

**Daejeon University**
**Instructor, AI Drone Programming** | *Feb 2023 – Present* 

---

### **EDUCATION**

* **Ph.D. in Computer Science** | Pusan National University (Mar 2002) 
    * *Thesis focus: Multimedia Stream Service Frameworks*
* **M.S. in Computer Science & Statistics** | Pusan National University (Aug 1990) 
* **B.S. in Computer Science & Statistics** | Pusan National University (Feb 1988) 

---

### **HONORS & AWARDS**

* **2025 Silver Tier Instructor**, NVIDIA Deep Learning Institute (2025)
* **Minister of Science and ICT Award (Grand Prize)**, 8th K-Hackathon Challenge (2020) 
* **Gold Prize**, 6th Busan Mobile App Competition (2015) 
* **Prime Minister’s Award**, Busan City Governance Research Committee (2013) 
* **Best Paper Award**, Korea Society of Computer Information (2012)