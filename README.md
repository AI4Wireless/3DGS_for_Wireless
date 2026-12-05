# 3DGS for Wireless Communications

**A collection of paper on 3DGS for wireless communications, extended from the overview paper by [Jinya Zhang, Jiajia Guo, Chao-Kai Wen, and Shi Jin.](https://arxiv.org/abs/2611.01122)**

For a Chinese overview of 3DGS for wireless communications, please refer to this [WeChat article](https://mp.weixin.qq.com/s/a99S-MPAHggg0IkoaP8vkw).

Wireless channels exhibit complex spatial variations determined by the surrounding environment. By representing the environment with explicit Gaussian primitives carrying geometric and radio attributes, 3DGS provides a promising approach to reconstructing, predicting, and updating spatial wireless channels.

Contributors：[Jiajia Guo](https://ece.hkust.edu.hk/eejiajiaguo), [Jinya Zhang](https://ieeexplore.ieee.org/author/37540266300), [Yumeng Zhang](https://scholar.google.com/citations?user=ueArr5YAAAAJ), Chunyu Ling, and [Yiming Cui](https://scholar.google.com/citations?hl=zh-CN&user=ZaKiYC8AAAAJ).
If there are any omissions in the collection of the papers, please feel free to contact [Jinya Zhang](mailto:zhangjinya@seu.edu.cn).

## Table of Contents
- [Overview](#overview)
- [Research Papers](#research-papers)


## Overview
- **[3DGS for Wireless Environment Representation](https://arxiv.org/abs/2611.01122)** (Oct. 2026): An overview of 3DGS as a new paradigm for wireless environment representation  
  Paper Title: 3D Gaussian Splatting: A New Paradigm for Wireless Environment Representation  
  Paper Authors: Jinya Zhang, Jiajia Guo, Chao-Kai Wen, Shi Jin

## Research Papers
- **[PINN-GS](https://arxiv.org/abs/2611.40706)** (Nov. 2026): PINN-GS integrates physics into the rendering pipeline rather than appending it afterward.  
  Paper Title: Short Paper: Rendering the Field, Obeying the Physics: Scene-Aware 3D Gaussian Splatting for Wireless Radiation Fields  
  Paper Authors: Jingzhou Shen, Xuyu Wang

- **[WRGS](https://arxiv.org/abs/2611.38587)** (Nov. 2026): WRGS integrates a wave-aware electromagnetic scattering model with two-bounce Gaussian ray tracing for RF relighting.  
  Paper Title: Beyond Optical Models: Wave-Aware Gaussian Splatting with Two-Bounce Transport for RF Relighting  
  Paper Authors: Hailiang Lu, Hongyu Mu, Wei Xu, Jie Liu, Yao Yao, Xun Cao, Jianhua Zhang

- **[MIMO-GS](https://arxiv.org/abs/2610.36880)** (Oct. 2026): MIMO-GS renders MIMO beam pair power maps via dual-sided projection and beam pair splatting for efficient multiuser beam management  
  Paper Title: Spatial MIMO Channel Rendering: A 3D Gaussian Splatting Approach  
  Paper Authors: Juntaek Han, Geonha Kim, Chaozheng Wen, Ahmed Alkhateeb, Jun Zhang, Jeonghun Park
  
- **[XBandGS](https://dl.acm.org/doi/abs/10.1145/3795866.3844449)** (Oct. 2026): A unified cross-band RF radiance field modeling framework built on 3DGS  
  Paper Title: Cross-Band RF Radiance Field Modeling via 3D Gaussian Splatting and Propagation Mixture-of-Experts  
  Paper Authors: Zechen Li, Hao Pan, Yu Lu, Yiheng Bian, Yongjian Fu, Yezhou Wang, Lanqing Yang, Guangtao Xue
  
- **[MAD-RM](https://ieeexplore.ieee.org/abstract/document/11712000)** (Oct. 2026): MAD-RM constructs a dynamic radio map by learning the time-varying WRF from the transmitter-receiver geometry and the spatio-temporal context  
  Paper Title: Multipath-Aware 3D Dynamic Radio Map Construction via Gaussian Splatting  
  Paper Authors: Huishan Zhang, Kequan Zhou, Shengli Liu, Yunlong Cai, Guanding Yu

- **[WRF-RAIN](https://dl.acm.org/doi/10.1145/3832013)** (Sept. 2026): A generic and effective framework capable of reconstructing robust wireless radiation fields from imperfect, low-quality input data  
  Paper Title: Wireless Radiation Field Reconstruction with Random Initialized 3D Gaussians  
  Paper Authors: Zezhou Yao, Chunhui Duan, Ruoxing Wang, Fan Li
  
- **[RadioSight](https://arxiv.org/abs/2608.29504)** (Aug. 2026): A real-time multi-modal radio field system for predictive mmWave optimization and proactive Multi-User MIMO beamforming, validated on a real-world 28 GHz testbed  
  Paper Title: RadioSight: Predictive mmWave XR Network Optimization from Dynamic Neural Radio Fields  
  Paper Authors: Lihao Zhang, Paul Kudyba, Zhenlin An, Haijian Sun

- **[GSBF](https://arxiv.org/abs/2608.05896)** (Aug. 2026): Learn a persistent electromagnetic scene representation with 3DGS and directly synthesize beamformers from AP-UE geometry without requiring online instantaneous CSI  
  Paper Title: GSBF: Gaussian Splatting for Environment-Aware Beamforming  
  Paper Authors: Yijie Bian, Wei Guo, Zixin Wang, Shenghui Song, Jun Zhang, Khaled B. Letaief

- **[CORF-GS](https://arxiv.org/abs/2607.25569)** (Jul. 2026): Real-time coupled optical-RF radiance-field reconstruction  
  Paper Title: CORF-GS: Real-Time Wireless Radiance Field Reconstruction via Coupled Optical-RF Gaussian Splatting  
  Paper Authors: Jinya Zhang, Jiajia Guo, Chao-Kai Wen, Shi Jin

- **[GS-CG](https://arxiv.org/abs/2607.21099)** (Jul. 2026): Dynamic channel-gain maps with incremental Gaussian updates  
  Paper Title: Construction and Dynamic Update of Channel Gain Maps via 3D Gaussian Splatting  
  Paper Authors: Yilong Chen, Yuan Guo, Juncong Zhou, Jie Xu, Rui Zhang

- **[HybridSim](https://arxiv.org/abs/2607.15806)** (Jul. 2026): Synthesize mmWave radar signals for dynamic human sensing by decoupling propagation into direct and indirect paths, modeled by inverse rendering and 3DGS, respectively  
  Paper Title: HybridSim: A Physics–Learning Hybrid Digital Twin for mmWave Human Sensing  
  Paper Authors: Weitao Xiong, Tianyu Liu, Peng Li, Kok Chung Chua, Toa Chean Khim, Pu Wang, Hongfei Xue

- **[BeamMix](https://dl.acm.org/doi/10.1145/3745756.3809247)** (Jun. 2026): Element-space channel modeling with Gaussian mixture-of-experts  
  Paper Title: BeamMix: 3D Gaussian Mixture-of-Experts for Element-Space Wireless Channel Modeling  
  Paper Authors: William Bjorndahl, Joseph Camp

- **[TeRFS](https://arxiv.org/abs/2605.02359)** (May 2026): Explicitly model multipath evolution via temporal envelopes of Gaussian directional lobes  
  Paper Title: TeRFS: Temporal-Evolving Radio Field Synthesis  
  Paper Author: Pengyang Zhang, Wenlihan Lu, Shijian Gao
  
- **[PC-TGS](https://ieeexplore.ieee.org/document/11540378)** (May 2026): LiDAR-assisted APS extrapolation at unmeasured outdoor grids  
  Paper Title: Point-Cloud-Assistant Localized Statistical Channel Prediction by Tangent Gaussian Splatting  
  Paper Authors: Ye Xue, Yiheng Wang, Xinhua Shao, Qi Yan, Shutao Zhang, Tsung-Hui Chang

- **[RxGS](https://arxiv.org/abs/2605.24290)** (May 2026): Receiver-generalizable RF synthesis within a single unified model  
  Paper Title: RxGS: Receiver-Generalizable 3D Gaussian Splatting for Radio-Frequency Data Synthesis  
  Paper Authors: Kang Yang, Mani Srivastava

- **[OctCGS](https://arxiv.org/abs/2605.22961)** (May 2026): Explicit multi-order propagation modeling for channel knowledge maps  
  Paper Title: OctCGS: Octree-Contextual Gaussian Splatting with Explicit Multi-Order Propagation Modeling for Channel Knowledge Map Construction  
  Paper Authors: Jinghan Zhang, Xitao Gong, Qi Wang, Richard A. Stirling-Gallacher, Giuseppe Caire

- **[GAI-GS](https://arxiv.org/abs/2605.19065)** (May 2026): Geometric-algebra attention for ray-object electromagnetic interactions  
  Paper Title: A Geometric Algebra-Informed 3D Gaussian Splatting Framework for Wireless Scene Representation  
  Paper Authors: Jingzhou Shen, Tianya Zhao, Xuyu Wang

- **[GeoGS-CE](https://arxiv.org/abs/2605.16094)** (May 2026): Delay-beam geometric priors for high-mobility channel estimation  
  Paper Title: GeoGS-CE: Learning Delay–Beam Channel Priors with 3D Gaussians for High-Mobility Scenarios  
  Paper Authors: Yumeng Zhang, Jiajia Guo, Chaozheng Wen, Chenghong Bian, Jun Zhang

- **[Eff-WRFGS](https://arxiv.org/abs/2605.15324)** (May 2026): Learnable-mask-guided Gaussian pruning for accelerated WRF rendering  
  Paper Title: Eff-WRFGS: Efficient Wireless Radiance Field Using 3D Gaussian Splatting  
  Paper Authors: Chenghong Bian, Meng Hua, Deniz Gunduz

- **[XFreq-GS](https://arxiv.org/abs/2605.11432)** (May 2026): Cross-frequency WRF reconstruction with frequency-adaptive attributes  
  Paper Title: XFreq-GS: Cross-Frequency Wireless Radiation Field Reconstruction with 3D Gaussian Splatting  
  Paper Authors: Sheng Wang, Hengtao He, Chaozheng Wen, Jingwen Tong, Xinyu Li, Xiao Li, Jun Zhang, Shi Jin

- **[PropSplat](https://arxiv.org/abs/2605.08035)** (May 2026): Map-free RF field reconstruction from sparse measurements  
  Paper Title: PropSplat: Map-Free RF Field Reconstruction via 3D Gaussian Propagation Splatting  
  Paper Authors: William Bjorndahl, Maninder Pal Singh, Farhad Nouri, Joseph Camp

- **[Gaussian DRT](https://arxiv.org/abs/2605.07781)** (May 2026): Unified differentiable radio simulation and visual view synthesis  
  Paper Title: Differentiable Ray Tracing with Gaussians for Unified Radio Propagation Simulation and View Synthesis  
  Paper Authors: Niklas Vaara, Lam Huynh, Pekka Sangi, Miguel Bordallo López, Janne Heikkilä

- **[Outdoor-Urban 3DGS](https://ieeexplore.ieee.org/document/11586740)** (May 2026): 3DGS-based channel modeling for outdoor urban scenarios  
  Paper Title: Channel Modeling Based on 3D Gaussian Splatting for Outdoor Urban Scenarios  
  Paper Authors: Zhuangfei Gui, Tianyun Feng, Wenfei Yang, Jingyuan Zhang, Zihao Zhou, Ziming Yu, Jian Li

- **[BiSplat-WRF](https://arxiv.org/abs/2604.25945)** (Apr. 2026): Planar splatting with global electromagnetic coupling  
  Paper Title: Planar Gaussian Splatting with Bilinear Spatial Transformer for Wireless Radiance Field Reconstruction  
  Paper Authors: Jinghan Zhang, Xitao Gong, Qi Wang, Richard A. Stirling-Gallacher, Giuseppe Caire

- **[RFIR](https://arxiv.org/abs/2604.07086)** (Apr. 2026): Physically grounded RF inverse rendering framework  
  Paper Title: Radio-Frequency Inverse Rendering for Wireless Environment Modeling  
  Paper Authors: Fuhai Wang, Zihan Jin, Lehang Wang, Xuehui Dong, Tiebin Mi, Robert Caiming Qiu, Zenan Ling

- **[RRF](https://arxiv.org/abs/2603.11588)** (Mar. 2026): Unified Spatial-CSI representation and digital radio twins  
  Paper Title: Radio Radiance Field: The New Frontier of Spatial Wireless Channel Representation  
  Paper Authors: Haijian Sun, Feng Ye

- **[URF-GS](https://arxiv.org/abs/2601.19216)** (Jan. 2026): Unified optical-RF inverse rendering  
  Paper Title: Bridging Visual and Wireless Sensing: A Unified Radiation Field for 3D Radio Map Construction  
  Paper Authors: Chaozheng Wen, Jingwen Tong, Zehong Lin, Chenghong Bian, Jun Zhang

- **[GSpaRC](https://arxiv.org/abs/2511.22793)** (Nov. 2025): Low-millisecond RF channel reconstruction  
  Paper Title: GSpaRC: Gaussian Splatting for Real-time Reconstruction of RF Channels  
  Paper Authors: Bhavya Sai Nukapotula, Rishabh Tripathi, Seth Pregler, Dileep Kalathil, Srinivas Shakkottai, Theodore S. Rappaport

- **[One-Walk RF Reconstruction](https://arxiv.org/abs/2511.16966)** (Nov. 2025): Single-walk reconstruction of occluded static RF scenes  
  Paper Title: One Walk is All You Need: Data-Efficient 3D RF Scene Reconstruction with Human Movements  
  Paper Authors: Yiheng Bian, Zechen Li, Lanqing Yang, Hao Pan, Yezhou Wang, Longyuan Ge, Jeffery Wu, Ruiheng Liu, Yongjian Fu, Yichao Chen, Guangtao Xue

- **[3D-GRF RIS-FAS](https://arxiv.org/abs/2511.01373)** (Nov. 2025): Real-time joint RIS phase and FAS position optimization  
  Paper Title: 3D Gaussian Radiation Field Modeling for Integrated RIS-FAS Systems: Analysis and Optimization  
  Paper Authors: Kaining Wang, Bo Yang, Yusheng Lei, Zhiwen Yu, Xuelin Cao, Liang Wang, Bin Guo, George C. Alexandropoulos, Mérouane Debbah, Zhu Han

- **[BiWGS](https://arxiv.org/abs/2510.26166)** (Oct. 2025): Six-dimensional channel maps for dynamic transmitter-receiver positions  
  Paper Title: 6D Channel Knowledge Map Construction via Bidirectional Wireless Gaussian Splatting  
  Paper Authors: Juncong Zhou, Chao Hu, Guanlin Wu, Zixiang Ren, Han Hu, Juyong Zhang, Rui Zhang, Jie Xu

- **[6G Twin](https://arxiv.org/abs/2509.18735)** (Sept. 2025): AI-native RAN design that jointly covers channel acquisition (GRF), continual channel prediction, and energy-optimal nonlinear scheduling  
  Paper Title: 6G Twin: Hybrid Gaussian Radio Fields for Channel Estimation and Non-Linear Precoder Design for Radio Access Networks  
  Paper Authors: Muhammad Ahmed Mohsin, Muhammad Umer, Ahsan Bilal, Muhammad Ali Jamshed, Dean F. Hougen, John M. Cioffi

- **[RF-PGS](http://arxiv.org/abs/2508.16849)** (Aug. 2025): Sparse-supervision planar-Gaussian Spatial-CSI representation  
  Paper Title: RF-PGS: Fully-structured Spatial Wireless Channel Representation with Planar Gaussian Splatting  
  Paper Authors: Lihao Zhang, Zongtan Li, Haijian Sun

- **[nGRF](https://arxiv.org/abs/2508.11668)** (Aug. 2025): Complex-valued Gaussian fields for physics-informed channel estimation  
  Paper Title: Neural Gaussian Radio Fields for Channel Estimation  
  Paper Authors: Muhammad Umer, Muhammad Ahmed Mohsin, Ahsan Bilal, John M. Cioffi

- **[Photon Splatting](https://arxiv.org/abs/2507.04595)** (Jul. 2025): Physics-guided virtual-photon splatting for real-time CIR prediction  
  Paper Title: Photon Splatting: A Physics-Guided Neural Surrogate for Real-Time Wireless Channel Prediction  
  Paper Authors: Ge Cao, Gabriele Gradoni, Zhen Peng

- **[SwiftWRF](https://arxiv.org/abs/2506.12787)** (Jun. 2025): Deformable 2D splatting for efficient WRF rendering  
  Paper Title: Rasterizing Wireless Radiance Field via Deformable 2D Gaussian Splatting  
  Paper Authors: Mufan Liu, Cixiao Zhang, Qi Yang, Yujie Cao, Yiling Xu, Yin Xu, Shu Sun, Mingzeng Dai, Yunfeng Guan

- **[Wideband 3DGS](https://arxiv.org/abs/2505.20714)** (May 2025): Wideband RF radiance fields at unseen frequencies  
  Paper Title: Wideband RF Radiance Field Modeling Using Frequency-embedded 3D Gaussian Splatting  
  Paper Authors: Zechen Li, Lanqing Yang, Yiheng Bian, Hao Pan, Yongjian Fu, Yezhou Wang, Yi-Chao Chen, Guangtao Xue, Ju Ren

- **[RF-3DGS+](https://arxiv.org/abs/2505.06277)** (May 2025): Sparse-measurement terahertz Spatial-CSI reconstruction  
  Paper Title: Terahertz Spatial Wireless Channel Modeling with Radio Radiance Field  
  Paper Authors: John Song, Lihao Zhang, Feng Ye, Haijian Sun

- **[GS3D](https://ieeexplore.ieee.org/document/10966455)** (Apr. 2025): Stable-diffusion signal recovery with 3DGS  
  Paper Title: GS3D: Signal Recovery in 3-D Wireless Networks With Gaussian Splatting-Synergized Stable Diffusion  
  Paper Authors: Abuzar B. M. Adam, Eva Lagunas, Mostafa Samy, Symeon Chatzinotas

- **[WRF-GS+](https://arxiv.org/abs/2412.04832v3)** (Mar. 2025): Deformable Gaussians for fine-grained WRF modeling  
  Paper Title: Neural Representation for Wireless Radiation Field Reconstruction: A 3D Gaussian Splatting Approach  
  Paper Authors: Chaozheng Wen, Jingwen Tong, Yingdong Hu, Zehong Lin, Jun Zhang

- **[RadSplatter](https://arxiv.org/abs/2502.12686)** (Feb. 2025): Sparse-measurement radiomap extrapolation  
  Paper Title: RadSplatter: Extending 3D Gaussian Splatting to Radio Frequencies for Wireless Radiomap Extrapolation  
  Paper Authors: Yiheng Wang, Ye Xue, Shutao Zhang, Tsung-Hui Chang

- **[GSRF](https://arxiv.org/abs/2502.01826)** (Feb. 2025): Complex-valued 3DGS for RF synthesis  
  Paper Title: Scalable 3D Gaussian Splatting-Based RF Signal Spatial Propagation Modeling  
  Paper Authors: Kang Yang, Gaofeng Dong, Sijie Ji, Wan Du, Mani Srivastava

- **[WRF-GS](https://arxiv.org/abs/2412.04832v1)** (Dec. 2024): WRF reconstruction and spatial-spectrum synthesis  
  Paper Title: WRF-GS: Wireless Radiation Field Reconstruction with 3D Gaussian Splatting  
  Paper Authors: Chaozheng Wen, Jingwen Tong, Yingdong Hu, Zehong Lin, Jun Zhang

- **[RF-3DGS](https://arxiv.org/abs/2411.19420)** (Nov. 2024): Two-stage RRF reconstruction and spatial-CSI synthesis  
  Paper Title: RF-3DGS: Wireless Channel Modeling with Radio Radiance Field and 3D Gaussian Splatting  
  Paper Authors: Lihao Zhang, Haijian Sun, Samuel Berweger, Camillo Gentile, Rose Qingyang Hu
