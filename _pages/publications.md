---
layout: page
permalink: /publications/
title: publications
description: 통계학과 머신러닝으로 제조, 헬스케어, 건축환경의 문제를 풀어온 연구 기록입니다.
nav: true
nav_order: 2
---

<style>
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css');
:root{--global-theme-color:#0e7490;--global-hover-color:#0e7490}
body{font-family:Pretendard,Roboto,sans-serif}
.scholar-link{display:inline-block;margin-bottom:24px;padding:9px 20px;border-radius:99px;background:#0b2545;color:#fff!important;font-weight:700}
.publications h2.bibliography{margin:40px 0 20px;padding:0 0 8px;border-top:0;border-bottom:3px solid #14b8a6;color:#d97706;font-size:1.7rem;font-weight:800;text-align:left}
.publications ol.bibliography li{margin-bottom:26px}
.publications .title{font-size:1.05rem;font-weight:700;line-height:1.5}
.publications .author em{border-bottom:0;color:var(--global-theme-color);font-style:normal;font-weight:800}
.publications .abbr abbr{white-space:normal;line-height:1.3}
.publications .author em::after{display:inline-block;margin-left:6px;border-radius:99px;color:#fff;font-size:.72rem;font-weight:700;line-height:1.5;white-space:nowrap}

/* 1저자 */
#choi2026pecs .author em::after,
#choi2025informatization .author em::after,
#choi2025homes .author em::after,
#choi2021cbecs .author em::after,
#choi2020robust .author em::after,
#choi2020brain .author em::after
{content:"1저자";padding:1px 9px;background:#b45309}

/* 교신저자 */
#bae2026stam .author em::after,
#do2026interval .author em::after,
#lee2026casting .author em::after
{content:"교신저자";padding:1px 9px;background:#0e7490}

/* 공동 교신저자 */
#park2026class .author em::after
{content:"공동 교신저자";padding:1px 9px;background:#0e7490}

/* 1저자이면서 교신저자 */
#choi2025isotonic .author em::after
{content:"1저자·교신저자";padding:1px 9px;background:#0b2545}
</style>

<a class="scholar-link" href="https://scholar.google.com/citations?user=XZdRkoEAAAAJ&hl=en">Google Scholar ↗</a>

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>
