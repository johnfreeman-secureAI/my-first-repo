# my-first-repo
Human-Centered Robotics Simulation with Privacy-Preserving AI
A flagship project by John Freeman

A privacy-preserving, human-centered robotics framework combining ROS2 simulation, embedded control, and federated learning.


![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![ROS2](https://img.shields.io/badge/ROS2-Foxy-blue)
![Python](https://img.shields.io/badge/Python-3.10%2B-green)


![Status: Research Prototype](https://img.shields.io/badge/Status-Research_Prototype-orange)


Abstract
This project presents a modular framework for simulating human-centered robotics with embedded AI and privacy-preserving capabilities. By integrating ROS2-based simulation, embedded C control logic, and federated learning, it explores how intelligent robotic systems can operate ethically and securely in human environments. The work serves as a research prototype for interdisciplinary exploration across robotics, cybersecurity, and AI ethics.


---


Table of Contents
- [Overview](#overview)
- [Objectives](#objectives)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Simulation](#running-the-simulation)
  - [Running Tests](#running-tests)
- [Results & Demo](#results-demo)
- [Research Context](#research-context)
- [Future Work](#future-work)
- [Author](#author)
- [License](#license)


Overview
This project demonstrates how embedded systems, artificial intelligence, and privacy-preserving methods can be combined to create robotic systems that are both intelligent and trustworthy.  

The focus is on simulating a human-following robot that makes decisions using AI modules while respecting privacy constraints. By integrating ROS-based simulation, embedded C control logic, and federated learning techniques, the project highlights how robotics research can move toward human-centered, secure, and ethical applications.  

This repository serves as my flagship academic project, showcasing the interdisciplinary expertise I bring to PhD research in human-centered robotics, embedded AI, and cybersecurity.

Objectives
- Develop a modular robotic control system in simulation
- Integrate AI decision-making with embedded control logic
- Implement privacy-preserving data handling (federated learning)
- Document results in a research-style format for academic review

Tech Stack
- Languages: C, Python  
- Frameworks: ROS2, PyTorch, TensorFlow  
- Tools: Docker, Git, Linux, MATLAB  
- Hardware (optional extension): STM32, Arduino, Jetson Orin  

Repository Structure

---

Getting Started
Follow these steps to set up and run the project on your system.

Prerequisites
Make sure you have the following installed:
- [Python 3.10+] https://www.python.org/downloads/

- [ROS2] https://docs.ros.org/en/foxy/Installation.html (for simulation)

- [Docker] https://docs.docker.com/get-docker/ (optional, for containerized setup)

- Git (for cloning the repository)


Installation
Clone the repository and install the required dependencies:

```
git clone https://github.com/johnfreeman/human-centered-robotics.git
cd human-centered-robotics
pip install -r requirements.txt
```

Running the Simulation
To launch the demo simulation in ROS2:

```
ros2 launch hcr_simulation demo.launch.py	
```

This will start the human-following robot simulation, where the robot uses AI decision-making integrated with embedded control logic.

Running Tests
To verify the setup and run unit tests:

```
pytest tests/
```

---

Results & Demo
- Human-following robot simulation in ROS2  
- AI decision-making integrated with embedded control logic  
- Privacy-preserving data handling demonstrated via federated learning  

(Screenshots and performance metrics will be added as the project evolves.)

Research Context
This project is situated at the intersection of human-centered robotics, privacy-preserving AI, and secure embedded systems. By combining ROS-based simulation, embedded C control logic, and federated learning, it demonstrates how robotics can be designed to be both intelligent and trustworthy.



The work aligns with ongoing academic efforts to:
- Advance human-robot interaction through adaptive, cognition-aware systems  
- Ensure privacy and security in AI-driven robotics  
- Bridge the gap between embedded engineering and ethical AI design
Potential applications include assistive robotics, healthcare, and collaborative AI systems where safety, trust, and privacy are critical.


Future Work
This project is an evolving research effort. Planned extensions include:

- Hardware Integration: Deploy the simulation framework onto real hardware platforms (e.g., STM32 microcontrollers, Jetson Orin) to validate embedded control and AI modules in physical environments.  
- Enhanced Privacy Techniques: Extend beyond federated learning to explore homomorphic encryption and differential privacy for secure data handling in robotics.  
- Expanded Human-Robot Interaction: Incorporate adaptive behaviors and cognition-aware decision-making to improve collaboration and trust between humans and robots.  
- Performance Benchmarking: Collect quantitative metrics (latency, accuracy, energy efficiency) to evaluate trade-offs between intelligence, privacy, and resource constraints.  
- Academic Dissemination: Prepare results for submission to peer-reviewed venues (IEEE, ACM) and contribute open-source modules for the research community.  

Contributing
Contributions, feedback, and academic collaboration are welcome.  
Please open an issue or submit a pull request with clear documentation and rationale.

---

Author
John Freeman  
Application Security Analyst | Embedded Systems Researcher  

- M.S. Cybersecurity (Boise State University, 2023)  
- B.S. Electrical & Computer Engineering (Shiraz University of Technology)  
- Research interests: Human-centered robotics, embedded AI, privacy-preserving systems  
- Professional focus: Application security, embedded systems, cryptographic implementation  
- LinkedIn: [linkedin.com/in/freeman264]( https://www.linkedin.com/in/freeman264)
- GitHub: [github.com/johnfreeman-secureAI]( https://github.com/johnfreeman-secureAI)  

License
This project is licensed under the MIT License — a permissive open-source license that allows reuse, modification, and distribution with proper attribution.  
Citation
If you use this project in academic work, please cite it as:

> Freeman, J. (2025). Human-Centered Robotics Simulation with Privacy-Preserving AI. GitHub repository: [https://github.com/johnfreeman-secureAI](https://github.com/johnfreeman-secureAI)

For BibTeX citation, see [`CITATION.bib`](CITATION.bib).

You are free to:
-  Use the code in personal, academic, or commercial projects  
-  Modify and adapt it for your own needs  
-  Distribute it as part of larger works  

With the condition that:
- The original copyright and license notice must be included  

For full details, see the [LICENSE](LICENSE) file in this repository.
<img width="468" height="645" alt="image" src="https://github.com/user-attachments/assets/da719775-0bcf-4d3a-8a65-ef1a062d3afe" />
