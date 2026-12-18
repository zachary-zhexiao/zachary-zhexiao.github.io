---
permalink: /
layout: home
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}




<section class="home-section section-about" id="about-me" aria-labelledby="heading-about" markdown="1">

## About me {#heading-about}

I am an M.S. student in Electrical and Computer Engineering at <a href='https://www.cmu.edu'>Carnegie Mellon University</a>, advised by [Prof. Fernando De La Torre](https://scholar.google.com/citations?user=YB8_6gkAAAAJ&hl=en) at the [Robotics Institute](https://www.ri.cmu.edu/).

I received my B.Eng. in Electronic and Information Engineering from <a href="https://www.polyu.edu.hk/">The Hong Kong Polytechnic University</a>. I collaborate closely with <a href="https://junxiao01.github.io/">Dr. Jun Xiao</a> and was supervised by <a href="https://scholar.google.com.hk/citations?user=6yK7bewAAAAJ">Prof. Kenneth Kin-Man Lam</a> on 3D vision.

From March to August 2026, I was an algorithm intern with the Wan team at [Tongyi Lab, Alibaba Group](https://tongyi.aliyun.com/), working on multimodal generative models for image, video, and audio generation. From May 2025 to Dec 2025, I worked as a research intern at [Sony Research](https://research.sony/), focusing on generative 3D vision.

<p class="research-focus">My research interests focus on generative modeling, including image and video generation and generative 3D vision. Recently, I have also been exploring the post-training of LLMs.</p>

<!-- I am also a photography lover—[check out my selected photos here](photowall/photowall.html)! -->
I am also a photography lover — <a href="{{ '/portfolio/' | relative_url }}" target="_self">check out my portfolio here</a>!
<!--Google citation: <a href='https://scholar.google.com/citations?user=kH0sdkwAAAAJ'><img src="https://img.shields.io/endpoint?logo=Google%20Scholar&url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2FYushenZuo%2Fyushenzuo.github.io@google-scholar-stats%2Fgs_data_shieldsio.json&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a> -->

<div class="affiliation-logos">
  <a href="https://www.polyu.edu.hk/">
    <img src="images/polyu.png" alt="The Hong Kong Polytechnic University" width="160">
  </a>
  <a href="https://research.sony/">
    <img src="images/sony.jpeg" alt="Sony Research" width="80">
  </a>
  <a href="https://tongyi.aliyun.com/">
    <img src="images/tongyi.jpeg" alt="Tongyi Lab" width="80">
  </a>
  <a href="https://www.cmu.edu/">
    <img src="images/CMU.png" alt="Carnegie Mellon University" width="80">
  </a>
</div>

</section>

<section class="home-section section-news" id="-news" aria-labelledby="heading-news" markdown="1">

## News {#heading-news}

- *2026.12:* My first-author paper, [LBTD](https://openreview.net/forum?id=TtpwEY0i4O), has been accepted to **ICLR 2027**.
- *2026.08:* Completed my *algorithm internship* at **Alibaba Tongyi Lab**.
- *2025.12:* Completed my research internship at **Sony Research**, with a first-author paper under review at **KBS**.

- *2025.04:* 3rd place in <a href='https://cvlai.net/ntire/2025/'>NTIRE 2025 Challenge</a> on Restore Any Image Model (RAIM) in the Wild (Track 1) at **CVPR 2025**. Honored to be the project lead for our team!


<!-- - *2025.01*:&nbsp;Our paper on enhancing 3D Gaussian splatting for novel view synthesis is submitted to **IEEE Transactions on Visualization and Computer Graphics (TVCG)**. -->

<!-- - *2025.01*: &nbsp;🎉🎉 Our paper **MFGAN: OCT Image Super-resolution and Enhancement with Blind Degradation and Multi-frame Fusion** has been awarded the **Best Paper Award** at **IWAIT 2025**. -->

- *2024.12:* Our paper **See In Detail: Enhancing Sparse-view 3D Gaussian Splatting with Local Depth and Semantic Regularization** is accepted by **ICASSP 2025**.
<!--on enhancing 3D Gaussian splatting for novel view synthesis under sparse views-->

- *2024.12:* Awarded **The Hong Kong Polytechnic University Scholarship** among a group of ~20 awardees!

- *2024.08:* 2nd place in <a href='https://codalab.lisn.upsaclay.fr/competitions/17705'>AIM 2024 Challenge on Efficient Video Super-Resolution for AV1 Compressed Content</a> at **ECCV 2024** and our method **Fast Sequential Motion Diffusion (FSMD)** is selected to present in the [summary paper](https://arxiv.org/pdf/2409.17256).

- *2024.08:* 3rd place in <a href='https://codalab.lisn.upsaclay.fr/competitions/19222'>AIM 2024 Challenge on Sparse Neural Rendering for Track 1 and Track 2</a> at **ECCV 2024** and our method **ESNeRF** is selected to present in the [summary paper](https://arxiv.org/pdf/2409.15045).

<!-- - *2024.12*: &nbsp;🎉🎉 Our paper **A Multi-Perceptual Learning Network for Retina OCT Image Denoising and Classification** is presented as an oral presentation at **APSIPA 2024**. -->

</section>

<section class="home-section section-publications" id="-publications" aria-labelledby="heading-publications" markdown="1">

## Publications {#heading-publications}

<div class='paper-box'><div class='paper-box-image'><img src='images/ICLR_2027.png' alt="LLFF results comparing fixed pseudo-HR, four stages of trajectory distillation, and ground truth" loading="lazy" width="1600" height="482"></div>
<div class='paper-box-text' markdown="1">
**Latent Bridge Trajectory Distillation for 3D Super-Resolution**
{: style="text-wrap: balance;"}

**Zhe Xiao**, Jun Xiao, Jiarong Lian, Yushen Zuo, Hao Xie, Kin-man Lam

**ICLR 2027**

[paper](https://openreview.net/forum?id=TtpwEY0i4O)

</div>
</div>

<div class='paper-box'><a class='paper-box-image' href='https://arxiv.org/pdf/2612.23217#page=3' title="View Figure 2 in the PDF"><img src='images/MEAKO.png' alt="MEAKO overview showing the progress monitor, router agent, direction experts, and search state" loading="lazy" width="6994" height="3377"></a>
<div class='paper-box-text' markdown="1">
**Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization**
{: style="text-wrap: balance;"}

Lin Gao, Ziqi Liu, **Zhe Xiao**

**Arxiv 2026**

[paper](https://arxiv.org/abs/2612.23217)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><img src='images/ICASSP_2025.png' alt="Overview of See In Detail: sparse-view 3D Gaussian splatting" loading="lazy" width="80%"></div>
<div class='paper-box-text' markdown="1">
**See In Detail: Enhancing Sparse-view 3D Gaussian Splatting with Local Depth and Semantic Regularization**
  
Zongqi He<sup>*</sup>, **Zhe Xiao**<sup>*</sup>, Kin-Chung Chan, Yushen Zuo, Jun Xiao, Kin-Man Lam

<sup>*</sup>Equal Contribution

**ICASSP 2025**

[paper](https://arxiv.org/abs/2501.11508) [code](https://github.com/wuyou012/SIDGaussian) ![](https://img.shields.io/github/stars/wuyou012/SIDGaussian?style=social)

</div>
</div>


<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">APSIPA 2024</div><img src='images/APSIPA2024.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
**A Multi-Perceptual Learning Network for Retina OCT Image Denoising and Classification**
  
**Zhe Xiao**, Zongqi He, Zhuoning Xu, Wenjing Jia, Kin-Man Lam et al.

**APSIPA 2024** <span style="color:red">**(Oral)**</span>

[paper](https://ieeexplore.ieee.org/document/10848686)
</div>
</div> -->


<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">IWAIT 2025</div><img src='images/iwait2025.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
**MFGAN: OCT Image Super‑resolution and Enhancement with Blind Degradation and Multi‑frame Fusion**

Zongqi He, **Zhe Xiao**, Wenjing Jia, Kin‑Man Lam et al.

**IWAIT 2025** <span style="color:red">**(Best Paper Award)**</span>

[paper](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13510/1351005/MFGAN--OCT-image-super-resolution-and-enhancement-with-blind/10.1117/12.3057230.short?webSyncID=6c60a397-8a3b-1bd9-3761-10bda6d2d646&sessionGUID=366cc9a6-5379-ee29-40a0-45b97a32d400)
</div>
</div> -->




<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">AIM@ECCV 2024</div><img src='images/AIM2024_video.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
**AIM 2024 Challenge on Efficient Video Super-Resolution for AV1 Compressed Content**
  
Marcos V Conde, Zhijun Lei, Wen Li, Christos Bampis, Ioannis Katsavounidis, Radu Timofte, **Zhe Xiao** et al.

**ECCV AIM Workshop 2024**

[paper](https://arxiv.org/abs/2409.17256)

</div>
</div> -->



<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">AIM@ECCV 2024</div><img src='images/AIM2024_3D.png' alt="sym" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
**AIM 2024 Sparse Neural Rendering Challenge: Methods and Results**

Michal Nazarczuk, Sibi Catley‑Chandar, Thomas Tanay, Richard Shaw, Eduardo Pérez‑Pellitero, Radu Timofte, **Zhe Xiao** et al.

**ECCV AIM Workshop 2024**

[paper](https://arxiv.org/abs/2409.15045)
</div>
</div> -->

</section>

<section class="home-section section-awards" id="-honors-and-awards" aria-labelledby="heading-awards" markdown="1">

## Honors & awards {#heading-awards}

- *2025.04:* **3<sup>rd</sup>** place in NTIRE 2025 Challenge on Restore Any Image Model (RAIM) in the Wild (Track 1) at **CVPR 2025**, project lead.


- *2024.12:* **The Hong Kong Polytechnic University Scholarship**
  *(Around 20 awardees university wise for outstanding achievements)*
  
- *2024.08:* **2<sup>nd</sup>** place in AIM 2024 Challenge on Efficient Video Super-Resolution for AV1 Compressed Content at **ECCV 2024**

- *2024.08:* **3<sup>rd</sup>** place in AIM 2024 Challenge on Sparse Neural Rendering for Track 1 and Track 2 at **ECCV 2024**
<!-- - *2024.10*: Dean’s Honours List -->
- *2024.04:* HKSAR Government Scholarship Fund - Talent Development Scholarship
<!-- - *2024.04*: HKSAR Government Scholarship Fund - Reaching Out Award -->
- *2024.09:* Undergraduate Research and Innovation Scheme Scholarship
<!-- *(the only awardee from the department for academic performance in the academic year)* -->
<!-- - *2023.10*: Dean’s Honours List -->

</section>

<section class="home-section section-projects" id="-projects" aria-labelledby="heading-projects" markdown="1">

## Projects {#heading-projects}

<div class="paper-box" markdown="0">
  <div class="paper-box-image">
    <div>
      <div class="badge">Reddit Reply Bot</div>
      <img src="{{ '/images/reddit-bot-architecture.png' | relative_url }}" alt="Training pipeline from Reddit posts through preference pair selection and length-balanced DPO" width="1840" height="987" loading="lazy">
    </div>
  </div>
  <div class="paper-box-text">
    <p><strong>Teaching a Reddit Bot to Write Better Replies</strong><br>
    <em>CMU 10-623 · Second Place at the Final Poster Session</em></p>
    <p>Post-trained Qwen3.5-2B to generate more useful Reddit replies through reward model-guided preference data construction and length-balanced DPO. The resulting model outperformed both the original Qwen model and the vanilla DPO baseline across all seven evaluation metrics, while using 96% fewer preference pairs than vanilla DPO.</p>
    <p><a href="https://zachary-zhexiao.github.io/reddit-dpo-alignment/">Project Page</a> <a href="https://github.com/zachary-zhexiao/reddit-dpo-alignment">Code</a></p>
  </div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Smart Medicine Box</div><img src='images/smart_medicine_box.png' alt="Smart Medicine Box prototype" loading="lazy" width="80%"></div></div>
<div class='paper-box-text' markdown="1">
**Smart Medicine Box**  
*Developed Jan. 2024 – Feb. 2024*  

Built an end-to-end digital medication management prototype integrating hardware sensors, computer vision, and a user interface. Deployed YOLOv5-based pill detection on Raspberry Pi to support automated medication retrieval workflows in clinics, reducing manual handling.

[demo](https://youtu.be/sFaivoMGTto) [details](https://youtu.be/UjaX1j2yP5U)

  </div>
</div>

</section>

<section class="home-section section-experience" id="-experience" aria-labelledby="heading-experience" markdown="1">

## Experience {#heading-experience}

- *2026.03 – 2026.08* Algorithm Intern, Wan Team, Alibaba Tongyi Lab, Hangzhou, China.
- *2025.05 – 2025.12* Research Intern, Sony Research, Beijing, China.
- *2025.02 – 2025.04* *Student Assistant*, The Hong Kong Polytechnic University.

</section>

<section class="home-section section-education" id="-educations" aria-labelledby="heading-education" markdown="1">

## Education {#heading-education}

- *2026.08 – 2028.05* **M.S. in Electrical and Computer Engineering**, Carnegie Mellon University.
- *2021.09 – 2025.06* **B.Eng. in Electronic and Information Engineering**, The Hong Kong Polytechnic University, with First Class Honours and Dean’s Honours List.

</section>

<section class="home-section section-portfolio" id="-portfolio" aria-labelledby="heading-portfolio" markdown="1">

## Photography {#heading-portfolio}

<!-- [![Portfolio Entry](images/Portfolio.jpg)](https://zachary-zhexiao.github.io/_pages/photowall/photowall.html) -->

<a href="{{ '/portfolio/' | relative_url }}" target="_self" class="portfolio-cover">
  <img src="{{ '/images/Portfolio.jpg' | relative_url }}" alt="Portfolio Entry" width="50%" loading="lazy">
</a>
<!-- 🖼️ -->


<!-- 
# 💻 Experience
- *2024.07 - 2024.08*, Engineering Summer Programme, Girton College, University of Cambridge
- *2023.09 – 2024.09*, Undergraduate Research and Innovation Scheme (URIS)
# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [video](https://github.com/)
# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China.
-->

<!-- 

-->

</section>
