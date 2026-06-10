# Q1 Does Nippon Steel use MATLAB to control its furnaces?
A1 by Gemini
Yes, Nippon Steel uses **MATLAB** (as well as related simulation and modeling software), though it is important to understand *how* it fits into their furnace and overall plant control architecture.

In the steel industry, direct, millisecond-by-millisecond physical control of high-stakes machinery like blast furnaces, basic oxygen furnaces (converters), and rolling mills is handled by highly stable, ruggedized hardware known as **Level 1 control systems**—predominantly **Industrial PLCs (Programmable Logic Controllers)**.

However, Nippon Steel relies on MATLAB as an advanced calculation and modeling engine that feeds instructions *into* those PLCs. Here is a breakdown of how it works:

### 1. Advanced Real-Time Modeling (Level 2/PC-PLC Integration)

According to technical papers published by Nippon Steel, they have modernized their control infrastructure by creating systems where general-purpose PCs run alongside industrial PLCs.

* Complex, physics-based mathematical models are configured in **MATLAB** to perform real-time online process simulations.
* For a furnace, this includes analyzing thermodynamic constraints, predicting temperature fluctuations hours in advance, tracking gas utilization, or calculating chemical reactions.
* The PC runs these heavy MATLAB computations and outputs the optimal operating variables, which are then fed directly into the PLC network to adjust the physical inputs (such as pulverized coal injection rates or blast moisture).

### 2. Upstream Research & Digital Twins

Before any control algorithm ever touches a live furnace, it is developed using **MATLAB and Simulink**. Nippon Steel engineers use these environments to build "Digital Twins" of metallurgical processes.

* **Combustion Rate Prediction:** Nippon Steel researchers have utilized MATLAB's machine learning toolboxes (like support vector machines and decision trees) to inputs elemental analyses of carbonaceous fuels to predict combustion rates under low oxygen levels—critical data for optimizing the iron ore sintering process before it enters the furnace.
* **Process Optimization:** In steelmaking converters (where molten iron is turned into steel), math-heavy models built via MATLAB are used to map chemical reactions (like slag control and dephosphorization) to automate target temperatures and chemical compositions.

### Summary

Nippon Steel **does not use MATLAB as a standalone software to physically toggle the valves or burners** of a furnace—that is left to industrial-grade PLCs to ensure the factory doesn't crash if a computer freezes. Instead, they use MATLAB as the **"brain"** that calculates complex thermodynamic and chemical models in real time, serving as the advanced guidance system that dictates how those PLCs should behave.

# Q2 Does Nippon Steel use DataRobot to control its furnaces?
A2
Similar to how they handle MATLAB, Nippon Steel **does not use DataRobot to directly control the physical, millisecond-by-millisecond operations of its furnaces.** Physical adjustments—like toggling blast valves, regulating burners, or managing gas pressure—remain securely in the hands of industrial PLCs (Programmable Logic Controllers) to ensure plant safety and operational stability.

However, Nippon Steel is **deeply interconnected with DataRobot**, utilizing it as a powerful upstream prediction and optimization layer.

The relationship between Nippon Steel and DataRobot operates through specific channels:

### 1. The NSSOL Connection (The Implementation Engine)

Nippon Steel's IT subsidiary, **NSSOL (NS Solutions)**, was the first domestic system integrator in Japan to partner with DataRobot. NSSOL actively sells, deploys, and builds custom industrial solutions around DataRobot. Because of this close-knit corporate relationship, Nippon Steel extensively leverages DataRobot's enterprise AI platform to analyze its massive volumes of factory data.

### 2. Materials Informatics (MI) and Process Prediction

In heavy process manufacturing—like ironmaking and steelmaking—furnace behavior is notoriously complex. Nippon Steel applies DataRobot here for **predictive modeling** rather than direct manipulation:

* **Predicting Anomalies & Equipment Failure:** Furnaces operate at volatile temperatures (often exceeding 1,500°C). DataRobot is used to ingest historical sensor data to build predictive models that catch blast furnace deviations or upcoming equipment failures *before* they occur.
* **Materials Informatics:** When trying to figure out how variations in raw materials (like iron ore composition or coal properties) will affect the final output inside the furnace, engineers use DataRobot to run hundreds of automated machine learning (AutoML) variations to predict chemistry and physical property changes.

### 3. The "Inverse" Control Setup (DataRobot + InverSol)

Because DataRobot is strictly a *predictive* tool (it tells you "what the output will be based on X inputs"), it cannot inherently "steer" a furnace.

To bridge this gap, NSSOL developed a specialized optimization solution called **InverSol**, which integrates directly with DataRobot.

* DataRobot acts as the brain that understands how the furnace behaves.
* InverSol performs "inverse problem analysis." Instead of asking what the output will be, engineers use it to ask: *"To get this exact target steel temperature and minimize CO2 emissions, what conditions do we need to feed into the furnace?"*
* The calculated parameters are then verified by operators and passed down to the level 1 automation systems (PLCs) to adjust the actual machinery.

> **In summary:** DataRobot isn't opening and closing the furnace valves. Rather, it serves as an advanced predictive oracle that calculates highly accurate operational variables, which human engineers and secondary control networks then use to safely optimize furnace performance.
