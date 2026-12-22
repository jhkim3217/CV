# Curriculum Vitae

## **Jong-hyun Kim, Ph.D.**

**Professor · CTO · AI Specialist**
*Busan, South Korea*

---

### **PROFESSIONAL SUMMARY**

**Professor and CTO** with over 30 years of experience in computer science education and software development. Professor at Dong-Eui Institute of Technology, Industry Adjunct Professor of AI at Silla University, and CTO of D&I Solution Co., Ltd., leading technology strategy and AI solution development.

**NVIDIA DLI University Ambassador** and **2025 Silver Tier Instructor**, specializing in Edge AI, Machine Learning, and Deep Learning. Track record of leading award-winning AI projects, including the "Deep Mask" system (Minister of Science and ICT Award). Currently focused on **multimodal AI and Agentic AI-based applications** for manufacturing and public services.

---

### **TECHNICAL SKILLS**

* **AI & Deep Learning:** Anomaly Detection (XGBoost, Autoencoders, GANs), Computer Vision, Face Recognition, Thermal Imaging Analysis
* **Multimodal & Vision AI:** Vision-Language Models (Qwen2.5-VL, VLM Fine-Tuning), Object Detection (YOLOv8, YOLO11 DET / OBB), Visual Embeddings (DINOv2), Multimodal Search & Matching, Engineering Drawing Analysis
* **LLM & Agentic AI:** LLM APIs (OpenAI GPT, Anthropic Claude), Prompt Engineering, Retrieval-Augmented Generation (RAG), Embeddings & Vector Search, AI Chatbots, Agentic Workflows (Tool Use, Model Context Protocol), LangChain, Streamlit
* **Frameworks & Tools:** PyTorch, TensorFlow, NVIDIA TAO Toolkit, Jupyter
* **Hardware & Edge AI:** NVIDIA Jetson (Nano, Xavier), NVIDIA DGX Systems, IoT Sensors (NodeMCU)
* **Development:** Python, C++, Docker, Linux (Ubuntu)

---

### **KEY PROJECTS & RESEARCH**

