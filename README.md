<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/>
<title>Glo – Look Good. Feel Good.</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,400&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600;9..40,700&display=swap" rel="stylesheet"/>
<style>
/* ═══════════════════════════════════════
   RESET & VARIABLES
═══════════════════════════════════════ */
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent;}
:root{
  /* Sky-blue palette replaces dark */
  --sky-deep:#3A7BD5;      /* main accent blue */
  --sky-mid:#5B9BD5;       /* mid blue */
  --sky-light:#DAEEFF;     /* lightest sky tint */
  --sky-pale:#EDF6FF;      /* near white blue */
  --sky-btn:#4A8FE0;       /* button blue */
  --sky-grad:linear-gradient(135deg,#5B9BD5,#3A7BD5);
  --sky-grad-soft:linear-gradient(160deg,#DAEEFF 0%,#B8DFFF 50%,#EDF6FF 100%);

  --gold:#C9A84C;--gold-l:#E8C97A;--gold-d:#A07830;
  --cream:#FAFCFF;         /* very slight blue-white */
  --white:#FFFFFF;
  --surface:#EDF6FF;       /* blue-tinted surface */
  --border:#C8E0F5;        /* blue-tinted border */
  --text:#1A2A3A;          /* deep navy text */
  --text-m:#4A6080;        /* mid blue-grey text */
  --muted:#7A96B0;
  --muted-l:#A8C4D8;
  --rose:#E07070;
  --green:#3DAA7A;
  --shadow:rgba(58,123,213,.1);
  --shadow-m:rgba(58,123,213,.18);
  --f-serif:'Cormorant Garamond',serif;
  --f-sans:'DM Sans',sans-serif;
}

html,body{
  height:100%;font-family:var(--f-sans);
  background:linear-gradient(135deg,#0A1628 0%,#1A3A5C 100%);
  display:flex;flex-direction:column;
  align-items:center;justify-content:center;min-height:100vh;
}

/* ═══════════════════════════════════════
   SHELL
═══════════════════════════════════════ */
#shell{
  width:390px;height:844px;background:var(--cream);
  border-radius:50px;overflow:hidden;position:relative;flex-shrink:0;
  box-shadow:0 40px 100px rgba(0,0,0,.6),0 0 0 10px #1A3A5C,0 0 0 12px #2A5080;
}
@media(max-width:430px){
  #shell{width:100vw;height:100svh;border-radius:0;box-shadow:none;}
}

/* ═══════════════════════════════════════
   SCREENS
═══════════════════════════════════════ */
.screen{
  position:absolute;inset:0;overflow-y:auto;overflow-x:hidden;
  scrollbar-width:none;background:var(--cream);
  opacity:0;pointer-events:none;transform:translateX(14px);
  transition:opacity .25s ease,transform .25s ease;
}
.screen::-webkit-scrollbar{display:none;}
.screen.active{opacity:1;pointer-events:all;transform:translateX(0);}

/* ═══════════════════════════════════════
   OVERLAY
═══════════════════════════════════════ */
#overlay{
  position:absolute;inset:0;z-index:300;
  overflow-y:auto;scrollbar-width:none;background:var(--cream);
  transform:translateX(100%);transition:transform .28s cubic-bezier(.4,0,.2,1);
}
#overlay::-webkit-scrollbar{display:none;}
#overlay.open{transform:translateX(0);}

/* ═══════════════════════════════════════
   BOTTOM NAV
═══════════════════════════════════════ */
#bnav{
  position:absolute;bottom:0;left:0;right:0;height:82px;
  background:var(--white);border-top:1px solid var(--border);
  display:flex;align-items:center;justify-content:space-around;
  padding:0 8px 18px;box-shadow:0 -6px 24px rgba(58,123,213,.08);z-index:200;
}
.ni{display:flex;flex-direction:column;align-items:center;gap:3px;padding:8px 12px;cursor:pointer;border-radius:12px;min-width:52px;}
.ni-ic{font-size:21px;color:var(--muted);transition:color .2s;}
.ni-lb{font-size:10px;color:var(--muted);font-weight:500;transition:color .2s;}
.ni.on .ni-ic,.ni.on .ni-lb{color:var(--sky-deep);}
.ni.on .ni-lb{font-weight:700;}

/* ═══════════════════════════════════════
   STATUS BAR
═══════════════════════════════════════ */
.sb{height:44px;display:flex;align-items:center;justify-content:space-between;padding:0 24px;font-size:12px;font-weight:600;flex-shrink:0;}
.sb::before{content:'9:41';}
.sb::after{content:'●●●';}
.sb-dark{color:var(--text);opacity:.55;}
.sb-light{color:rgba(255,255,255,.6);}
.sb-blue{color:var(--sky-deep);opacity:.7;}

/* ═══════════════════════════════════════
   TYPOGRAPHY
═══════════════════════════════════════ */
.serif{font-family:var(--f-serif);}
.h1{font-family:var(--f-serif);font-size:42px;font-weight:600;color:var(--white);line-height:1.05;}
.h2{font-family:var(--f-serif);font-size:28px;font-weight:600;color:var(--text);}
.h3{font-family:var(--f-serif);font-size:22px;font-weight:600;color:var(--text);}
.sec-title{font-family:var(--f-serif);font-size:20px;font-weight:600;color:var(--text);}
.text-m{color:var(--text-m);}
.text-sky{color:var(--sky-deep);}
.sm{font-size:13px;}
.link{font-size:13px;color:var(--sky-deep);font-weight:600;cursor:pointer;}
.label{font-size:12px;font-weight:600;color:var(--text);display:block;margin-bottom:6px;}
.field{margin-bottom:13px;}

