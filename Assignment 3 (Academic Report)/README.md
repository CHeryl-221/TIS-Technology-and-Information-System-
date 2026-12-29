# Industrial Talk 3.0 — IoT in Action: Connecting Technology to Real-World Solutions

![Talk Poster](Talk%20Poster.png)


## Event Details
* **Date:** 16 December 2026 (Wednesday)
* **Platform:** Webex
* **Speaker:** Mr. Eric Low (Director & Founder, AeroGreen Asia Sdn. Bhd.)
* **Guest Sharers (Interns):** Mohamed Ali Abouelela, Ma Li Wei, and Bing Yan
* **Understanding IoT & How It Works**


The **Internet of Things (IoT)** is a network of physical objects that collect and exchange data through connected systems to **monitor remotely**, **make informed decisions**, and **automate actions**.

---

## Speaker Profile
* **Speaker:** Mr. Eric Low: Director & Founder of AeroGreen Asia Sdn. Bhd., focusing on software and information systems, AI/IoT integration, and urban precision farming

  
* **Intern Sharers:**
* Mohamed Ali Abouelela (UTM, Network & Security): decoupled backend/database, dashboard UX, testing, and API security
* Ma Li Wei (UTM, Network & Security): translating AeroPod data into KSSR/KSSM school STEM activities
* Bing Yan (Southern University College): native SwiftUI iOS app, localisation, and real-device/network testing


## Highlights of the Webinar
![Screenshot of Webinar](Screenshot%20of%20Webinar.png)



### The 5 Core Components
| Stage | Component | Role | AeroPod Example |
| :--- | :--- | :--- | :--- |
| **01** | **Sensors** | Measure physical conditions | pH, EC, water temp, air temp, humidity |
| **02** | **Microcontroller** | Reads & processes sensor data | ESP32 (programmed in C) |
| **03** | **Connectivity** | Transmits data over a network | Wi-Fi / Internet (4G/5G/Bluetooth) |
| **04** | **Servers & Database** | Stores and analyses data | Linux backend, Python, PostgreSQL, REST API |
| **05** | **Applications** | Displays data & enables control | Android (Kotlin) & iOS (SwiftUI) mobile apps |

*Data does not only travel one way—control commands flow backwards from the app, through the API and server, back to the device.*

### From Data to Action (Feedback Loop)
1. **Monitoring:** Collect real-time sensor readings (e.g., 32°C).
2. **Analysis:** Identify patterns or trends (e.g., temperature steadily rising past 30°C).
3. **Decision-making:** Evaluate conditions against rules/thresholds (e.g., *Is temperature > 30°C?*).
4. **Automation:** Trigger actuators (e.g., turn on cooling fan) and **measure again** to verify the result. If automated actions fail to fix the issue, the system should alert a human.

---

## IoT Across Everyday Life & Industries
* **Everyday Life:** Smart homes (remote lighting/AC control), wearables (heart rate/activity tracking), and connected appliances (status/maintenance alerts).
* **Manufacturing:** Machine condition sensors (heat, noise, vibration) to reduce unplanned downtime.
* **Healthcare:** Remote patient monitoring and alerts for timely medical intervention.
* **Logistics:** GPS and asset tracking for shipment visibility and accurate delivery estimates.
* **Agriculture:** Crop and climate sensors to optimise watering and nutrients.
* **Smart Cities:** Connected traffic sensors to adapt signal timing and improve traffic flow.

---

## Real-World Case Study: AeroPod (AeroGreen Asia Sdn. Bhd.)
### The Urban Problems
* **Food Security:** Supply disruptions and rising vegetable prices during floods/rainy seasons.
* **Urbanisation & Limited Space:** Dense city living (KL, JB, Singapore) leaves little land for traditional farming.
* **Ageing Workforce:** Nearly 80% of Malaysian farmers are aged 65 and above.
* **Consistency & Distance:** Long farm-to-table chains and the difficulty of sustaining homegrown crops without constant manual care.

### The AIoT Solution
AeroPod combines **hydroponics** (recirculating water with nutrients—using ~90% less water than soil-based farming), **IoT sensing**, and **AI analysis** in a compact vertical unit.
* **When IoT Meets AI:** `IoT Data` → `AI Analysis` → `Safety Checks (Guardrails)` → `Automation` → `Monitor Outcome`.
* **Fail-Safe Design:** Because internet connections are unreliable, the ESP32 caches recent readings locally to continue operating for several days during outages while alerting the owner.

---

##  Intern Insights & Engineering Realities
* **Mohamed Ali Abouelela (UTM, Network & Security):** Built a decoupled backend/database polling AeroPod data every 2 minutes so restaurant displays stay up even if the main server goes down (flagging stale data after 15 minutes). Separated technical staff views from diner-friendly visual scenes, wrote automated backend/frontend tests, validated impossible sensor readings (e.g., pH 15), and stressed keeping secrets in `.env` files rather than hardcoding API keys.
* **Ma Li Wei (UTM, Network & Security):** Bridged sensor data and plant observations into step-by-step STEM activities aligned with Malaysian KSSR and KSSM school curricula.
* **Bing Yan (Southern University College):** Built a native **SwiftUI iOS app** (supporting English, Bahasa Malaysia, and Traditional/Simplified Chinese) over the existing REST API, tackling real-world campus/hotel captive-portal Wi-Fi sign-ins and testing on physical iPhones.

---

## 5. Production Challenges & Future Trends
* **Engineering Trade-offs:** Sensor drift and calibration (balancing US$1,000–$1,500 high-end probes against ~RM200 practical units), connectivity drops, cybersecurity (layered firewalls, API protection, avoiding blind trust in AI-generated code), hardware reliability, and cost.
* **Future of IoT:** **AIoT**, **Autonomous Systems**, **Edge Computing** (processing locally on devices like Raspberry Pi), and **Machine-to-Machine (M2M)** coordination via AI agents.

---

## Personal Reflection
***The things we are now learning abstractly is the key idea of how a system is built.***


Attending this webinar shifted how I view the subjects I am currently studying in my first year. 
In class, things like `if-else` loops, databases, APIs, and hardware pins often feel like isolated exercises with fixed answers. 
Seeing AeroPod in action—and hearing from senior UTM interns—showed me that real-world engineering is about connecting all of those pieces around messy constraints: unreliable Wi-Fi, drifting sensors, security risks, and non-technical users. 
More than anything, it reminded me that good technology starts with a real problem, and that while AI can speed up how we build, we still have to understand our architecture and security well enough to keep it reliable.

*Here is the group report for this webinar. Do have a look!*


[Open the PDF](A3%20_Group3.pdf)
