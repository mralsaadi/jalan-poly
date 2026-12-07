<html>
<head>
<meta charset="utf-8">
<title>Portal</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="css/fontawesome6.min.css" rel="stylesheet">
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wdth,wght@75..100,300..800&400,700&display=swap" rel="stylesheet">
<link href="css/Portal.css" rel="stylesheet">
<link href="css/Documents.css" rel="stylesheet">
<script src="js/jquery-3.7.1.min.js"></script>
<script src="js/jquery.ui.effect.min.js"></script>
<script src="js/wb.carousel.min.js"></script>
<script src="js/wwb19.min.js"></script>
<script>
$(document).ready(function()
{
   $('#wb_Heading8').addClass('visibility-hidden');
   $("a[href*='#headerLayoutGird']").click(function(event)
   {
      event.preventDefault();
      $('html, body').stop().animate({ scrollTop: $('#wb_headerLayoutGird').offset().top }, 600, 'easeOutCirc');
   });
   var Carousel1Opts =
   {
      delay: 3000,
      duration: 500,
      easing: 'linear',
      mode: 'forward',
      direction: '',
      scalemode: 1,
      pagination: true,
      pause: null,
      start: 0
   };
   $("#Carousel1").on('beforeActivate', function(event, index)
   {
      switch(index)
      {
            case 0:
               AnimateCss('Title1', 'transform-scale-in', 400, 500);
               AnimateCss('Review1', 'transform-lightspeed-in', 800, 500);
               AnimateCss('User1', 'animate-rotate-in-left', 800, 1000);
               break;
            case 1:
               AnimateCss('Title2', 'transform-scale-in', 500, 500);
               AnimateCss('Review2', 'transform-lightspeed-in', 800, 500);
               AnimateCss('User2', 'animate-rotate-in-left', 800, 1000);
               break;
            case 2:
               AnimateCss('Title3', 'transform-scale-in', 500, 500);
               AnimateCss('Review3', 'transform-lightspeed-in', 800, 500);
               AnimateCss('User3', 'animate-rotate-in-left', 800, 1000);
               break;
      }
   });
   $("#Carousel1").carousel(Carousel1Opts);
   $("#Carousel1_back a").click(function()
   {
      $('#Carousel1').carousel('prev');
   });
   $("#Carousel1_next a").click(function()
   {
      $('#Carousel1').carousel('next');
   });
   $("a[href*='#faqLayoutGrid1']").click(function(event)
   {
      event.preventDefault();
      $('html, body').stop().animate({ scrollTop: $('#wb_faqLayoutGrid1').offset().top }, 600, 'easeOutCirc');
   });
   function onScrollHeading8()
   {
      var $obj = $("#wb_Heading8");
      if (!$obj.hasClass("in-viewport") && $obj.inViewPort(false))
      {
         $obj.addClass("in-viewport");
         AnimateCss('wb_Heading8', 'transform-swing', 100, 1000);
      }
      else
      if ($obj.hasClass("in-viewport") && !$obj.inViewPort(true))
      {
         $obj.removeClass("in-viewport");
         AnimateCss('wb_Heading8', 'animate-fade-out', 0, 0);
      }
   }
   if (!$('#wb_Heading8').inViewPort(true))
   {
      $('#wb_Heading8').addClass("in-viewport");
   }
   onScrollHeading8();
   $(window).scroll(function(event)
   {
      onScrollHeading8();
   });
});
</script>
</head>
<body>
<div id="wb_headerLayoutGird">
<div id="headerLayoutGird">
<div class="col-1">
</div>
<div class="col-2">
<div id="wb_headerMenu" style="display:block;width:100%;z-index:0;">
<ul id="headerMenu" role="menubar" class="nav">
<li role="menuitem" class="nav-item firstmain"><a class="nav-link headerMenu-effect" href="./HOME.html" target="_self" title="Home">Home</a>
</li>
<li role="menuitem" class="nav-item"><a class="nav-link headerMenu-effect" href="./Services.html" target="_self" title="Services">Services</a>
</li>
<li role="menuitem" class="nav-item"><a class="nav-link headerMenu-effect" href="./About.html" target="_self" title="About Us">About&nbsp;Us</a>
</li>
<li role="menuitem" class="nav-item"><a class="nav-link headerMenu-effect" href="./Gallery.html" target="_self" title="Gallery">Gallery</a>
</li>
<li role="menuitem" class="nav-item"><a class="nav-link headerMenu-effect" href="" target="_self" title="More">More</a>
</li>
<li role="menuitem" class="nav-item"><a class="nav-link headerMenu-effect" href="./Contact.html" target="_self" title="Contact">Contact</a>
</li>
</ul>

