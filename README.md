# -Open-Source-Software-cse0002-project
# The Open Source Audit  
**Course:** Open Source Software (Units 1–5)  
**Max Marks:** 100  

**Student Name:** Yashvi Kumari  
**Registration Number:** 24BCY10091  
**Slot:** F11  
**Date of Submission:** 31-03-2026  
**Chosen Software:** Git  

---

## 1. Introduction

Open source software (OSS) plays a major role in modern computer science.

OSS allows users to study, modify, and distribute source code freely. Unlike proprietary software, it promotes collaboration and transparency.

This project analyzes **Git**, a widely used distributed version control system. The aim is to understand:
- Its origin  
- Licensing model  
- Ethical implications  
- Role in the open-source ecosystem  

---

# Part A — Origin and Philosophy

## A1 - The Origin Story of Git

### The World Before Git
Version control systems help developers:
- Track changes  
- Collaborate efficiently  
- Revert to previous versions  

Earlier systems:
- CVS (Concurrent Versions System)  
- SVN (Subversion)  

Problems:
- Centralized architecture  
- Server dependency  
- Slow performance  
- Difficult merging  

### The Trigger Event (2005)
- Linux used **BitKeeper** (proprietary tool)
- License revoked after reverse engineering attempt
- Linux community lost version control access overnight

### The Build
- Created by **Linus Torvalds** (April 2005)
- Goals:
  - Speed  
  - Distributed system  
  - High reliability  

- Became usable within **2 months**

### Why Git is Free
- Released under **GPL v2**
- Ensures:
  - Freedom to use
  - Freedom to modify
  - Freedom to distribute

### Impact
- Used by 100+ million developers  
- Foundation of platforms like GitHub  
- Adopted by major companies worldwide  

---

## A2 - Licence Analysis

### What is a Software Licence?
A licence defines:
- Permissions to use software  
- Conditions for modification and distribution  

### The Four Freedoms
1. Freedom to run the program  
2. Freedom to study and modify  
3. Freedom to redistribute  
4. Freedom to distribute modified versions  

### Git’s Licence: GPL v2
- Based on **copyleft**
- Ensures all derivatives remain open source  

### GPL vs MIT Licence

| Feature | GPL v2 | MIT |
|--------|--------|-----|
| Freedom | Protected | Permissive |
| Redistribution | Must remain open | Can become proprietary |
| Length | Detailed | Very short |

---

## A3 - Ethics of Open Source

### Advantages
- Accessibility for students  
- Faster innovation  
- Collaborative development  

### Challenges
- Business revenue concerns  
- Security risks  
- Fairness debates  

### Conclusion
Not all software should be open source, but it is highly beneficial for:
- Learning  
- Innovation  
- Collaboration  

---

# Part B — Linux Footprint of Git

## B1. Installation Method
```bash
sudo apt install git
