---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<a href="{{ base_path }}/files/CV_JhonPilataxi.pdf" class="btn btn--primary"><i class="fas fa-file-pdf"></i> Download CV (PDF)</a>

Education
======
* **Ph.D. in Electrical Engineering**, Universidad de Chile, Santiago, Chile, 2025
  * Thesis: *Neural Architecture Classifier for Improving Search in Neuroevolution Applied to Pattern Recognition*
* **M.Sc. in Automatic Systems and Industrial Electronics Engineering**, Universitat Politècnica de Catalunya, Barcelona, Spain, 2019
  * Thesis: *Accelerometer and pressure sensor-based postural transition detection using machine learning algorithms*
* **Electronic and Control Engineering**, Escuela Politécnica Nacional, Quito, Ecuador, 2014
  * Final project: *Design and implementation of a driving assistance system in a car-like robot when fatigue in the user is detected*

Academic experience
======
* **Associate Professor** (Profesor Adjunto), Universidad de Valparaíso, Valparaíso, Chile — March 2026 – present
  * Programming, Optimization, Digital Hardware
* **Part-time Lecturer**, Universidad del Desarrollo, Santiago, Chile — March 2025 – July 2025
  * Python Programming, Introduction to Artificial Intelligence
* **Teaching Assistant**, Universidad de Chile, Santiago, Chile — March 2022 – December 2024
  * EL7909 Thesis Seminar, EL7038 Introduction to Fuzzy Sets and Intelligent Systems, ED740 Doctoral Seminar, EL7007 Introduction to Image Processing
* **Lecturer**, Escuela Politécnica Nacional, Quito, Ecuador — April 2019 – March 2021
  * Microprocessor Programming, Control Systems, Electric Circuits
* **Lecturer**, Escuela Politécnica Nacional, Quito, Ecuador — October 2014 – February 2017
  * Control Systems, Electric Circuits, Fundamentals of Mathematics

Research experience
======
* **Researcher, FONDECYT project 1231675**, Universidad de Chile, Santiago, Chile — April 2023 – August 2025
  * Advances in iris and face biometrics: design of CNNs with spatial invariance, anti-aliasing filters, and new structures for improved accuracy
* **Research Intern**, Universitat Politècnica de Catalunya, Barcelona, Spain — June 2018 – December 2018
  * Development of machine learning algorithms for human activity recognition

Student supervision
======
### Master's thesis
* **Francisca Quijada** — M.Sc. in Applied Informatics, Universidad de Valparaíso. Co-advisor. *In progress*
  * *Predicción de las variables del oleaje en zonas costeras de Chile mediante modelos de aprendizaje automático*

### Undergraduate thesis
* **Andrés González** — Informatics Engineering, Universidad de Valparaíso. Advisor. *In progress*
  * *Marco de búsqueda metaheurística de subredes para la optimización de MobileNetV3 en dispositivos embebidos*
* **Sebastián Rodríguez** — Informatics Engineering, Universidad de Valparaíso. Advisor. *In progress*
  * *Estimación de los movimientos de los dedos mediante señales sEMG e IMU utilizando TinyML*
* **Cristián Córdova** — Applied Informatics Engineering, Universidad de Valparaíso. Advisor. *In progress*
  * *Detección automática de daños en pavimentos mediante aprendizaje profundo en Valparaíso*
* **Henry Paúl Espinosa Peralta** — Electronic and Control Engineering, Escuela Politécnica Nacional, Ecuador. Advisor. *Completed, 2016*
  * [Thesis available at the EPN digital library](https://bibdigital.epn.edu.ec/browse?type=author&value=Espinosa+Peralta%2C+Henry+Pa%C3%BAl)

Publications
======
{% for category in site.publication_category %}
{% assign pubs = site.publications | where: "category", category[0] | reverse %}
{% if pubs.size > 0 %}
### {{ category[1].title }}
<ul>{% for post in pubs %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>
{% endif %}
{% endfor %}

Prizes and scholarships
======
* **CIFAR Inclusive AI Scholarship**, Canadian Institute for Advanced Research (CIFAR), to attend the 2025 CIFAR Deep Learning + Reinforcement Learning Summer School (DLRL 2025), Edmonton, Canada, 2025
* **First place, poster contest**, XVII Computational Intelligence Summer School (EVIC 2022), 2022
* **Ph.D. Scholarship**, Agencia Nacional de Investigación y Desarrollo (ANID), Chile, 2021
* **Postgraduate Scholarship**, Secretaría de Educación Superior, Ciencia, Tecnología e Innovación (Senescyt), Ecuador, 2017
