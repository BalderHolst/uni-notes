---
created: 2026-12-25
tags:
  - controlsystems
slides:
  - "[[CAS-2026-Lecture9-exercises.pdf]]"
  - "[[CAS-2026-Lecture9-LectureNotes.pdf]]"
  - "[[CAS-2026-Lecture9-ParEst.pdf]]"
---

# Parameter Estimation

![[Pasted image 20261225121706.png]]


### Tuning the SVFs
```matlab
A = [0 1; 0 0];
B = [0; 1];
K = acker(A, B, [-10 -10]);   % K = [a0 a1] = [100 20]
AF = A - B*K;                 % [0 1; -100 -20]
BF = [0; K(1)];               % DC gain 1
```
Use same values for both.