</div>
</div>
</div>
</div>
<div id="wb_Carousel1" style="position:absolute;left:0px;top:80px;width:970px;height:408px;z-index:276;overflow:hidden;position:relative;">
<div id="Carousel1" style="position:absolute;">
<div class="frame frame-1">
</div>
<div class="frame frame-2">
</div>
<div class="frame frame-3">
</div>
</div>
<div id="Carousel1_back"><a><img alt="Back" width="20" height="30" src="images/arrow-prev-white.png"></a></div>
<div id="Carousel1_next"><a><img alt="Next" width="20" height="30" src="images/arrow-next-white.png"></a></div>
</div>
<div id="wb_heroLayoutGrid">
<section id="heroLayoutGrid">
<div class="row">
<div class="col-1">
<div id="wb_Heading8" style="display:block;width:100%;z-index:1;">
<h1 id="Heading8">Documents</h1>
</div>
</div>
</div>
</section>
</div>
<div id="wb_faqLayoutGrid1">
<div id="faqLayoutGrid1-overlay"></div>
<div id="faqLayoutGrid1">
<div class="row">
<div class="col-1">
</div>
</div>
</div>
</div>
<div id="Layer2" style="position:relative;text-align:center;width:100%;height:220px;float:left;clear:left;display:block;z-index:279;">
<div id="Layer2_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer1" style="position:absolute;left:0px;top:36px;width:293px;height:158px;overflow:hidden;z-index:20">
<div class="hover">
<div id="wb_Shape1" style="position:absolute;left:14px;top:48px;width:268px;height:93px;z-index:2;">
<a href="./Administrator.html" target="_blank"><div id="Shape1"></div></a></div>
<div id="wb_Icon2" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:3;">
<a href="./Administrator.html" target="_blank"><div id="Icon2"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text3" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:4;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Administrator</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape2" style="position:absolute;left:13px;top:48px;width:268px;height:100px;z-index:5;">
<a href="./Administrator.html"><div id="Shape2"></div></a></div>
<div id="wb_Icon1" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:6;">
<a href="./Administrator.html"><div id="Icon1"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text2" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:7;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Administrator</strong></span></div>
</div>
</div>
<div id="RollOverLayer2" style="position:absolute;left:302px;top:36px;width:293px;height:158px;overflow:hidden;z-index:21">
<div class="hover">
<div id="wb_Shape3" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:8;">
<a href="./Doctors.html" target="_blank"><div id="Shape3"></div></a></div>
<div id="wb_Icon4" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:9;">
<a href="./Doctors.html" target="_blank"><div id="Icon4"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text5" style="position:absolute;left:39px;top:103px;width:214px;height:18px;text-align:center;z-index:10;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Doctors</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape4" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:11;">
<a href="./Doctors.html"><div id="Shape4"></div></a></div>
<div id="wb_Icon3" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:12;">
<a href="./Doctors.html"><div id="Icon3"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text4" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:13;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Doctors</strong></span></div>
</div>
</div>
<div id="RollOverLayer3" style="position:absolute;left:608px;top:36px;width:293px;height:158px;overflow:hidden;z-index:22">
<div class="hover">
<div id="wb_Shape5" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:14;">
<a href="./Nursing.html" target="_blank"><div id="Shape5"></div></a></div>
<div id="wb_Icon6" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:15;">
<a href="./Nursing.html" target="_blank"><div id="Icon6"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text7" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:16;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Nursing</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape6" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:17;">
<a href="./Nursing.html"><div id="Shape6"></div></a></div>
<div id="wb_Icon5" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:18;">
<a href="./Nursing.html"><div id="Icon5"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text6" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:19;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Nursing</strong></span></div>
</div>
</div>
</div>
</div>
<div id="Layer1" style="position:relative;text-align:center;width:100%;height:199px;float:left;clear:left;display:block;z-index:280;">
<div id="Layer1_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer4" style="position:absolute;left:0px;top:15px;width:293px;height:158px;overflow:hidden;z-index:59">
<div class="hover">
<div id="wb_Shape7" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:41;">
<a href="./Emergency.html" target="_blank"><div id="Shape7"></div></a></div>
<div id="wb_Icon8" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:42;">
<a href="./Emergency.html" target="_blank"><div id="Icon8"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text8" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:43;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Emergency</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape8" style="position:absolute;left:13px;top:48px;width:268px;height:100px;z-index:44;">
<a href="./Emergency.html"><div id="Shape8"></div></a></div>
<div id="wb_Icon7" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:45;">
<a href="./Emergency.html"><div id="Icon7"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text1" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:46;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Emergency</strong></span></div>
</div>
</div>
<div id="RollOverLayer5" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:60">
<div class="hover">
<div id="wb_Shape9" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:47;">
<a href="./General-Surgery.html" target="_blank"><div id="Shape9"></div></a></div>
<div id="wb_Icon10" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:48;">
<a href="./General-Surgery.html" target="_blank"><div id="Icon10"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text10" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:49;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>General Surgery</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape10" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:50;">
<a href="./General-Surgery.html"><div id="Shape10"></div></a></div>
<div id="wb_Icon9" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:51;">
<a href="./General-Surgery.html"><div id="Icon9"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text9" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:52;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>General Surgery</strong></span></div>
</div>
</div>
<div id="RollOverLayer6" style="position:absolute;left:607px;top:15px;width:293px;height:158px;overflow:hidden;z-index:61">
<div class="hover">
<div id="wb_Shape11" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:53;">
<div id="Shape11"></div></div>
<div id="wb_Icon12" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:54;">
<a href="./General-Medicine.html" target="_blank"><div id="Icon12"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text12" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:55;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>General Medicine</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape12" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:56;">
<a href="./General-Medicine.html" target="_blank"><div id="Shape12"></div></a></div>
<div id="wb_Icon11" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:57;">
<a href="./General-Medicine.html"><div id="Icon11"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text11" style="position:absolute;left:39px;top:103px;width:214px;height:18px;text-align:center;z-index:58;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>General Medicine</strong></span></div>
</div>
</div>
</div>
</div>
<div id="Layer3" style="position:relative;text-align:center;width:100%;height:199px;float:left;clear:left;display:block;z-index:281;">
<div id="Layer3_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer7" style="position:absolute;left:0px;top:15px;width:293px;height:158px;overflow:hidden;z-index:98">
<div class="hover">
<div id="wb_Shape13" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:80;">
<a href="./Anesthesia.html" target="_blank"><div id="Shape13"></div></a></div>
<div id="wb_Icon14" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:81;">
<a href="./Anesthesia.html" target="_blank"><div id="Icon14"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text14" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:82;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Anesthesia</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape14" style="position:absolute;left:14px;top:49px;width:268px;height:100px;z-index:83;">
<div id="Shape14"></div></div>
<div id="wb_Icon13" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:84;">
<a href="./HOME.html"><div id="Icon13"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text13" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:85;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Anesthesia</strong></span></div>
</div>
</div>
<div id="RollOverLayer8" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:99">
<div class="hover">
<div id="wb_Shape15" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:86;">
<a href="./Paediatric.html" target="_blank"><div id="Shape15"></div></a></div>
<div id="wb_Icon16" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:87;">
<a href="./Paediatric.html" target="_blank"><div id="Icon16"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text16" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:88;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Paediatric </strong></span></div>
</div>
<div class="default">
<div id="wb_Shape16" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:89;">
<a href="./Paediatric.html" target="_blank"><div id="Shape16"></div></a></div>
<div id="wb_Icon15" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:90;">
<a href="./Paediatric.html" target="_blank"><div id="Icon15"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text15" style="position:absolute;left:39px;top:103px;width:214px;height:18px;text-align:center;z-index:91;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Paediatric </strong></span></div>
</div>
</div>
<div id="RollOverLayer9" style="position:absolute;left:607px;top:15px;width:293px;height:158px;overflow:hidden;z-index:100">
<div class="hover">
<div id="wb_Shape17" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:92;">
<div id="Shape17"></div></div>
<div id="wb_Icon18" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:93;">
<a href="./Obstetrics-&-Gynecology.html" target="_blank"><div id="Icon18"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text18" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:94;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Obstetrics &amp; Gynecology</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape18" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:95;">
<a href="./Obstetrics-&-Gynecology.html" target="_blank"><div id="Shape18"></div></a></div>
<div id="wb_Icon17" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:96;">
<a href="./Obstetrics-&-Gynecology.html" target="_blank"><div id="Icon17"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text17" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:97;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Obstetrics &amp; Gynecology</strong></span></div>
</div>
</div>
</div>
</div>
<div id="Layer4" style="position:relative;text-align:center;width:100%;height:199px;float:left;clear:left;display:block;z-index:282;">
<div id="Layer4_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer10" style="position:absolute;left:0px;top:15px;width:293px;height:158px;overflow:hidden;z-index:137">
<div class="hover">
<div id="wb_Shape19" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:119;">
<div id="Shape19"></div></div>
<div id="wb_Icon20" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:120;">
<a href="./Pharmacy.html" target="_blank"><div id="Icon20"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text20" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:121;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Pharmacy</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape20" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:122;">
<a href="./Pharmacy.html" target="_blank"><div id="Shape20"></div></a></div>
<div id="wb_Icon19" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:123;">
<a href="./Pharmacy.html" target="_blank"><div id="Icon19"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text19" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:124;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Pharmacy</strong></span></div>
</div>
</div>
<div id="RollOverLayer11" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:138">
<div class="hover">
<div id="wb_Shape21" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:125;">
<div id="Shape21"></div></div>
<div id="wb_Icon22" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:126;">
<a href="./Laboratory.html" target="_blank"><div id="Icon22"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text22" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:127;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Laboratory</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape22" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:128;">
<a href="./Laboratory.html" target="_blank"><div id="Shape22"></div></a></div>
<div id="wb_Icon21" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:129;">
<a href="./Laboratory.html" target="_blank"><div id="Icon21"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text21" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:130;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Laboratory</strong></span></div>
</div>
</div>
<div id="RollOverLayer12" style="position:absolute;left:607px;top:15px;width:293px;height:158px;overflow:hidden;z-index:139">
<div class="hover">
<div id="wb_Shape23" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:131;">
<div id="Shape23"></div></div>
<div id="wb_Icon24" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:132;">
<a href="./Radiology.html" target="_blank"><div id="Icon24"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text24" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:133;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Radiology</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape24" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:134;">
<a href="./Radiology.html" target="_blank"><div id="Shape24"></div></a></div>
<div id="wb_Icon23" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:135;">
<a href="./Radiology.html"><div id="Icon23"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text23" style="position:absolute;left:39px;top:108px;width:214px;height:18px;text-align:center;z-index:136;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Radiology </strong></span></div>
</div>
</div>
</div>
</div>
<div id="Layer5" style="position:relative;text-align:center;width:100%;height:199px;float:left;clear:left;display:block;z-index:283;">
<div id="Layer5_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer13" style="position:absolute;left:1px;top:15px;width:293px;height:158px;overflow:hidden;z-index:176">
<div class="hover">
<div id="wb_Shape25" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:158;">
<a href="./Information-Technology.html" target="_blank"><div id="Shape25"></div></a></div>
<div id="wb_Icon26" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:159;">
<a href="./Information-Technology.html" target="_blank"><div id="Icon26"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text26" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:160;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Information Technology</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape26" style="position:absolute;left:12px;top:49px;width:268px;height:100px;z-index:161;">
<div id="Shape26"></div></div>
<div id="wb_Icon25" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:162;">
<a href="./HOME.html"><div id="Icon25"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text25" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:163;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Information Technology</strong></span></div>
</div>
</div>
<div id="RollOverLayer14" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:177">
<div class="hover">
<div id="wb_Shape27" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:164;">
<a href="./Obstetrics-&-Gynecology.html" target="_blank"><div id="Shape27"></div></a></div>
<div id="wb_Icon28" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:165;">
<a href="./Quality-Assurance.html" target="_blank"><div id="Icon28"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text28" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:166;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Quality Assurance</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape28" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:167;">
<div id="Shape28"></div></div>
<div id="wb_Icon27" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:168;">
<a href="./HOME.html"><div id="Icon27"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text27" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:169;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Quality Assurance</strong></span></div>
</div>
</div>
<div id="RollOverLayer15" style="position:absolute;left:607px;top:15px;width:293px;height:158px;overflow:hidden;z-index:178">
<div class="hover">
<div id="wb_Shape29" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:170;">
<div id="Shape29"></div></div>
<div id="wb_Icon30" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:171;">
<a href="./Physiotherapy.html" target="_blank"><div id="Icon30"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text30" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:172;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Physiotherapy</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape30" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:173;">
<a href="./Physiotherapy.html" target="_blank"><div id="Shape30"></div></a></div>
<div id="wb_Icon29" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:174;">
<a href="./Physiotherapy.html" target="_blank"><div id="Icon29"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text29" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:175;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Physiotherapy</strong></span></div>
</div>
</div>
</div>
</div>
<div id="wb_Text37" style="position:absolute;left:342px;top:1938px;width:214px;height:18px;text-align:center;z-index:284;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Infection Control</strong></span></div>
<div id="wb_Text38" style="position:absolute;left:342px;top:1938px;width:214px;height:18px;text-align:center;z-index:285;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Infection Control</strong></span></div>
<div id="Layer7" style="position:relative;text-align:center;width:100%;height:199px;float:left;clear:left;display:block;z-index:286;">
<div id="Layer7_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer19" style="position:absolute;left:0px;top:15px;width:293px;height:158px;overflow:hidden;z-index:215">
<div class="hover">
<div id="wb_Shape37" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:197;">
<a href="./CSSD.html" target="_blank"><div id="Shape37"></div></a></div>
<div id="wb_Icon38" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:198;">
<a href="./CSSD.html" target="_blank"><div id="Icon38"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text40" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:199;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>CSSD</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape38" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:200;">
<div id="Shape38"></div></div>
<div id="wb_Icon37" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:201;">
<a href="./HOME.html"><div id="Icon37"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text39" style="position:absolute;left:39px;top:108px;width:214px;height:18px;text-align:center;z-index:202;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>CSSD</strong></span></div>
</div>
</div>
<div id="RollOverLayer20" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:216">
<div class="hover">
<div id="wb_Shape39" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:203;">
<a href="./Finance.html" target="_blank"><div id="Shape39"></div></a></div>
<div id="wb_Icon40" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:204;">
<a href="./Finance.html" target="_blank"><div id="Icon40"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text42" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:205;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Finance</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape40" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:206;">
<div id="Shape40"></div></div>
<div id="wb_Icon39" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:207;">
<a href="./HOME.html"><div id="Icon39"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text41" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:208;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Finance</strong></span></div>
</div>
</div>
<div id="RollOverLayer21" style="position:absolute;left:607px;top:15px;width:293px;height:158px;overflow:hidden;z-index:217">
<div class="hover">
<div id="wb_Shape41" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:209;">
<a href="./Nutrition-&-Detition.html" target="_blank"><div id="Shape41"></div></a></div>
<div id="wb_Icon42" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:210;">
<a href="./Nutrition-&-Detition.html" target="_blank"><div id="Icon42"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text44" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:211;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Nutrition &amp; Detition</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape42" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:212;">
<div id="Shape42"></div></div>
<div id="wb_Icon41" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:213;">
<a href="./HOME.html"><div id="Icon41"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text43" style="position:absolute;left:41px;top:103px;width:214px;height:18px;text-align:center;z-index:214;">
<span style="color:#00BFFF;font-family:Arial;font-size:16px;"><strong>Nutrition &amp; Detition</strong></span></div>
</div>
</div>
</div>
</div>
<div id="Layer6" style="position:relative;text-align:center;width:100%;height:199px;float:left;clear:left;display:block;z-index:287;">
<div id="Layer6_Container" style="width:970px;position:relative;margin-left:auto;margin-right:auto;text-align:left;">
<div id="RollOverLayer16" style="position:absolute;left:0px;top:15px;width:293px;height:158px;overflow:hidden;z-index:254">
<div class="hover">
<div id="wb_Shape31" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:236;">
<a href="./ENT.html" target="_blank"><div id="Shape31"></div></a></div>
<div id="wb_Icon32" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:237;">
<a href="./ENT.html" target="_blank"><div id="Icon32"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text32" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:238;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>ENT</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape32" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:239;">
<a href="./ENT.html"><div id="Shape32"></div></a></div>
<div id="wb_Icon31" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:240;">
<a href="./ENT.html" target="_blank"><div id="Icon31"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text31" style="position:absolute;left:39px;top:108px;width:214px;height:18px;text-align:center;z-index:241;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>ENT</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Dental.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Dental.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Dental</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Dental.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Dental.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Dental</strong></span></div>
</div>
</div>
<div id="RollOverLayer18" style="position:absolute;left:608px;top:15px;width:293px;height:158px;overflow:hidden;z-index:256">
<div class="hover">
<div id="wb_Shape35" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:248;">
<a href="./Others.html" target="_blank"><div id="Shape35"></div></a></div>
<div id="wb_Icon36" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:249;">
<a href="./Others.html" target="_blank"><div id="Icon36"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text36" style="position:absolute;left:41px;top:103px;width:214px;height:18px;text-align:center;z-index:250;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Others</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./psychiatric.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./psychiatric.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>psychiatric</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./psychiatric.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./psychiatric.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>psychiatric</strong></span></div>
</div>

