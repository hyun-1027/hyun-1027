# chaehyun

산업 이미지 이상 탐지(Anomaly Detection)를 연구했고, 지금은 이상 탐지와 생성 모델(Generative Models) 논문을 공부하고 있습니다.

## Research Interests

아래 흐름의 논문은 원문으로 읽고 노트로 정리했습니다. 식을 직접 유도하고, 논문의 실험을 표와 그림마다 분석(파라미터 수 세기, 표 수치 다시 계산하기, 그림 눈금 읽기)했습니다. 각 칸의 「노트 보기」를 펼치면 노트 링크가 있습니다.

**Anomaly Detection**
- 정상 이미지만으로 학습해 결함을 찾는 방법. 특히 PatchCore 계열(사전학습 CNN 특징을 메모리 뱅크에 모아 두고, 새 이미지 조각과의 최근접 이웃 거리로 이상을 판단하는 방식)
- 메모리 뱅크가 GPU 메모리보다 커질 때, 뱅크를 파티션으로 나누어 정해진 메모리 안에서 빠르게 최근접 이웃을 검색하는 방법
- 정상 이미지에서 무엇을 남겨 두는가로 갈리는 흐름: 조각 특징 저장(SPADE → 코어셋 → PatchCore) · 특징 재구성(UniAD) · 확산 모델로 이미지 복원(AnoDDPM) · 합성한 가짜 결함으로 판별 망을 학습(이미지에 만드는 DRAEM, 특징에 만드는 SimpleNet) · 선생 망의 특징을 학생 망이 따라 하게 배워 그 차이로 판단(Reverse Distillation → EfficientAD) · 정상 이미지 학습 없이 「정상 · 결함」 을 적은 글과 이미지를 맞대어 판단(CLIP → WinCLIP → AnomalyCLIP)
- 센서 시계열에서 앞을 예측하고 어긋남을 재는 흐름. 칼만 필터 → Telemanom(LSTM 예측 오차에 분포 가정 없이 문턱을 정하는 방식) → OmniAnomaly(센서 여럿을 한 확률 순환 모형으로 복원하고 극값 이론으로 문턱을 정하는 방식) → Anomaly Transformer(주의 분포와 이웃에 몰린 가우스 분포의 어긋남을 점수로 쓰는 방식) → Wu · Keogh(이 방법들이 쓰는 벤치마크가 한 줄 코드로 풀리고 라벨이 어긋난다는 비판)까지 읽었다. 공개 라벨 파일로 그 비판을 다시 셌다
- SMART 기록(디스크가 스스로 남기는 오류 · 재할당 횟수 같은 자가 진단 값)으로 디스크 고장을 맞히는 흐름. Pinheiro(Google 디스크 10만 대 넘게에서 SMART 신호와 고장의 관계를 센 연구) → Botezatu(SMART 로 교체를 맞히는 모형) → Xu(SMART 에 운영 체제 사건 같은 시스템 신호를 더하고, 무작위로 나눈 시험과 시간으로 나눈 시험을 맞댐) → Lu(성능 지표와 디스크 자리 정보를 더한 모형) → Lyu(학습 · 시험을 무작위로 나누는가 시간으로 나누는가가 성능을 바꾸는지 잰 연구)까지 읽었다. 논문의 정밀도 · 재현율과 그림 값으로 시험 집합의 정상 / 고장 비를 거꾸로 세어, Lu 의 시험 집합이 3.5\~21.5 로 읽혀 원문 고장률로 어림한 382 와 다르고, 382 에 놓으면 정밀도가 0.95 에서 0.33 이 된다는 것을 짚었다

<details>
<summary>노트 보기</summary>

