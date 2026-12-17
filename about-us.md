---
title: 'About Us'
meta_title: "At Divine Property Maintenance"
description: "At Divine Property Maintenance, we're more than just a pressure washing business — we're a family-owned company that takes pride in helping our community shine, one surface at a time. With years of hands-on experience and a commitment to quality, we treat every home and business like it's our own."
date: 2018-02-22T17:01:34+07:00
layout: default
banner_image: "/assets/images/divine-property-maintenance-family.jpg"
intro_image: "../assets/images/about-image.jpg"
bodyClass: page-about
--- 
<style>
.page-about .banner-inner {
  background-position: center 51%;
  min-height: clamp(340px, 48vw, 500px);
  align-items: flex-start;
  padding-top: 34px;
}
.page-about .banner-inner::before {
  background: linear-gradient(180deg, rgba(9, 18, 28, .77) 0%, rgba(9, 18, 28, .29) 38%, transparent 70%);
  opacity: 1;
}
@media (min-width: 768px) {
  .page-about .banner-inner {
    align-items: center;
    padding-top: 0;
  }
  .page-about .banner-inner::before {
    background: linear-gradient(90deg, rgba(9, 18, 28, .77) 0%, rgba(9, 18, 28, .43) 30%, transparent 57%);
  }
  .page-about .banner-inner .row { justify-content: flex-start !important; text-align: left !important; }
  .page-about .banner-inner .banner-breadcrumb { justify-content: flex-start !important; }
}
</style>

{% include banner.html %}
{% include about.html %}
{% include cta.html %}

