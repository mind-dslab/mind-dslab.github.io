---
layout: page
title: research area
permalink: /research/
nav: true
nav_order: 1
---

<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css');
:root{--global-theme-color:#0e7490;--global-hover-color:#0e7490}
body{font-family:Pretendard,Roboto,sans-serif}
.post-header{display:none}
.research{word-break:keep-all}
.research .top{padding:52px 44px;border-radius:18px;background:linear-gradient(135deg,#0b2545,#0b3b5c 60%,#0e7490)}
.research .top h1{margin:0 0 18px;color:#fff;font-size:2.2rem;font-weight:800;line-height:1.4}
.research .top h1 b{color:#fbbf24;font-weight:800}
.research .top p{margin:0;color:#dbe7f0;font-size:1.08rem;line-height:1.9}
.research h2{margin:60px 0 6px;font-size:1.7rem;font-weight:800}
.research .sub{margin:0 0 24px;color:var(--global-text-color-light)}
.research .area{display:flex;align-items:flex-start;gap:34px;margin-bottom:28px;padding:30px;border:1px solid var(--global-divider-color);border-top:4px solid #14b8a6;border-radius:16px;background:var(--global-card-bg-color)}
.research .area>img{flex:0 0 40%;width:40%;height:auto;border:1px solid var(--global-divider-color);border-radius:10px;background:#fff}
.research .text{flex:1;min-width:0}
.research .text h3{margin:0;font-size:1.4rem;font-weight:800}
.research .en{margin:2px 0 14px;color:var(--global-theme-color);font-size:.92rem;font-weight:600}
.research .ask{margin:0 0 18px;padding-left:14px;border-left:4px solid #d97706;font-size:1.12rem;font-weight:700;line-height:1.6}
.research h4{margin:0 0 4px;color:#d97706;font-size:.95rem;font-weight:800}
.research .text p.desc{margin:0 0 16px;line-height:1.8}
.research .papers{padding-top:12px;border-top:1px solid var(--global-divider-color);font-size:.86rem;line-height:1.6}
.research .papers a{display:block;margin-top:4px}
@media(max-width:700px){
.research .top{padding:36px 24px}
.research .top h1{font-size:1.6rem}
.research .area{flex-direction:column;gap:20px;padding:20px}
.research .area>img{flex:none;width:100%}
}
</style>
<div class="research">
<div class="top">
<h1>데이터의 구조를 모델링하고,<br>그 안의 <b>해석 가능한 지식으로</b>으로 답하고자 합니다.</h1>
<p>MIND 연구실은 통계적 학습 이론을 바탕으로 데이터에 내재한 이질성과 변화를 규명하고, 예측의 근거를 설명하는 방법론을 연구합니다. 제조, 헬스케어, 건축환경 등 실제 문제에서 연구 질문을 도출하고, 개발한 방법론을 현장 데이터로 검증하여 이론과 응용이 서로를 발전시키는 연구를 지향합니다.</p>
</div>
<h2>연구 방법론</h2>
<p class="sub">Methodology</p>
<div class="area">
<img src="/assets/img/subgroup.png" alt="회귀나무로 서로 다른 집단을 찾는 과정">
<div class="text">
<h3>서브그룹 식별</h3>
<p class="en">Subgroup Identification</p>
<p class="ask">모두에게 같은 결론을 적용해도 될까?</p>
<h4>왜 중요한가</h4>
<p class="desc">같은 조건도 집단에 따라 다른 결과를 낳습니다. 전체 평균만 보면 어떤 집단에서는 강하고 어떤 집단에서는 반대인 관계가 서로 상쇄되어, 중요한 차이를 놓칠 수 있습니다.</p>
<h4>MIND의 접근</h4>
<p class="desc">데이터를 단계적으로 나누는 회귀나무에 통계 모형을 결합하여, 변수 간 관계가 달라지는 집단과 그 조건을 찾습니다. 분할 변수가 편향되게 선택되는 문제를 줄이고 현장의 사전 지식을 모형에 반영하여, 믿고 해석할 수 있는 집단을 찾는 데 집중합니다.</p>
<h4>어디로 확장되는가</h4>
<p class="desc">환자 집단의 차이를 찾는 헬스케어가 주된 분야이지만, '집단마다 관계가 다르다'는 문제는 다른 현장에도 있습니다. 제조 공정에서는 같은 공정 조건이라도 품질에 미치는 영향이 달라지는 설비나 제품군을 찾는 문제로 확장할 수 있습니다. 건물 에너지 분야에서는 건물 특성에 따라 달라지는 에너지 소비 요인을 진단하는 데 이미 적용했습니다.</p>
<div class="papers"><strong>관련 논문</strong>
<a href="/publications/#choi2025isotonic">Unbiased Isotonic Regression Tree (Applied Sciences, 2025)</a>
<a href="/publications/#choi2020robust">Robust Logistic Regression Tree (IISE Trans. on Healthcare Systems Engineering, 2020)</a></div>
</div>
</div>
<div class="area">
<img src="/assets/img/change.png" alt="시계열에서 상태가 달라진 구간을 찾는 그림">
<div class="text">
<h3>변화 탐지 및 이상 감지</h3>
<p class="en">Change-Point &amp; Anomaly Detection</p>
<p class="ask">언제부터, 어느 구간에서 달라졌을까?</p>
<h4>왜 중요한가</h4>
<p class="desc">이상이 있다는 사실만으로는 조치하기 어렵습니다. 언제, 어느 구간에서 달라졌는지를 알아야 원인을 좁히고 제때 대응할 수 있습니다. 그러나 긴 시계열을 평균 같은 몇 개의 값으로 요약하면 이 단서가 사라지기 쉽습니다.</p>
<h4>MIND의 접근</h4>
<p class="desc">센서 신호를 하나의 연속된 곡선으로 다루는 함수형 데이터 분석을 활용합니다. 함수형 로지스틱 회귀로 결과에 영향을 준 혐의 구간을 찾고, 관리도와 같은 통계적 공정 관리 기법으로 우연한 변동과 실제 변화를 구분합니다.</p>
<div class="papers"><strong>관련 연구</strong>
<a href="https://datascience.inha.ac.kr/bbs/datascience/753/195005/artclView.do?layout=unknown" target="_blank" rel="noopener">Interpretable Fault Detection Using Functional Logistic Regression (한국데이터정보과학회 장려상, 2026)</a>
<a href="/publications/#ontai2022honduras">Shewhart 관리도 기반 COVID-19 치명률 변화 분석 (Epidemiology International Journal, 2022)</a></div>
</div>
</div>
<div class="area">
<img src="/assets/img/interpretable.png" alt="예측에 영향을 준 센서와 시간 구간을 보여주는 그림">
<div class="text">
<h3>해석가능한 머신러닝</h3>
<p class="en">Interpretable Machine Learning</p>
<p class="ask">모델은 왜 그렇게 판단했을까?</p>
<h4>왜 중요한가</h4>
<p class="desc">아무리 정확한 모델도 근거를 알 수 없으면 중요한 결정에 쓰기 어렵습니다. 특히 품질과 안전, 건강이 걸린 문제에서는 예측값과 함께 사람이 검토할 수 있는 이유가 필요합니다.</p>
<h4>MIND의 접근</h4>
<p class="desc">딥러닝이 어떤 센서의 어느 시점을 근거로 판단했는지 보여주는 구조를 설계합니다. Grad-CAM 기반의 센서-시간 기여도 지도를 개발했으며, 어텐션을 활용해 혐의 구간을 찾는 연구도 진행하고 있습니다.</p>
<div class="papers"><strong>관련 논문</strong>
<a href="/publications/#bae2026stam">STAM-MTS: Sensor–Time Activation Mapping (품질경영학회지, 2026)</a></div>
</div>
</div>
<h2>응용 도메인</h2>
<p class="sub">Application Domains</p>
<div class="area">
<img src="/assets/img/manufacturing.png" alt="공정 데이터로 불량의 원인을 찾는 그림">
<div class="text">
<h3>제조 공정</h3>
<p class="en">Manufacturing Processes</p>
<p class="ask">수많은 공정 중 불량은 어디에서 시작됐을까?</p>
<h4>왜 중요한가</h4>
<p class="desc">다단계 공정의 불량은 하나의 설비가 아니라 설비 경로, 체류 시간, 공정 조건이 함께 작용해 생기는 경우가 많습니다. 변수는 많고 불량 표본은 적어, 경험만으로 원인을 찾는 데에는 한계가 있습니다.</p>
<h4>MIND의 접근</h4>
<p class="desc">품질 저하를 일으키는 설비 조합과 시간 구간을 사람이 읽을 수 있는 규칙으로 찾아냅니다. 나아가 이상에 영향을 준 핵심 변수를 가려내고 최적의 공정 조건 범위를 제안하여, 원인 분석이 실제 개선으로 이어지도록 합니다.</p>
<div class="papers"><strong>관련 논문</strong>
<a href="/publications/#do2026interval">Interval Lower-Bound QuantMiner (품질경영학회지, 2026)</a>
<a href="/publications/#lee2026casting">Prediction and Optimization Model for Casting Process Defects (품질경영학회지, 2026)</a>
<a href="/publications/#sim2014pcb">Causal Analysis of Product Faults in Multi-Stage PCB Manufacturing (IJPEM, 2014)</a></div>
</div>
</div>
<div class="area">
<img src="/assets/img/healthcare.png" alt="건강 데이터로 집단별 결과의 차이를 찾는 그림">
<div class="text">
<h3>헬스케어</h3>
<p class="en">Healthcare</p>
<p class="ask">누구에게, 어떤 차이가 있을까?</p>
<h4>왜 중요한가</h4>
<p class="desc">사람마다 특성이 다르기에 같은 요인도 건강 결과에 다르게 작용할 수 있습니다. 평균적인 환자만을 기준으로 삼으면, 더 세심한 관심이 필요한 집단을 놓칠 수 있습니다.</p>
<h4>MIND의 접근</h4>
<p class="desc">서브그룹 식별 방법론으로 건강 결과의 양상이 다른 집단과 그 특징을 찾습니다. 뇌 활동과 행동의 관계가 집단마다 어떻게 다른지도 분석하며, 개인의 특성을 고려한 의사결정의 근거를 마련하고자 합니다.</p>
<div class="papers"><strong>관련 논문</strong>
<a href="/publications/#choi2020robust">Subgroup Identification in Healthcare Outcome Modeling (IISE Trans. on Healthcare Systems Engineering, 2020)</a>
<a href="/publications/#choi2020brain">Subgroup Identification in Brain–Behaviour Correlation Analysis (Pattern Analysis and Applications, 2020)</a></div>
</div>
</div>
<div class="area">
<img src="/assets/img/building.png" alt="실내 데이터로 쾌적함과 에너지 사용을 개선하는 그림">
<div class="text">
<h3>건축환경 및 에너지</h3>
<p class="en">Building Environment &amp; Energy</p>
<p class="ask">에너지는 줄이고 쾌적함은 높일 수 있을까?</p>
<h4>왜 중요한가</h4>
<p class="desc">우리는 하루의 대부분을 실내에서 보냅니다. 그러나 쾌적하다고 느끼는 조건은 사람마다 다르고, 에너지 소비의 원인도 건물마다 다릅니다. 획일적인 기준만으로는 쾌적함과 효율을 함께 얻기 어렵습니다.</p>
<h4>MIND의 접근</h4>
<p class="desc">건물 특성에 따라 달라지는 에너지 소비 요인을 진단하고, 장기간 측정한 데이터로 실내 공기질을 분석합니다. 또한 개인의 특성과 활동에 맞는 냉방 기기를 추천하는 의사결정 방법을 연구합니다.</p>
<div class="papers"><strong>관련 논문</strong>
<a href="/publications/#choi2026pecs">Data-Driven Decision Framework for Optimal PECS Selection (Indoor Air, 2026)</a>
<a href="/publications/#choi2025homes">Energy Consumption in U.S. Homes (Building and Environment, 2025)</a>
<a href="/publications/#kim2021daycare">Indoor Air Contaminants in a Daycare Center (Building and Environment, 2021)</a></div>
</div>
</div>
</div>
