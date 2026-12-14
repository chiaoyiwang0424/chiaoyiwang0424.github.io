---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
I am a Postdoctoral Scholar in the Department of Bioengineering at the University of Washington (UW), working with Prof. [Patrick M. Boyle](https://cardsslab.org/people/patrick-m-boyle/) in the [Cardiac Systems Simulation (CardSS) Lab](https://cardsslab.org/). My current research focuses on developing AI-driven approaches for early cardiomyopathy risk prediction among childhood cancer survivors by identifying subtle changes in cardiac structure and function from longitudinal echocardiographic videos before clinical diagnosis.

I earned my Ph.D. in Bioengineering from the [University of Maryland College Park](https://bioe.umd.edu/), where I worked with Prof. [Yang Tao](https://bioe.umd.edu/clark/faculty/222/Yang-Tao) in the [Bio-imaging and Machine Vision Lab](https://taolab.umd.edu/). I received my M.S. degrees from the Graduate Institue of Biomedical Electronics and Bioinformatics at National Taiwan University, where I was advised by Prof. [Kung-Bin Sung](https://www.ee.ntu.edu.tw/bio1.php?teacher_id=945010) in [Biomedical Optical Spectroscopy and Imaging lab](https://homepage.ntu.edu.tw/~kbsung/). I earned my B.S. degree in Electrical Engineering from National Taiwan University.


Research Overview
======
My research focuses on <strong>multimodal AI</strong>, <strong>computer vision</strong>, <strong>machine learning</strong>, and <strong>human-centered sensing</strong>. I am particularly interested in developing robust and generalizable machine learning frameworks that integrate diverse data modalities, including imaging, video, wearable sensor signals, and multivariate time-series data, to better understand complex human, biological, and real-world systems. My overarching goal is to transform heterogeneous sensing data into meaningful insights that enable quantitative assessment, predictive modeling, and intelligent decision-making, with a particular emphasis on healthcare and biomedical applications.

My work spans biomedical imaging, egocentric sensing, multimodal data fusion, generative AI, and autonomous systems, with an emphasis on building robust benchmark datasets, simulation platforms, and deployable AI pipelines. My technical expertise includes image registration, segmentation, detection and tracking, pose estimation, multimodal representation learning, foundation models (e.g., DINO), generative modeling (e.g., GANs), LLM-based frameworks, and deep learning for 2D/3D imaging and temporal data. Representative projects include:


<div style="font-size: 0.9em; margin-top: 0; margin-bottom: 20px;">
<strong>&bull; Multimodal AI & Human-Centered Sensing:</strong> <a href="#egofall">EgoFall</a> (ICASSP 2024; TNSRE 2025), <a href="#autocompose">AutoComPose</a> (ICCV 2025)<br>
<strong>&bull; Biomedical Imaging & Computational Sensing:</strong> <a href="#emtrack">EMTrack</a> (submitted), <a href="#memo">MEMO</a> (BOEx 2024), <a href="#hsi">Hyperspectral Imaging</a> (EMBC 2021), <a href="#microscopy">Microscopy</a> (BOEx 2020), <a href="#spectroscopy">Diffuse Reflectance/Near-infrared Spectroscopy</a> (Photonics 2019; BOEx 2018; Frontiers in Optics / Laser Science 2018; SPIE 2018)<br>
<strong>&bull; Autonomous Systmes :</strong> <a href="#shell">ShellCollect</a> (IEEE Access2024)<br>



</div>




Publications
======
<div id="emtrack" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/emtrack.png" alt="EMTrack" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Automated Erythrocyte Detection and Tracking for Retinal Blood Flow Quantification in Erythrocyte-Mediated Angiography
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Havish S Gadde, Yi-Ting Shen, Saige M. Oechsli, Osamah Saeedi, Yang Tao
      <a href="https://arxiv.org/abs/2606.01006">[arXiv]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We introduce EMTrack, an automated framework for detecting and tracking individual erythrocytes in erythrocyte-mediated angiography videos to quantify capillary-level retinal blood flow. By combining temporal moving-cell detection with topology-aware tracking, EMTrack outperforms baseline methods on the new RBF-EMA dataset and shows promise for scalable retinal blood-flow measurement.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/emtrack.png" alt="EMTrack Enlarged" class="enlarged-image">
  </div>
</div>

<div id="autocompose" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/autocompose.jpg" alt="AutoComPose" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      AutoComPose: Automatic Generation of Pose Transition Descriptions for Composed Pose Retrieval Using Multimodal LLMs
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      Yi-Ting Shen*, Sungmin Eum*, Doheon Lee, Rohit Shete, <strong>Chiao-Yi Wang</strong>, Heesung Kwon, and Shuvra S. Bhattacharyya (* equal contribution)
      <br>
      <em>ICCV 2025</em>
      <br>
      <a href="https://arxiv.org/abs/2503.22884">[arXiv]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We introduce AutoComPose, the first framework to automatically generate pose transition annotations using multimodal large language models, significantly improving composed pose retrieval performance while reducing reliance on costly human labeling.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/autocompose.jpg" alt="AutoComPose Enlarged" class="enlarged-image">
  </div>
</div>


<div id="egofall" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/TNSREfig.jpg" alt="Memo" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      EgoFall: Real-time Privacy-Preserving Fall Risk Assessment with a Single On-Body Tracking Camera
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Faranguisse Kakhi Sadrieh, Yi-Ting Shen, Giovanni Oppizzi, Li-Qun Zhang, Yang Tao
      <br>
      <em>ICASSP 2024</em>
      <em>IEEE Transactions on Neural Systems and Rehabilitation Engineering 2025</em>
      <br>
      <a href="https://ieeexplore.ieee.org/abstract/document/10447770">[Conference Paper]</a><a href="https://ieeexplore.ieee.org/document/11027155">[Journal Extension]</a><a href="https://github.com/chiaoyiwang0424/EgoFall-IEEETNSRE2025">[Code]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      This paper presents EgoFall, a real-time, privacy-preserving fall risk assessment system using a chest-mounted tracking camera and a lightweight CNN-Transformer model to identify direction-specific instability walking patterns.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/TNSREfig.jpg" alt="Memo Enlarged" class="enlarged-image">
  </div>
</div>

<div id="memo" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/memo_fig.jpg" alt="Memo" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      MEMO: dataset and methods for robust multimodal retinal image registration with large or small vessel density differences
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Faranguisse Kakhi Sadrieh, Yi-Ting Shen, Shih-En Chen, Sarah Kim, Victoria Chen, Achyut Raghavendra, Dongyi Wang, Osamah Saeedi, and Yang Tao
      <br>
      <em>Biomedical Optics Express 2024</em>
      <br>
      <a href="https://doi.org/10.1364/BOE.516481">[Paper]</a><a href="https://chiaoyiwang0424.github.io/MEMO/">[Dataset]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We propose VDD-Reg, a segmentation-based deep-learning framework for multimodal retinal image registration that can robustly register two imaging modalities despite vessel density differences.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/memo_fig.jpg" alt="Memo Enlarged" class="enlarged-image">
  </div>
</div>

<div id="shell" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/shellcollect.jpg" alt="Memo" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      ShellCollect: A Framework for Smart Precision Shellfish Harvesting Using Data Collection Path Planning
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, ADP Guru Nandhan, Yi-Ting Shen, Wei-Yu Chen, Sandip Sharan Senthil Kumar, Alexander Long, Alan Williams, Gudjon Magnusson, Allen Pattillo, Don Webster, Matthew Gray, Miao Yu, Yang Tao
      <br>
      <em>IEEE Access 2024</em>
      <br>
      <a href="https://ieeexplore.ieee.org/abstract/document/10766580">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We introduce ShellCollect, the first smart precision shellfish harvesting framework that plans efficient dredging paths based on underwater oyster distributions using a novel VNS-based algorithm.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/shellcollect.jpg" alt="Memo Enlarged" class="enlarged-image">
  </div>
</div>

<div id="hsi" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/EMBCfig.png" alt="EMBC" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Prediction of Aqueous Glucose Concentration Using Hyperspectral Imaging
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Anjana Hevaganinge, Dongyi Wang, Mohamed Ali, Maurizio Cattaneo, Yang Tao
      <br>
      <em>IEEE EMBC 2021</em>
      <br>
      <a href="https://ieeexplore.ieee.org/abstract/document/9630670">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We demonstrate a non-invasive method for predicting aqueous glucose concentration using near-infrared hyperspectral imaging (HSI) combined with Partial Least Squares Regression (PLSR), achieving accurate results across a wide concentration range.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/EMBCfig.png" alt="EMBC Enlarged" class="enlarged-image">
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/tcell.jpg" alt="tcell" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Evaluation of cytotoxic T lymphocyte-mediated anticancer response against tumor interstitium-simulating physical barriers
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      Shu-Ching Chen, Po-Cheng Wu, <strong>Chiao-Yi Wang</strong>, Po-Ling Kuo
      <br>
      <em>Scientific Reports 2020</em>
      <br>
      <a href="https://www.nature.com/articles/s41598-020-70694-8">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      Using a microfluidic platform that mimics tumor physical barriers, we show that while antigen-specific CTLs retain cytotoxic efficacy, increased interstitial fluid pressure hinders their infiltration, underscoring the need to consider tumor microenvironments in immunotherapy design.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/tcell.jpg" alt="tcell Enlarged" class="enlarged-image">
  </div>
</div>

<div id="microscopy" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/THG_BOE2020.jpg" alt="thg" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Slide-free clinical imaging of melanin with absolute quantities using label-free third-harmonic-generation enhancement-ratio microscopy
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      Chi-Kuang Sun, Pei-Jhe Wu, Sheng-Tse Chen, Yu-Hsiang Su, Ming-Liang Wei, <strong>Chiao-Yi Wang</strong>, Hao-Cheng Gao, Kung-Bing Sung, Yi-Hua Liao
      <br>
      <em>Biomedical Optics Express 2020</em>
      <br>
      <a href="https://doi.org/10.1364/BOE.391451">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We present a label-free third-harmonic-generation (THG) enhancement-ratio microscopy technique that enables in vivo 3D imaging of melanin distribution in human skin with microscopic detail and absolute mass density, offering a powerful tool for noninvasive diagnosis and long-term treatment assessment of melanin-related disorders.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/THG_BOE2020.jpg" alt="thg Enlarged" class="enlarged-image">
  </div>
</div>

<div id="spectroscopy" style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/photonics2019.png" alt="photonics2019" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Validation of an Inverse Fitting Method of Diffuse Reflectance Spectroscopy to Quantify Multi-Layered Skin Optical Properties
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Tzu-Chia Kao, Yin-Fu Chen, Wen-Wei Su, Hsin-Jou Shen, Kung-Bin Sung
      <br>
      <em>Photonics MDPI 2019</em>
      <br>
      <a href="https://www.mdpi.com/2304-6732/6/2/61">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We propose a fast and accurate inverse fitting method using neural networks to quantify key skin optical properties and chromophore concentrations without requiring prior knowledge of epidermis thickness, enabling practical and cost-effective in vivo skin analysis.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/photonics2019.png" alt="photonics2019 Enlarged" class="enlarged-image">
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/BOE2018.jpg" alt="BOE2018" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Modelling spatially-resolved diffuse reflectance spectra of a multi-layered skin model by artificial neural networks trained with Monte Carlo simulations
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      Sheng-Yang Tsui, <strong>Chiao-Yi Wang</strong>, Tsan-Hsueh Huang, Kung-Bin Sung
      <br>
      <em>Biomedical Optics Express 2018</em>
      <br>
      <a href="https://doi.org/10.1364/BOE.9.001531">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We propose a neural network-based modeling method to efficiently and accurately extract chromophore concentrations and oxygen saturation from spatially-resolved diffuse reflectance spectra of multilayered skin, outperforming GPU-accelerated Monte Carlo simulations in both speed and fitting accuracy.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/BOE2018.jpg" alt="BOE2018 Enlarged" class="enlarged-image">
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/OSA2018.jpg" alt="OSA2018" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Improved Inverse Two- Layered Monte Carlo Fitting of In-vivo Skin Diffuse Reflectance Spectra
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Ting-Xuan Lin, Kung-Bin Sung
      <br>
      <em>Frontiers in Optics / Laser Science 2018</em>
      <br>
      <a href="https://doi.org/10.1364/FIO.2018.JW3A.121">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We present an improved inverse Monte Carlo fitting method for reliably extracting optical coefficients of the epidermis and shallow dermis from in-vivo skin reflectance spectra, achieving fitting errors below 13%.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/OSA2018.jpg" alt="OSA2018 Enlarged" class="enlarged-image">
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/SPIE2018_skin_final.jpg" alt="SPIE2018skin" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      Developing visible and near-infrared reflectance spectroscopy to detect changes of the dermal collagen concentration
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Andy Ying Chi Liao, Kung Bin Sung
      <br>
      <em>SPIE 2018</em>
      <br>
      <a href="https://doi.org/10.1117/12.2289637">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We developed a cost-effective, hand-held system using Monte Carlo simulations and diffuse reflectance spectroscopy to detect in vivo changes in dermal collagen concentration, accounting for the influence of underlying fat and muscle layers to improve measurement accuracy.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/SPIE2018_skin_final.jpg" alt="SPIE2018skin Enlarged" class="enlarged-image">
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 20px; position: relative;">
  <img src="/images/SPIE2018_muscle_final.jpg" alt="SPIE2018muscle" style="width: 150px; height: auto; margin-right: 20px; border-radius: 4px;" class="original-image">
  <div>
    <h3 style="margin: 0; font-size: 0.8em;">
      In vivo measurements of optical properties of human muscles with visible and near infrared reflectance spectroscopy
    </h3>
    <p style="margin: 5px 0; font-size: 0.8em;">
      <strong>Chiao-Yi Wang</strong>, Ting Wen Yu, Kung Bin Sung
      <br>
      <em>SPIE 2018</em>
      <br>
      <a href="https://doi.org/10.1117/12.2288876">[Paper]</a>
    </p>
    <p style="margin: 0; font-size: 0.8em;">
      We used in-vivo diffuse reflectance spectroscopy with an inverse Monte Carlo model to estimate wavelength-dependent absorption and scattering coefficients of human muscles, offering more accurate optical property measurements than traditional ex-vivo methods.
    </p>
  </div>
  <div class="enlarged-image-container">
    <img src="/images/SPIE2018_muscle_final.jpg" alt="SPIE2018muscle Enlarged" class="enlarged-image">
  </div>
</div>


<style>
/* Add this CSS to your page or a linked stylesheet */
.original-image {
  z-index: 1;
}

.enlarged-image-container {
  display: none;
  position: absolute;
  top: 0;
  left:170px; /* Adjust to position beside the original image */
  z-index: 10; /* Ensure it appears above other elements */
}

.enlarged-image {
  width: 600px; /* Adjust size for enlargement */
  height: auto;
  border: 2px solid #ccc; /* Optional: Add a border for better visibility */
  background: white; /* Optional: Add a background to avoid overlap issues */
}

.original-image:hover ~ .enlarged-image-container {
  display: block;
}
</style>