</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./RDU.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./RDU.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>RDU</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./RDU.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./RDU.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>RDU</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Health Education.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Health Education.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Health Education</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Health Education.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Health Education.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Health Education</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./General practic.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./General practic.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>General practic</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./General practic.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./General practic.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>General practic</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Finance.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Finance.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Finance</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Finance.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Finance.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Finance</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Epi.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Epi.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Epi</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Epi.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Epi.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Epi</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Dermatology.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Dermatology.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Dermatology</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Dermatology.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Dermatology.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Dermatology</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Disability screening.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Disability screening.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Disability screening</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Disability screening.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Disability screening.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Disability screening</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Diabetes.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Diabetes.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Diabetes</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Diabetes.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Diabetes.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Diabetes</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Medical records.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Medical records.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Medical records</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Medical records.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Medical records.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Medical records</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./CPD.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./CPD.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>CPD</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./CPD.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./CPD.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>CPD</strong></span></div>
</div>
</div>
<div id="RollOverLayer17" style="position:absolute;left:302px;top:15px;width:293px;height:158px;overflow:hidden;z-index:255">
<div class="hover">
<div id="wb_Shape33" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:242;">
<a href="./Communuity health.html" target="_blank"><div id="Shape33"></div></a></div>
<div id="wb_Icon34" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:243;">
<a href="./Communuity health.html" target="_blank"><div id="Icon34"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text34" style="position:absolute;left:40px;top:103px;width:214px;height:18px;text-align:center;z-index:244;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Communuity health</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape34" style="position:absolute;left:13px;top:49px;width:268px;height:100px;z-index:245;">
<a href="./Communuity health.html" target="_blank"><div id="Shape34"></div></a></div>
<div id="wb_Icon33" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:246;">
<a href="./Communuity health.html" target="_blank"><div id="Icon33"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text33" style="position:absolute;left:40px;top:108px;width:214px;height:18px;text-align:center;z-index:247;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Communuity health</strong></span></div>
</div>
</div>
<div id="RollOverLayer18" style="position:absolute;left:608px;top:15px;width:293px;height:158px;overflow:hidden;z-index:256">
<div class="hover">
<div id="wb_Shape35" style="position:absolute;left:13px;top:48px;width:268px;height:93px;z-index:248;">
<a href="./Others.html" target="_blank"><div id="Shape35"></div></a></div>
<div id="wb_Icon36" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:249;">
<a href="./Others.html" target="_blank"><div id="Icon36"><i class="fa fa-folder-plus"></i></div></a></div>
<div id="wb_Text36" style="position:absolute;left:41px;top:103px;width:214px;height:18px;text-align:center;z-index:250;">
<span style="color:#FFFFFF;font-family:Arial;font-size:16px;"><strong>Others</strong></span></div>
</div>
<div class="default">
<div id="wb_Shape36" style="position:absolute;left:14px;top:48px;width:268px;height:100px;z-index:251;">
<a href="./Others.html" target="_blank"><div id="Shape36"></div></a></div>
<div id="wb_Icon35" style="position:absolute;left:107px;top:10px;width:36px;height:36px;text-align:center;z-index:252;">
<a href="./Others.html" target="_blank"><div id="Icon35"><i class="fa fa-folder-minus"></i></div></a></div>
<div id="wb_Text35" style="position:absolute;left:41px;top:103px;width:214px;height:18px;text-align:center;z-index:253;">
<span style="color:#0AABE1;font-family:Arial;font-size:16px;"><strong>Others</strong></span></div>
</div>
</div>
</div>
</div>
</body>
</html>