**D&I Drawing AI: Multimodal Drawing Identity Verification & Part Number Management** | *Project Leader*
* **Period:** *2026* · 2026 Manufacturing AI Convergence Project (Busan City · MSIT · NIPA)
* **Description:** Developed an on-premise multimodal AI solution that identifies the same part across different drawing numbers and unifies part data across inventory, purchasing, and ERP/BOM.
* **Approach:** YOLO11 (DET/OBB) layout detection → fine-tuned VLM for dimension, tolerance, and GD&T extraction → DINOv2 + Qwen2.5-VL for matching and cross-verification, with **Human-in-the-Loop** review and gold-set evaluation.
* **Results:** Detection mAP50 of **99.4%**; reading accuracy improved from 87.0% to **91.5%** and field F1 from 90.4% to **95.3%**; validated on real drawings with two manufacturers (TAEWOONG, KADINEC).
* **Link:** [Project Page](https://dnisolution.kr/sub/ax.php)

**AI Drone for Marine Debris Detection on the Busan Coast** | *Code for Busan · Civic Tech*
* **Period:** *2024*
* **Description:** Developed an AI drone system that detects marine debris in real time, identifies its type and count, and reports its GPS location for efficient cleanup, including hard-to-reach coastal areas.
* **Approach:** **YOLOv8n** transfer learning on marine debris images (Coastal Big Data Platform, AI-Hub, self-collected; Roboflow labeling) → DJI Tello drone with OpenCV live streaming → Tkinter control GUI with GPS map → Telegram alerts to cleanup staff.
* **Results:** Detection model with **94% mAP**; integrated drone, UI, and mobile alert system with a marine debris distribution map of the Busan coast.
* **Recognition:** Presented at **Code for Busan 2024** (Nov 19, 2024)
* **Link:** [Video](https://www.youtube.com/watch?v=S9nVSi_3YvI)

**Busan Youth Policy AI Chatbot (부산청년정책 AI 챗봇)** | *Code for Busan · Civic Tech*
* **Period:** *2023*
* **Description:** Built a ChatGPT-based **RAG chatbot** that answers questions about Busan youth support policies in natural language, grounding answers in public policy data and citing source web pages to reduce hallucination.
* **Approach:** Scraped policy pages from the Busan Youth Portal → automated cleanup of unstructured tables into plain text with GPT-4 prompts → vector database knowledge base for semantic search → LangChain + Streamlit web app with preset and free-form prompt modes.
* **Tech Stack:** OpenAI GPT-4 / GPT-3.5-turbo, LangChain, Embeddings & Vector Database, Streamlit, Python
* **Recognition:** Presented at the **Code for Korea Civic Tech Conference** (Oct 27, 2023, Seoul) and the **6th Code for Busan** technical seminar (Nov 14, 2023, Busan)
* **Link:** [Project Page](https://codefor.kr/posts/1RtJJw3) · [6th Code for Busan Talk](https://www.dxchallenge.co.kr/events/6th-code-for-busan)

**AI Chef: LLM-Based Recipe Generation App** | *Speaker, Code for Busan 4th Meeting*
* **Period:** *2023*
* **Description:** Developed and presented a food recipe generation app built with **ChatGPT and LangChain**, as an NVIDIA AI Ambassador talk.
* **Approach:** Used LangChain SequentialChains to generate meal ideas and calorie estimates from ingredients, and ingredient lists and step-by-step cooking instructions from a meal name.
* **Insights:** Compared GPT-3.5-turbo, GPT-3.5-turbo-16k, and GPT-4; highlighted prompt design and **RAG** (context injection vs. fine-tuning) for reducing hallucination.

**Deep Mask: AI-Based Unmanned Access Control System** | *Project Leader*
* **Period:** *2020*
* **Description:** Developed a contactless access control system that uses AI to detect mask usage and measure body temperature in real time during the COVID-19 pandemic.
* **Recognition:** **Grand Prize (Minister of Science and ICT Award)**, 8th K-Hackathon Challenge (Nov 2020)
* **Link:** [Project Page](https://github.com/DIT-AI-Project-2021/DIT-IoT-Deep-Mask/tree/master)

**Smart Urban Safety Systems**
* **Busan Public Crime Prevention System (2013):** Researched a Big Data-based crime prevention system; received the **Prime Minister's Award**.
* **Fire Prevention IoT Smart Hood (2015):** Developed an IoT-based smart hood for fire safety; won the **Gold Prize** at the 6th Busan Mobile App Competition hosted by the Busan IT Industry Promotion Agency (Sep 2015).

**Motion Gesture Framework**
* **Period:** *2012*
* **Description:** Designed and implemented a motion gesture framework using smartphone accelerometer sensors.
* **Recognition:** **Best Paper Award**, Korea Society of Computer Information (2012)
* **Link:** [Paper](https://koreascience.kr/article/CFKO201202135240542.view) (Proc. Korean Society of Computer Information Conference, Jul 2012, pp. 305–308)

---

### **PROFESSIONAL EXPERIENCE**

**Silla University** | *Busan, South Korea*
**Industry Adjunct Professor, Department of Computer Education** | *Jul 2026 – Present*
* Teach **"Deep Learning & Edge AI"** as an industry-affiliated faculty member, bringing hands-on AI development experience into the classroom.

**D&I Solution Co., Ltd.** | *Busan, South Korea*
**Chief Technology Officer (CTO)** | *Mar 2023 – Present*
* Lead the company-wide technology roadmap and R&D strategy.
* Direct the development of AI solutions and digital transformation initiatives.

**Kyrgyz Korean College (KCC)** | *Bishkek, Kyrgyz Republic*
**Visiting Professor** | *2023 – 2025*
* Dispatched under the Ministry of Education's International Cooperation Leading University Program (국제협력선도대학 육성·지원사업).
* Taught **AI Drone Programming** and **Deep Learning**.

**Dong-Eui Institute of Technology (DIT)** | *Busan, South Korea*
**Professor** | *Mar 1991 – Present*
* **Director, AI Convergence Center** (Mar 2021 – Mar 2023): Led the university's AI curriculum and industry partnerships.
* **Director, University Mobile AI Center** (Mar 2011 – Dec 2021): Led mobile computing and AI research initiatives.

---

### **AI LEADERSHIP & TEACHING ACTIVITIES**

**NVIDIA Deep Learning Institute (DLI)**
**Jetson AI Ambassador & Certified Instructor** | *Jan 2022 – Present*
* **Recognition:** Named a **2025 Silver Tier Instructor** for contributions to AI education and community engagement.
* **Certification:** Certified instructor for "Fundamentals of Deep Learning" and "Getting Started with AI on Jetson Nano."
* **Impact:** Deliver certified workshops for students and developers, bridging AI theory and practical edge deployment.

**ICT Innovation Square (NIPA · Busan City)**
**Technical Instructor** | *Mar 2021 – Aug 2023*
* **AIoT Application Service Development** (Jan 2023 – Aug 2023): Taught AI integration with IoT devices.
* **Unmanned Vehicle Development** (Mar 2022 – Aug 2022): Taught AI for drones and autonomous driving.
* **AI Convergence Education** (Mar 2021 – Aug 2021): Taught building AI-powered drones and autonomous cars.

**Busan Techno Park**
**Technical Mentor, DX Challenger** | *Mar 2023 – Nov 2023*
* Mentored participants at the Busan Big Data Innovation Center on digital transformation projects.

**Daejeon University**
**Instructor, AI Drone Programming** | *Feb 2023 – Present*

---

### **EDUCATION**

* **Ph.D. in Computer Science** | Pusan National University | *Mar 2002*
    * *Thesis focus: Design and Implementation of Multimedia Stream Service Frameworks*
* **M.S. in Computer Science & Statistics** | Pusan National University | *Aug 1990*
* **B.S. in Computer Science & Statistics** | Pusan National University | *Feb 1988*

---

### **HONORS & AWARDS**

* **2025 Silver Tier Instructor**, NVIDIA Deep Learning Institute (2025)
* **Grand Prize (Minister of Science and ICT Award)**, 8th K-Hackathon Challenge (2020)
* **Gold Prize**, 6th Busan Mobile App Competition, Busan IT Industry Promotion Agency (2015) – Fire Prevention IoT Smart Hood
* **Prime Minister's Award**, Busan City Governance Research Committee (2013)
* **Best Paper Award**, Korea Society of Computer Information (2012)
