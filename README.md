# Unified_GFML_Testcase
This repository includes all the Simulink test case and Hardware-in-the Loop (HIL) test case for unified GFM/L model proposed in our paper. 
## Case 1: Individual inverter connected with an infinite bus; 
<img width="400" alt="SIMBtest" src="https://github.com/user-attachments/assets/025ff89b-11e4-4012-bc6c-7a558704337e" />


## Case 2: Two-inverter system (PQ-Vf) and (PV-Qf). 
<img width="400"  alt="PQandVf" src="https://github.com/user-attachments/assets/d89c2404-1cd4-4e18-854c-5ee1c9f0728c" />
<img width="400"  alt="PVandQf" src="https://github.com/user-attachments/assets/ccd18ae2-99c2-4bac-9e3f-ffcb0cad6c60" />



## Case 3: IEEE39 bus system.
For Case 3, the system data is included in "IEEE39data_UGFandGFM.m".
<img width="600"  alt="UGFMLIEEE39" src="https://github.com/user-attachments/assets/03276c55-7745-4c46-96cf-446d811e81e9" />

# HIL Test
The HIL PLECS simulation file is also included in "HIL_UGFMLPredictAIO.plecs". It can be either run in local PC or in PLECS RT box.
<img width="600" alt="HILdiagram (2)" src="https://github.com/user-attachments/assets/5e1235db-18b6-455d-bf26-d30cc67c8edd" />


Please refer to our paper for more information:

Xiaoyang Wang, Xin Chen. *A Unified Framework for Hybrid Grid-Forming and Grid-Following Inverter Control*. *arXiv preprint*, 2026. [arXiv:2607.01616.](https://arxiv.org/abs/2607.01616)


All the Simulink cases are built based on MatLab/Simulink R2024a. For other versions 2020a-2023b are provided in the folder OtherSimulinkVersion""

Note: For the simulink case, it is suggested to use the continuous simulation mode, otherwise there is a reactive power control error in the discrete mode. The reason is that the used control is in $\alpha \beta$ frame and the steady state is a limit cycle. There is a one time-step error and there is a virtual susceptance due to the current feedback. There are two solutions: 1) for the control in the  $\alpha \beta$  frame, a compensator for the control error can be added, which is used in the HIL test, PLECS simulation model. 2) use the proposed algorithm in $dq$ frame. 