/* ═══════════════════════════════════════
   BUTTONS
═══════════════════════════════════════ */
.btn{width:100%;border:none;border-radius:16px;padding:15px 20px;font-family:var(--f-sans);font-size:15px;font-weight:600;cursor:pointer;transition:transform .15s,opacity .15s;}
.btn:active{transform:scale(.97);}
.btn-sky{background:var(--sky-grad);color:var(--white);box-shadow:0 4px 20px rgba(58,123,213,.35);}
.btn-gold{background:linear-gradient(135deg,var(--gold-l),var(--gold));color:#1A2A3A;box-shadow:0 4px 18px rgba(201,168,76,.3);}
.btn-out{background:transparent;border:1.5px solid var(--sky-deep);color:var(--sky-deep);}
.btn-white{background:var(--white);color:var(--sky-deep);border:1.5px solid var(--border);}
.btn-ghost{background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.3);color:var(--white);font-size:14px;}
.btn-sm{border:none;border-radius:10px;padding:8px 16px;font-family:var(--f-sans);font-size:12px;font-weight:700;cursor:pointer;transition:transform .15s;}
.btn-sm:active{transform:scale(.96);}
.btn-sm-sky{background:var(--sky-grad);color:var(--white);}
.btn-sm-gold{background:linear-gradient(135deg,var(--gold-l),var(--gold));color:#1A2A3A;}
.btn-sm-white{background:var(--white);color:var(--sky-deep);border:1.5px solid var(--border);}
.btn-sm-muted{background:var(--surface);color:var(--muted);border:1px solid var(--border);}
.icon-btn{width:38px;height:38px;border-radius:12px;background:var(--surface);display:flex;align-items:center;justify-content:center;font-size:18px;cursor:pointer;transition:transform .15s;flex-shrink:0;position:relative;border:1px solid var(--border);}
.icon-btn:active{transform:scale(.92);}

/* ═══════════════════════════════════════
   INPUTS
═══════════════════════════════════════ */
.inp{width:100%;background:var(--white);border:1.5px solid var(--border);border-radius:14px;padding:13px 16px;font-family:var(--f-sans);font-size:15px;color:var(--text);outline:none;transition:border-color .2s;}
.inp:focus{border-color:var(--sky-deep);}
.inp::placeholder{color:var(--muted-l);}
.inp-sm{padding:10px 14px;font-size:14px;}
select.inp{appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%234A6080' stroke-width='1.5' fill='none'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 14px center;}
textarea.inp{resize:none;line-height:1.5;}

/* ═══════════════════════════════════════
   CARDS
═══════════════════════════════════════ */
.card{background:var(--white);border-radius:20px;box-shadow:0 2px 16px var(--shadow);overflow:hidden;border:1px solid var(--border);}
.pro-card{background:var(--white);border-radius:20px;overflow:hidden;box-shadow:0 4px 20px var(--shadow);cursor:pointer;transition:transform .2s;border:1px solid var(--border);}
.pro-card:active{transform:scale(.97);}
.product-card{background:var(--white);border-radius:18px;overflow:hidden;box-shadow:0 4px 16px var(--shadow);cursor:pointer;border:1px solid var(--border);}

/* ═══════════════════════════════════════
   BADGES & CHIPS
═══════════════════════════════════════ */
.badge{display:inline-block;border-radius:20px;padding:3px 9px;font-size:10px;font-weight:700;}
.bdg-sky{background:var(--sky-grad);color:var(--white);}
.bdg-gold{background:linear-gradient(135deg,var(--gold-l),var(--gold));color:#1A2A3A;}
.bdg-green{background:#E0F5EC;color:#2A8A5A;}
.bdg-blue{background:#DAEEFF;color:var(--sky-deep);}
.bdg-rose{background:#FFF0F0;color:var(--rose);}
.bdg-soft{background:var(--surface);color:var(--sky-deep);border:1px solid var(--border);}
.stars{color:#F0A030;font-size:12px;}
.chip{display:inline-flex;align-items:center;gap:5px;background:var(--white);border:1.5px solid var(--border);border-radius:40px;padding:7px 14px;font-size:13px;font-weight:500;color:var(--text);cursor:pointer;transition:all .2s;white-space:nowrap;box-shadow:0 2px 8px var(--shadow);}
.chip.on{background:var(--sky-deep);color:var(--white);border-color:var(--sky-deep);}
.chip-sm{padding:6px 12px;font-size:12px;}

/* ═══════════════════════════════════════
   TAB BAR
═══════════════════════════════════════ */
.tab-bar{display:flex;background:var(--surface);border-radius:14px;padding:4px;gap:2px;}
.tab{flex:1;padding:9px;text-align:center;border-radius:10px;font-size:12px;font-weight:500;color:var(--muted);cursor:pointer;transition:all .2s;}
.tab.on{background:var(--white);color:var(--sky-deep);font-weight:700;box-shadow:0 2px 8px var(--shadow);}

/* ═══════════════════════════════════════
   PROGRESS BAR
═══════════════════════════════════════ */
.progress-bar{height:4px;background:var(--border);border-radius:2px;overflow:hidden;}
.pbar-fill{height:100%;border-radius:2px;background:var(--sky-grad);transition:width .4s ease;}

/* ═══════════════════════════════════════
   SWIPE DOTS
═══════════════════════════════════════ */
.sdots{display:flex;gap:6px;justify-content:center;padding-bottom:14px;}
.sdot{width:6px;height:6px;border-radius:3px;background:rgba(255,255,255,.3);transition:all .3s;}
.sdot.on{width:20px;background:var(--white);}

/* ═══════════════════════════════════════
   AVATAR
═══════════════════════════════════════ */
.avatar{border-radius:50%;background:var(--sky-grad);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:600;flex-shrink:0;}
.av-lg{width:62px;height:62px;border-radius:22px;font-size:28px;}
.av-md{width:44px;height:44px;border-radius:14px;font-size:20px;}
.av-sm{width:36px;height:36px;border-radius:11px;font-size:16px;}

/* ═══════════════════════════════════════
   MISC HELPERS
═══════════════════════════════════════ */
.pb-nav{padding-bottom:96px;}
.ph{padding:0 20px;}
.row{display:flex;align-items:center;}
.row-between{display:flex;align-items:center;justify-content:space-between;}
.scroll-x{display:flex;gap:12px;overflow-x:auto;scrollbar-width:none;padding-bottom:4px;}
.scroll-x::-webkit-scrollbar{display:none;}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.divider{height:1px;background:var(--border);}
.heart{cursor:pointer;font-size:20px;transition:transform .2s;display:inline-block;}
.heart:active{transform:scale(1.3);}
.notif-dot{width:8px;height:8px;background:var(--rose);border-radius:50%;position:absolute;top:-2px;right:-2px;border:2px solid var(--white);}
.or-div{display:flex;align-items:center;gap:10px;margin:14px 0;}
.or-div::before,.or-div::after{content:'';flex:1;height:1px;background:var(--border);}
.or-div span{font-size:12px;color:var(--muted);}
.social-row{display:flex;gap:9px;margin-bottom:18px;}
.soc-btn{flex:1;background:var(--white);border:1.5px solid var(--border);border-radius:13px;padding:12px 6px;font-size:12px;font-weight:600;cursor:pointer;font-family:var(--f-sans);color:var(--text);transition:border-color .2s;}
.soc-btn:hover{border-color:var(--sky-deep);}
.flash-badge{background:var(--rose);border-radius:8px;padding:3px 8px;font-size:11px;color:#fff;font-weight:700;}

/* ═══════════════════════════════════════
   ANIMATIONS
═══════════════════════════════════════ */
@keyframes fadeUp{from{opacity:0;transform:translateY(14px);}to{opacity:1;transform:translateY(0);}}
@keyframes pulseBlue{0%,100%{box-shadow:0 0 0 0 rgba(58,123,213,.4);}50%{box-shadow:0 0 0 10px rgba(58,123,213,0);}}
@keyframes shimmer{0%{background-position:-400px 0;}100%{background-position:400px 0;}}
.fade-up{animation:fadeUp .45s ease both;}
.d1{animation-delay:.08s;}.d2{animation-delay:.16s;}.d3{animation-delay:.24s;}.d4{animation-delay:.32s;}

/* ═══════════════════════════════════════
   TOAST
═══════════════════════════════════════ */
#toast{
  position:absolute;bottom:100px;left:50%;
  transform:translateX(-50%) translateY(20px);
  background:var(--sky-deep);color:var(--white);
  padding:10px 20px;border-radius:12px;
  font-size:13px;font-weight:600;white-space:nowrap;
  opacity:0;transition:all .3s;z-index:999;pointer-events:none;
  box-shadow:0 4px 20px rgba(58,123,213,.4);
}
#toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

/* ═══════════════════════════════════════
   SPLASH SCREEN
═══════════════════════════════════════ */
#s-splash{background:var(--sky-grad-soft);}
.splash-blob-a{position:absolute;width:320px;height:320px;border-radius:50%;background:radial-gradient(rgba(91,155,213,.25),transparent 70%);top:-80px;right:-80px;pointer-events:none;}
.splash-blob-b{position:absolute;width:240px;height:240px;border-radius:50%;background:radial-gradient(rgba(201,168,76,.1),transparent 70%);bottom:80px;left:-60px;pointer-events:none;}
.splash-blob-c{position:absolute;width:160px;height:160px;border-radius:50%;background:radial-gradient(rgba(58,123,213,.15),transparent 70%);bottom:200px;right:-40px;pointer-events:none;}

/* ═══════════════════════════════════════
   ONBOARDING
═══════════════════════════════════════ */
#s-onboard{background:var(--sky-grad);}

/* ═══════════════════════════════════════
   HOME HEADER
═══════════════════════════════════════ */
.home-hdr{background:var(--sky-grad);padding:0 20px 22px;}
.home-hdr-soft{background:linear-gradient(160deg,#DAEEFF,#EDF6FF);padding:0 20px 22px;border-bottom:1px solid var(--border);}

/* ═══════════════════════════════════════
   MAP
═══════════════════════════════════════ */
.map-dot{position:absolute;width:14px;height:14px;background:var(--sky-deep);border-radius:50%;border:2.5px solid #fff;box-shadow:0 2px 8px rgba(58,123,213,.5);cursor:pointer;transform:translate(-50%,-50%);animation:pulseBlue 2s infinite;}
.map-you{position:absolute;width:16px;height:16px;background:#E07070;border-radius:50%;border:3px solid #fff;box-shadow:0 2px 8px rgba(224,112,112,.5);transform:translate(-50%,-50%);}
.map-ring{position:absolute;width:40px;height:40px;border-radius:50%;background:rgba(224,112,112,.1);border:1.5px solid rgba(224,112,112,.25);transform:translate(-50%,-50%);}

/* ═══════════════════════════════════════
   OVERLAY HEADERS
═══════════════════════════════════════ */
.ov-hdr{background:var(--white);padding:0 20px 14px;box-shadow:0 2px 8px var(--shadow);position:sticky;top:0;z-index:10;border-bottom:1px solid var(--border);}
.ov-hdr-sky{background:var(--sky-grad);padding:0 20px 22px;position:sticky;top:0;z-index:10;}
.ov-back{background:none;border:none;font-size:22px;cursor:pointer;padding:4px;line-height:1;color:var(--text);}
.ov-back-light{background:rgba(255,255,255,.2);border:none;width:34px;height:34px;border-radius:11px;color:#fff;font-size:18px;cursor:pointer;display:flex;align-items:center;justify-content:center;}

/* ═══════════════════════════════════════
   BOOKING SHELL
═══════════════════════════════════════ */
.bk-shell{display:flex;flex-direction:column;background:var(--cream);min-height:844px;}
.bk-hdr{background:var(--white);padding:0 20px 13px;box-shadow:0 2px 8px var(--shadow);flex-shrink:0;border-bottom:1px solid var(--border);}
.bk-body{flex:1;overflow-y:auto;padding:18px 20px;}
.bk-foot{padding:13px 20px 26px;background:var(--white);border-top:1px solid var(--border);flex-shrink:0;}

/* ═══════════════════════════════════════
   FAQ
═══════════════════════════════════════ */
.faq-item{background:var(--white);border-radius:13px;margin-bottom:9px;overflow:hidden;box-shadow:0 2px 6px var(--shadow);border:1px solid var(--border);}
.faq-q{padding:14px 16px;display:flex;justify-content:space-between;align-items:center;cursor:pointer;}
.faq-a{display:none;padding:0 16px 14px;font-size:13px;color:var(--text-m);line-height:1.6;border-top:1px solid var(--border);}
.star-ic{font-size:36px;cursor:pointer;opacity:.3;transition:opacity .2s;line-height:1;}
.star-ic.lit{opacity:1;}

/* ═══════════════════════════════════════
   CATEGORY PILL
═══════════════════════════════════════ */
.cat-pill{display:flex;flex-direction:column;align-items:center;gap:7px;cursor:pointer;flex-shrink:0;}
.cat-ic{width:60px;height:60px;border-radius:20px;display:flex;align-items:center;justify-content:center;font-size:26px;box-shadow:0 4px 12px var(--shadow);transition:transform .2s;border:1.5px solid var(--border);}
.cat-ic:active{transform:scale(.9);}
.cat-lb{font-size:10px;font-weight:600;color:var(--text-m);text-align:center;}

/* ═══════════════════════════════════════
   LOYALTY / PROFILE CARDS
═══════════════════════════════════════ */
.loyalty-card{background:var(--sky-grad);border-radius:20px;padding:18px;margin-bottom:14px;}
.ref-card{background:var(--surface);border-radius:16px;padding:14px;margin-bottom:16px;border:1.5px solid var(--border);}
</style>
</head>
<body>
<div id="shell">

<!-- ════════════════════════════════════════
     SPLASH
════════════════════════════════════════ -->
<div class="screen active" id="s-splash">
  <div class="splash-blob-a"></div>
  <div class="splash-blob-b"></div>
  <div class="splash-blob-c"></div>
  <div class="sb sb-blue"></div>
  <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;height:calc(100% - 44px);padding:0 32px;">
    <div style="display:flex;flex-direction:column;align-items:center;gap:12px;margin-bottom:28px;" class="fade-up">
      <div style="width:76px;height:76px;border-radius:26px;background:var(--sky-grad);display:flex;align-items:center;justify-content:center;font-size:36px;box-shadow:0 8px 32px rgba(58,123,213,.4);">✦</div>
      <div style="font-family:var(--f-serif);font-size:54px;font-weight:600;color:var(--sky-deep);line-height:1;letter-spacing:.5px;">Glo</div>
      <div style="font-size:11px;font-weight:600;color:var(--sky-mid);letter-spacing:3px;text-transform:uppercase;">Lifestyle &amp; Self-Care</div>
    </div>
    <div style="font-size:88px;margin-bottom:20px;" class="fade-up d1">✨</div>
    <p style="font-size:16px;color:var(--text-m);line-height:1.65;text-align:center;max-width:280px;margin-bottom:12px;" class="fade-up d2">Everything you need to <b style="color:var(--sky-deep);">look good</b> and <b style="color:var(--sky-deep);">feel good</b> — in one place.</p>
    <p style="font-size:13px;color:var(--muted);text-align:center;margin-bottom:36px;" class="fade-up d2">Book. Shop. Glow.</p>
    <div style="width:100%;display:flex;flex-direction:column;gap:11px;" class="fade-up d3">
      <button class="btn btn-sky" onclick="G.goTo('s-onboard')">Get Started — It's Free →</button>
      <button class="btn btn-out" onclick="G.goTo('s-login')">I already have an account</button>
    </div>
    <div style="margin-top:18px;font-size:11px;color:var(--muted);">🇿🇦 South Africa</div>
  </div>
</div>

<!-- ════════════════════════════════════════
     ONBOARDING
════════════════════════════════════════ -->
<div class="screen" id="s-onboard">
  <div style="position:absolute;width:280px;height:280px;border-radius:50%;background:rgba(255,255,255,.08);top:-80px;right:-80px;pointer-events:none;"></div>
  <div style="position:absolute;width:200px;height:200px;border-radius:50%;background:rgba(255,255,255,.06);bottom:120px;left:-60px;pointer-events:none;"></div>
  <div class="sb sb-light"></div>
  <div style="padding:6px 22px 0;display:flex;align-items:center;gap:8px;">
    <div style="width:32px;height:32px;border-radius:10px;background:rgba(255,255,255,.25);display:flex;align-items:center;justify-content:center;font-size:16px;">✦</div>
    <span style="font-family:var(--f-serif);font-size:24px;font-weight:600;color:var(--white);">Glo</span>
  </div>
  <div style="display:flex;flex-direction:column;align-items:center;justify-content:center;padding:20px 32px;text-align:center;gap:16px;height:calc(100% - 200px);">
    <div id="ob-emoji" style="font-size:86px;transition:all .3s;">🌟</div>
    <h1 id="ob-title" style="font-family:var(--f-serif);font-size:38px;font-weight:600;color:var(--white);line-height:1.1;">Discover Your<br>Next Look</h1>
    <p id="ob-sub" style="font-size:14px;color:rgba(255,255,255,.7);line-height:1.65;max-width:270px;">Find trusted hair, nail, barber, makeup, and grooming specialists near you — all in one app.</p>
  </div>
  <div class="sdots" id="ob-dots"><div class="sdot"></div><div class="sdot on"></div><div class="sdot"></div></div>
  <div style="padding:0 22px 34px;display:flex;flex-direction:column;gap:10px;">
    <button class="btn btn-gold" id="ob-btn" onclick="G.obNext()">Continue →</button>
    <button onclick="G.goTo('s-login')" style="background:none;border:none;color:rgba(255,255,255,.5);font-size:14px;cursor:pointer;font-family:var(--f-sans);">Skip for now</button>
  </div>
</div>

<!-- ════════════════════════════════════════
     LOGIN / SIGNUP
════════════════════════════════════════ -->
<div class="screen" id="s-login">
  <div style="position:absolute;top:0;left:0;right:0;height:200px;background:linear-gradient(160deg,var(--sky-light),#C8E0F5,rgba(237,246,255,0));border-radius:0 0 40px 40px;pointer-events:none;"></div>
  <div class="sb sb-blue"></div>
  <div style="position:relative;z-index:1;padding:6px 22px 0;overflow-y:auto;height:calc(100% - 44px);">
    <div style="display:flex;align-items:center;gap:10px;margin-bottom:22px;">
      <div style="width:44px;height:44px;border-radius:15px;background:var(--sky-grad);display:flex;align-items:center;justify-content:center;font-size:22px;box-shadow:0 4px 16px rgba(58,123,213,.3);">✦</div>
      <div>
        <div style="font-family:var(--f-serif);font-size:28px;font-weight:600;color:var(--sky-deep);line-height:1;">Glo</div>
        <div style="font-size:10px;color:var(--muted);letter-spacing:1.5px;">LIFESTYLE &amp; SELF-CARE</div>
      </div>
    </div>
    <h2 id="lg-head" style="font-family:var(--f-serif);font-size:28px;font-weight:600;color:var(--text);margin-bottom:4px;">Create account</h2>
    <p id="lg-sub" class="text-m sm" style="margin-bottom:18px;">Join thousands across South Africa</p>
    <div id="lg-role-wrap" style="margin-bottom:14px;">
      <div class="label">I'm here for…</div>
      <div class="tab-bar" id="lg-roles">
        <div class="tab on" onclick="Auth.roleSelect(this)">✨ Self-care</div>
        <div class="tab"    onclick="Auth.roleSelect(this)">💼 Events</div>
        <div class="tab"    onclick="Auth.roleSelect(this)">🎁 Gifting</div>
      </div>
    </div>
    <div id="lg-name-wrap" class="field"><label class="label">Full Name</label><input class="inp" id="inp-name" placeholder="e.g. Naledi Dlamini"/></div>
    <div class="field">
      <label class="label">Phone Number</label>
      <div style="position:relative;"><span style="position:absolute;left:14px;top:50%;transform:translateY(-50%);font-size:13px;color:var(--muted);pointer-events:none;">🇿🇦 +27</span><input class="inp" id="inp-phone" placeholder="82 000 0000" style="padding-left:78px;"/></div>
    </div>
    <div class="field"><label class="label">Email Address</label><input class="inp" id="inp-email" placeholder="you@email.com" type="email"/></div>
    <div class="field" id="lg-pw-wrap"><label class="label">Password</label><input class="inp" id="inp-pw" placeholder="Create a strong password" type="password"/></div>
    <div class="or-div"><span>or continue with</span></div>
    <div class="social-row">
      <button class="soc-btn" onclick="Auth.social('Google')">🔵 Google</button>
      <button class="soc-btn" onclick="Auth.social('Apple')">⚫ Apple</button>
      <button class="soc-btn" onclick="Auth.social('Facebook')">🔷 Facebook</button>
    </div>
    <button class="btn btn-sky" id="lg-cta" onclick="Auth.doLogin()" style="margin-bottom:12px;">Create Account →</button>
    <div style="text-align:center;font-size:13px;color:var(--muted);padding-bottom:30px;">
      <span id="lg-tog-txt">Already have an account? </span><span style="color:var(--sky-deep);font-weight:700;cursor:pointer;" onclick="Auth.toggleMode()" id="lg-tog">Sign in</span>
    </div>
  </div>
</div>

<!-- ════════════════════════════════════════
     HOME
════════════════════════════════════════ -->
<div class="screen" id="s-home">
  <div class="pb-nav">
    <div class="home-hdr">
      <div class="sb sb-light"></div>
      <div class="row-between" style="margin-bottom:14px;">
        <div>
          <div style="font-family:var(--f-serif);font-size:26px;font-weight:600;color:var(--white);">Glo ✦</div>
          <div style="font-size:12px;color:rgba(255,255,255,.65);">📍 Sandton, Johannesburg</div>
        </div>
        <div class="row" style="gap:8px;">
          <div style="position:relative;width:38px;height:38px;border-radius:12px;background:rgba(255,255,255,.2);display:flex;align-items:center;justify-content:center;cursor:pointer;" onclick="OV.open('notif')">🔔<div class="notif-dot" style="border-color:transparent;"></div></div>
          <div style="width:38px;height:38px;border-radius:12px;background:rgba(255,255,255,.25);display:flex;align-items:center;justify-content:center;font-size:18px;cursor:pointer;" onclick="G.navTo('profile')">👤</div>
        </div>
      </div>
      <!-- search -->
      <div style="background:rgba(255,255,255,.2);border-radius:15px;padding:12px 15px;display:flex;align-items:center;gap:9px;border:1px solid rgba(255,255,255,.3);cursor:pointer;" onclick="OV.open('search')">
        <span style="font-size:16px;">🔍</span>
        <span style="color:rgba(255,255,255,.7);font-size:14px;">Find specialists, services, styles…</span>
      </div>
    </div>

    <!-- tagline banner -->
    <div style="padding:18px 20px 0;">
      <div style="background:linear-gradient(135deg,var(--sky-pale),var(--white));border-radius:16px;padding:14px 18px;border:1.5px solid var(--border);display:flex;align-items:center;gap:14px;">
        <div>
          <div style="font-size:10px;font-weight:700;color:var(--sky-deep);letter-spacing:1px;margin-bottom:3px;">YOUR LIFESTYLE PLATFORM</div>
          <div style="font-family:var(--f-serif);font-size:19px;font-weight:600;color:var(--text);line-height:1.2;">Look good.<br>Feel good. Always.</div>
        </div>
        <div style="font-size:46px;margin-left:auto;">🌟</div>
      </div>
    </div>

    <!-- categories -->
    <div class="row-between ph" style="padding-top:20px;padding-bottom:10px;"><span class="sec-title">Services</span><span class="link" onclick="G.navTo('explore')">See all</span></div>
    <div class="scroll-x" style="padding:0 20px;" id="h-cats"></div>

    <!-- promo -->
    <div style="padding:18px 20px 0;" id="h-promo"></div>

    <!-- nearby -->
    <div class="row-between ph" style="padding-top:22px;padding-bottom:10px;"><span class="sec-title">Near You</span><span class="link" onclick="G.navTo('explore')">View all</span></div>
    <div class="scroll-x" style="padding:0 20px;" id="h-nearby"></div>

    <!-- for him section -->
    <div style="padding:22px 20px 0;">
      <div style="background:linear-gradient(135deg,#1A3A5C,#2A5C8A);border-radius:20px;padding:18px;position:relative;overflow:hidden;cursor:pointer;" onclick="G.filterExplore('Barber')">
        <div style="position:absolute;right:-10px;bottom:-10px;font-size:80px;opacity:.12;pointer-events:none;">💈</div>
        <div style="font-size:10px;color:rgba(255,255,255,.55);letter-spacing:1px;margin-bottom:3px;font-weight:600;">GROOMING FOR HIM</div>
        <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);margin-bottom:3px;">Sharp. Clean. Confident.</div>
        <p style="font-size:12px;color:rgba(255,255,255,.55);margin-bottom:12px;">Barbers · Fades · Beard Grooming · Dreads</p>
        <button class="btn-sm btn-sm-white">Book a Grooming Expert →</button>
      </div>
    </div>

    <!-- for her section -->
    <div style="padding:14px 20px 0;">
      <div style="background:linear-gradient(135deg,#2A4A7A,#3A6AAA);border-radius:20px;padding:18px;position:relative;overflow:hidden;cursor:pointer;" onclick="G.filterExplore('Hair')">
        <div style="position:absolute;right:-10px;bottom:-10px;font-size:80px;opacity:.12;pointer-events:none;">💄</div>
        <div style="font-size:10px;color:rgba(255,255,255,.55);letter-spacing:1px;margin-bottom:3px;font-weight:600;">BEAUTY FOR HER</div>
        <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);margin-bottom:3px;">Your Style. Your Way.</div>
        <p style="font-size:12px;color:rgba(255,255,255,.55);margin-bottom:12px;">Nails · Hair · Makeup · Lashes · Wigs</p>
        <button class="btn-sm btn-sm-white">Book a Beauty Expert →</button>
      </div>
    </div>

    <!-- trending -->
    <div class="row-between ph" style="padding-top:22px;padding-bottom:10px;"><span class="sec-title">Trending Now</span><span class="link">Explore</span></div>
    <div class="scroll-x" style="padding:0 20px;" id="h-trending"></div>

    <!-- group booking -->
    <div style="padding:22px 20px 0;">
      <div style="background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);border-radius:20px;padding:18px;position:relative;overflow:hidden;cursor:pointer;" onclick="OV.open('group-book')">
        <div style="position:absolute;right:0;bottom:0;font-size:72px;opacity:.1;pointer-events:none;">👥</div>
        <div style="font-size:10px;color:rgba(255,255,255,.6);letter-spacing:1px;margin-bottom:3px;font-weight:600;">EVENTS &amp; OCCASIONS</div>
        <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);margin-bottom:3px;">Book for a Group</div>
        <p style="font-size:12px;color:rgba(255,255,255,.5);margin-bottom:12px;">Weddings · Matric Dances · Graduations · Parties</p>
        <button class="btn-sm btn-sm-gold">Get a Group Quote →</button>
      </div>
    </div>

    <!-- top rated -->
    <div class="row-between ph" style="padding-top:22px;padding-bottom:10px;"><span class="sec-title">Top Specialists</span><span class="link" onclick="G.navTo('explore')">See all</span></div>
    <div id="h-toprated"></div>

    <!-- recently viewed -->
    <div id="h-recent-wrap" style="display:none;">
      <div class="row-between ph" style="padding-top:16px;padding-bottom:10px;"><span class="sec-title">Recently Viewed</span></div>
      <div class="scroll-x" style="padding:0 20px;" id="h-recent"></div>
    </div>
    <div style="height:8px;"></div>
  </div>
</div>

<!-- ════════════════════════════════════════
     EXPLORE
════════════════════════════════════════ -->
<div class="screen" id="s-explore">
  <div class="pb-nav">
    <div style="background:var(--white);padding:0 20px 14px;box-shadow:0 2px 8px var(--shadow);border-bottom:1px solid var(--border);">
      <div class="sb sb-blue"></div>
      <div class="row-between" style="margin-bottom:10px;">
        <div class="h3">Find Specialists</div>
        <div style="background:var(--surface);border-radius:10px;padding:7px 12px;font-size:12px;font-weight:600;color:var(--sky-deep);cursor:pointer;border:1px solid var(--border);" onclick="OV.open('map')">🗺️ Map</div>
      </div>
      <div style="background:var(--surface);border-radius:13px;padding:10px 14px;display:flex;align-items:center;gap:8px;margin-bottom:10px;cursor:pointer;border:1px solid var(--border);" onclick="OV.open('search')">
        <span>🔍</span><span style="font-size:14px;color:var(--muted-l);">Search by name, service, or style…</span>
      </div>
    </div>
    <div class="scroll-x" style="padding:10px 20px;" id="exp-cats"></div>
    <div class="scroll-x" style="padding:0 20px 8px;" id="exp-sort"></div>
    <div id="exp-list" style="padding:0 20px 10px;"></div>
  </div>
</div>

<!-- ════════════════════════════════════════
     SHOP
════════════════════════════════════════ -->
<div class="screen" id="s-shop">
  <div class="pb-nav">
    <div style="background:var(--white);padding:0 20px 14px;box-shadow:0 2px 8px var(--shadow);border-bottom:1px solid var(--border);">
      <div class="sb sb-blue"></div>
      <div class="row-between" style="margin-bottom:10px;">
        <div>
          <div class="h3">Self-Care Shop ✦</div>
          <div class="text-m sm">Your grooming &amp; care essentials</div>
        </div>
        <div class="row" style="gap:8px;">
          <div class="icon-btn" onclick="OV.open('wishlist')">❤️</div>
          <div class="icon-btn" style="position:relative;" onclick="OV.open('cart')">🛒<div class="notif-dot" id="cart-dot" style="display:none;"></div></div>
        </div>
      </div>
      <div style="background:var(--surface);border-radius:13px;padding:10px 14px;display:flex;align-items:center;gap:8px;cursor:pointer;border:1px solid var(--border);" onclick="OV.open('search')">
        <span>🔍</span><span style="font-size:14px;color:var(--muted-l);">Search products, brands…</span>
      </div>
    </div>
    <div style="padding:16px 20px 0;">
      <!-- hero banner -->
      <div style="background:var(--sky-grad);border-radius:20px;padding:18px;margin-bottom:16px;display:flex;align-items:center;justify-content:space-between;box-shadow:0 4px 20px rgba(58,123,213,.25);">
        <div>
          <div style="font-size:10px;color:rgba(255,255,255,.65);letter-spacing:1px;margin-bottom:3px;font-weight:600;">YOUR ROUTINE ESSENTIALS</div>
          <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);margin-bottom:3px;">Up to 40% Off</div>
          <div style="font-size:12px;color:rgba(255,255,255,.6);">Professional-grade products this week</div>
        </div>
        <div style="font-size:48px;">🛍️</div>
      </div>
      <div class="scroll-x" style="gap:7px;margin-bottom:14px;" id="shop-cats"></div>
      <div class="row" style="gap:8px;margin-bottom:12px;">
        <span class="sec-title" style="font-size:18px;">Flash Sale</span>
        <div class="flash-badge" id="flash-timer">⚡ 2:14:33</div>
      </div>
      <div class="grid2" id="shop-flash" style="margin-bottom:20px;"></div>
      <div class="sec-title" style="margin-bottom:12px;font-size:18px;">All Products</div>
      <div class="grid2" id="shop-all" style="margin-bottom:20px;"></div>
      <div style="background:linear-gradient(135deg,#1A3A5C,#2A5C8A);border-radius:20px;padding:18px;margin-bottom:20px;">
        <div style="font-family:var(--f-serif);font-size:20px;color:var(--white);margin-bottom:5px;">Sell on Glo Shop</div>
        <p style="font-size:13px;color:rgba(255,255,255,.5);margin-bottom:13px;line-height:1.5;">Join 200+ brands selling to self-care lovers across SA.</p>
        <button class="btn-sm btn-sm-white">Become a Partner →</button>
      </div>
    </div>
  </div>
</div>

<!-- ════════════════════════════════════════
     PROFILE
════════════════════════════════════════ -->
<div class="screen" id="s-profile">
  <div class="pb-nav">
    <div style="background:var(--sky-grad);padding:0 20px 22px;">
      <div class="sb sb-light"></div>
      <div class="row" style="gap:14px;margin-bottom:16px;">
        <div class="avatar av-lg">👤</div>
        <div>
          <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);" id="acc-name">Welcome!</div>
          <div style="font-size:12px;color:rgba(255,255,255,.55);">Member since 2024</div>
          <div class="row" style="gap:6px;margin-top:4px;">
            <span class="badge bdg-gold" style="font-size:9px;">Gold Member</span>
            <span style="font-size:10px;color:rgba(255,255,255,.45);" id="acc-pts">1,240 Glo Points</span>
          </div>
        </div>
      </div>
    </div>
    <div class="ph" style="padding-top:18px;">
      <!-- loyalty -->
      <div class="loyalty-card">
        <div class="row-between" style="margin-bottom:9px;">
          <div>
            <div style="font-size:10px;color:rgba(255,255,255,.6);letter-spacing:1px;">GLO LOYALTY</div>
            <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);" id="acc-loy">1,240 Points</div>
          </div>
          <span style="font-size:34px;">🎁</span>
        </div>
        <div class="progress-bar" style="background:rgba(255,255,255,.25);"><div class="pbar-fill" style="width:62%;background:rgba(255,255,255,.9);"></div></div>
        <div style="font-size:11px;color:rgba(255,255,255,.5);margin-top:5px;">760 points to Platinum status</div>
      </div>
      <!-- referral -->
      <div class="ref-card">
        <div class="row-between">
          <div>
            <div style="font-weight:700;font-size:14px;color:var(--text);">Refer &amp; Earn</div>
            <div class="text-m sm">Code: <b style="color:var(--sky-deep);" id="ref-code">GLO-XK92</b></div>
          </div>
          <button class="btn-sm btn-sm-sky" onclick="Profile.copyRef()">Copy</button>
        </div>
      </div>
      <div id="acc-menu"></div>
      <button class="btn btn-out" style="color:var(--rose);border-color:var(--rose);margin-top:8px;" onclick="Auth.signOut()">Sign Out</button>
    </div>
  </div>
</div>

<!-- ════════════════════════════════════════
     OVERLAY
════════════════════════════════════════ -->
<div id="overlay"></div>

<!-- ════════════════════════════════════════
     BOTTOM NAV
════════════════════════════════════════ -->
<nav id="bnav" style="display:none;">
  <div class="ni on" id="ni-home"    onclick="G.navTo('home')">   <span class="ni-ic">🏠</span><span class="ni-lb">Home</span></div>
  <div class="ni"    id="ni-explore" onclick="G.navTo('explore')"><span class="ni-ic">🔍</span><span class="ni-lb">Explore</span></div>
  <div class="ni"    id="ni-shop"    onclick="G.navTo('shop')">   <span class="ni-ic">🛍️</span><span class="ni-lb">Shop</span></div>
  <div class="ni"    id="ni-profile" onclick="G.navTo('profile')"><span class="ni-ic">👤</span><span class="ni-lb">Profile</span></div>
</nav>
<div id="toast"></div>
</div><!-- /shell -->

<script>

/* DATA */
const PROS=[{id:0,name:"Naledi Dlamini",spec:"Nail Specialist",rating:4.9,reviews:287,price:350,img:"💅",loc:"Sandton",dist:1.2,badge:"Top Rated",avail:true,cats:["Nails"],services:[{n:"Gel Nails",p:350,t:"60 min"},{n:"Acrylic Set",p:420,t:"90 min"},{n:"Nail Art",p:180,t:"45 min"},{n:"Pedicure",p:250,t:"60 min"}],packages:[{n:"Monthly Nail Care",p:900,inc:"2x gel manicures per month"},{n:"Bridal Nail Experience",p:1200,inc:"Bridal nails + pedicure + art"}],bio:"Certified nail specialist with 6 years of experience. Known for intricate nail art and long-lasting gel sets.",portfolio:["🌸","✨","💎","🌿"],promos:["10% off your first appointment","Free nail art on sets over R400"]},{id:1,name:"Thandiwe Mokoena",spec:"Hair Stylist & Braiding Expert",rating:4.8,reviews:412,price:550,img:"✂️",loc:"Rosebank",dist:2.4,badge:"Elite",avail:true,cats:["Hair","Braids"],services:[{n:"Box Braids",p:550,t:"3 hrs"},{n:"Knotless Braids",p:650,t:"4 hrs"},{n:"Natural Styles",p:380,t:"90 min"},{n:"Cut & Style",p:280,t:"60 min"}],packages:[{n:"Wedding Hair Experience",p:1500,inc:"Trial + Wedding day styling"},{n:"Monthly Braid Plan",p:1200,inc:"2x installs per month"}],bio:"Award-winning hair stylist and braiding expert. Known for flawless knotless braids.",portfolio:["🎀","🌟","💫","🎵"],promos:["Free wash with braids over R500"]},{id:2,name:"Kuhle Nkosi",spec:"Makeup Artist",rating:5.0,reviews:156,price:800,img:"💄",loc:"Melrose",dist:3.1,badge:"Verified",avail:false,cats:["Makeup"],services:[{n:"Bridal Makeup",p:1200,t:"2 hrs"},{n:"Editorial Look",p:950,t:"2 hrs"},{n:"Glam Look",p:800,t:"90 min"},{n:"Natural Look",p:500,t:"60 min"}],packages:[{n:"Bridal Party Experience",p:3500,inc:"Bride + 2 bridesmaids + trial"},{n:"Matric Dance Package",p:1000,inc:"Full glam + touch-up kit"}],bio:"Celebrity makeup artist with 8+ years in editorial and bridal makeup.",portfolio:["👑","💍","🌹","⭐"],promos:["Complimentary lashes with any glam appointment"]},{id:3,name:"Sipho Mthembu",spec:"Master Barber",rating:4.9,reviews:623,price:280,img:"🪒",loc:"Hyde Park",dist:0.8,badge:"Top Rated",avail:true,cats:["Barber"],services:[{n:"Fade",p:280,t:"45 min"},{n:"Shape-up",p:120,t:"20 min"},{n:"Beard Grooming",p:100,t:"20 min"},{n:"Full Groom",p:380,t:"60 min"}],packages:[{n:"Monthly Grooming Plan",p:700,inc:"2x fades + beard groom"},{n:"Matric Grooming Special",p:350,inc:"Fade + shape + beard design"}],bio:"Master barber with 10+ years of precision cutting. Specialist in fades and beard grooming.",portfolio:["✂️","🔥","💈","👊"],promos:["Complimentary beard groom with any haircut"]},{id:4,name:"Ayanda Zulu",spec:"Lash & Brow Specialist",rating:4.7,reviews:198,price:420,img:"👁️",loc:"Fourways",dist:4.2,badge:"Verified",avail:true,cats:["Lashes"],services:[{n:"Classic Lashes",p:420,t:"90 min"},{n:"Volume Lashes",p:580,t:"2 hrs"},{n:"Hybrid Set",p:500,t:"2 hrs"},{n:"Brow Lamination",p:350,t:"60 min"}],packages:[{n:"Lash & Brow Experience",p:750,inc:"Full lash set + brow lamination"},{n:"Matric Glam",p:600,inc:"Volume lashes + brow shaping"}],bio:"Lash and brow specialist certified by LVLUP Academy. Known for natural-looking results.",portfolio:["✨","🌙","💎","🌺"],promos:["20% off refills within 3 weeks"]},{id:5,name:"Zintle Mthethwa",spec:"Wig & Hair Installation Expert",rating:4.8,reviews:143,price:680,img:"👑",loc:"Bryanston",dist:3.6,badge:"Elite",avail:true,cats:["Wigs"],services:[{n:"Lace Front Install",p:680,t:"2 hrs"},{n:"Full Lace Install",p:850,t:"2.5 hrs"},{n:"Wig Customisation",p:400,t:"90 min"},{n:"Closure Install",p:550,t:"2 hrs"}],packages:[{n:"Matric Wig Experience",p:1200,inc:"Install + customisation + styling"},{n:"Bridal Wig Package",p:1800,inc:"2 installs + travel"}],bio:"Wig installation expert specialising in natural-looking HD lace installs.",portfolio:["👑","💎","🌟","✨"],promos:["Complimentary styling with every install"]},{id:6,name:"Amara Dube",spec:"Braiding & Locs Specialist",rating:4.6,reviews:89,price:480,img:"🎀",loc:"Midrand",dist:5.8,badge:"Rising Star",avail:true,cats:["Braids"],services:[{n:"Goddess Braids",p:480,t:"3 hrs"},{n:"Cornrows",p:300,t:"2 hrs"},{n:"Crochet Braids",p:420,t:"2.5 hrs"},{n:"Feed-in Braids",p:380,t:"2 hrs"}],packages:[{n:"Kids Braiding Plan",p:350,inc:"Cornrows or small twists"},{n:"Graduation Style",p:600,inc:"Braids + accessories + styling"}],bio:"Braiding and locs specialist trained in Durban and Johannesburg.",portfolio:["🎀","🌸","✨","💫"],promos:["10% off for first-time clients"]},{id:7,name:"Keanu Petersen",spec:"Barber & Locs Expert",rating:4.8,reviews:201,price:320,img:"💈",loc:"Randburg",dist:3.2,badge:"Verified",avail:true,cats:["Barber"],services:[{n:"Dreadlocks Maintenance",p:320,t:"90 min"},{n:"Fade & Design",p:300,t:"45 min"},{n:"Cornrows (Men)",p:280,t:"90 min"},{n:"Beard Sculpt",p:150,t:"30 min"}],packages:[{n:"Monthly Locs Plan",p:850,inc:"2x maintenance + beard groom"},{n:"Full Groom Experience",p:500,inc:"Locs + beard + shape-up"}],bio:"Specialist in dreadlock maintenance, cornrows, and precision barbering.",portfolio:["💈","🔥","✊","🌿"],promos:["Free beard sculpt with any locs service"]}];
const CATS=[{icon:"💅",name:"Nails",bg:"#FFF0F8"},{icon:"✂️",name:"Hair",bg:"#FFF8E8"},{icon:"🪒",name:"Barber",bg:"#EEF4FF"},{icon:"💄",name:"Makeup",bg:"#FFF0F0"},{icon:"👁️",name:"Lashes",bg:"#F0FFF8"},{icon:"🎀",name:"Braids",bg:"#FFF5F0"},{icon:"👑",name:"Wigs",bg:"#F5F0FF"},{icon:"💈",name:"Locs",bg:"#EDF6FF"}];
const PRODUCTS=[{id:0,name:"OPI Gel Polish Set",price:890,img:"💅",cat:"Nails",sold:234,badge:"Bestseller",desc:"12 long-lasting professional colours."},{id:1,name:"Dyson Blow Dryer",price:2100,img:"💇",cat:"Hair",sold:89,badge:"Premium",desc:"Salon-grade ionic technology."},{id:2,name:"Lash Adhesive Pro",price:180,img:"👁️",cat:"Lashes",sold:412,badge:"",desc:"Medical-grade bonding, latex-free."},{id:3,name:"24pc Makeup Brush Kit",price:650,img:"💄",cat:"Makeup",sold:178,badge:"New",desc:"Vegan synthetic fibres."},{id:4,name:"Beard Grooming Kit",price:480,img:"🪒",cat:"Grooming",sold:156,badge:"",desc:"Oil, balm, comb, and shaping tool set."},{id:5,name:"HD Lace Wig 22in",price:3200,img:"👑",cat:"Hair",sold:45,badge:"Premium",desc:"Transparent HD lace, natural hairline."},{id:6,name:"Braid Extensions 500g",price:280,img:"🎀",cat:"Hair",sold:320,badge:"",desc:"Kanekalon pre-stretched fibre."},{id:7,name:"Men's Skincare Set",price:560,img:"🧴",cat:"Grooming",sold:112,badge:"New",desc:"Face wash, moisturiser + SPF 50."},{id:8,name:"Nail Drill Machine",price:780,img:"⚡",cat:"Nails",sold:88,badge:"",desc:"35,000 RPM motor."},{id:9,name:"Curl Defining Cream",price:220,img:"🌀",cat:"Hair",sold:290,badge:"",desc:"Frizz-free definition, 48hr hold."},{id:10,name:"Setting Spray Pro",price:195,img:"💨",cat:"Makeup",sold:340,badge:"Bestseller",desc:"16-hour hold in any climate."},{id:11,name:"Dreadlock Wax",price:160,img:"💈",cat:"Grooming",sold:178,badge:"",desc:"Natural beeswax formula for locs."}];
const TRENDING=[{title:"Knotless Braids",likes:"12k",emoji:"💫",tag:"Braids",bg:"#1A3A5C",bg2:"#2A5C8A"},{title:"French Tip Gel",likes:"8.2k",emoji:"💅",tag:"Nails",bg:"#2A1A4A",bg2:"#4A2A7A"},{title:"Soft Glam",likes:"15k",emoji:"💄",tag:"Makeup",bg:"#3A1A2A",bg2:"#6A2A4A"},{title:"Low Fade",likes:"6.1k",emoji:"✂️",tag:"Barber",bg:"#0A1A2A",bg2:"#1A3A5C"},{title:"Volume Lashes",likes:"9.4k",emoji:"👁️",tag:"Lashes",bg:"#0A2A1A",bg2:"#1A4A2A"},{title:"HD Lace Install",likes:"7.3k",emoji:"👑",tag:"Wigs",bg:"#2A0A3A",bg2:"#4A1A6A"},{title:"Locs Retwist",likes:"5.8k",emoji:"💈",tag:"Locs",bg:"#1A2A0A",bg2:"#2A4A1A"}];
const FAQ_DATA=[{q:"How does booking work?",a:"Browse specialists, choose a service, pick a date and time, then pay securely through Glo. You get a confirmation instantly."},{q:"Can specialists come to my home?",a:"Yes! Most specialists offer home visits. A travel fee is added based on distance. You can also visit their studio."},{q:"How do I cancel an appointment?",a:"Profile → My Appointments → select appointment → Cancel. Free cancellation up to 24 hours before. Late cancellations may incur a 50% fee."},{q:"Are specialists verified?",a:"Every specialist goes through ID verification and a background check. Verified and Top Rated badges show on their profiles."},{q:"What payments are accepted?",a:"Visa, Mastercard, SnapScan, Capitec Pay, and Instant EFT. All payments secured and encrypted."},{q:"How does group booking work?",a:"Tap Book for a Group on the Home screen. Tell us your event, date, number of people and services needed. We send a quote within 2 hours."},{q:"How does the loyalty programme work?",a:"Earn 10 Glo Points for every R100 spent. Redeem for discounts. Gold at 1,000 points, Platinum at 2,000."},{q:"What are experience packages?",a:"Packages bundle multiple services at a better rate. Perfect for weddings, matric events, or regular routines."}];
const MAP_POS=[{t:"33%",l:"42%"},{t:"56%",l:"28%"},{t:"43%",l:"66%"},{t:"26%",l:"72%"},{t:"64%",l:"56%"},{t:"38%",l:"72%"},{t:"58%",l:"18%"},{t:"20%",l:"35%"}];
const PROMOS=[{title:"First Appointment Free",sub:"New members get R200 off their first experience",icon:"🎁",bg:"linear-gradient(135deg,var(--sky-deep),#2A5C8A)"},{title:"Wedding Season",sub:"Group experiences from R1,500",icon:"💍",bg:"linear-gradient(135deg,#2A1A4A,#4A2A7A)"},{title:"Refer & Earn R100",sub:"Share your code, earn on every friend who books",icon:"💸",bg:"linear-gradient(135deg,#0A2A1A,#1A4A2A)"}];

/* STORAGE */
const Store={
  get(k,d){try{return JSON.parse(localStorage.getItem('glo_'+k))??d;}catch{return d;}},
  set(k,v){try{localStorage.setItem('glo_'+k,JSON.stringify(v));}catch{}},
  getUser(){return this.get('user',null);},setUser(u){this.set('user',u);},
  getFavs(){return this.get('favs',[]);},isFav(id){return this.getFavs().includes(id);},
  toggleFav(id){const f=this.getFavs(),i=f.indexOf(id);i===-1?f.push(id):f.splice(i,1);this.set('favs',f);return i===-1;},
  getWish(){return this.get('wish',[]);},isWish(id){return this.getWish().includes(id);},
  toggleWish(id){const w=this.getWish(),i=w.indexOf(id);i===-1?w.push(id):w.splice(i,1);this.set('wish',w);return i===-1;},
  getCart(){return this.get('cart',[]);},
  addToCart(id){const c=this.getCart(),e=c.find(x=>x.id===id);e?e.qty++:c.push({id,qty:1});this.set('cart',c);},
  cartQty(id,d){const c=this.getCart(),i=c.find(x=>x.id===id);if(i){i.qty+=d;if(i.qty<=0)c.splice(c.indexOf(i),1);}this.set('cart',c);},
  clearCart(){this.set('cart',[]);},
  getBookings(){return this.get('bookings',[]);},
  addBooking(b){const l=this.getBookings();l.unshift(b);this.set('bookings',l);},
  getOrders(){return this.get('orders',[]);},
  addOrder(o){const l=this.getOrders();l.unshift(o);this.set('orders',l);},
  getReviews(id){return this.get('rev_'+id,[]);},
  addReview(id,r){const l=this.getReviews(id);l.unshift(r);this.set('rev_'+id,l);},
  getAddrs(){return this.get('addrs',[{label:'Home',addr:'123 Sandton Drive, Sandton 2196',icon:'🏠'},{label:'Work',addr:'45 Rivonia Rd, Sandton City 2128',icon:'💼'}]);},
  getRecent(){return this.get('recent',[]);},
  addRecent(id){let r=this.getRecent().filter(x=>x!==id);r.unshift(id);this.set('recent',r.slice(0,6));},
  addPts(n){const u=this.getUser()||{};u.pts=(u.pts||1240)+n;this.setUser(u);return u.pts;}
};
/* TOAST */
function toast(msg){const el=document.getElementById('toast');if(!el)return;el.textContent=msg;el.classList.add('show');clearTimeout(toast._t);toast._t=setTimeout(()=>el.classList.remove('show'),2800);}
/* CART / WISH helpers */
function addCart(id,btn){Store.addToCart(id);updateCartDot();if(btn){btn.textContent='✓';btn.style.background='var(--green)';setTimeout(()=>{btn.textContent='+';btn.style.background='var(--sky-grad)';},1200);}toast('Added to cart 🛒');}
function updateCartDot(){const d=document.getElementById('cart-dot');if(d)d.style.display=Store.getCart().length?'':'none';}
function quickFav(id,el){const a=Store.toggleFav(id);el.textContent=a?'❤️':'🤍';toast(a?'Saved to favourites ❤️':'Removed from favourites');}
function toggleWish(id,el){const a=Store.toggleWish(id);el.textContent=a?'❤️':'🤍';toast(a?'Added to wishlist ❤️':'Removed from wishlist');}

/* AUTH */
const Auth={
  _mode:'signup',
  roleSelect(el){document.querySelectorAll('#lg-roles .tab').forEach(t=>t.classList.remove('on'));el.classList.add('on');},
  toggleMode(){
    this._mode=this._mode==='signup'?'login':'signup';const isL=this._mode==='login';
    document.getElementById('lg-head').textContent=isL?'Welcome back':'Create account';
    document.getElementById('lg-sub').textContent=isL?'Sign in to your lifestyle account':'Join thousands across South Africa';
    document.getElementById('lg-role-wrap').style.display=isL?'none':'';
    document.getElementById('lg-name-wrap').style.display=isL?'none':'';
    document.getElementById('lg-pw-wrap').style.display=isL?'none':'';
    document.getElementById('lg-cta').textContent=isL?'Sign In →':'Create Account →';
    document.getElementById('lg-tog-txt').textContent=isL?'New to Glo? ':'Already have an account? ';
    document.getElementById('lg-tog').textContent=isL?'Sign up free':'Sign in';
  },
  social(p){const ref='GLO-'+Math.random().toString(36).substr(2,4).toUpperCase();Store.setUser({name:'User via '+p,email:p.toLowerCase()+'@social.com',pts:1240,ref});this._launch();},
  doLogin(){
    const name=document.getElementById('inp-name').value.trim()||'Lifestyle Member';
    const email=document.getElementById('inp-email').value.trim()||'user@glo.co.za';
    const ref='GLO-'+Math.random().toString(36).substr(2,4).toUpperCase();
    Store.setUser({name,email,pts:1240,ref});this._launch();
  },
  signOut(){Store.setUser(null);document.getElementById('bnav').style.display='none';G.goTo('s-splash');toast('Signed out. See you soon! 👋');},
  _launch(){
    document.getElementById('bnav').style.display='';
    initHome();initExplore();initShop();initProfile();
    G.goTo('s-home');G.setNav('home');
    const u=Store.getUser();const el=document.getElementById('acc-name');
    if(el&&u)el.textContent=u.name.split(' ')[0];
  }
};
const Profile={copyRef(){const u=Store.getUser()||{ref:'GLO-XXXX'};navigator.clipboard?.writeText(u.ref||'GLO-XXXX').catch(()=>{});toast('Code "'+( u.ref||'GLO-XXXX' )+'" copied! Share & earn R100 🎁');}};

/* APP CONTROLLER */
const G=(()=>{
  let cur='s-splash',_ob=1;
  const OB=[
    {emoji:'🌟',title:'Discover Your<br>Next Look',sub:'Find trusted hair, nail, barber, makeup, and grooming specialists near you.'},
    {emoji:'📍',title:'Specialists<br>Near You',sub:'Browse by location, rating, or service. Book same-day or ahead. Home visits available.'},
    {emoji:'✨',title:'Look Good.<br>Feel Good. Always.',sub:'Earn loyalty points and manage your entire self-care routine in one place.'}
  ];
  function goTo(id){
    document.getElementById(cur).classList.remove('active');
    document.getElementById(id).classList.add('active');
    cur=id;setTimeout(()=>document.getElementById(id).scrollTop=0,30);
  }
  function navTo(tab){
    OV.close();
    const map={home:'s-home',explore:'s-explore',shop:'s-shop',profile:'s-profile'};
    if(map[tab])goTo(map[tab]);setNav(tab);
  }
  function setNav(tab){
    document.querySelectorAll('.ni').forEach(n=>n.classList.remove('on'));
    const el=document.getElementById('ni-'+tab);if(el)el.classList.add('on');
  }
  function filterExplore(cat){setExpFilter(cat);navTo('explore');}
  function obNext(){
    _ob++;if(_ob>OB.length){goTo('s-login');return;}
    const s=OB[_ob-1];
    document.getElementById('ob-emoji').textContent=s.emoji;
    document.getElementById('ob-title').innerHTML=s.title;
    document.getElementById('ob-sub').textContent=s.sub;
    document.querySelectorAll('#ob-dots .sdot').forEach((d,i)=>d.classList.toggle('on',i===_ob-1));
    if(_ob===OB.length){const b=document.getElementById('ob-btn');b.textContent='Get Started →';b.onclick=()=>goTo('s-login');}
  }
  return{goTo,navTo,setNav,filterExplore,obNext};
})();

/* HOME SCREEN */
let _promoIdx=0,_promoTimer=null;
function initHome(){renderCats();renderPromo();renderNearby();renderTrending();renderTopRated();renderRecent();}
function renderCats(){
  const el=document.getElementById('h-cats');if(!el)return;
  el.innerHTML=CATS.map((c,i)=>`<div class="cat-pill" onclick="G.filterExplore('${c.name}')">
    <div class="cat-ic" style="background:${c.bg};${i===0?'border:2px solid var(--sky-deep);':''}">${c.icon}</div>
    <span class="cat-lb" style="${i===0?'color:var(--sky-deep);':''}">${c.name}</span></div>`).join('');
}
function renderPromo(){
  const el=document.getElementById('h-promo');if(!el)return;
  const draw=()=>{
    const s=PROMOS[_promoIdx];
    el.innerHTML=`<div style="background:${s.bg};border-radius:20px;padding:17px;position:relative;overflow:hidden;cursor:pointer;" onclick="toast('Offer applied! ✓')">
      <div style="position:absolute;right:-15px;top:-15px;font-size:75px;opacity:.1;">${s.icon}</div>
      <div style="font-size:10px;color:rgba(255,255,255,.65);letter-spacing:1px;margin-bottom:3px;font-weight:600;">EXCLUSIVE OFFER</div>
      <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);margin-bottom:3px;">${s.title}</div>
      <div style="font-size:12px;color:rgba(255,255,255,.55);margin-bottom:12px;">${s.sub}</div>
      <div class="row-between"><button class="btn-sm btn-sm-white" onclick="event.stopPropagation();toast('Offer applied! ✓')">Claim Now</button>
      <div style="display:flex;gap:5px;">${PROMOS.map((_,i)=>`<div style="width:${i===_promoIdx?18:6}px;height:6px;border-radius:3px;background:${i===_promoIdx?'rgba(255,255,255,.9)':'rgba(255,255,255,.3)'};transition:all .3s;"></div>`).join('')}</div></div></div>`;
  };
  draw();if(_promoTimer)clearInterval(_promoTimer);
  _promoTimer=setInterval(()=>{_promoIdx=(_promoIdx+1)%PROMOS.length;draw();},4000);
}
function _proCard(p){
  return`<div class="pro-card" style="width:190px;flex-shrink:0;" onclick="OV.openPro(${p.id})">
    <div style="height:110px;background:${p.avail?'linear-gradient(135deg,var(--sky-deep),#2A5C8A)':'linear-gradient(135deg,#888,#aaa)'};display:flex;align-items:center;justify-content:center;font-size:50px;position:relative;">
      ${p.img}
      <div style="position:absolute;bottom:6px;left:8px;"><span class="badge bdg-gold" style="font-size:9px;">${p.badge}</span></div>
      <div class="heart" id="fh-${p.id}" style="position:absolute;top:6px;right:8px;font-size:18px;" onclick="event.stopPropagation();quickFav(${p.id},this)">${Store.isFav(p.id)?'❤️':'🤍'}</div>
      ${!p.avail?'<div style="position:absolute;inset:0;background:rgba(0,0,0,.45);display:flex;align-items:center;justify-content:center;"><span style="color:#fff;font-size:10px;font-weight:600;">Unavailable</span></div>':''}
    </div>
    <div style="padding:10px 11px;">
      <div style="font-weight:700;font-size:13px;color:var(--text);">${p.name}</div>
      <div style="font-size:11px;color:var(--text-m);margin-bottom:7px;">${p.spec}</div>
      <div class="row-between">
        <div class="row" style="gap:3px;"><span class="stars">⭐</span><span style="font-size:12px;font-weight:700;color:var(--text);">${p.rating}</span><span style="font-size:10px;color:var(--muted);">(${p.reviews})</span></div>
        <span style="font-size:12px;font-weight:700;color:var(--sky-deep);">R${p.price}</span>
      </div>
      <div style="font-size:10px;color:var(--muted);margin-top:3px;">📍 ${p.dist}km away</div>
    </div>
  </div>`;
}
function renderNearby(){const el=document.getElementById('h-nearby');if(!el)return;el.innerHTML=PROS.map(_proCard).join('');}
function renderTrending(){
  const el=document.getElementById('h-trending');if(!el)return;
  el.innerHTML=TRENDING.map(t=>`<div style="width:120px;flex-shrink:0;cursor:pointer;" onclick="G.filterExplore('${t.tag}')">
    <div style="height:120px;border-radius:16px;background:linear-gradient(135deg,${t.bg},${t.bg2});display:flex;align-items:center;justify-content:center;font-size:50px;margin-bottom:7px;position:relative;">
      ${t.emoji}<div style="position:absolute;bottom:5px;right:5px;background:rgba(0,0,0,.5);border-radius:7px;padding:2px 5px;font-size:9px;color:rgba(255,255,255,.8);">❤️ ${t.likes}</div></div>
    <div style="font-size:12px;font-weight:600;color:var(--text);">${t.title}</div>
    <div style="font-size:10px;color:var(--muted);">${t.tag}</div></div>`).join('');
}
function renderTopRated(){
  const el=document.getElementById('h-toprated');if(!el)return;
  el.innerHTML=PROS.slice(0,5).map(p=>`
    <div style="margin:0 20px 10px;background:var(--white);border-radius:15px;padding:13px;display:flex;gap:12px;align-items:center;cursor:pointer;box-shadow:0 2px 10px var(--shadow);border:1px solid var(--border);" onclick="OV.openPro(${p.id})">
      <div style="width:52px;height:52px;border-radius:15px;background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);display:flex;align-items:center;justify-content:center;font-size:26px;flex-shrink:0;">${p.img}</div>
      <div style="flex:1;">
        <div style="font-weight:700;font-size:13px;color:var(--text);">${p.name}</div>
        <div style="font-size:11px;color:var(--text-m);margin-bottom:3px;">${p.spec}</div>
        <div class="row" style="gap:5px;"><span class="stars" style="font-size:10px;">⭐</span><span style="font-size:11px;font-weight:700;color:var(--text);">${p.rating}</span><span class="badge bdg-blue" style="font-size:9px;">📍${p.dist}km</span></div>
      </div>
      <div style="text-align:right;">
        <div style="font-weight:800;font-size:14px;color:var(--sky-deep);">R${p.price}</div>
        <div style="font-size:10px;color:var(--muted);">from</div>
        <div style="font-size:10px;color:${p.avail?'var(--green)':'var(--rose)'};font-weight:600;margin-top:2px;">${p.avail?'● Available':'● Unavailable'}</div>
      </div>
    </div>`).join('');
}
function renderRecent(){
  const rv=Store.getRecent(),wrap=document.getElementById('h-recent-wrap'),row=document.getElementById('h-recent');
  if(!wrap||!row)return;
  if(!rv.length){wrap.style.display='none';return;}
  wrap.style.display='';
  row.innerHTML=rv.map(id=>{const p=PROS.find(x=>x.id===id);if(!p)return'';
    return`<div style="width:110px;flex-shrink:0;cursor:pointer;text-align:center;" onclick="OV.openPro(${p.id})">
      <div style="width:100%;height:90px;border-radius:14px;background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);display:flex;align-items:center;justify-content:center;font-size:38px;margin-bottom:6px;">${p.img}</div>
      <div style="font-size:11px;font-weight:600;color:var(--text);">${p.name.split(' ')[0]}</div>
      <div style="font-size:10px;color:var(--sky-deep);">R${p.price}</div></div>`;}).join('');
}

/* EXPLORE */
let _expF='All',_expS='rating';
function initExplore(){renderExpCats();renderExpSort();renderExpList();}
function setExpFilter(f){_expF=f;renderExpCats();renderExpList();}
function setExpSort(s){_expS=s;renderExpSort();renderExpList();}
function renderExpCats(){
  const el=document.getElementById('exp-cats');if(!el)return;
  el.innerHTML=['All',...CATS.map(c=>c.name)].map(n=>{
    const c=CATS.find(x=>x.name===n);const lbl=n==='All'?'✦ All':(c?c.icon+' '+n:n);
    return`<div class="chip chip-sm ${n===_expF?'on':''}" onclick="setExpFilter('${n}')">${lbl}</div>`;}).join('');
}
function renderExpSort(){
  const el=document.getElementById('exp-sort');if(!el)return;
  el.innerHTML=[{v:'rating',l:'⭐ Top Rated'},{v:'dist',l:'📍 Nearest'},{v:'price_asc',l:'💰 Price ↑'},{v:'price_desc',l:'💰 Price ↓'}]
    .map(s=>`<div class="chip chip-sm ${s.v===_expS?'on':''}" onclick="setExpSort('${s.v}')">${s.l}</div>`).join('');
}
function renderExpList(){
  const el=document.getElementById('exp-list');if(!el)return;
  let list=_expF==='All'?[...PROS]:PROS.filter(p=>p.cats.includes(_expF)||p.cats.some(c=>c.startsWith(_expF)));
  if(_expS==='rating')list.sort((a,b)=>b.rating-a.rating);
  else if(_expS==='dist')list.sort((a,b)=>a.dist-b.dist);
  else if(_expS==='price_asc')list.sort((a,b)=>a.price-b.price);
  else list.sort((a,b)=>b.price-a.price);
  el.innerHTML=list.length?list.map(p=>`
    <div style="background:var(--white);border-radius:16px;padding:14px;margin-bottom:11px;display:flex;gap:13px;align-items:center;cursor:pointer;box-shadow:0 2px 10px var(--shadow);border:1px solid var(--border);" onclick="OV.openPro(${p.id})">
      <div style="width:64px;height:64px;border-radius:18px;background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);display:flex;align-items:center;justify-content:center;font-size:30px;flex-shrink:0;position:relative;">
        ${p.img}${!p.avail?'<div style="position:absolute;inset:0;background:rgba(0,0,0,.4);border-radius:18px;display:flex;align-items:center;justify-content:center;"><span style="font-size:9px;color:#fff;font-weight:600;">Busy</span></div>':''}
      </div>
      <div style="flex:1;">
        <div class="row-between"><div style="font-weight:700;font-size:14px;color:var(--text);">${p.name}</div>
          <div class="heart" id="fe-${p.id}" onclick="event.stopPropagation();quickFav(${p.id},this)">${Store.isFav(p.id)?'❤️':'🤍'}</div></div>
        <div style="font-size:12px;color:var(--text-m);margin-bottom:4px;">${p.spec}</div>
        <div class="row" style="gap:6px;flex-wrap:wrap;">
          <span class="badge bdg-sky" style="font-size:9px;">${p.badge}</span>
          <span style="font-size:12px;">⭐ ${p.rating}</span>
          <span style="font-size:11px;color:var(--muted);">(${p.reviews})</span>
          <span class="badge bdg-blue" style="font-size:9px;">📍${p.dist}km</span>
        </div>
      </div>
      <div style="text-align:right;flex-shrink:0;">
        <div style="font-weight:800;font-size:15px;color:var(--sky-deep);">R${p.price}</div>
        <div style="font-size:10px;color:var(--muted);">from</div>
        <div style="font-size:10px;color:${p.avail?'var(--green)':'var(--rose)'};font-weight:600;margin-top:2px;">${p.avail?'● Open':'● Busy'}</div>
      </div>
    </div>`).join('')
    :`<div style="text-align:center;padding:50px 20px;color:var(--muted);"><div style="font-size:40px;margin-bottom:12px;">🔍</div><div style="font-size:15px;font-weight:600;color:var(--text);">No specialists found</div><div style="font-size:13px;margin-top:6px;">Try a different category</div></div>`;
}
/* SHOP */
let _shopF='All';
function initShop(){renderShopCats();renderShopProds();updateCartDot();startFlash();}
function renderShopCats(){
  const el=document.getElementById('shop-cats');if(!el)return;
  const cats=['All',...new Set(PRODUCTS.map(p=>p.cat))];
  el.innerHTML=cats.map(n=>`<div class="chip chip-sm ${n===_shopF?'on':''}" onclick="setShopFilter('${n}')">${n}</div>`).join('');
}
function setShopFilter(f){_shopF=f;renderShopCats();renderShopProds();}
function _prodCard(p){
  return`<div class="product-card" onclick="OV.openProduct(${p.id})">
    <div style="height:100px;background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);display:flex;align-items:center;justify-content:center;font-size:46px;position:relative;">
      ${p.img}<div class="heart" style="position:absolute;top:5px;right:8px;font-size:16px;" onclick="event.stopPropagation();toggleWish(${p.id},this)">${Store.isWish(p.id)?'❤️':'🤍'}</div>
    </div>
    <div style="padding:9px 11px;">
      ${p.badge?`<div style="font-size:10px;color:var(--sky-deep);font-weight:700;margin-bottom:2px;">${p.badge}</div>`:'<div style="height:14px;"></div>'}
      <div style="font-weight:700;font-size:12px;color:var(--text);margin-bottom:3px;line-height:1.3;">${p.name}</div>
      <div class="row" style="gap:3px;margin-bottom:7px;"><span style="font-size:10px;">⭐ 4.8</span><span style="font-size:10px;color:var(--muted);">(${p.sold})</span></div>
      <div class="row-between"><span style="font-weight:800;font-size:14px;color:var(--text);">R${p.price}</span>
        <button id="cb-${p.id}" onclick="event.stopPropagation();addCart(${p.id},this)" style="width:26px;height:26px;border-radius:8px;background:var(--sky-grad);color:#fff;border:none;font-size:15px;cursor:pointer;display:flex;align-items:center;justify-content:center;">+</button>
      </div>
    </div>
  </div>`;
}
function renderShopProds(){
  const filtered=_shopF==='All'?PRODUCTS:PRODUCTS.filter(p=>p.cat===_shopF);
  const f=document.getElementById('shop-flash');const a=document.getElementById('shop-all');
  if(f)f.innerHTML=PRODUCTS.slice(0,4).map(_prodCard).join('');
  if(a)a.innerHTML=filtered.map(_prodCard).join('');
}
let _flashInt=null;
function startFlash(){
  if(_flashInt)clearInterval(_flashInt);let s=2*3600+14*60+33;
  _flashInt=setInterval(()=>{s--;if(s<0)s=3600;const h=Math.floor(s/3600),m=Math.floor((s%3600)/60),sc=s%60;const el=document.getElementById('flash-timer');if(el)el.textContent=`⚡ ${h}:${String(m).padStart(2,'0')}:${String(sc).padStart(2,'0')}`;},1000);
}
/* PROFILE */
function initProfile(){
  const u=Store.getUser()||{name:'Member',pts:1240,ref:'GLO-XXXX'};
  const n=document.getElementById('acc-name');if(n)n.textContent=u.name.split(' ')[0];
  const p=document.getElementById('acc-pts');if(p)p.textContent=(u.pts||1240)+' Glo Points';
  const l=document.getElementById('acc-loy');if(l)l.textContent=(u.pts||1240)+' Points';
  const r=document.getElementById('ref-code');if(r)r.textContent=u.ref||'GLO-XXXX';
  renderAccMenu();
}
function renderAccMenu(){
  const el=document.getElementById('acc-menu');if(!el)return;
  const items=[
    {icon:'📅',label:'My Appointments',sub:'View upcoming & past bookings',fn:"OV.open('my-bookings')"},
    {icon:'❤️',label:'Saved Specialists',sub:'Your favourite professionals',fn:"OV.open('favourites')"},
    {icon:'📍',label:'Saved Addresses',sub:'Home, work & more',fn:"OV.open('addresses')"},
    {icon:'🛍️',label:'Order History',sub:'Past shop purchases',fn:"OV.open('order-history')"},
    {icon:'🎁',label:'Refer & Earn',sub:'Get R100 per referral',fn:"OV.open('referral')"},
    {icon:'🛡️',label:'Safety & Verification',sub:'ID verified ✓',fn:"OV.open('safety')"},
    {icon:'❓',label:'Help & FAQ',sub:'Self-care tips & FAQs',fn:"OV.open('faq')"},
    {icon:'⚙️',label:'Settings',sub:'Notifications, privacy, account',fn:"OV.open('settings')"}
  ];
  el.innerHTML=items.map(i=>`
    <div style="background:var(--white);border-radius:13px;padding:13px 15px;margin-bottom:8px;display:flex;gap:13px;align-items:center;cursor:pointer;box-shadow:0 2px 6px var(--shadow);border:1px solid var(--border);" onclick="${i.fn}">
      <div style="width:38px;height:38px;border-radius:12px;background:var(--surface);display:flex;align-items:center;justify-content:center;font-size:19px;border:1px solid var(--border);">${i.icon}</div>
      <div style="flex:1;"><div style="font-weight:600;font-size:13px;color:var(--text);">${i.label}</div><div style="font-size:11px;color:var(--text-m);">${i.sub}</div></div>
      <span style="color:var(--muted);font-size:17px;">›</span>
    </div>`).join('');
}

/* OVERLAY SYSTEM */
const OV=(()=>{
  let _pid=null,_bk={},_stars=0;
  function open(type,data){const ov=document.getElementById('overlay');ov.innerHTML=_build(type,data);ov.classList.add('open');ov.scrollTop=0;}
  function close(){const ov=document.getElementById('overlay');ov.classList.remove('open');setTimeout(()=>ov.innerHTML='',300);}
  function openPro(id){_pid=id;Store.addRecent(id);setTimeout(renderRecent,100);open('pro-profile');}
  function openProduct(id){open('product',id);}

  const backBtn=`<button style="background:none;border:none;font-size:22px;cursor:pointer;padding:4px;line-height:1;color:var(--text);" onclick="OV.close()">←</button>`;
  const backLight=`<button style="background:rgba(255,255,255,.2);border:none;width:34px;height:34px;border-radius:11px;color:#fff;font-size:18px;cursor:pointer;display:flex;align-items:center;justify-content:center;" onclick="OV.close()">←</button>`;
  const hdr=t=>`<div style="background:var(--white);padding:0 20px 14px;box-shadow:0 2px 8px var(--shadow);position:sticky;top:0;z-index:10;border-bottom:1px solid var(--border);"><div class="sb sb-blue"></div><div class="row" style="gap:10px;">${backBtn}<div style="font-family:var(--f-serif);font-size:20px;font-weight:600;color:var(--text);">${t}</div></div></div>`;
  const hdrSky=t=>`<div style="background:var(--sky-grad);padding:0 20px 22px;position:sticky;top:0;z-index:10;"><div class="sb sb-light"></div><div class="row" style="gap:10px;">${backLight}<div style="font-family:var(--f-serif);font-size:22px;color:var(--white);">${t}</div></div></div>`;

  function _build(type,data){
    switch(type){
      case 'pro-profile': return _pro();
      case 'booking':     return _booking();
      case 'group-book':  return _group();
      case 'cart':        return _cart();
      case 'wishlist':    return _wish();
      case 'product':     return _prod(data);
      case 'my-bookings': return _myBk();
      case 'favourites':  return _favs();
      case 'addresses':   return _addrs();
      case 'order-history':return _orders();
      case 'referral':    return _ref();
      case 'faq':         return _faq();
      case 'notif':       return _notif();
      case 'search':      return _search();
      case 'map':         return _map();
      case 'safety':      return _safety();
      case 'settings':    return _settings();
      case 'review':      return _review(data);
      default: return `${hdr(type)}<div style="padding:40px;text-align:center;color:var(--muted);">Coming soon!</div>`;
    }
  }

  /* PRO PROFILE */
  function _ppContent(tab,p,revs){
    if(tab==='services')return p.services.map(s=>`<div style="background:var(--white);border-radius:13px;padding:13px 15px;margin-bottom:9px;display:flex;align-items:center;justify-content:space-between;border:1.5px solid var(--border);cursor:pointer;" onclick="toast('${s.n} selected')"><div><div style="font-weight:600;font-size:14px;color:var(--text);">${s.n}</div><div style="font-size:11px;color:var(--muted);">⏱ ${s.t}</div></div><div style="text-align:right;"><div style="font-weight:700;font-size:14px;color:var(--sky-deep);">R${s.p}</div><div style="font-size:10px;color:var(--muted);">home / studio</div></div></div>`).join('');
    if(tab==='packages')return p.packages.map(pk=>`<div style="background:var(--sky-grad);border-radius:13px;padding:15px;margin-bottom:9px;"><div style="font-family:var(--f-serif);font-size:17px;color:var(--white);margin-bottom:3px;">${pk.n}</div><div style="font-size:12px;color:rgba(255,255,255,.65);margin-bottom:9px;">Includes: ${pk.inc}</div><div class="row-between"><div style="font-weight:800;font-size:18px;color:var(--white);">R${pk.p}</div><button class="btn-sm btn-sm-white" onclick="toast('Package selected!')">Select</button></div></div>`).join('');
    if(tab==='portfolio')return`<div class="grid2" style="gap:9px;">${p.portfolio.map(e=>`<div style="aspect-ratio:1;background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:48px;">${e}</div>`).join('')}<div style="aspect-ratio:1;background:var(--surface);border-radius:14px;display:flex;align-items:center;justify-content:center;border:2px dashed var(--border);flex-direction:column;gap:5px;cursor:pointer;" onclick="toast('Full portfolio coming soon!')"><span style="font-size:26px;">📷</span><span style="font-size:11px;color:var(--muted);">View all</span></div></div>`;
    if(tab==='reviews')return`<div><div class="row-between" style="margin-bottom:12px;"><span style="font-weight:700;font-size:14px;color:var(--text);">${revs.length} Reviews</span><button class="btn-sm btn-sm-sky" onclick="OV.open('review',${p.id})">Write Review</button></div>${revs.map(r=>`<div style="background:var(--white);border-radius:13px;padding:13px;margin-bottom:10px;box-shadow:0 2px 8px var(--shadow);border:1px solid var(--border);"><div class="row" style="gap:9px;margin-bottom:7px;"><div class="avatar av-sm">👤</div><div style="flex:1;"><div style="font-weight:600;font-size:13px;color:var(--text);">${r.name}</div><div class="stars">${'⭐'.repeat(r.stars)}</div></div><div style="font-size:11px;color:var(--muted);">${r.date}</div></div><p style="font-size:13px;color:var(--text-m);line-height:1.5;">${r.text}</p></div>`).join('')}</div>`;
    return`<p style="font-size:14px;color:var(--text-m);line-height:1.7;margin-bottom:14px;">${p.bio}</p>${["💳 Card & mobile wallet","🏠 Home visits available","🏪 Studio visits available","🛡️ Background verified","📱 Responds within 1 hour"].map(i=>`<div style="font-size:13px;color:var(--text);margin-bottom:8px;">${i}</div>`).join('')}`;
  }
  function ppTab(tab,el){
    const p=PROS[_pid];const revs=Store.getReviews(_pid).length?Store.getReviews(_pid):[{name:"Lebo M.",stars:5,text:"Absolutely incredible! Results lasted 3 weeks.",date:"2 days ago"},{name:"Thandi K.",stars:5,text:"So professional. Already booked again!",date:"1 week ago"}];
    document.querySelectorAll('#pp-tabs .tab').forEach(t=>t.classList.remove('on'));el.classList.add('on');
    document.getElementById('pp-content').innerHTML=_ppContent(tab,p,revs);
  }
  function _pro(){
    const p=PROS[_pid];const isFav=Store.isFav(_pid);
    const revs=Store.getReviews(_pid).length?Store.getReviews(_pid):[{name:"Lebo M.",stars:5,text:"Absolutely incredible! Results lasted 3 weeks.",date:"2 days ago"},{name:"Thandi K.",stars:5,text:"So professional and talented. Already booked again!",date:"1 week ago"},{name:"Ayanda N.",stars:4,text:"Highly skilled. Long-lasting results every time!",date:"2 weeks ago"}];
    return`<div style="padding-bottom:90px;">
      <div style="height:220px;background:linear-gradient(135deg,var(--sky-deep),#2A5C8A);display:flex;align-items:center;justify-content:center;font-size:88px;position:relative;">
        ${p.img}
        <div style="position:absolute;top:0;left:0;right:0;"><div class="sb sb-light"></div>
          <div class="row-between" style="padding:0 14px;">
            ${backLight}
            <div class="row" style="gap:7px;">
              <div class="heart" id="fav-ov-${p.id}" style="width:34px;height:34px;border-radius:11px;background:rgba(255,255,255,.2);display:flex;align-items:center;justify-content:center;font-size:17px;" onclick="OV.toggleFav(${p.id})">${isFav?'❤️':'🤍'}</div>
              <div style="width:34px;height:34px;border-radius:11px;background:rgba(255,255,255,.2);display:flex;align-items:center;justify-content:center;cursor:pointer;" onclick="toast('Link copied!')">↗</div>
            </div>
          </div>
        </div>
        <div style="position:absolute;bottom:8px;left:12px;"><span class="badge bdg-gold" style="font-size:9px;">${p.badge}</span></div>
        ${!p.avail?'<div style="position:absolute;inset:0;background:rgba(0,0,0,.45);display:flex;align-items:center;justify-content:center;"><span style="color:#fff;font-size:13px;font-weight:600;">Currently Unavailable</span></div>':''}
      </div>
      <div style="padding:17px 20px 0;">
        <div class="row-between" style="margin-bottom:6px;">
          <div><div style="font-family:var(--f-serif);font-size:26px;font-weight:600;color:var(--text);">${p.name}</div><div style="font-size:13px;color:var(--text-m);">${p.spec}</div></div>
          <div style="text-align:right;"><div style="font-family:var(--f-serif);font-size:24px;font-weight:600;color:var(--sky-deep);">R${p.price}</div><div style="font-size:10px;color:var(--muted);">from</div></div>
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:8px;margin-bottom:13px;">
          ${[['⭐',p.rating,'Rating'],['💬',p.reviews,'Reviews'],['📅','5+','Yrs Exp'],['',p.avail?'Open':'Busy','Status']].map(([ic,v,l])=>`<div style="background:var(--surface);border-radius:12px;padding:10px;text-align:center;border:1px solid var(--border);"><div style="font-size:16px;font-weight:800;color:${l==='Status'?(p.avail?'var(--green)':'var(--rose)'):'var(--sky-deep)'};">${v}</div><div style="font-size:13px;">${ic}</div><div style="font-size:9px;color:var(--muted);">${l}</div></div>`).join('')}
        </div>
        <div class="row" style="gap:7px;margin-bottom:13px;">
          <div style="flex:1;background:var(--sky-pale);border-radius:11px;padding:9px 11px;display:flex;gap:5px;align-items:center;border:1px solid var(--border);"><span>📍</span><span style="font-size:11px;color:var(--sky-deep);">${p.loc} · ${p.dist}km</span></div>
          <div style="flex:1;background:#E0F5EC;border-radius:11px;padding:9px 11px;display:flex;gap:5px;align-items:center;border:1px solid #A0E0C0;"><span>🛡️</span><span style="font-size:11px;color:var(--green);">ID Verified</span></div>
        </div>
        ${p.promos.length?`<div style="background:var(--sky-pale);border-radius:12px;padding:11px;margin-bottom:13px;border:1.5px solid var(--border);"><div style="font-size:11px;font-weight:700;color:var(--sky-deep);margin-bottom:4px;">🏷️ CURRENT OFFERS</div>${p.promos.map(pr=>`<div style="font-size:12px;color:var(--text-m);margin-bottom:2px;">✓ ${pr}</div>`).join('')}</div>`:''}
        <div class="tab-bar" id="pp-tabs" style="margin-bottom:16px;">
          <div class="tab on" onclick="OV.ppTab('services',this)">Services</div>
          <div class="tab"    onclick="OV.ppTab('packages',this)">Packages</div>
          <div class="tab"    onclick="OV.ppTab('portfolio',this)">Portfolio</div>
          <div class="tab"    onclick="OV.ppTab('reviews',this)">Reviews</div>
        </div>
        <div id="pp-content">${_ppContent('services',p,revs)}</div>
      </div>
      <div style="position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:390px;background:var(--white);padding:13px 18px 24px;border-top:1px solid var(--border);display:flex;gap:10px;z-index:400;">
        <button style="width:44px;height:44px;border-radius:14px;background:var(--surface);border:1.5px solid var(--border);font-size:20px;cursor:pointer;" onclick="toast('Chat coming soon!')">💬</button>
        <button class="btn btn-sky" style="flex:1;" onclick="OV.startBooking(${p.id})" ${!p.avail?'disabled style="opacity:.5;"':''}>Book Appointment</button>
      </div>
    </div>`;
  }
  function toggleFav(id){const a=Store.toggleFav(id);const btn=document.getElementById('fav-ov-'+id);if(btn)btn.innerHTML=a?'❤️':'🤍';const h=document.getElementById('fh-'+id);if(h)h.innerHTML=a?'❤️':'🤍';toast(a?'Saved ❤️':'Removed from favourites');}

  /* BOOKING */
  function startBooking(id){_pid=id;_bk={step:1,day:0,time:null,type:'home',confirmed:false};open('booking');}
  function _booking(){
    if(_bk.confirmed)return _bookDone();
    const p=PROS[_pid];const{step,day,time,type}=_bk;
    const days=['Mon','Tue','Wed','Thu','Fri','Sat'],dates=['9','10','11','12','13','14'],times=['09:00','10:00','11:00','12:00','14:00','15:00','16:00','17:00'];
    return`<div style="display:flex;flex-direction:column;background:var(--cream);min-height:844px;">
      <div style="background:var(--white);padding:0 20px 13px;box-shadow:0 2px 8px var(--shadow);flex-shrink:0;border-bottom:1px solid var(--border);">
        <div class="sb sb-blue"></div>
        <div class="row" style="gap:10px;margin-bottom:10px;">
          <button style="background:none;border:none;font-size:22px;cursor:pointer;color:var(--text);" onclick="${step>1?'OV.bkBack()':'OV.close()'}">←</button>
          <div style="flex:1;"><div style="font-family:var(--f-serif);font-size:19px;font-weight:600;color:var(--text);">Book Appointment</div><div style="font-size:11px;color:var(--text-m);">${p.name} · ${p.spec}</div></div>
          <span style="font-size:12px;color:var(--muted);">${step}/3</span>
        </div>
        <div style="height:4px;background:var(--border);border-radius:2px;overflow:hidden;"><div style="height:100%;border-radius:2px;background:var(--sky-grad);width:${(step/3)*100}%;transition:width .4s;"></div></div>
        <div class="row-between" style="margin-top:5px;">${['Date & Time','Location','Payment'].map((s,i)=>`<span style="font-size:9px;color:${step>i?'var(--sky-deep)':'var(--muted)'};font-weight:${step>i?700:400};">${s}</span>`).join('')}</div>
      </div>
      <div style="flex:1;overflow-y:auto;padding:18px 20px;">
        ${step===1?`<div>
          <div style="font-family:var(--f-serif);font-size:20px;font-weight:600;color:var(--text);margin-bottom:13px;">Choose a Date</div>
          <div style="display:flex;gap:9px;overflow-x:auto;margin-bottom:20px;padding-bottom:2px;">
            ${days.map((d,i)=>`<div style="min-width:50px;text-align:center;cursor:pointer;" onclick="OV.bkDay(${i})">
              <div style="font-size:10px;color:var(--muted);margin-bottom:5px;font-weight:500;">${d}</div>
              <div style="width:50px;height:50px;border-radius:15px;background:${day===i?'var(--sky-grad)':'var(--white)'};display:flex;align-items:center;justify-content:center;font-size:17px;font-weight:700;color:${day===i?'#fff':'var(--text)'};border:1.5px solid ${day===i?'transparent':'var(--border)'};box-shadow:${day===i?'0 4px 12px rgba(58,123,213,.3)':'none'};transition:all .2s;">${dates[i]}</div>
            </div>`).join('')}
          </div>
          <div style="font-family:var(--f-serif);font-size:20px;font-weight:600;color:var(--text);margin-bottom:13px;">Choose a Time</div>
          <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:9px;">
            ${times.map(t=>`<div style="text-align:center;padding:11px 6px;border-radius:11px;background:${time===t?'var(--sky-grad)':'var(--white)'};color:${time===t?'#fff':'var(--text)'};border:1.5px solid ${time===t?'transparent':'var(--border)'};cursor:pointer;font-size:13px;font-weight:600;box-shadow:${time===t?'0 4px 12px rgba(58,123,213,.3)':'none'};transition:all .2s;" onclick="OV.bkTime('${t}')">${t}</div>`).join('')}
          </div>
        </div>`:step===2?`<div>
          <div style="font-family:var(--f-serif);font-size:20px;font-weight:600;color:var(--text);margin-bottom:13px;">Appointment Type</div>
          ${[{t:'home',ic:'🏠',tit:'Home Visit',sub:'Specialist comes to you',fee:'+R70 travel fee'},{t:'salon',ic:'🏪',tit:'Studio Visit',sub:"Visit the specialist's studio",fee:'No travel fee'}].map(o=>`
          <div style="background:${type===o.t?'var(--sky-grad)':'var(--white)'};border-radius:15px;padding:14px;margin-bottom:10px;cursor:pointer;border:1.5px solid ${type===o.t?'transparent':'var(--border)'};box-shadow:${type===o.t?'0 4px 16px rgba(58,123,213,.3)':'none'};transition:all .2s;" onclick="OV.bkType('${o.t}')">
            <div class="row" style="gap:13px;">
              <div style="width:50px;height:50px;border-radius:13px;background:${type===o.t?'rgba(255,255,255,.2)':'var(--surface)'};display:flex;align-items:center;justify-content:center;font-size:24px;">${o.ic}</div>
              <div style="flex:1;">
                <div style="font-weight:700;font-size:14px;color:${type===o.t?'#fff':'var(--text)'};">${o.tit}</div>
                <div style="font-size:12px;color:${type===o.t?'rgba(255,255,255,.65)':'var(--text-m)'};">${o.sub}</div>
                <div style="font-size:11px;color:${type===o.t?'rgba(255,255,255,.8)':'var(--green)'};font-weight:600;margin-top:2px;">${o.fee}</div>
              </div>
              <div style="width:20px;height:20px;border-radius:10px;border:2px solid ${type===o.t?'#fff':'var(--border)'};display:flex;align-items:center;justify-content:center;">${type===o.t?'<div style="width:9px;height:9px;border-radius:5px;background:#fff;"></div>':''}</div>
            </div>
          </div>`).join('')}
          ${type==='home'?`<div style="margin-top:14px;"><div style="font-family:var(--f-serif);font-size:18px;font-weight:600;color:var(--text);margin-bottom:10px;">Your Address</div><input class="inp" placeholder="123 Sandton Drive, Sandton" style="margin-bottom:8px;"/><input class="inp" placeholder="Apartment / Unit (optional)"/></div>`:''}
        </div>`:_bkPay(p)}
      </div>
      <div style="padding:13px 20px 26px;background:var(--white);border-top:1px solid var(--border);flex-shrink:0;">
        <button class="btn btn-sky" onclick="OV.bkNext()" ${step===1&&!time?'style="opacity:.5;pointer-events:none;"':''}>
          ${step===3?`Confirm & Pay R${type==='home'?p.price+70:p.price}`:'Continue →'}
        </button>
      </div>
    </div>`;
  }
  function _bkPay(p){
    const{type,day}=_bk;const total=type==='home'?p.price+70:p.price;
    const days=['Mon','Tue','Wed','Thu','Fri','Sat'],dates=['9','10','11','12','13','14'];
    return`<div>
      <div style="font-family:var(--f-serif);font-size:20px;font-weight:600;color:var(--text);margin-bottom:13px;">Summary</div>
      <div style="background:var(--white);border-radius:15px;padding:15px;margin-bottom:16px;box-shadow:0 2px 10px var(--shadow);border:1px solid var(--border);">
        <div class="row" style="gap:11px;margin-bottom:12px;padding-bottom:12px;border-bottom:1px solid var(--border);">
          <div style="width:46px;height:46px;border-radius:13px;background:var(--sky-grad);display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0;">${p.img}</div>
          <div><div style="font-weight:700;font-size:13px;color:var(--text);">${p.name}</div><div style="font-size:11px;color:var(--text-m);">${p.services[0].n} · ${type==='home'?'Home Visit':'Studio Visit'}</div><div style="font-size:11px;color:var(--text-m);">${days[day]}, ${dates[day]} Jun · ${_bk.time}</div></div>
        </div>
        ${[['Service',`R${p.price}`],['Travel Fee',type==='home'?'R70':'Free'],['Platform Fee','R25'],['Total',`R${total}`]].map(([l,v],i)=>`
        <div style="display:flex;justify-content:space-between;padding:6px 0;${i<3?'border-bottom:1px solid var(--border);':''}">
          <span style="font-size:13px;color:${i===3?'var(--text)':'var(--muted)'};font-weight:${i===3?700:400};">${l}</span>
          <span style="font-size:13px;font-weight:${i===3?800:500};color:${i===3?'var(--sky-deep)':'var(--text)'};">${v}</span>
        </div>`).join('')}
      </div>
      <div style="font-family:var(--f-serif);font-size:18px;font-weight:600;color:var(--text);margin-bottom:11px;">Payment Method</div>
      ${[{ic:"💳",tit:"Visa •••• 4521",sub:"Expires 03/28",sel:true},{ic:"📱",tit:"SnapScan",sub:"Mobile wallet"},{ic:"🏦",tit:"Instant EFT",sub:"Capitec / FNB"}].map((m,i)=>`
      <div style="background:${i===0?'var(--sky-grad)':'var(--white)'};border-radius:13px;padding:13px;margin-bottom:9px;cursor:pointer;border:1.5px solid ${i===0?'transparent':'var(--border)'};display:flex;gap:11px;align-items:center;box-shadow:${i===0?'0 4px 14px rgba(58,123,213,.25)':'none'};" onclick="toast('Payment method selected')">
        <div style="font-size:24px;">${m.ic}</div>
        <div style="flex:1;"><div style="font-weight:600;font-size:13px;color:${i===0?'#fff':'var(--text)'};">${m.tit}</div><div style="font-size:11px;color:${i===0?'rgba(255,255,255,.6)':'var(--muted)'};">${m.sub}</div></div>
        ${i===0?'<span style="color:#fff;font-size:16px;">✓</span>':''}
      </div>`).join('')}
    </div>`;
  }
  function _bookDone(){
    const p=PROS[_pid];const{day,time,type}=_bk;
    const days=['Mon','Tue','Wed','Thu','Fri','Sat'],dates=['9','10','11','12','13','14'];
    const total=`R${type==='home'?p.price+70:p.price}`;
    Store.addBooking({id:Date.now(),proId:p.id,proName:p.name,proImg:p.img,svc:p.services[0].n,date:`${days[day]}, ${dates[day]} Jun`,time:time||'10:00',type,price:total,status:'confirmed'});
    const pts=Store.addPts(50);initProfile();
    return`<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;padding:36px 28px;text-align:center;min-height:844px;background:var(--cream);">
      <div style="width:96px;height:96px;border-radius:50%;background:var(--sky-grad);display:flex;align-items:center;justify-content:center;font-size:42px;margin-bottom:22px;box-shadow:0 8px 28px rgba(58,123,213,.4);" class="fade-up">✓</div>
      <div style="font-family:var(--f-serif);font-size:32px;font-weight:600;color:var(--text);margin-bottom:7px;" class="fade-up d1">Appointment Confirmed!</div>
      <p style="font-size:13px;color:var(--text-m);margin-bottom:7px;line-height:1.6;" class="fade-up d2">Your appointment with <strong>${p.name}</strong> is confirmed.</p>
      <div style="background:var(--sky-pale);border-radius:10px;padding:7px 16px;margin-bottom:22px;border:1px solid var(--border);" class="fade-up d2"><span style="font-size:12px;color:var(--sky-deep);font-weight:600;">+50 Glo Points earned · Total: ${pts} 🎁</span></div>
      <div style="background:var(--white);border-radius:18px;padding:18px;width:100%;margin-bottom:24px;box-shadow:0 4px 18px var(--shadow);border:1px solid var(--border);" class="fade-up d3">
        ${[['📅 Date',`${days[day]}, ${dates[day]} Jun`],['🕐 Time',time||'10:00'],['📍 Type',type==='home'?'Home Visit':'Studio Visit'],['💳 Total',total]].map(([l,v])=>`<div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border);"><span style="font-size:13px;color:var(--muted);">${l}</span><span style="font-size:13px;font-weight:600;color:var(--text);">${v}</span></div>`).join('')}
      </div>
      <button class="btn btn-sky" style="margin-bottom:10px;" onclick="OV.close();G.navTo('profile');OV.open('my-bookings')">View My Appointments</button>
      <button class="btn btn-out" onclick="OV.close()">Back to Home</button>
    </div>`;
  }
  function bkDay(i){_bk.day=i;open('booking');}
  function bkTime(t){_bk.time=t;open('booking');}
  function bkType(t){_bk.type=t;open('booking');}
  function bkBack(){_bk.step--;open('booking');}
  function bkNext(){if(_bk.step<3){_bk.step++;open('booking');}else{_bk.confirmed=true;open('booking');}}

  /* GROUP BOOKING */
  function _group(){
    const events=['Wedding','Matric Dance','Birthday Party','Corporate Event','Photoshoot','Baby Shower','Graduation'];
    const svcs=['Nails','Hair','Makeup','Braids','Lashes','Wig Install','Barber','Beard Grooming','Locs'];
    return`<div style="padding-bottom:30px;">${hdrSky('Group Experience')}
      <div style="padding:20px;">
        <div style="background:var(--surface);border-radius:16px;padding:16px;margin-bottom:14px;border:1.5px solid var(--border);">
          <div style="font-weight:700;font-size:14px;color:var(--text);margin-bottom:12px;">Event Details</div>
          <div style="margin-bottom:10px;"><label class="label">Occasion</label><select class="inp inp-sm"><option value="">Select occasion type</option>${events.map(e=>`<option>${e}</option>`).join('')}</select></div>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:9px;margin-bottom:10px;">
            <div><label class="label">Date</label><input class="inp inp-sm" type="date"/></div>
            <div><label class="label">Time</label><input class="inp inp-sm" type="time"/></div>
          </div>
          <div style="margin-bottom:10px;"><label class="label">Number of People</label>
            <div class="row" style="flex-wrap:wrap;gap:8px;" id="grp-cnt">
              ${[1,2,3,4,5,'6+','10+','20+'].map((n,i)=>`<div style="width:52px;height:38px;border-radius:10px;background:${i===1?'var(--sky-grad)':'var(--white)'};color:${i===1?'#fff':'var(--text)'};border:1.5px solid ${i===1?'transparent':'var(--border)'};display:flex;align-items:center;justify-content:center;font-size:13px;font-weight:700;cursor:pointer;transition:all .2s;box-shadow:${i===1?'0 4px 12px rgba(58,123,213,.3)':'none'};" onclick="OV.grpPick(this)">${n}</div>`).join('')}
            </div>
          </div>
          <div><label class="label">Venue / Location</label><input class="inp" placeholder="Venue name or address"/></div>
        </div>
        <div style="background:var(--surface);border-radius:16px;padding:16px;margin-bottom:14px;border:1.5px solid var(--border);">
          <div style="font-weight:700;font-size:14px;color:var(--text);margin-bottom:10px;">Services Needed</div>
          <div class="row" style="flex-wrap:wrap;gap:7px;">${svcs.map(s=>`<div class="chip chip-sm" onclick="this.classList.toggle('on')">${s}</div>`).join('')}</div>
        </div>
        <div style="margin-bottom:14px;"><label class="label">Special Requests</label><textarea class="inp" placeholder="Any specific requirements, theme, or notes for the team…" style="height:80px;"></textarea></div>
        <div style="background:var(--sky-grad);border-radius:16px;padding:16px;margin-bottom:16px;box-shadow:0 4px 16px rgba(58,123,213,.25);">
          <div style="font-size:11px;color:rgba(255,255,255,.65);margin-bottom:5px;">ESTIMATED INVESTMENT</div>
          <div style="font-family:var(--f-serif);font-size:22px;color:var(--white);">From R1,500</div>
          <div style="font-size:12px;color:rgba(255,255,255,.6);">Personalised quote within 2 hours</div>
        </div>
        <button class="btn btn-sky" onclick="OV.submitGrp()">Submit Request →</button>
      </div>
    </div>`;
  }
  function grpPick(el){document.querySelectorAll('#grp-cnt > div').forEach(d=>{d.style.background='var(--white)';d.style.color='var(--text)';d.style.borderColor='var(--border)';d.style.boxShadow='none';});el.style.background='var(--sky-grad)';el.style.color='#fff';el.style.borderColor='transparent';el.style.boxShadow='0 4px 12px rgba(58,123,213,.3)';}
  function submitGrp(){toast('Request submitted! We will contact you within 2 hours 🎉');setTimeout(close,1500);}

  /* CART */
  function _cart(){
    const cart=Store.getCart();const items=cart.map(ci=>({...PRODUCTS.find(p=>p.id===ci.id),qty:ci.qty})).filter(x=>x.name);
    const total=items.reduce((s,i)=>s+i.price*i.qty,0);
    return`<div style="padding-bottom:${items.length?100:30}px;">${hdr('My Cart')}
      <div style="padding:16px 20px;">
        ${!items.length?`<div style="text-align:center;padding:50px 20px;color:var(--muted);"><div style="font-size:52px;margin-bottom:12px;">🛒</div><div style="font-size:16px;font-weight:600;color:var(--text);">Your cart is empty</div><button class="btn-sm btn-sm-sky" style="margin-top:14px;" onclick="OV.close();G.navTo('shop')">Start Shopping</button></div>`:
        `${items.map(item=>`<div style="background:var(--white);border-radius:14px;padding:13px;margin-bottom:10px;display:flex;gap:12px;align-items:center;box-shadow:0 2px 8px var(--shadow);border:1px solid var(--border);">
          <div style="width:56px;height:56px;border-radius:12px;background:var(--sky-grad);display:flex;align-items:center;justify-content:center;font-size:28px;flex-shrink:0;">${item.img}</div>
          <div style="flex:1;"><div style="font-weight:700;font-size:13px;color:var(--text);">${item.name}</div><div style="font-size:11px;color:var(--text-m);">${item.cat}</div></div>
          <div style="display:flex;flex-direction:column;align-items:flex-end;gap:7px;">
            <div style="font-weight:800;font-size:14px;color:var(--sky-deep);">R${item.price*item.qty}</div>
            <div class="row" style="gap:8px;align-items:center;">
              <div style="width:24px;height:24px;border-radius:7px;background:var(--surface);display:flex;align-items:center;justify-content:center;font-size:14px;cursor:pointer;font-weight:700;border:1px solid var(--border);" onclick="OV.cQty(${item.id},-1)">−</div>
              <span style="font-size:13px;font-weight:700;color:var(--text);">${item.qty}</span>
              <div style="width:24px;height:24px;border-radius:7px;background:var(--surface);display:flex;align-items:center;justify-content:center;font-size:14px;cursor:pointer;font-weight:700;border:1px solid var(--border);" onclick="OV.cQty(${item.id},1)">+</div>
            </div>
          </div>
        </div>`).join('')}
        <div style="background:var(--white);border-radius:14px;padding:15px;margin-bottom:14px;border:1px solid var(--border);">
          <div class="row-between" style="margin-bottom:7px;"><span style="font-size:13px;color:var(--muted);">Subtotal</span><span style="font-size:13px;font-weight:600;">R${total}</span></div>
          <div class="row-between" style="margin-bottom:7px;"><span style="font-size:13px;color:var(--muted);">Delivery</span><span style="font-size:13px;font-weight:600;color:var(--green);">Free over R500</span></div>
          <div style="height:1px;background:var(--border);margin:8px 0;"></div>
          <div class="row-between"><span style="font-size:14px;font-weight:700;color:var(--text);">Total</span><span style="font-size:15px;font-weight:800;color:var(--sky-deep);">R${total}</span></div>
        </div>
        <input class="inp" placeholder="Promo / referral code" style="margin-bottom:10px;"/>`}
      </div>
      ${items.length?`<div style="position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:390px;background:var(--white);padding:13px 20px 24px;border-top:1px solid var(--border);"><button class="btn btn-sky" onclick="OV.checkout(${total})">Checkout · R${total}</button></div>`:''}
    </div>`;
  }
  function cQty(id,d){Store.cartQty(id,d);updateCartDot();open('cart');}
  function checkout(total){Store.clearCart();Store.addOrder({id:'ORD-'+Date.now(),date:'Today',total:'R'+total,status:'Processing'});updateCartDot();document.getElementById('overlay').innerHTML=`<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:844px;padding:32px;text-align:center;"><div style="font-size:80px;margin-bottom:20px;">🛍️</div><div style="font-family:var(--f-serif);font-size:32px;color:var(-