- 조각 특징 저장: [SPADE](https://github.com/hyun-1027/paper_study/blob/main/notes/arXiv20_SPADE_Sub_Image_Anomaly_Detection_with_Deep_Pyramid_Correspondences.md) · [코어셋](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR18_Coreset_Active_Learning_for_Convolutional_Neural_Networks_A_Core_Set_Approach.md) · [PatchCore](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR22_PatchCore_Towards_Total_Recall_in_Industrial_Anomaly_Detection.md)
- 특징 재구성: [UniAD](https://github.com/hyun-1027/paper_study/blob/main/notes/NeurIPS22_UniAD_A_Unified_Model_for_Multi_class_Anomaly_Detection.md)
- 이미지 복원: [AnoDDPM](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPRW22_AnoDDPM_Anomaly_Detection_with_Denoising_Diffusion_Probabilistic_Models_using_Simplex_Noise.md)
- 가짜 결함 합성: [DRAEM](https://github.com/hyun-1027/paper_study/blob/main/notes/ICCV21_DRAEM_A_Discriminatively_Trained_Reconstruction_Embedding_for_Surface_Anomaly_Detection.md) · [SimpleNet](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR23_SimpleNet_A_Simple_Network_for_Image_Anomaly_Detection_and_Localization.md)
- 선생 · 학생 증류: [Reverse Distillation](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR22_RD_Anomaly_Detection_via_Reverse_Distillation_from_One_Class_Embedding.md) · [EfficientAD](https://github.com/hyun-1027/paper_study/blob/main/notes/WACV24_EfficientAD_Accurate_Visual_Anomaly_Detection_at_Millisecond_Level_Latencies.md)
- 글-이미지 제로샷: [CLIP](https://github.com/hyun-1027/paper_study/blob/main/notes/ICML21_CLIP_Learning_Transferable_Visual_Models_From_Natural_Language_Supervision.md) · [WinCLIP](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR23_WinCLIP_Zero_Few_Shot_Anomaly_Classification_and_Segmentation.md) · [AnomalyCLIP](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR24_AnomalyCLIP_Object_Agnostic_Prompt_Learning_for_Zero_Shot_Anomaly_Detection.md)
- 시계열 예측 · 이상 탐지: [칼만 필터](https://github.com/hyun-1027/paper_study/blob/main/notes/JBE60_Kalman_A_New_Approach_to_Linear_Filtering_and_Prediction_Problems.md) · [Telemanom](https://github.com/hyun-1027/paper_study/blob/main/notes/KDD18_Telemanom_Detecting_Spacecraft_Anomalies_Using_LSTMs_and_Nonparametric_Dynamic_Thresholding.md) · [OmniAnomaly](https://github.com/hyun-1027/paper_study/blob/main/notes/KDD19_OmniAnomaly_Robust_Anomaly_Detection_for_Multivariate_Time_Series_through_Stochastic_Recurrent_Neural_Network.md) · [Anomaly Transformer](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR22_AnomalyTransformer_Time_Series_Anomaly_Detection_with_Association_Discrepancy.md) · [Wu · Keogh 벤치마크 비판](https://github.com/hyun-1027/paper_study/blob/main/notes/TKDE21_WuKeogh_Current_Time_Series_Anomaly_Detection_Benchmarks_are_Flawed_and_are_Creating_the_Illusion_of_Progress.md)
- 디스크 고장 예측: [Pinheiro](https://github.com/hyun-1027/paper_study/blob/main/notes/FAST07_Pinheiro_Failure_Trends_in_a_Large_Disk_Drive_Population.md) · [Botezatu](https://github.com/hyun-1027/paper_study/blob/main/notes/KDD16_Botezatu_Predicting_Disk_Replacement_towards_Reliable_Data_Centers.md) · [Xu](https://github.com/hyun-1027/paper_study/blob/main/notes/ATC18_Xu_Improving_Service_Availability_of_Cloud_Systems_by_Predicting_Disk_Error.md) · [Lu](https://github.com/hyun-1027/paper_study/blob/main/notes/FAST20_Lu_Making_Disk_Failure_Predictions_SMARTer.md) · [Lyu 평가 분할](https://github.com/hyun-1027/paper_study/blob/main/notes/TOSEM21_Lyu_An_Empirical_Study_of_the_Impact_of_Data_Splitting_Decisions_on_the_Performance_of_AIOps_Solutions.md)

</details>

**Deep Learning**
- 깊은 신경망이 학습되게 만든 장치: 역전파 → 사전학습 → AlexNet → VGG → 배치 정규화 → ResNet → 사전 활성 ResNet → Wide ResNet
- 순차 데이터에서 Transformer 까지: RNN → LSTM → GRU → seq2seq → Attention → Transformer → ViT · BERT
- 이미지 안에서 위치를 찾는 분할 · 검출: U-Net → Faster R-CNN → Mask R-CNN → YOLO

<details>
<summary>노트 보기</summary>

- 학습 장치: [역전파](https://github.com/hyun-1027/paper_study/blob/main/notes/Nature86_Backprop_Learning_representations_by_back_propagating_errors.md) · [사전학습](https://github.com/hyun-1027/paper_study/blob/main/notes/AISTATS10_Pretrain_Why_Does_Unsupervised_Pre_training_Help_Deep_Learning.md) · [DBN](https://github.com/hyun-1027/paper_study/blob/main/notes/NC06_DBN_A_Fast_Learning_Algorithm_for_Deep_Belief_Nets.md) · [AlexNet](https://github.com/hyun-1027/paper_study/blob/main/notes/NIPS12_AlexNet_ImageNet_Classification_with_Deep_Convolutional_Neural_Networks.md) · [VGG](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR15_VGG_Very_Deep_Convolutional_Networks_for_Large_Scale_Image_Recognition.md) · [배치 정규화](https://github.com/hyun-1027/paper_study/blob/main/notes/ICML15_BN_Batch_Normalization_Accelerating_Deep_Network_Training_by_Reducing_Internal_Covariate_Shift.md) · [ResNet](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR16_ResNet_Deep_Residual_Learning_for_Image_Recognition.md) · [사전 활성 ResNet](https://github.com/hyun-1027/paper_study/blob/main/notes/ECCV16_PreAct_Identity_Mappings_in_Deep_Residual_Networks.md) · [Wide ResNet](https://github.com/hyun-1027/paper_study/blob/main/notes/BMVC16_WRN_Wide_Residual_Networks.md)
- 순차 데이터: [RNN](https://github.com/hyun-1027/paper_study/blob/main/notes/CogSci90_Elman_Finding_Structure_in_Time.md) · [LSTM](https://github.com/hyun-1027/paper_study/blob/main/notes/NC97_LSTM_Long_Short_Term_Memory.md) · [GRU](https://github.com/hyun-1027/paper_study/blob/main/notes/EMNLP14_GRU_Learning_Phrase_Representations_using_RNN_Encoder_Decoder_for_Statistical_Machine_Translation.md) · [seq2seq](https://github.com/hyun-1027/paper_study/blob/main/notes/NIPS14_Seq2Seq_Sequence_to_Sequence_Learning_with_Neural_Networks.md) · [Attention](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR15_Attention_Neural_Machine_Translation_by_Jointly_Learning_to_Align_and_Translate.md) · [Transformer](https://github.com/hyun-1027/paper_study/blob/main/notes/NIPS17_Transformer_Attention_Is_All_You_Need.md) · [ViT](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR21_ViT_An_Image_is_Worth_16x16_Words_Transformers_for_Image_Recognition_at_Scale.md) · [BERT](https://github.com/hyun-1027/paper_study/blob/main/notes/NAACL19_BERT_Pre_training_of_Deep_Bidirectional_Transformers_for_Language_Understanding.md)
- 분할 · 검출: [U-Net](https://github.com/hyun-1027/paper_study/blob/main/notes/MICCAI15_UNet_Convolutional_Networks_for_Biomedical_Image_Segmentation.md) · [Faster R-CNN](https://github.com/hyun-1027/paper_study/blob/main/notes/NIPS15_FasterRCNN_Towards_Real_Time_Object_Detection_with_Region_Proposal_Networks.md) · [Mask R-CNN](https://github.com/hyun-1027/paper_study/blob/main/notes/ICCV17_MaskRCNN_Mask_R_CNN.md) · [YOLO](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR16_YOLO_You_Only_Look_Once_Unified_Real_Time_Object_Detection.md)

</details>

**Generative Models**
- 데이터 분포를 다루는 방식에 따라 이어지는 흐름: 오토인코더 → VAE → GAN → Wasserstein GAN → 확산 모델(DDPM) → DDIM → Score SDE → Latent Diffusion
- 생성 모델을 이상 탐지에 쓰는 방법(확산 모델로 정상 이미지를 재구성해 차이를 보는 방식 등)

<details>
<summary>노트 보기</summary>

- [오토인코더](https://github.com/hyun-1027/paper_study/blob/main/notes/Science06_AE_Reducing_the_Dimensionality_of_Data_with_Neural_Networks.md) · [VAE](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR14_VAE_Auto_Encoding_Variational_Bayes.md) · [GAN](https://github.com/hyun-1027/paper_study/blob/main/notes/NIPS14_GAN_Generative_Adversarial_Nets.md) · [Wasserstein GAN](https://github.com/hyun-1027/paper_study/blob/main/notes/ICML17_WGAN_Wasserstein_GAN.md) · [DDPM](https://github.com/hyun-1027/paper_study/blob/main/notes/NeurIPS20_DDPM_Denoising_Diffusion_Probabilistic_Models.md) · [DDIM](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR21_DDIM_Denoising_Diffusion_Implicit_Models.md) · [Score SDE](https://github.com/hyun-1027/paper_study/blob/main/notes/ICLR21_ScoreSDE_Score_Based_Generative_Modeling_through_Stochastic_Differential_Equations.md) · [Latent Diffusion](https://github.com/hyun-1027/paper_study/blob/main/notes/CVPR22_LDM_High_Resolution_Image_Synthesis_with_Latent_Diffusion_Models.md)

</details>

## Projects

| Project | Description | Stack |
|---|---|---|
| [Obsidian Task Organizer](https://github.com/hyun-1027/Obsidian-Task-Organizer)<br>[사이트 열기](https://organizer-eta-beryl.vercel.app) | 생각나는 대로 적은 메모를 Gemini 또는 Claude 로 정리해 Obsidian 데일리 노트로 저장하는 웹 앱. 사람별 계정, 설정과 API 키는 암호화해 서버에 저장, push 마다 시험을 도는 CI | JavaScript, Vercel 서버 함수, Upstash Redis, Gemini API, Claude API, GitHub Actions |
| [paper_study](https://github.com/hyun-1027/paper_study) | 퍼셉트론부터 ViT · BERT, Latent Diffusion, PatchCore, U-Net · YOLO, DRAEM · EfficientAD, CLIP · WinCLIP · AnomalyCLIP, 칼만 필터 · Telemanom · OmniAnomaly · Anomaly Transformer · Wu · Keogh, 디스크 고장 예측(Pinheiro · Botezatu · Xu · Lu · Lyu) 까지 논문 노트 54편과 직접 돌린 실험 4개. 노트마다 한계를 적고, 그 한계를 푼 논문을 다음에 읽는 순서로 정리 | Python, PyTorch, NumPy, Jupyter |
| [beyond-mvtec](https://github.com/hyun-1027/beyond-mvtec) | MVTec AD 에서 고른 이상 탐지 설정의 순위가 VisA · Real-IAD · MVTec AD 2 에서도 유지되는지 잰 프로젝트(PatchCore 는 원 저자 코드, PaDiM 과 PRO 지표는 직접 구현). MVTec AD 에서 원 논문 결과를 재현한 뒤 설정 10개를 시드 3개로 비교했고, 순위는 같은 방향이지만(Kendall 순위 상관 0.51\~0.78) MVTec AD 1위 설정이 VisA 에서는 5위였다 | Python, PyTorch, FAISS, Google Colab |
| [Fitness AI 운동 추천 앱](https://github.com/hyun-1027/graduate_project)<br>[데모 열기](https://fitness-ai-coach-seven.vercel.app) | 오늘 컨디션(피로도, 운동할 수 있는 시간)과 부상 · 장비로 운동 후보를 거른 뒤, 운동 기록(완료 여부, 체감 강도, 통증)을 보상으로 배우는 hybrid LinUCB 로 다음 운동을 고르는 앱. 가상 사용자 시뮬레이션에서 원래 쓰던 epsilon-greedy 가 이미 해 본 운동에 묶여 무작위보다 낮은 것을 찾아 바꿨다(세션당 기대 보상 0.964 → 1.034, 무작위 0.977). Claude 로 AI 코치와 운동 가이드, push 마다 시험을 도는 CI | Python, FastAPI, PostgreSQL(Neon), React Native(Expo), Claude API, Vercel, GitHub Actions |
| 찾아핑: 공공 웹사이트 불법광고 탐지<br>(AI+X 팀 프로젝트, 비공개) | 공공기관 웹사이트에 몰래 끼워 넣은 불법광고(도박, 불법 대출, 의약품 등)를 찾는 도구. 1차(공모전)는 사이트 주소 하나를 넣으면 Edge 로 하위 페이지를 돌며 숨기거나 글자를 바꿔 쓴 광고(화면 밖에 둔 글, 투명 글자, 자모를 쪼갠 글 등)를 숨김 기법 규칙과 글 판정 모델로 찾고, 애매한 것만 Claude 에 다시 묻는 Windows 실행 파일. 2차(수업 프로젝트)는 이미지 속 광고로 넓혀, 실제 웹사이트 471곳의 이미지 10,001장으로 OCR 글 모델, CLIP 그림 특징과 글을 합친 분류기, 점수가 애매한 이미지만 Claude 비전에 다시 묻는 단계를 비교했다. 모델을 동결한 뒤 평가셋을 한 번만 채점해 F1 이 OCR 글만 본 기준 모델 0.748, 그림과 글을 합친 분류기 0.875, Claude 재확인까지 0.940 이었고, 분류기가 이미지 여백 같은 지름길을 보는지 Grad-CAM 으로 점검했다. 두 단계를 한 화면에 묶은 웹 시연 콘솔도 만들었다. 내가 맡은 것은 OCR 글 모델과 Claude 재확인 단계 | Python, Playwright, scikit-learn, PaddleOCR, CLIP, KLUE-RoBERTa, Claude API, PyInstaller, AWS EC2 |
| 모꼬지: 공모전 · 해커톤 팀원 모집 서비스<br>(SUMTECH 2026 해커톤 팀 프로젝트, 비공개) | 팀장이 지원자를 같은 항목으로 받아 비교하고, 1:1 채팅으로 확인한 뒤 선발해 팀을 꾸리는 웹 서비스. 내가 맡은 것은 API 15개, 추천 알림 규칙, 사용 흐름 시나리오 8개를 브라우저로 끝까지 도는 E2E 시험(Playwright) | TypeScript, Node.js, Express, Prisma, PostgreSQL, Playwright |
| PatchCore 메모리 뱅크 검색 연구<br>(비공개) | 이상 탐지 모델 PatchCore 의 메모리 뱅크를 파티션으로 나누어, 정해진 GPU 메모리 안에서 최근접 이웃 검색 시간을 줄이는 방법 연구 | Python, PyTorch, FAISS, Google Colab |

## Tech Stack

| Category | Stack |
|---|---|
| Languages | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| ML / DL | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) |
| Frontend & Mobile | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) |
| Databases | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Upstash Redis](https://img.shields.io/badge/Upstash%20Redis-047857?style=flat-square&logo=upstash&logoColor=white) |
| Notebooks & GPU | ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) ![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white) |
| Deployment | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![PyInstaller](https://img.shields.io/badge/PyInstaller-1F4E79?style=flat-square) |
| AI Coding Tools | ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-000000?style=flat-square) ![Antigravity](https://img.shields.io/badge/Antigravity-4285F4?style=flat-square) |
| Dev Tools | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |

---

Contact: one08988@tukorea.ac.kr
