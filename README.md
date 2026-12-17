# DoS in Action: Comparing the Effectiveness of Four Common Attacks

**Rider University | CYB 260 – Network Defense and Countermeasures | Spring 2025**

## Project Overview

This collaborative cybersecurity research project examined the impact of four Denial-of-Service (DoS) attack scenarios on web server availability. Our team evaluated differences in packet volume, packet loss, duration, and website responsiveness.

We also compared ChatGPT-generated predictions with our experimental results to evaluate the accuracy of AI-generated assessments in a cybersecurity context.

## Research Objectives

- Compare the impact of four different DoS scenarios on service availability.
- Analyze differences in packet transmission and packet loss.
- Examine the relationship between packet volume and service disruption.
- Compare AI-generated predictions with experimental findings.

## Tools and Technologies

| Category | Technology |
|----------|------------|
| Operating System | Kali Linux |
| Environment | Virtual Machine (VM) |
| Programming Language | Python |
| Network Testing Tools | Scapy, hping3, Slowloris |
| Applications Evaluated | Google Gruyere, Apache Default Page |

## My Contributions

- Implemented the Slowloris and Scapy SYN Flood scripts.
- Assisted with conducting the SYN Flood and UDP Flood experiments.
- Recorded the experiments to document their impact on server availability.
- Collaborated with team members to collect and analyze experimental data and create the results tables and graphs.
- Coordinated project responsibilities among team members.
- Troubleshot and resolved an issue with the Slowloris script.

## Methodology

Our team used a mixed-methods research approach, combining quantitative measurements with qualitative observations of website behavior.

The four scenarios evaluated were:

- SYN Flood
- UDP Flood
- Scapy SYN Flood
- Slowloris

For each experiment, we collected and compared the following metrics:

- Experiment duration
- Number of packets transmitted
- Number of packets reported lost
- Website loading and refresh behavior
- Observed service availability

## Results and Analysis

### 1. Experimental Results

The following table summarizes the measurements and observations recorded during our experiments.

![Experimental Results](images/results-table.png)

### 2. Packet Transmission and Loss

We compared the number of packets transmitted and reported lost across all four experiments.

![Packet Comparison](images/packet-comparison.png)

The results demonstrated that higher packet volumes did not necessarily correspond to more severe service disruption in our experiments.

### 3. Duration and Effectiveness

We compared the duration of each experiment with its observed impact on website availability.

![Duration Comparison](images/duration-comparison.png)

Despite relatively similar experiment durations, the observed effects on service availability varied.

### 4. AI Predictions vs. Experimental Results

We compared ChatGPT-generated predictions with our experimental observations to evaluate whether the predicted rankings aligned with our findings.

![Predicted vs Actual Results](images/predicted-vs-actual.png)

The predicted rankings differed from the experimental outcomes, highlighting the importance of independently validating AI-generated information.

The prediction scores and experimental ratings use different scales, so the comparison focuses on relative rankings.

## Key Findings

- Packet volume alone was not a reliable indicator of service disruption in our experiments.
- The SYN Flood and UDP Flood experiments interrupted website loading and refreshing.
- The Scapy SYN Flood experiment produced no noticeable disruption.
- The Slowloris experiment resulted in the most significant observed service disruption.
- AI-generated predictions did not consistently align with experimental results.

These findings are specific to our experimental environment and may differ from those observed in production environments.

## Lessons Learned

Through this project, I strengthened my understanding of network security, service availability, and the importance of data-driven cybersecurity analysis.

I also developed practical experience in:

- Network traffic analysis
- Linux-based testing environments
- Python scripting and troubleshooting
- Quantitative and qualitative data analysis
- Data visualization
- Technical documentation
- Teamwork and project coordination
- Critical evaluation of AI-generated information

## Research Poster

[View Original Research Poster (PDF)](documentation/DoS-Attack-Analysis-Poster.pdf)
