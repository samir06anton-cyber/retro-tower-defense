
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>RETRO TOWER DEFENSE</title>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<meta name="author" content="Tower Defense Multiverse">
<style>
  :root{
    --bg:#1b1e3c; --panel:#2b2f56; --panel2:#22264a; --line:#000;
    --txt:#fff; --accent:#e14b3b; --accent2:#39b54a; --gold:#f2b53a;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{background:var(--bg); color:#fff; font-family:'PT Sans', Verdana, Arial, sans-serif;
    min-height:100vh; background-image:
      linear-gradient(rgba(255,255,255,.03) 2px, transparent 2px),
      linear-gradient(90deg, rgba(255,255,255,.03) 2px, transparent 2px);
    background-size:32px 32px;}
  button{font-family:inherit; cursor:pointer; border:3px solid #000; color:#fff; font-weight:bold;}
  .btn{background:#3a7bd5; padding:10px 18px; font-size:16px;
    box-shadow:0 4px 0 #000; transition:transform .08s;}
  .btn:hover{transform:translateY(-2px);}
  .btn:active{transform:translateY(2px); box-shadow:0 1px 0 #000;}
  .btn.green{background:#2e9e46;}
  .btn.red{background:#c0392b;}
  .btn.gold{background:#b8860b;}
  .btn:disabled{opacity:.45; cursor:default; transform:none;}
  .screen{max-width:960px; margin:0 auto; padding:20px 14px 40px;}
  .hidden{display:none !important;}
  h1.logo{font-family:'Arial Black', 'PT Sans', sans-serif; font-size:44px; letter-spacing:2px;
    color:#e14b3b; text-shadow:4px 4px 0 #000, -2px -2px 0 #000; text-align:center; margin:18px 0 4px;}
  .subtitle{text-align:center; color:#aeb4e8; margin-bottom:24px; font-size:15px;}
  .panel{background:var(--panel); border:4px solid #000; box-shadow:0 6px 0 rgba(0,0,0,.5);
    padding:16px; margin-bottom:18px;}
  .panel h2{font-size:19px; letter-spacing:1px; border-bottom:3px solid #000; padding-bottom:8px; margin-bottom:12px;}
  .row{display:flex; flex-wrap:wrap; gap:10px;}
  .mapcard{flex:1 1 180px; min-width:150px; max-width:280px; border:4px solid #000; cursor:pointer; padding:0;
    background:#15172e; box-shadow:0 4px 0 #000; transition:transform .08s; text-align:left; color:#fff; overflow:hidden;}
  .mapcard:hover{transform:translateY(-3px);}
  .mapcard.sel{outline:4px solid var(--gold);}
  .mapcard .prev{width:100%; aspect-ratio:10/7; overflow:hidden; border-bottom:4px solid #000; background:#15172e; display:block; position:relative;}
  .mapcard .prev canvas{width:100%; height:100%; max-width:100%; max-height:100%; display:block; position:absolute; inset:0; image-rendering:pixelated;}
  .mapcard .stars{padding:6px 10px 0; color:#ffd35c; font-size:13px; letter-spacing:1px; white-space:nowrap; overflow:hidden;}
  .mapcard .mname{padding:8px 10px; font-weight:bold; font-size:15px;}
  .mapcard .mdesc{padding:0 10px 8px; font-size:12px; color:#aeb4e8;}
  .modebtn{flex:1 1 120px; padding:10px; font-size:14px; background:#3a7bd5;}
  .modebtn.sel{outline:4px solid var(--gold); background:#2a5da8;}
  #gameScreen{max-width:1280px; margin:0 auto; padding:8px; height:100vh; height:100dvh;
    display:flex; flex-direction:column; gap:8px; overflow:hidden;}
  #hud{display:flex; flex-wrap:wrap; gap:8px; align-items:center; background:var(--panel);
    border:4px solid #000; padding:8px 10px; flex:0 0 auto; font-size:15px; font-weight:bold;}
  .hkHint{color:#8f96d0; font-size:11px; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; max-width:320px;}
  .hudbox{background:#15172e; border:3px solid #000; padding:5px 10px; white-space:nowrap;}
  #hud .spacer{flex:1;}
  #canvasWrap{position:relative; border:4px solid #000; line-height:0; background:#000;
    flex:1 1 auto; min-height:0; display:flex; align-items:center; justify-content:center; overflow:hidden;}
  #cv{width:auto; height:auto; max-width:100%; max-height:100%; display:block;}
  #msg{line-height:1.5; position:absolute; inset:0; display:flex; align-items:center; justify-content:center;
    flex-direction:column; gap:12px; background:rgba(10,10,20,.82); text-align:center; padding:16px;}
  #msg h2{font-size:34px; font-family:'Arial Black',sans-serif; text-shadow:3px 3px 0 #000;}
  #banner{line-height:1.4; position:absolute; top:10px; left:50%; transform:translateX(-50%); background:rgba(21,23,46,.94);
    border:3px solid #000; padding:8px 16px; text-align:center; font-size:14px; z-index:5; max-width:90%;}
  #shop{display:grid; grid-template-columns:repeat(auto-fill, minmax(94px,1fr)); gap:6px; max-height:30vh; overflow-y:auto;
    background:var(--panel); border:4px solid #000; padding:10px; margin-top:8px;}
  .twbtn{border:3px solid #000; padding:3px 4px; font-size:11.5px; background:#15172e; color:#fff;
    text-align:center; box-shadow:0 3px 0 #000; line-height:1.3;}
  .twbtn small{display:block; color:#ffd35c; font-size:10px; margin-top:1px;}
  .twbtn:hover{transform:translateY(-2px);}
  .twbtn.sel{outline:4px solid var(--gold);}
  .twbtn.own-no{opacity:.35;}
  .r-common{border-color:#8a8f98 !important;}
  .r-rare{border-color:#3aa0ff !important;}
  .r-epic{border-color:#b44bff !important;}
  .r-legend{border-color:#f2b53a !important;}
  .r-myth{border-color:#ff3bd4 !important;}
  .r-godly{border-color:#ffd75e !important;}
  #towerPanel{display:none; background:var(--panel2); border:4px solid #000; padding:8px 10px; flex:0 0 auto;
    font-size:14px; gap:10px; align-items:center; flex-wrap:wrap;}
  #towerPanel.show{display:flex;}
  .switch{display:inline-flex; align-items:center; gap:6px; cursor:pointer; font-size:13px;
    background:#15172e; border:3px solid #000; padding:4px 8px;}
  .switch input{accent-color:#e14b3b;}
  #overlay{position:fixed; inset:0; background:rgba(8,8,18,.9); display:flex;
    align-items:center; justify-content:center; z-index:50; padding:16px;}
  #caseBox{background:var(--panel); border:5px solid #000; padding:24px; text-align:center;
    max-width:420px; width:100%; box-shadow:0 10px 0 rgba(0,0,0,.6);}
  /* ===== КЕЙСЫ: ВИД И АНИМАЦИИ ===== */
  .casegrid{display:grid; grid-template-columns:repeat(auto-fill, minmax(180px,1fr)); gap:10px;}
  .casecard{position:relative; overflow:hidden; border:4px solid #000; background:#15172e;
    box-shadow:0 4px 0 #000; padding:0 0 12px; text-align:center; color:#fff;
    transition:transform .1s, box-shadow .2s;}
  .casecard:hover{transform:translateY(-4px); box-shadow:0 4px 0 #000, 0 0 18px var(--cc);}
  .casecard:active{transform:translateY(1px);}
  .cstage{display:flex; align-items:flex-end; justify-content:center; height:98px; position:relative;
    overflow:hidden; border-bottom:4px solid #000;}
  .cglow{position:absolute; left:-20%; right:-20%; bottom:-60%; height:160%;
    background:radial-gradient(ellipse at 50% 115%, var(--cc) 0%, transparent 62%); opacity:.55;}
  .cstage::before{content:""; position:absolute; inset:0;
    background:repeating-linear-gradient(0deg, rgba(255,255,255,.04) 0 2px, transparent 2px 6px);}
  .cname{display:block; font-size:15px; font-weight:bold; margin-top:8px; letter-spacing:.5px;}
  .cprice{display:block; color:#ffd35c; font-size:13px; margin-top:3px;}
  .cbars{display:flex; height:9px; margin:9px 10px 0; border:2px solid #000; overflow:hidden; background:#0d0e1e;}
  .cbars i{display:block; height:100%;}
  .crate{position:relative; display:block; width:86px; height:58px; margin-bottom:2px; z-index:1;
    animation:cfloat 2.6s ease-in-out infinite;}
  .crate::after{content:""; position:absolute; left:6%; right:6%; bottom:-9px; height:9px;
    background:rgba(0,0,0,.45); border-radius:50%;}
  .cbody{position:absolute; inset:0; display:block; border:4px solid #000;
    background:linear-gradient(180deg, var(--cc), var(--cd)); box-shadow:inset 0 -12px 0 rgba(0,0,0,.28);}
  .cbody::before{content:""; position:absolute; inset:5px; border:3px dashed rgba(0,0,0,.3);}
  .clid{position:absolute; left:-5px; right:-5px; top:-12px; height:24px; display:block; z-index:2;
    border:4px solid #000; background:linear-gradient(180deg, var(--cd) 45%, var(--cc) 45%);
    transition:transform .45s cubic-bezier(.2,.7,.3,1.35);}
  .clid .clatch{position:absolute; left:50%; bottom:-8px; width:20px; height:16px; margin-left:-10px;
    display:block; background:var(--gold); border:3px solid #000;}
  .clid .clatch::after{content:""; position:absolute; left:50%; top:50%; width:5px; height:5px;
    margin:-2px 0 0 -2px; background:#000;}
  .cbeam{position:absolute; left:50%; bottom:4px; width:0; height:0; display:block; z-index:1;
    transform:translateX(-50%); border-left:26px solid transparent; border-right:26px solid transparent;
    border-bottom:130px solid var(--cc); opacity:0; transition:opacity .25s;}
  /* оверлей кейса */
  #caseBox{position:relative; overflow:hidden;}
  #rays{position:absolute; left:50%; top:40%; width:620px; height:620px; margin:-310px 0 0 -310px; z-index:0;
    background:repeating-conic-gradient(var(--cc) 0 10deg, transparent 10deg 24deg);
    opacity:.12; pointer-events:none; animation:rayspin 16s linear infinite;}
  #caseGlow{position:absolute; left:50%; top:42%; width:340px; height:340px; margin:-170px 0 0 -170px; z-index:0;
    border-radius:50%; background:radial-gradient(circle, var(--cc) 0%, transparent 62%);
    opacity:.22; pointer-events:none; animation:cpulse 2.2s ease-in-out infinite;}
  #caseFlash{position:absolute; inset:0; z-index:8; pointer-events:none; opacity:0;
    background:radial-gradient(circle at 50% 44%, rgba(255,255,255,.95), rgba(255,255,255,0) 62%);}
  #caseBox .crate{width:150px; height:102px; margin:14px auto 6px;}
  #caseBox .crate .clid{height:38px; top:-16px;}
  #caseBox .crate .clid .clatch{width:28px; height:22px; margin-left:-14px; bottom:-10px;}
  #caseBox .crate .cbeam{border-bottom-width:190px; border-left-width:44px; border-right-width:44px;}
  #caseBox.opened .crate .clid{transform:translateY(-78px) rotate(-13deg);}
  #caseBox.opened .cbeam{opacity:.55;}
  #caseBox.shaking .crate{animation:cshake .3s linear infinite;}
  #caseBox.fever #rays{opacity:.3; animation-duration:4s;}
  #caseBox.flashed #caseFlash{animation:cflash .55s ease-out;}
  .cfly{position:absolute; left:50%; top:42%; width:9px; height:9px; border:2px solid #000; z-index:7;
    pointer-events:none; animation:cfly 1s ease-out forwards;}
  #caseReveal{min-height:70px; margin:14px 0; font-size:22px; font-weight:bold; position:relative; z-index:4;}
  .card{border:4px solid #000; padding:10px 6px; font-size:15px; font-weight:bold; position:relative; z-index:4;
    animation:cpop .5s cubic-bezier(.2,1.4,.4,1);
    box-shadow:0 4px 0 rgba(0,0,0,.5), 0 0 24px var(--cc);}
  @keyframes cfloat{0%,100%{transform:translateY(0);}50%{transform:translateY(-7px);}}
  @keyframes rayspin{to{transform:rotate(360deg);}}
  @keyframes cpulse{0%,100%{opacity:.18; transform:scale(1);}50%{opacity:.42; transform:scale(1.14);}}
  @keyframes cshake{0%,100%{transform:translateX(0) rotate(0);}25%{transform:translateX(-5px) rotate(-2deg);}
    50%{transform:translateX(5px) rotate(2deg);}75%{transform:translateX(-4px) rotate(-1deg);}}
  @keyframes cfly{from{transform:translate(0,0) rotate(0); opacity:1;}
    to{transform:translate(var(--tx,0px),var(--ty,0px)) rotate(var(--rot,0deg)); opacity:0;}}
  @keyframes cflash{0%{opacity:.9;}100%{opacity:0;}}
  @keyframes cpop{0%{transform:scale(.3) rotate(-6deg); opacity:0;}60%{transform:scale(1.14) rotate(2deg); opacity:1;}
    100%{transform:scale(1) rotate(0); opacity:1;}}
  @media (prefers-reduced-motion:reduce){
    .crate,#rays,#caseGlow,.cfly,.card,#caseBox.flashed #caseFlash{animation:none !important;}
    .clid{transition:none !important;}
  }
  /* ===== 3D-КЕЙС: сцена открывания ===== */
  #caseArt{--bw:120px; --bh:82px; --bd:66px; position:relative; display:block; width:190px; height:224px;
    margin:12px auto 2px; perspective:680px; perspective-origin:50% 24%; z-index:2;}
  #caseBox .cshadow3{position:absolute; left:50%; bottom:14px; width:150px; height:20px; margin-left:-75px;
    border-radius:50%; background:radial-gradient(ellipse at center, rgba(0,0,0,.55) 0%, rgba(0,0,0,0) 66%); z-index:0;}
  #caseBox .cbeam{position:absolute; left:50%; bottom:112px; transform:translateX(-50%); z-index:1;
    border-left:34px solid transparent; border-right:34px solid transparent;
    border-bottom:150px solid var(--cc); opacity:0; transition:opacity .3s;}
  #caseBox.opened .cbeam{opacity:.4;}
  #caseBox .crate{position:absolute; left:50%; bottom:28px; width:var(--bw); height:var(--bh); margin:0;
    transform:translateX(-50%); transform-style:preserve-3d; z-index:2;
    animation:cfloat3d 3.2s ease-in-out infinite;}
  #caseBox .crate::after{display:none;}
  .cface{position:absolute; left:50%; top:50%; box-sizing:border-box; border:4px solid #000; background:var(--cd);}
  .cf-back{width:var(--bw); height:var(--bh);
    transform:translate(-50%,-50%) rotateY(180deg) translateZ(calc(var(--bd)/2));
    box-shadow:inset 0 0 30px rgba(0,0,0,.55);}
  .cf-left,.cf-right{width:var(--bd); height:var(--bh); box-shadow:inset 0 0 20px rgba(0,0,0,.45);}
  .cf-left{transform:translate(-50%,-50%) rotateY(-90deg) translateZ(calc(var(--bw)/2));}
  .cf-right{transform:translate(-50%,-50%) rotateY(90deg) translateZ(calc(var(--bw)/2));}
  .cf-left::after,.cf-right::after{content:""; position:absolute; inset:7px 5px;
    background:repeating-linear-gradient(0deg, rgba(0,0,0,.16) 0 5px, transparent 5px 16px);}
  .cf-bottom{width:var(--bw); height:var(--bd); background:#0b0c16;
    transform:translate(-50%,-50%) rotateX(-90deg) translateZ(calc(var(--bh)/2));}
  #caseBox .crate .cbody{transform:translateZ(calc(var(--bd)/2));}
  #caseBox .crate .cbody::before{inset:6px; border-width:3px;}
  #caseBox .clidWrap{position:absolute; left:50%; top:50%; box-sizing:border-box;
    width:calc(var(--bw) + 14px); height:calc(var(--bd) + 10px);
    transform:translate(-50%,-50%) rotateX(90deg) translateZ(calc(var(--bh)/2));
    transform-style:preserve-3d;}
  #caseBox .clidWrap .clid{position:absolute; top:-2px; left:-2px; right:-2px;
    height:calc(var(--bd) + 10px); display:block; transform-origin:50% 0%; transform:rotateX(0deg);
    transition:transform .55s cubic-bezier(.2,.75,.3,1.25);}
  #caseBox.shaking .clid{animation:lidRattle .34s linear infinite;}
  #caseBox.opened .crate .clidWrap .clid{transform:rotateX(114deg);}
  #caseBox .cprize{position:absolute; left:50%; top:50%; width:0; height:0; z-index:3;
    transform-style:preserve-3d; opacity:0; pointer-events:none;
    transform:translateY(14px) scale(.3);
    transition:transform .7s cubic-bezier(.2,1.3,.35,1), opacity .35s;}
  #caseBox .pzHalo{position:absolute; left:-55px; top:-55px; width:110px; height:110px; border-radius:50%;
    display:block; background:radial-gradient(circle, var(--pz,var(--cc)) 0%, transparent 62%);
    opacity:0; transition:opacity .4s;}
  #caseBox.opened .pzHalo{opacity:.5; animation:cpulse 1.6s ease-in-out infinite;}
  #caseBox .cprizeSpin{display:none;}
  #caseBox.opened .cprizeSpin{animation:pspin 2.6s linear infinite;}
  #caseBox .pz{display:none;}
    box-sizing:border-box; border:4px solid #000; background:var(--pz,var(--cc));}
  .pzF{transform:translateZ(19px);}
  .pzB{transform:rotateY(180deg) translateZ(19px);}
  .pzL{transform:rotateY(-90deg) translateZ(19px);}
  .pzR{transform:rotateY(90deg) translateZ(19px);}
  .pzT{transform:rotateX(90deg) translateZ(19px);
    background:linear-gradient(rgba(255,255,255,.3),rgba(255,255,255,.3)),var(--pz,var(--cc));}
  .pzD{transform:rotateX(-90deg) translateZ(19px);
    background:linear-gradient(rgba(0,0,0,.45),rgba(0,0,0,.45)),var(--pz,var(--cc));}
  #caseBox.opened .cprize{opacity:1; transform:translateY(-104px) scale(1);}
  #caseBox.fever .cprize{transform:translateY(-114px) scale(1.22);}
  #caseBox.fever.opened .cprizeSpin{animation-duration:1.3s;}
  @keyframes cfloat3d{0%,100%{transform:translateX(-50%) translateY(0) rotateY(0deg);}
    50%{transform:translateX(-50%) translateY(-7px) rotateY(-8deg);}}
  @keyframes cshake3d{0%,100%{transform:translateX(-50%) rotateY(0deg) rotateZ(0deg);}
    20%{transform:translateX(calc(-50% - 7px)) rotateY(-10deg) rotateZ(-3deg);}
    40%{transform:translateX(calc(-50% + 7px)) rotateY(10deg) rotateZ(3deg);}
    60%{transform:translateX(calc(-50% - 5px)) rotateY(-8deg) rotateZ(-2deg);}
    80%{transform:translateX(calc(-50% + 5px)) rotateY(6deg) rotateZ(2deg);}}
  @keyframes lidRattle{0%,100%{transform:rotateX(1deg);}50%{transform:rotateX(6deg);}}
  @keyframes pspin{to{transform:rotateX(-14deg) rotateY(360deg);}}
  #caseBox .pzPortrait{position:absolute; left:-46px; top:-50px; width:92px; height:92px;
    display:block; image-rendering:pixelated; z-index:3; pointer-events:none;
    filter:drop-shadow(0 4px 0 rgba(0,0,0,.45)) drop-shadow(0 0 10px rgba(255,255,255,.25));}
  #caseBox .pzPortrait:not([src]), #caseBox .pzPortrait[src=""]{display:none;}
  .card .pzImg{width:88px; height:88px; image-rendering:pixelated; display:block;
    margin:4px auto 6px; filter:drop-shadow(0 4px 0 rgba(0,0,0,.45));}
  .sumPz{width:34px; height:34px; flex:0 0 34px; image-rendering:pixelated;
    border:2px solid rgba(0,0,0,.55); background:rgba(0,0,0,.3); box-sizing:border-box;}
  #caseBox.shaking .crate{animation:cshake3d .34s linear infinite;}
  @media (prefers-reduced-motion:reduce){
    #caseBox .crate,#caseBox .cprizeSpin{animation:none !important;}
    #caseBox .clidWrap .clid,#caseBox .cprize{transition:none !important;}
  }
  #qtyRow{margin-top:10px; gap:6px;}
  #qtyRow .qtybtn{background:#20263a; padding:6px 12px; font-size:14px; box-shadow:0 3px 0 #000; opacity:.72;}
  #qtyRow .qtybtn:hover{transform:translateY(-2px); opacity:1;}
  #qtyRow .qtybtn.qon{background:#b8860b; opacity:1; box-shadow:0 0 12px rgba(255,196,60,.45),0 3px 0 #000;}
  .caseSum{max-height:170px; overflow:auto; margin:4px 0 2px; text-align:left; border:3px solid #000; background:rgba(0,0,0,.35);}
  .sumrow{display:flex; align-items:center; gap:7px; padding:4px 8px; font-size:13px; border-bottom:1px solid rgba(255,255,255,.08);}
  .sumrow:last-child{border-bottom:none;}
  .sdot{width:8px; height:8px; flex:0 0 8px; border:1px solid rgba(0,0,0,.5);}
  .sname{flex:1; color:#fff; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;}
  .sxd{color:#ffd76a; font-weight:bold;}
  .snew{color:#7dff7d; font-weight:bold; font-size:11px;}
  .srar{font-size:11px; white-space:nowrap;}
  .sumhdr{font-size:15px; letter-spacing:1px; margin:8px 0 4px; color:#ffd76a; text-shadow:2px 2px 0 #000;}
  #inv{display:grid; grid-template-columns:repeat(auto-fill, minmax(110px,1fr)); gap:8px;}
  .invcard{border:4px solid #000; padding:8px 6px; text-align:center; font-size:13px; background:#15172e;}
  .invcard.locked{opacity:.35;}
  .invcard b{display:block; margin-bottom:4px; font-size:13px;}
  .rarityTag{display:block; font-size:11px; margin-top:4px;}
  .statline{font-size:13px; color:#aeb4e8; margin-top:4px;}
  .questitem{background:#15172e; border:3px solid #000; padding:10px 12px; margin-bottom:8px; display:flex; gap:10px; align-items:center;}
  .questitem.done{border-color:#2e9e46; background:#182a1e;}
  .qicon{font-size:24px; flex:0 0 30px; text-align:center;}
  .qmain{flex:1; min-width:0;}
  .qname{font-weight:bold; font-size:14px; display:flex; justify-content:space-between; gap:8px;}
  .qname small{color:#ffd35c; white-space:nowrap;}
  .qdesc{font-size:12px; color:#aeb4e8; margin:2px 0 6px;}
  .qbar{height:10px; background:#0d0e1e; border:2px solid #000;}
  .qbar>i{display:block; height:100%; background:#4ec950;}
  .questitem.done .qbar>i{background:#2e9e46;}
  .qnum{font-size:11px; color:#aeb4e8; margin-top:3px; display:flex; justify-content:space-between; gap:8px;}
  #questList{max-height:560px; overflow-y:auto; padding-right:6px;}
  .qcat{font-weight:bold; font-size:12px; letter-spacing:1px; color:#ffd35c; text-transform:uppercase; margin:12px 0 6px; border-bottom:2px solid #000; padding-bottom:4px;}
  .qcat:first-child{margin-top:0;}
  .qsummary{font-size:12px; color:#7ee3ff; background:#15172e; border:3px solid #000; padding:6px 10px; font-weight:bold;}
  .toprow{display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px;}
  .coinpill{background:#15172e; border:3px solid #000; padding:6px 14px; font-weight:bold;}
  .coinpill span{color:#ffd35c;}
  a.backlink{color:#aeb4e8;}
  #fxLayer{position:absolute; inset:0; pointer-events:none; z-index:5;
    background:
      repeating-linear-gradient(0deg, rgba(0,0,0,.07) 0 2px, rgba(0,0,0,0) 2px 4px),
      radial-gradient(ellipse at center, rgba(0,0,0,0) 55%, rgba(0,0,0,.32) 100%);
    mix-blend-mode:multiply;}
  .twbtn.cantbuy{opacity:.4; filter:grayscale(.5);}
  .twbtn.limhit{outline:2px solid #ff6b6b; opacity:.55;}
  .ab{background:#5a3aa8; padding:5px 8px; font-size:13px; min-width:66px;}
  .ab.aim{outline:4px solid var(--gold); background:#7a52d8;}
  @keyframes hudpop{0%{transform:scale(1)}45%{transform:scale(1.16)}100%{transform:scale(1)}}
  .hudbox.pop{animation:hudpop .35s ease;}
  @keyframes waveglow{0%,100%{box-shadow:0 0 0 rgba(78,201,80,0);}50%{box-shadow:0 0 12px rgba(78,201,80,.8);}}
  #btnWave:not(:disabled){animation:waveglow 1.8s ease-in-out infinite;}
  #waveBar{transition:width .25s linear;}
  @media (prefers-reduced-motion: reduce){ .hudbox.pop, #btnWave:not(:disabled){animation:none;} }
  @media (max-width:560px){ h1.logo{font-size:32px;} #hud{font-size:13px;} }
  /* ===== ДОП. МЕНЮ: НАСТРОЙКИ/РЕЙТИНГ/ТИР/ЛОГ/ЭНЦИКЛОПЕДИЯ ===== */
  .menuExtra{display:flex; flex-wrap:wrap; gap:8px; justify-content:center; margin:14px 0 2px;}
  .menuExtra button{font-size:13px; padding:7px 12px;}
  .menuExtra .mbtn{position:relative; display:inline-flex; align-items:center; gap:8px;
    padding:9px 14px; font-size:13px; letter-spacing:.6px; text-transform:uppercase;
    text-shadow:1px 1px 0 rgba(0,0,0,.55); overflow:hidden;
    background-image:linear-gradient(180deg, rgba(255,255,255,.30), rgba(255,255,255,0) 45%, rgba(0,0,0,.30));}
  .menuExtra .mbtn::before{content:""; position:absolute; left:0; top:0; bottom:0; width:4px;
    background:rgba(255,255,255,.45); box-shadow:1px 0 0 rgba(0,0,0,.4);}
  .menuExtra .mbtn .mico{font-size:17px; line-height:1; transition:transform .12s;}
  .menuExtra .mbtn:hover .mico{transform:scale(1.22) rotate(-6deg);}
  .mb-settings{background-color:#3d4f70; background-image:linear-gradient(180deg,#93a7c9,#4a5d85 55%,#2f3f5e);}
  .mb-rating{background-color:#b8860b; background-image:linear-gradient(180deg,#ffe083,#d9a21c 55%,#966a06);}
  .mb-music{background-color:#2f7d46;}   .mb-music.off{background-color:#4a4a52;}   .mb-music.off .mico{opacity:.35; filter:grayscale(1);}   .mb-tier{background-color:#6a3fb0; background-image:linear-gradient(180deg,#b385e8,#7d4fd0 55%,#4f2f96);}
  .mb-log{background-color:#8a5a2b; background-image:linear-gradient(180deg,#e2aa70,#a06a34 55%,#6b421c);}
  .mb-towers{background-color:#2a5c8f; background-image:linear-gradient(180deg,#7fb2e8,#3f6f9c 55%,#224261);}
  .mb-towers:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(127,178,232,.75);}
  .mb-cp{background-color:#4a4a5a; background-image:linear-gradient(180deg,#9aa0b8,#5a5f78 55%,#3a3e52);}
  .mb-cp:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(154,160,184,.65);}
  .copyright{margin-top:14px; text-align:center; color:#8f96c9; font-size:12px; letter-spacing:.5px; padding:10px 6px 2px;}
  .copyright .cpLink{color:#f2b53a; cursor:pointer; text-decoration:underline;}
  .copyright .cpLink:hover{color:#ffd97a;}
  .cpDoc{max-width:640px; margin:0 auto; line-height:1.55; font-size:14px;}
  .cpDoc h3{margin:16px 0 6px; color:#f2b53a; font-size:16px;}
  .cpDoc .cpBig{font-size:26px; font-weight:bold; text-align:center; color:#fff; margin-bottom:2px;}
  .cpDoc .cpSub{text-align:center; color:#aeb4e8; margin-bottom:14px;}
  .cpDoc .cpNote{background:rgba(0,0,0,.25); border:1px solid #3a3e6a; border-radius:8px; padding:10px 12px; margin:10px 0; color:#dfe3ff;}
  .cpDoc p{margin:6px 0;}
  .mb-enc{background-color:#2e7d3a; background-image:linear-gradient(180deg,#7fd68c,#3f9c4c 55%,#22612c);}
  .mb-settings:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(147,167,201,.65);}
  .mb-rating:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(255,224,131,.8);}
  .mb-tier:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(179,133,232,.65);}
  .mb-log:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(224,168,110,.65);}
  .mb-enc:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(127,214,140,.65);}
  .mb-quests{background-color:#a63a30; background-image:linear-gradient(180deg,#f19c8f,#c94436 55%,#7c241c);}
  .mb-cases{background-color:#2a6f7a; background-image:linear-gradient(180deg,#7fd4dd,#3a9aa6 55%,#1f5a63);}
  .mb-quests:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(241,156,143,.75);}
  .mb-cases:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(127,212,221,.7);}
  .mb-inv{background-color:#7a4f22; background-image:linear-gradient(180deg,#d9a45f,#a3702f 55%,#6b431a);}
  .mb-inv:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(217,164,95,.75);}
  .mb-ach{background-color:#5a4a96; background-image:linear-gradient(180deg,#b3a3f0,#7a63c9 55%,#463469);}
  .mb-ach:hover{box-shadow:0 4px 0 #000, 0 0 14px rgba(179,163,240,.75);}
  /* ----- АВТОРИЗАЦИЯ ----- */
  #authOv{position:fixed; inset:0; z-index:300; display:flex; align-items:center; justify-content:center;
    background:rgba(8,8,16,.88); backdrop-filter:blur(3px);}
  #authBox{width:min(360px,92vw); background:linear-gradient(180deg,#2a2f3d,#1b1f2a);
    border:3px solid #6d5533; border-radius:14px; padding:18px;
    box-shadow:0 12px 40px rgba(0,0,0,.7), inset 0 0 0 2px rgba(0,0,0,.55);
    display:flex; flex-direction:column; gap:8px;}
  #authTitle{font-size:21px; font-weight:bold; color:#ffd76a; text-align:center; text-shadow:2px 2px 0 rgba(0,0,0,.6);}
  #authSub{font-size:13px; color:#8a93b8; text-align:center; margin-bottom:4px;}
  #authTabs{display:flex; gap:8px;}
  .abtn{flex:1; padding:7px 0; background:#232838; color:#aeb6d8; border:2px solid #444d68; border-radius:8px; cursor:pointer; font-weight:bold;}
  .abtn.on{background:#3a4a6e; color:#ffd76a; border-color:#ffd76a;}
  .ainp{width:100%; box-sizing:border-box; padding:9px 10px; background:#141824; color:#eef1ff; border:2px solid #444d68; border-radius:8px; font-size:15px;}
  .ainp:focus{outline:none; border-color:#ffd76a;}
  #authErr{min-height:16px; font-size:13px; color:#ff7a6b; text-align:center;}
  #authGuest{font-size:14px;}
  /* ----- АВАТАРЫ ----- */
  #avOv{position:fixed; inset:0; z-index:310; display:flex; align-items:center; justify-content:center;
    background:rgba(8,8,16,.85); backdrop-filter:blur(3px);}
  #avBox{width:min(560px,94vw); max-height:86vh; overflow:auto; background:linear-gradient(180deg,#2a2f3d,#1b1f2a);
    border:3px solid #6d5533; border-radius:14px; padding:16px;
    box-shadow:0 12px 40px rgba(0,0,0,.7), inset 0 0 0 2px rgba(0,0,0,.55);}
  #avTitle{font-size:19px; font-weight:bold; color:#ffd76a; text-align:center; margin-bottom:10px;}
  #avGrid{display:grid; grid-template-columns:repeat(auto-fill,minmax(96px,1fr)); gap:8px;}
  .avcell{position:relative; background:rgba(20,26,44,.9); border:2px solid #3a4160; border-radius:10px;
    padding:10px 4px; text-align:center; cursor:pointer; user-select:none;}
  .avcell:hover{border-color:#ffd76a; background:rgba(30,38,64,.9);}
  .avcell.sel{border-color:#ffd76a; background:rgba(255,215,106,.14); box-shadow:0 0 10px rgba(255,215,106,.35);}
  .avcell.locked{opacity:.55; cursor:default;}
  .avbig{font-size:32px;}
  .avname{font-size:11px; color:#aeb4e8; margin-top:4px;}
  .avlockname{font-size:10px; color:#ff9d6b; margin-top:2px;}
  .avlock{position:absolute; top:4px; right:6px; font-size:13px;}
  #avHint{font-size:12px; color:#8a93b8; text-align:center; margin:10px 0 6px;}
  /* ----- ИНВЕНТАРЬ (окно-заглушка) ----- */
  #invOv{position:fixed; inset:0; z-index:95; display:flex; align-items:center; justify-content:center;
    background:rgba(10,10,18,.72); backdrop-filter:blur(2px);}
  #invBox{width:min(560px,92vw); max-height:80vh; overflow:auto; background:linear-gradient(180deg,#2a2f3d,#1b1f2a);
    border:3px solid #6d5533; border-radius:14px; padding:16px;
    box-shadow:0 12px 40px rgba(0,0,0,.7), inset 0 0 0 2px rgba(0,0,0,.55);}
  #invTitle{font-size:22px; font-weight:bold; color:#ffd76a; text-align:center;
    text-shadow:2px 2px 0 rgba(0,0,0,.6); margin-bottom:10px;
    background-image:linear-gradient(90deg,#ffd76a,#ff9d5c,#ffd76a);
    -webkit-background-clip:text; background-clip:text; -webkit-text-fill-color:transparent;}
  .invEmpty{display:flex; flex-direction:column; align-items:center; justify-content:center; min-height:220px;
    border:2px dashed rgba(255,255,255,.25); border-radius:10px; background:rgba(255,255,255,.03);}
  .invEmptyIcon{font-size:46px; filter:drop-shadow(0 4px 6px rgba(0,0,0,.5)); animation:invBob 2.2s ease-in-out infinite;}
  .invEmptyTxt{margin-top:10px; font-weight:bold; font-size:17px; color:#e8e2cf;}
  .invEmptySub{margin-top:4px; font-size:13px; color:rgba(232,226,207,.65); text-align:center; padding:0 20px;}
  @keyframes invBob{0%,100%{transform:translateY(0) rotate(-3deg);}50%{transform:translateY(-6px) rotate(3deg);}}
  .invGrid{display:grid; grid-template-columns:repeat(auto-fill,minmax(210px,1fr)); gap:10px;}
  .invItem{position:relative; padding:14px 12px 10px; border:2px solid #6d5533; border-radius:10px;
    background:linear-gradient(180deg,#33394a,#22262f); text-align:center;
    box-shadow:0 4px 0 rgba(0,0,0,.5), inset 0 0 0 2px rgba(0,0,0,.35);}
  .invItem:hover{border-color:#ffd76a; box-shadow:0 4px 0 rgba(0,0,0,.5), 0 0 14px rgba(255,215,106,.45);}
  .invItemIcon{font-size:40px; filter:drop-shadow(0 3px 4px rgba(0,0,0,.6));}
  .invItemName{margin-top:6px; font-weight:bold; font-size:16px; color:#ffe9b0;}
  .invItemCnt{position:absolute; top:8px; right:10px; padding:2px 8px; border-radius:10px;
    background:#ffd76a; color:#3a2400; font-weight:bold; font-size:13px; box-shadow:0 0 8px rgba(255,215,106,.8);}
  .invItemDesc{margin-top:6px; font-size:12px; color:rgba(232,226,207,.75); line-height:1.35;}
  .invHint{margin-top:12px; font-size:12px; color:rgba(232,226,207,.6); text-align:center; line-height:1.5;}
  .qbadge{margin-left:6px; min-width:18px; height:18px; padding:0 5px; border-radius:9px;
    background:#ffd35c; color:#3a2400; font-size:11px; font-weight:bold; line-height:18px;
    display:inline-block; text-align:center; box-shadow:0 0 8px rgba(255,211,92,.9);
    animation:qbadgePulse 1.4s ease-in-out infinite;}
  @keyframes qbadgePulse{0%,100%{transform:scale(1);}50%{transform:scale(1.18);}}
  @media (prefers-reduced-motion: reduce){ .qbadge{animation:none;} }
  .menuExtra .mbtn:active{box-shadow:0 1px 0 #000;}
  @media (prefers-reduced-motion: reduce){ .menuExtra .mbtn .mico{transition:none;} .menuExtra .mbtn:hover .mico{transform:none;} }
  #infoOv{position:fixed; inset:0; background:rgba(5,5,15,.8); z-index:60;
    display:flex; align-items:flex-start; justify-content:center; padding:24px 10px; overflow:auto;}
  #infoBox{background:#15172e; border:5px solid #000; box-shadow:0 10px 0 rgba(0,0,0,.6);
    max-width:880px; width:100%; padding:16px 18px 18px;}
  #infoTabs{display:flex; flex-wrap:wrap; gap:8px; margin-bottom:14px;}
  #infoTabs button{font-size:13px; padding:7px 12px;}
  #infoBody{max-height:58vh; overflow:auto; padding-right:6px;}
  .optWrap{border:3px solid #000; background:#0d0e1e; padding:4px 14px;}
  .optRow{display:flex; justify-content:space-between; align-items:center; gap:12px;
    padding:10px 2px; border-bottom:2px solid rgba(255,255,255,.08); cursor:pointer;}
  .optRow:last-child{border-bottom:none;}
  .optRow small{color:#aeb4e8; font-size:12px;}
  .optRow input[type=checkbox]{width:22px; height:22px; accent-color:#f2b53a;}
  table.ratTable{width:100%; border-collapse:collapse; font-size:14px;}
  table.ratTable th{background:#0d0e1e; color:#ffd35c; text-align:left; padding:7px 10px; border:2px solid #000;}
  table.ratTable td{padding:6px 10px; border-bottom:2px solid rgba(255,255,255,.08); color:#fff;}
  table.ratTable td b{color:#f2b53a;}
  .tierRows{display:flex; flex-direction:column; gap:7px;}
  .tierRow{display:flex; gap:7px; border:3px solid #000; background:#0d0e1e;}
  .tierLabel{flex:0 0 112px; width:112px; display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; gap:3px; color:#000; padding:8px 6px;}
  .tierLabel .tbig{font-size:28px; line-height:1; font-weight:bold;}
  .tierLabel .tsub{font-size:10px; font-weight:bold; letter-spacing:.5px;}
  .tierLabel .tcnt{font-size:9px; opacity:.75;}
  .lb-S{background:#f2b53a;} .lb-A{background:#7ddc4e;} .lb-B{background:#3aa0ff; color:#06213d;} .lb-C{background:#aeb4e8;} .lb-D{background:#8a8f98;}
  .tierChips{flex:1; display:flex; flex-wrap:wrap; gap:6px; padding:8px; align-content:flex-start;}
  .tchip{display:inline-block; font-size:12px; font-weight:bold; color:#fff; padding:4px 8px;
    background:#15172e; border:2px solid #8a8f98; border-left-width:6px; max-width:210px;}
  .tchip small{display:block; font-weight:normal; font-size:10px; color:#aeb4e8; white-space:normal;}
  @media(max-width:640px){ .tierRow{flex-direction:column;} .tierLabel{flex:0 0 auto; width:auto; flex-direction:row; gap:8px;} }
  .chlog .chv{border:3px solid #000; background:#0d0e1e; padding:10px 12px; margin-bottom:8px;}
  .chlog .chv b{display:block; color:#ffd35c; margin-bottom:4px; letter-spacing:.5px;}
  .chlog .chv span{color:#aeb4e8; font-size:13px;}
  .encGrid{display:grid; grid-template-columns:repeat(auto-fill, minmax(200px,1fr)); gap:8px;}
  .encStats{margin:8px 0 2px; padding-left:16px; font-size:12px; color:#aeb4e8; font-weight:normal; text-align:left;}
  .encStats li{margin-bottom:2px;}
  /* ===== МЕНЮ БАШЕН ===== */
  .twrBar{display:flex; flex-wrap:wrap; gap:6px; margin:0 0 8px;}
  .twrBar button{font-size:12px; padding:6px 10px;}
  .twrCard{display:flex; flex-direction:column; gap:3px; padding:8px 10px; text-align:left; font-size:12.5px;}
  .twrCard b{font-size:14px;}
  .twrCard .rarityTag{font-size:11.5px;}
  .twrDps{color:#aeb4e8; font-size:12px;}
  .twrOwn{color:#7ddc4e; font-size:11.5px; font-weight:bold;}
  .twrNo{color:#ff6b6b; font-size:11.5px;}
  .twrDesc{color:#8a8f98; font-size:11.5px; margin-top:2px; line-height:1.35;}
  .twrActs{display:flex; gap:6px; flex-wrap:wrap; margin-top:5px;}
  /* спокойный режим */
  .calm #rays,.calm #caseGlow,.calm .cglow{display:none;}
  .calm .crate,.calm .cfly{animation:none;}
  /* ===== МЕНЮ КЕЙСОВ ===== */
  .casesTop{display:flex; align-items:center; gap:10px; flex-wrap:wrap; margin-bottom:14px;}
  .casebig{display:flex; gap:16px; flex-wrap:wrap;}
  .caseSide{flex:0 0 190px; display:flex; flex-direction:column; gap:8px; align-items:center;}
  .caseSide .btn{align-self:stretch; text-align:center;}
  .caseArtBig{width:100%; height:132px; position:relative; overflow:hidden; background:#101124;
    border:4px solid #000; display:flex; align-items:center; justify-content:center;}
  .caseArtBig::before{content:""; position:absolute; inset:0;
    background:repeating-linear-gradient(0deg, rgba(255,255,255,.04) 0 2px, transparent 2px 6px);}
  .caseArtBig .cglow{position:absolute; left:-20%; right:-20%; bottom:-60%; height:160%;
    background:radial-gradient(ellipse at 50% 115%, var(--cc) 0%, transparent 62%); opacity:.6;}
  .caseArtBig .crate{width:104px; height:70px; z-index:2;}
  .caseSide .cname{font-size:17px;}
  .droptable{flex:1 1 280px; min-width:250px;}
  .drophdr{font-size:13px; font-weight:bold; letter-spacing:.5px; margin:10px 0 2px;}
  .droprow{display:flex; align-items:center; gap:8px; padding:4px 8px; font-size:14px;
    border-bottom:2px solid rgba(0,0,0,.35);}
  .droprow.own{opacity:.8;}
  .ownTag{margin-left:8px; font-size:12px; color:#7be27b; white-space:nowrap;}
  .ownTag.lock{color:#565c7d;}
  .dropChance{margin-left:auto; font-size:13px; color:#aeb4e8; white-space:nowrap;}
  .caseCount{font-size:13px; color:#aeb4e8; margin:10px 0 6px;}
  .caseProg{height:14px; border:3px solid #000; background:#0d0e1e; overflow:hidden;}
  .caseProg i{display:block; height:100%; background:#39b54a; transition:width .3s;}
.skinbtn{margin-top:8px; padding:6px 10px; font-size:12px; background:#181820; color:#ffd35c; border:2px solid #000; box-shadow:0 0 0 2px #3a3a4a; cursor:pointer; width:100%; font-family:inherit;}
.skinbtn:hover{background:#23232e;}
.skinbtn.on{color:#7ee3ff; box-shadow:0 0 0 2px #2f6fd1;}
  /* ===== ТЕМАТИЧЕСКИЙ ВИД КЕЙСОВ ===== */
  [data-case] .cbody::after{content:"";position:absolute;left:50%;top:54%;width:42%;height:48%;
    transform:translate(-50%,-50%);background-position:center;background-size:contain;background-repeat:no-repeat;}
  /* Новогодний: снежинка + падающий снег */
  [data-case="ny"] .cbody::after{background-image:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><g stroke='%23fff' stroke-width='1.7' stroke-linecap='round' fill='none'><path d='M8 1v14M2.5 4.8l11 6.4M13.5 4.8l-11 6.4'/><path d='M8 3.2 6.4 4.8M8 3.2l1.6 1.6M8 12.8 6.4 11.2M8 12.8l1.6-1.6'/></g></svg>");}
  [data-case="ny"] .cstage::after,[data-case="ny"].caseArtBig::after,#caseBox[data-case="ny"]::after{content:"";position:absolute;inset:0;z-index:3;pointer-events:none;
    background-image:radial-gradient(circle,rgba(255,255,255,.95) 1.6px,transparent 2.2px),radial-gradient(circle,rgba(255,255,255,.6) 1.1px,transparent 1.7px);
    background-size:52px 52px,31px 31px;background-position:0 -52px,16px -31px;
    animation:csnow 8s linear infinite;}
  @keyframes csnow{to{background-position:0 104px,16px 62px;}}
  /* Андертеил: пиксельное сердце + мерцающие звёзды */
  [data-case="undertale"] .cbody::after{background-image:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><path fill='%23ff3355' stroke='%23000' stroke-width='.8' d='M4 2h3v2h2V2h3v2h2v5h-2v2h-2v2h-2v2H8v-2H6v-2H4V9H2V4h2z'/></svg>");}
  [data-case="undertale"] .cstage::after,[data-case="undertale"].caseArtBig::after,#caseBox[data-case="undertale"]::after{content:"";position:absolute;inset:0;z-index:0;pointer-events:none;
    background-image:radial-gradient(circle,#ffd35c 1.4px,transparent 2px),radial-gradient(circle,rgba(255,255,255,.8) .9px,transparent 1.4px);
    background-size:64px 64px,44px 44px;background-position:8px 10px,30px 28px;
    animation:ctwinkle 2.4s ease-in-out infinite alternate;}
  @keyframes ctwinkle{from{opacity:.25}to{opacity:.8}}
  /* Нуб-кейс: картон + дурацкая рожица */
  [data-case="noob"] .cbody{background-image:repeating-linear-gradient(0deg,transparent 0 10px,rgba(0,0,0,.09) 10px 14px),linear-gradient(180deg,var(--cc),var(--cd));}
  [data-case="noob"] .cbody::after{background-image:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><circle cx='8' cy='8' r='6.6' fill='%23ffd35c' stroke='%23000' stroke-width='1.2'/><rect x='4.6' y='5.4' width='2' height='2.4' fill='%23000'/><rect x='9.4' y='5.8' width='2' height='2.4' fill='%23000'/><path d='M4.8 10.2q3.2 2.6 6.4 0' stroke='%23000' stroke-width='1.4' fill='none'/></svg>");}
  /* Военный: камуфляж + белая звезда */
  [data-case="military"] .cbody{background-image:
    radial-gradient(ellipse 24px 15px at 22% 26%,#2c3a22 40%,transparent 41%),
    radial-gradient(ellipse 28px 17px at 72% 58%,#5b6d3e 40%,transparent 41%),
    radial-gradient(ellipse 20px 13px at 38% 82%,#2c3a22 40%,transparent 41%),
    radial-gradient(ellipse 18px 11px at 80% 22%,#5b6d3e 40%,transparent 41%),
    linear-gradient(180deg,var(--cc),var(--cd));}
  [data-case="military"] .cbody::after{background-image:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><path fill='%23f2f5ea' d='M8 1l2 4.6 5 .5-3.8 3.2 1.2 4.9L8 11.5 3.6 14.2l1.2-4.9L1 6.1l5-.5z'/></svg>");}
  /* Кейс скинов: футболка + бегущий блик */
  [data-case="skins"] .cbody::after{background-image:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><path fill='%23fff' d='M5.5 2h5L15 4.8 13 7.4l-1.4-.9V14H4.4V6.5L3 7.4 1 4.8z'/></svg>");}
  [data-case="skins"] .cstage::after,[data-case="skins"].caseArtBig::after,#caseBox[data-case="skins"]::after{content:"";position:absolute;top:0;left:-60%;width:40%;height:100%;z-index:3;pointer-events:none;
    background:linear-gradient(105deg,transparent,rgba(255,255,255,.35),transparent);
    animation:cshine 2.8s ease-in-out infinite;}
  @keyframes cshine{0%{left:-60%}60%,100%{left:120%}}
  /* БАГ-кейс: глитч! */
  [data-case="bug"] .cbody{animation:cjit 2.4s steps(1,end) infinite;}
  @keyframes cjit{0%,82%{transform:translate(0,0)}84%{transform:translate(-2px,1px)}86%{transform:translate(2px,-1px)}88%{transform:translate(-1px,-2px)}92%{transform:translate(3px,1px)}94%,100%{transform:translate(0,0)}}
  [data-case="bug"] .cbody::after{background-image:url("data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'><rect x='5.5' y='2' width='3' height='9' fill='%23ff2d2d'/><rect x='7.5' y='3' width='3' height='9' fill='%2300e5ff'/><rect x='6.5' y='2' width='3' height='9' fill='%230b0b0b'/><rect x='6.5' y='13' width='3' height='2.6' fill='%230b0b0b'/></svg>");}
  [data-case="bug"] .cstage::after,[data-case="bug"].caseArtBig::after,#caseBox[data-case="bug"]::after{content:"";position:absolute;inset:0;z-index:3;pointer-events:none;
    background:repeating-linear-gradient(0deg,rgba(57,255,20,.13) 0 3px,transparent 3px 7px);
    animation:cstat .6s steps(4) infinite;}
  @keyframes cstat{0%{background-position:0 0}25%{background-position:0 3px}50%{background-position:0 -2px}75%{background-position:0 2px}100%{background-position:0 0}}
  /* спокойный режим: анимации тем выключаем */
  .calm [data-case] .cstage::after,.calm #caseBox::after,.calm .caseArtBig::after,.calm [data-case="bug"] .cbody{animation:none;}
/* ==== НОВОГОДНЕЕ МЕНЮ ==== */
#xmasLayer{position:fixed; inset:0; pointer-events:none; z-index:-1; overflow:hidden;}
.xm-bg{position:absolute; inset:0;
  background:linear-gradient(180deg, rgba(46,86,168,.28), rgba(20,26,60,0) 46%);}
.xm-drift{position:absolute; left:-4%; right:-4%; bottom:-34px; height:120px; opacity:.4;
  background:
    radial-gradient(58% 100% at 18% 100%, rgba(255,255,255,.95), transparent 72%),
    radial-gradient(50% 90% at 52% 100%, rgba(255,255,255,.8), transparent 72%),
    radial-gradient(46% 85% at 84% 100%, rgba(255,255,255,.9), transparent 72%);}
.xm-gar{position:absolute; top:0; width:420px; height:70px;}
.xm-g1{left:24px;}
.xm-g2{right:24px;}
.xm-tree{position:absolute; bottom:-8px;}
.xm-tl{left:max(8px, calc(50% - 740px));}
.xm-tr{right:max(8px, calc(50% - 740px)); transform:scaleX(-1);}
.xm-tr .xm-gifts{transform:scaleX(-1);}
.xm-tree svg{display:block; filter:drop-shadow(0 6px 10px rgba(0,0,0,.35));}
.xm-gifts{display:flex; gap:6px; justify-content:center; margin-top:-6px; width:100%;}
.xm-gift{width:36px; height:28px; border:3px solid #000; position:relative; box-shadow:0 4px 8px rgba(0,0,0,.35);}
.xm-gift.sm{width:28px; height:22px;}
.xm-gift i{position:absolute; left:50%; top:-3px; bottom:-3px; width:5px; transform:translateX(-50%); border-left:3px solid #000; border-right:3px solid #000;}
.xm-bulb{animation:xmBlink 1.7s ease-in-out infinite alternate;}
@keyframes xmBlink{from{opacity:1;} to{opacity:.35;}}
.xm-flake{position:absolute; top:-14px; border-radius:50%; background:#fff;
  box-shadow:0 0 4px rgba(255,255,255,.9); animation-name:xmFall; animation-timing-function:linear; animation-iteration-count:infinite;}
@keyframes xmFall{
  0%{transform:translate(0,-6vh);}
  50%{transform:translate(16px,52vh);}
  100%{transform:translate(-8px,112vh);}
}
@media (max-width:1240px){
  .xm-tl{left:6px;} .xm-tr{right:6px;}
  .xm-tree{opacity:.9;}
}
@media (max-width:720px){
  .xm-g1{left:-140px;} .xm-g2{right:-140px;}
  .xm-tree{opacity:.5;}
  .xm-tl{left:-60px;} .xm-tr{right:-60px;}
}
.calm #xmasSnow{display:none;}
.calm .xm-bulb{animation:none;}
@media (prefers-reduced-motion: reduce){
  .xm-bulb{animation:none;}
}
  /* ===== v7.1 КРАСОЧНОЕ МЕНЮ ===== */
  @keyframes logoShift{0%,100%{background-position:0% 50%;}50%{background-position:100% 50%;}}
  h1.logo{background:linear-gradient(90deg,#ffd35c 0%,#ff8ac2 22%,#8a6bff 45%,#4fc3f7 68%,#7dff8a 85%,#ffd35c 100%);
    background-size:280% 100%; -webkit-background-clip:text; background-clip:text;
    color:transparent; -webkit-text-fill-color:transparent;
    filter:drop-shadow(3px 3px 0 #000) drop-shadow(-1px -1px 0 #000);
    animation:logoShift 7s ease-in-out infinite;}
  .subtitle{color:#c8cdf5;}
  @keyframes panelGlow{0%,100%{opacity:.85;}50%{opacity:1;}}
  #menuScreen > .panel{position:relative; overflow:hidden;
    background:linear-gradient(180deg,#2f3364 0%,#252a52 60%,#20234a 100%);}
  #menuScreen > .panel::before{content:""; position:absolute; left:0; top:0; right:0; height:6px;
    background:linear-gradient(90deg,var(--pc,#e14b3b) 0%,var(--pc,#e14b3b) 34%,rgba(0,0,0,0) 100%);
    animation:panelGlow 2.6s ease-in-out infinite;}
  #menuScreen > .panel:nth-of-type(4){--pc:#e14b3b;}
  #menuScreen > .panel:nth-of-type(5){--pc:#3a7bd5;}
  #menuScreen > .panel:nth-of-type(6){--pc:#f2b53a;}
  #menuScreen > .panel:nth-of-type(7){--pc:#39b54a;}
  #menuScreen > .panel h2{position:relative; color:#fff;}
  #menuScreen > .panel h2::after{content:""; position:absolute; left:0; bottom:-3px; height:4px; width:56px;
    background:linear-gradient(90deg,var(--pc,#f2b53a),rgba(0,0,0,0));}
  .btn{background-image:linear-gradient(180deg,rgba(255,255,255,.28),rgba(255,255,255,0) 48%,rgba(0,0,0,.25));}
  .btn:not(:disabled):hover{box-shadow:0 4px 0 #000,0 0 16px rgba(255,255,255,.35);}
  .btn.green{background-color:#2e9e46; background-image:linear-gradient(180deg,#4ed06a,#247d33);}
  .btn.red{background-color:#c0392b; background-image:linear-gradient(180deg,#ef6b55,#8e2418);}
  .btn.gold{background-color:#b8860b; background-image:linear-gradient(180deg,#ffd35c,#a57509); color:#2b1c00; text-shadow:none;}
  @keyframes playPulse{0%,100%{box-shadow:0 4px 0 #000,0 0 0 rgba(110,255,140,0);}50%{box-shadow:0 4px 0 #000,0 0 22px rgba(110,255,140,.75);}}
  #btnPlay{background-color:#2e9e46; background-image:linear-gradient(180deg,#5ee87e,#1f7a30); font-weight:bold; animation:playPulse 1.6s ease-in-out infinite;}
  @keyframes mapSel{0%,100%{outline-color:#ffd35c;}50%{outline-color:#fff;}}
  .mapcard{background:linear-gradient(180deg,#1d2140,#12142a);}
  .mapcard:hover{transform:translateY(-4px); box-shadow:0 4px 0 #000,0 0 18px rgba(255,211,92,.55);}
  .mapcard.sel{animation:mapSel 1.2s ease-in-out infinite;}
  .mapcard .mname{color:#ffe9a8;}
  .modebtn{background-image:linear-gradient(180deg,rgba(255,255,255,.3),rgba(0,0,0,.22));}
  #modeList .modebtn:nth-child(5n+1){background-color:#3a7bd5;}
  #modeList .modebtn:nth-child(5n+2){background-color:#c95f10;}
  #modeList .modebtn:nth-child(5n+3){background-color:#2e9e46;}
  #modeList .modebtn:nth-child(5n+4){background-color:#7a3cc9;}
  #modeList .modebtn:nth-child(5n+5){background-color:#b33250;}
  .modebtn.sel{filter:brightness(1.18); box-shadow:0 0 16px rgba(255,211,92,.55);}
  .mb-quests{background-color:#c95f10;}
  .mb-cases{background-color:#2e9e46;}
  .mb-settings{background-color:#4a5578;}
  .mb-rating{background-color:#a57509; color:#ffe9a8;}
  .mb-tier{background-color:#7a3cc9;}
  .mb-log{background-color:#a03a2a;}
  .mb-enc{background-color:#1f7fa8;}
  .menuExtra .mbtn:not(:disabled):hover{box-shadow:0 3px 0 #000,0 0 14px rgba(255,255,255,.4); transform:translateY(-2px);}
  .coinpill{background:linear-gradient(180deg,#2a2d54,#1a1c38); box-shadow:inset 0 0 12px rgba(0,0,0,.5);}
  .coinpill span{color:#ffd35c; text-shadow:0 0 8px rgba(255,211,92,.5);}
  /* ===== v7.1 КРАСОЧНЫЙ БОЕВОЙ HUD ===== */
  #hud{background:linear-gradient(180deg,#333a72,#262b58); box-shadow:0 4px 0 #000;}
  #hud .hudbox:nth-of-type(1){background:linear-gradient(180deg,#42371a,#2b230e); color:#ffd35c; text-shadow:0 0 8px rgba(255,211,92,.55);}
  #hud .hudbox:nth-of-type(2){background:linear-gradient(180deg,#4a1d1d,#2e1113); color:#ff8a8a; text-shadow:0 0 8px rgba(255,80,80,.5);}
  #hud .hudbox:nth-of-type(3){background:linear-gradient(180deg,#1d3350,#12203a); color:#9fd4ff;}
  @keyframes waveStripes{from{background-position:0 0;}to{background-position:24px 0;}}
  #waveBar{background-image:repeating-linear-gradient(45deg,rgba(255,255,255,.35) 0 6px,rgba(255,255,255,0) 6px 12px),linear-gradient(90deg,#2e9e46,#7dff8a);
    animation:waveStripes 1s linear infinite;}
  #btnWave:not(:disabled){background-color:#2e9e46; background-image:linear-gradient(180deg,#5ee87e,#1f7a30);}
  .ab{background-image:linear-gradient(180deg,#ff9b3d,#b55c0c); text-shadow:1px 1px 0 rgba(0,0,0,.6);}
  .ab:not(:disabled):hover{box-shadow:0 4px 0 #000,0 0 14px rgba(255,155,61,.65);}
  #abHeal{background-image:linear-gradient(180deg,#ff7d9a,#b32b52);}
  #abHeal:not(:disabled):hover{box-shadow:0 4px 0 #000,0 0 14px rgba(255,125,154,.6);}
  #towerPanel{background:linear-gradient(180deg,#2f3364,#232752);}
  #tpName{color:#ffe9a8; text-shadow:1px 1px 0 #000;}
  @keyframes upGlow{0%,100%{box-shadow:0 4px 0 #000,0 0 0 rgba(255,211,92,0);}50%{box-shadow:0 4px 0 #000,0 0 16px rgba(255,211,92,.8);}}
  #btnUp:not(:disabled){animation:upGlow 1.5s ease-in-out infinite;}
  #shop{background:linear-gradient(180deg,#2b2f56,#1e2142);}
  .twbtn{background:linear-gradient(180deg,#1d2140,#12142a);}
  .twbtn.r-common:hover{box-shadow:0 3px 0 #000,0 0 14px rgba(138,143,152,.8);}
  .twbtn.r-rare:hover{box-shadow:0 3px 0 #000,0 0 14px rgba(58,160,255,.85);}
  .twbtn.r-epic:hover{box-shadow:0 3px 0 #000,0 0 14px rgba(180,75,255,.85);}
  .twbtn.r-legend:hover{box-shadow:0 3px 0 #000,0 0 14px rgba(242,181,58,.9);}
  .twbtn.r-myth:hover{box-shadow:0 3px 0 #000,0 0 14px rgba(255,59,212,.9);}
  #banner{background:linear-gradient(180deg,#2f3364,#1e2244);}
  .calm h1.logo,.calm #menuScreen > .panel::before,.calm #btnPlay,.calm .mapcard.sel,
  .calm #waveBar,.calm #btnUp:not(:disabled){animation:none;}
  @media (prefers-reduced-motion: reduce){
    h1.logo,#menuScreen > .panel::before,#btnPlay,.mapcard.sel,#waveBar,#btnUp:not(:disabled){animation:none;}
  }
  /* ===== УДОБНЫЙ ИНТЕРФЕЙС БОЯ ===== */
  .hudgroup{display:flex; align-items:center; gap:6px; background:rgba(0,0,0,.28); border:3px solid #000; padding:5px 8px;}
  #hud .hkHint{order:99; flex-basis:100%;}
  #waveWrap{display:inline-flex; flex-direction:column; gap:2px; min-width:150px;}
  #waveBarOuter{width:100%; height:12px; background:#181820; border:2px solid #000; overflow:hidden;}
  #waveBar{height:100%; width:0; background:#4ec950; transition:width .25s linear;}
  #waveTxt{font-size:10px; color:#8f96d0; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;}
  .twbtn{position:relative; padding-top:9px;}
  .twbtn .hk{position:absolute; top:2px; left:4px; font-style:normal; font-size:9px; color:#8f96d0; border:1px solid #444; padding:0 3px; background:rgba(0,0,0,.4);}
  .twbtn small.pr{display:block; color:#7ee3a0; font-size:11px; margin-top:2px; font-weight:bold;}
  .twbtn small.pr.no{color:#ff7d7d;}
  .twbtn small.lim{display:block; color:#8f96d0; font-size:10px; margin-top:1px;}
  .shopwrap{margin-top:0; flex:0 0 auto; min-height:0;}
  .shophead{display:flex; justify-content:space-between; align-items:baseline; background:var(--panel); border:4px solid #000; border-bottom:none; padding:6px 10px 3px; font-weight:bold; font-size:14px;}
  .shophead .shopsub{font-weight:normal; font-size:11px; color:#8f96d0;}
  .shopwrap #shop{margin-top:0;}
  .tpLv{color:#ffd35c; letter-spacing:2px; font-size:13px;}
  .tpgap{flex:1;}
  @media (max-width:640px){
    #hud{font-size:13px;}
    .hudgroup{flex-wrap:wrap;}
    #btnWave{flex:1;}
    .ab{min-width:86px;}
    #waveWrap{min-width:110px;}
  }
  @media (min-width:761px) and (max-height:860px){
    #hud .hkHint{display:none;}
  }
  @media (max-width:760px){
    #gameScreen{height:auto; overflow:visible; padding:10px;}
    #canvasWrap{flex:0 0 auto;}
    #cv{width:100%; height:auto; max-height:none;}
    #shop{max-height:200px;}
  }
.tpsrch{width:100%;box-sizing:border-box;background:#10162c;color:#fff;border:2px solid #000;padding:5px 8px;font-family:inherit;font-size:13px;margin-bottom:4px;}
.tplist{max-height:260px;overflow-y:auto;border:2px solid #000;background:rgba(0,0,0,.25);}
.tprow{display:flex;align-items:center;gap:5px;padding:4px 6px;border-left:4px solid #888;margin:2px 0;background:rgba(255,255,255,.03);}
.tpnm{flex:1;min-width:0;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;font-size:13px;}
.tpbtn{background:#2a2f5a;color:#fff;border:2px solid #000;font-family:inherit;font-size:12px;font-weight:bold;padding:2px 8px;cursor:pointer;}
.tpbtn:disabled{opacity:.35;cursor:default;}
.tpbtn.tpall{font-size:10px;padding:2px 5px;}
.tpqty{min-width:28px;text-align:center;font-weight:bold;font-size:14px;}
.tpof{color:#8f97c4;font-size:11px;min-width:56px;text-align:right;}
.tpmoney{display:flex;align-items:center;gap:6px;margin-top:8px;font-size:13px;flex-wrap:wrap;}
.tpin{width:110px;background:#10162c;color:#fff;border:2px solid #000;padding:4px 6px;font-family:inherit;font-size:14px;}
.tpclr{background:none;border:none;color:#8f97c4;font-size:11px;cursor:pointer;text-decoration:underline;font-family:inherit;padding:0;}
.trsumbox{border:2px solid #000;background:rgba(0,0,0,.25);padding:8px 10px;font-size:13px;line-height:2;}
.tphead{font-weight:bold;margin-bottom:6px;display:flex;align-items:center;gap:8px;}
</style>
</head>
<body>
<!-- ===== МЕНЮ ===== -->
<div id="menuScreen" class="screen">
<div id="xmasLayer" aria-hidden="true"><div class="xm-bg"></div><div id="xmasSnow"></div><div class="xm-drift"></div><div class="xm-gar xm-g1"><svg viewBox="0 0 420 70" width="420" height="70"><path d="M0,8 Q210,66 420,8" fill="none" stroke="#0c1030" stroke-width="3"/><line x1="32.3" y1="16.2" x2="32.3" y2="22.2" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-0.4s" cx="32.3" cy="27.2" r="5" fill="#f2b53a" stroke="#000" stroke-width="1.5"/><line x1="64.6" y1="23.1" x2="64.6" y2="29.1" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-0.8s" cx="64.6" cy="34.1" r="5" fill="#39b54a" stroke="#000" stroke-width="1.5"/><line x1="96.9" y1="28.6" x2="96.9" y2="34.6" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-1.2s" cx="96.9" cy="39.6" r="5" fill="#4fc3f7" stroke="#000" stroke-width="1.5"/><line x1="129.2" y1="32.7" x2="129.2" y2="38.7" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-1.6s" cx="129.2" cy="43.7" r="5" fill="#ff8ac2" stroke="#000" stroke-width="1.5"/><line x1="161.5" y1="35.5" x2="161.5" y2="41.5" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-2.0s" cx="161.5" cy="46.5" r="5" fill="#e14b3b" stroke="#000" stroke-width="1.5"/><line x1="193.8" y1="36.8" x2="193.8" y2="42.8" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-2.4s" cx="193.8" cy="47.8" r="5" fill="#f2b53a" stroke="#000" stroke-width="1.5"/><line x1="226.2" y1="36.8" x2="226.2" y2="42.8" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-2.8s" cx="226.2" cy="47.8" r="5" fill="#39b54a" stroke="#000" stroke-width="1.5"/><line x1="258.5" y1="35.5" x2="258.5" y2="41.5" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-3.2s" cx="258.5" cy="46.5" r="5" fill="#4fc3f7" stroke="#000" stroke-width="1.5"/><line x1="290.8" y1="32.7" x2="290.8" y2="38.7" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-3.6s" cx="290.8" cy="43.7" r="5" fill="#ff8ac2" stroke="#000" stroke-width="1.5"/><line x1="323.1" y1="28.6" x2="323.1" y2="34.6" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-4.0s" cx="323.1" cy="39.6" r="5" fill="#e14b3b" stroke="#000" stroke-width="1.5"/><line x1="355.4" y1="23.1" x2="355.4" y2="29.1" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-4.4s" cx="355.4" cy="34.1" r="5" fill="#f2b53a" stroke="#000" stroke-width="1.5"/><line x1="387.7" y1="16.2" x2="387.7" y2="22.2" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-4.8s" cx="387.7" cy="27.2" r="5" fill="#39b54a" stroke="#000" stroke-width="1.5"/></svg></div><div class="xm-gar xm-g2"><svg viewBox="0 0 420 70" width="420" height="70"><path d="M0,8 Q210,66 420,8" fill="none" stroke="#0c1030" stroke-width="3"/><line x1="32.3" y1="16.2" x2="32.3" y2="22.2" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-0.4s" cx="32.3" cy="27.2" r="5" fill="#f2b53a" stroke="#000" stroke-width="1.5"/><line x1="64.6" y1="23.1" x2="64.6" y2="29.1" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-0.8s" cx="64.6" cy="34.1" r="5" fill="#39b54a" stroke="#000" stroke-width="1.5"/><line x1="96.9" y1="28.6" x2="96.9" y2="34.6" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-1.2s" cx="96.9" cy="39.6" r="5" fill="#4fc3f7" stroke="#000" stroke-width="1.5"/><line x1="129.2" y1="32.7" x2="129.2" y2="38.7" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-1.6s" cx="129.2" cy="43.7" r="5" fill="#ff8ac2" stroke="#000" stroke-width="1.5"/><line x1="161.5" y1="35.5" x2="161.5" y2="41.5" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-2.0s" cx="161.5" cy="46.5" r="5" fill="#e14b3b" stroke="#000" stroke-width="1.5"/><line x1="193.8" y1="36.8" x2="193.8" y2="42.8" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-2.4s" cx="193.8" cy="47.8" r="5" fill="#f2b53a" stroke="#000" stroke-width="1.5"/><line x1="226.2" y1="36.8" x2="226.2" y2="42.8" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-2.8s" cx="226.2" cy="47.8" r="5" fill="#39b54a" stroke="#000" stroke-width="1.5"/><line x1="258.5" y1="35.5" x2="258.5" y2="41.5" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-3.2s" cx="258.5" cy="46.5" r="5" fill="#4fc3f7" stroke="#000" stroke-width="1.5"/><line x1="290.8" y1="32.7" x2="290.8" y2="38.7" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-3.6s" cx="290.8" cy="43.7" r="5" fill="#ff8ac2" stroke="#000" stroke-width="1.5"/><line x1="323.1" y1="28.6" x2="323.1" y2="34.6" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-4.0s" cx="323.1" cy="39.6" r="5" fill="#e14b3b" stroke="#000" stroke-width="1.5"/><line x1="355.4" y1="23.1" x2="355.4" y2="29.1" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-4.4s" cx="355.4" cy="34.1" r="5" fill="#f2b53a" stroke="#000" stroke-width="1.5"/><line x1="387.7" y1="16.2" x2="387.7" y2="22.2" stroke="#0c1030" stroke-width="2"/><circle class="xm-bulb" style="animation-delay:-4.8s" cx="387.7" cy="27.2" r="5" fill="#39b54a" stroke="#000" stroke-width="1.5"/></svg></div><div class="xm-tree xm-tl"><svg viewBox="0 0 200 250" width="200" height="250"><rect x="86" y="204" width="28" height="42" fill="#6b4a2b" stroke="#3f2b16" stroke-width="3"/><path d="M100,64 L188,208 L12,208 Z" fill="#1e6b3a" stroke="#0f3f21" stroke-width="3"/><path d="M100,64 L12,208 L100,208 Z" fill="#2a8a4d"/><path d="M63.0,104.3 Q100,87.0 137.0,104.3 L122.2,118.7 L77.8,118.7 Z" fill="#ffffff" opacity="0.92"/><path d="M100,36 L162,148 L38,148 Z" fill="#1e6b3a" stroke="#0f3f21" stroke-width="3"/><path d="M100,36 L38,148 L100,148 Z" fill="#2a8a4d"/><path d="M74.0,67.4 Q100,53.9 126.0,67.4 L115.6,78.6 L84.4,78.6 Z" fill="#ffffff" opacity="0.92"/><path d="M100,8 L140,92 L60,92 Z" fill="#1e6b3a" stroke="#0f3f21" stroke-width="3"/><path d="M100,8 L60,92 L100,92 Z" fill="#2a8a4d"/><path d="M83.2,31.5 Q100,21.4 116.8,31.5 L110.1,39.9 L89.9,39.9 Z" fill="#ffffff" opacity="0.92"/><circle class="xm-bulb" style="animation-delay:0.0s" cx="75" cy="107" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-0.3s" cx="125" cy="107" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-0.6s" cx="66" cy="123" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-0.9s" cx="134" cy="123" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-1.2s" cx="56" cy="140" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-1.6s" cx="144" cy="140" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-1.9s" cx="47" cy="156" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-2.2s" cx="153" cy="156" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-2.5s" cx="37" cy="172" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-2.8s" cx="163" cy="172" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-3.1s" cx="100" cy="136" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-3.4s" cx="100" cy="154" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-3.7s" cx="100" cy="172" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-4.0s" cx="100" cy="191" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-4.3s" cx="82" cy="70" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-4.7s" cx="118" cy="70" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.0s" cx="76" cy="82" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.3s" cx="124" cy="82" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.6s" cx="69" cy="95" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.9s" cx="131" cy="95" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-6.2s" cx="62" cy="107" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-6.5s" cx="138" cy="107" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-6.8s" cx="56" cy="120" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-7.1s" cx="144" cy="120" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-7.4s" cx="100" cy="92" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-7.8s" cx="100" cy="106" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-8.1s" cx="100" cy="120" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-8.4s" cx="100" cy="135" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-8.7s" cx="89" cy="33" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.0s" cx="111" cy="33" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.3s" cx="84" cy="43" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.6s" cx="116" cy="43" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.9s" cx="80" cy="52" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-10.2s" cx="120" cy="52" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-10.5s" cx="76" cy="62" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-10.8s" cx="124" cy="62" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-11.2s" cx="72" cy="71" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-11.5s" cx="128" cy="71" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-11.8s" cx="100" cy="50" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-12.1s" cx="100" cy="61" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-12.4s" cx="100" cy="71" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-12.7s" cx="100" cy="82" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><polygon points="100.0,1.0 104.4,11.9 116.2,12.7 107.1,20.3 110.0,31.8 100.0,25.5 90.0,31.8 92.9,20.3 83.8,12.7 95.6,11.9" fill="#ffd93d" stroke="#b8860b" stroke-width="2.5"/></svg><div class="xm-gifts"><div class="xm-gift" style="background:#e14b3b"><i style="background:#f2b53a"></i></div><div class="xm-gift sm" style="background:#2f6bc9"><i style="background:#fff"></i></div></div></div><div class="xm-tree xm-tr"><svg viewBox="0 0 200 250" width="200" height="250"><rect x="86" y="204" width="28" height="42" fill="#6b4a2b" stroke="#3f2b16" stroke-width="3"/><path d="M100,64 L188,208 L12,208 Z" fill="#1e6b3a" stroke="#0f3f21" stroke-width="3"/><path d="M100,64 L12,208 L100,208 Z" fill="#2a8a4d"/><path d="M63.0,104.3 Q100,87.0 137.0,104.3 L122.2,118.7 L77.8,118.7 Z" fill="#ffffff" opacity="0.92"/><path d="M100,36 L162,148 L38,148 Z" fill="#1e6b3a" stroke="#0f3f21" stroke-width="3"/><path d="M100,36 L38,148 L100,148 Z" fill="#2a8a4d"/><path d="M74.0,67.4 Q100,53.9 126.0,67.4 L115.6,78.6 L84.4,78.6 Z" fill="#ffffff" opacity="0.92"/><path d="M100,8 L140,92 L60,92 Z" fill="#1e6b3a" stroke="#0f3f21" stroke-width="3"/><path d="M100,8 L60,92 L100,92 Z" fill="#2a8a4d"/><path d="M83.2,31.5 Q100,21.4 116.8,31.5 L110.1,39.9 L89.9,39.9 Z" fill="#ffffff" opacity="0.92"/><circle class="xm-bulb" style="animation-delay:0.0s" cx="75" cy="107" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-0.3s" cx="125" cy="107" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-0.6s" cx="66" cy="123" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-0.9s" cx="134" cy="123" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-1.2s" cx="56" cy="140" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-1.6s" cx="144" cy="140" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-1.9s" cx="47" cy="156" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-2.2s" cx="153" cy="156" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-2.5s" cx="37" cy="172" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-2.8s" cx="163" cy="172" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-3.1s" cx="100" cy="136" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-3.4s" cx="100" cy="154" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-3.7s" cx="100" cy="172" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-4.0s" cx="100" cy="191" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-4.3s" cx="82" cy="70" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-4.7s" cx="118" cy="70" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.0s" cx="76" cy="82" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.3s" cx="124" cy="82" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.6s" cx="69" cy="95" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-5.9s" cx="131" cy="95" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-6.2s" cx="62" cy="107" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-6.5s" cx="138" cy="107" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-6.8s" cx="56" cy="120" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-7.1s" cx="144" cy="120" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-7.4s" cx="100" cy="92" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-7.8s" cx="100" cy="106" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-8.1s" cx="100" cy="120" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-8.4s" cx="100" cy="135" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-8.7s" cx="89" cy="33" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.0s" cx="111" cy="33" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.3s" cx="84" cy="43" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.6s" cx="116" cy="43" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-9.9s" cx="80" cy="52" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-10.2s" cx="120" cy="52" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-10.5s" cx="76" cy="62" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-10.8s" cx="124" cy="62" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-11.2s" cx="72" cy="71" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-11.5s" cx="128" cy="71" r="4.5" fill="#39b54a" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-11.8s" cx="100" cy="50" r="4.5" fill="#4fc3f7" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-12.1s" cx="100" cy="61" r="4.5" fill="#ff8ac2" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-12.4s" cx="100" cy="71" r="4.5" fill="#e14b3b" stroke="#000" stroke-width="1.2"/><circle class="xm-bulb" style="animation-delay:-12.7s" cx="100" cy="82" r="4.5" fill="#f2b53a" stroke="#000" stroke-width="1.2"/><polygon points="100.0,1.0 104.4,11.9 116.2,12.7 107.1,20.3 110.0,31.8 100.0,25.5 90.0,31.8 92.9,20.3 83.8,12.7 95.6,11.9" fill="#ffd93d" stroke="#b8860b" stroke-width="2.5"/></svg><div class="xm-gifts"><div class="xm-gift sm" style="background:#39b54a"><i style="background:#f2b53a"></i></div></div></div></div>
<h1 class="logo">RETRO TOWER DEFENSE</h1>
<div class="subtitle">Классика старого Роблокса: блоки, стади и волны нубов</div>
<div class="menuExtra" id="menuExtra"></div>
<div class="panel">
<div class="toprow">
<h2 style="border:none;margin:0;padding:0;">Выбери карту</h2>
<div class="coinpill">Монет: <span id="menuCoins">0</span> 💰</div>
<div class="coinpill">Пряники: <span id="menuGb">0</span> 🍪</div>
<div class="coinpill">👤 <span id="menuUser">Гость</span></div>
</div>
<div class="row" id="mapList"></div>
</div>
<div class="panel">
<h2>Режим</h2>
<div class="row" id="modeList"></div>
<div class="statline" id="recLine"></div>
</div>
<div class="panel">
<h2>Промокоды</h2>
<div style="display:flex; gap:8px; flex-wrap:wrap;">
<input id="promoInput" class="btn" style="flex:1; min-width:160px; text-transform:uppercase;" placeholder="ВВЕДИ КОД" maxlength="20">
<button class="btn gold" id="btnPromo">Активировать</button>
</div>
<div class="statline" id="promoMsg">Один код работает один раз.</div>
<div class="statline" id="promoDone"></div>
</div>
<button class="btn" id="btnFSMenu" style="width:100%; padding:10px; margin-bottom:8px;" title="Полный экран">⛶ ПОЛНЫЙ ЭКРАН</button>
<button class="btn green" id="btnPlay" style="width:100%; font-size:20px; padding:14px;">▶ ИГРАТЬ</button>
<div class="copyright">© 2026 RETRO TOWER DEFENSE · Все права защищены · <span class="cpLink" onclick="openInfo('copyright'); beep(760,.06,'square',.04);">⚖ Авторские права</span></div>
</div>
<!-- ===== МЕНЮ КЕЙСОВ ===== -->
<div id="casesScreen" class="screen hidden">
<h1 class="logo" style="font-size:32px; margin-top:10px;">КЕЙСЫ</h1>
<p class="subtitle">Смотри шансы, выбирай кейс и собирай коллекцию башен</p>
<div class="casesTop">
<button class="btn" id="btnCasesBack">← В меню</button>
<div class="coinpill">Монет: <span id="casesCoins">0</span> 💰</div>
<div class="coinpill">Пряники: <span id="casesGb">0</span> 🍪</div>
<div class="coinpill">Открыто кейсов: <span id="casesOpened">0</span></div>
</div>
<div id="casesBig"></div>
</div>
<!-- ===== ИГРА ===== -->
<div id="gameScreen" class="hidden">
<div id="hud">
<div class="hudgroup">
<div class="hudbox">💰 <span id="hudCoins">0</span></div>
<div class="hudbox" id="hudBoxP2" style="display:none">P2 💰 <span id="hudCoins2">0</span></div>
<div class="hudbox">❤️ <span id="hudLives">0</span></div>
<div class="hudbox">Волна: <span id="hudWave">0</span></div>
<div id="waveWrap"><div id="waveBarOuter"><div id="waveBar"></div></div><span id="waveTxt">нажми НАЧАТЬ</span></div>
</div>
<div class="hudgroup">
<button class="btn green" id="btnWave" style="padding:8px 14px; font-size:14px; min-width:110px;">НАЧАТЬ</button>
<button class="btn ab" id="abStrike" title="Авиаудар: выбери и кликни по карте (клавиша A)">💥</button>
<button class="btn ab" id="abHeal" title="Ремонт базы: +6 жизней (клавиша R)">❤️</button>
</div>
<div class="hudgroup">
<label class="switch"><input type="checkbox" id="chkAuto"> АВТО-СКИП</label>
<button class="btn" id="btnSpeed" style="padding:8px 12px; font-size:13px;" title="Скорость игры (клавиша V)">x1</button>
<button class="btn" id="btnMusic" style="padding:8px 12px; font-size:13px;" title="Музыка вкл/выкл">🎵</button>
<button class="btn" id="btnFS" style="padding:8px 12px; font-size:13px;" title="Полный экран (клавиша F)">⛶</button>
<button class="btn gold" id="btnPause" style="padding:8px 12px; font-size:13px;" title="Пауза (клавиша P или Space)">⏸</button>
<button class="btn red" id="btnQuit" style="padding:8px 12px; font-size:13px;">Выход</button>
</div>
<div class="spacer"></div>
<span class="hkHint">1–9 башня · Space волна/пауза · A авиаудар · R ремонт · V скорость · U улучшить · Del продать</span>
</div>
<div id="canvasWrap">
<canvas id="cv" width="1280" height="896"></canvas>
<div id="msg" class="hidden"></div>
<div id="banner" class="hidden"></div>
<div id="fxLayer"></div>
</div>
<div id="towerPanel">
<span class="tpLv" id="tpLv"></span>
<span id="tpName" style="font-weight:bold;"></span>
<span id="tpStats" style="color:#aeb4e8;"></span>
<span class="tpgap"></span>
<button class="btn gold" id="btnUp" style="padding:8px 12px; font-size:13px;">Улучшить</button>
<button class="btn red" id="btnSell" style="padding:8px 12px; font-size:13px;">Продать</button>
<button class="btn" id="btnPri" style="padding:8px 10px; font-size:12px;">🎯 Первый</button>
<button class="btn" id="btnTpClose" title="Закрыть панель" style="padding:8px 10px; font-size:12px;">✕</button>
</div>
<div class="shopwrap">
<div class="shophead"><span>🏰 ТОЧКА БАШЕН</span><span class="shopsub">кликни башню, потом по полю · наведи на карточку для подробностей</span></div>
<div id="shop"></div>
</div>
</div>
<!-- ===== КЕЙС ===== -->
<div id="overlay" class="hidden">
<div id="caseBox">
<div id="rays"></div>
<div id="caseGlow"></div>
<div id="caseFlash"></div>
<h2 style="letter-spacing:1px; position:relative; z-index:4;" id="caseTitle">КЕЙС «НОВОГОДНИЙ КЕЙС»</h2>
<div id="caseArt">
<div class="cshadow3"></div>
<div class="cbeam"></div>
<div class="crate">
<div class="cface cf-back"></div>
<div class="cface cf-left"></div>
<div class="cface cf-right"></div>
<div class="cface cf-bottom"></div>
<div class="cbody"></div>
<div class="cprize"><i class="pzHalo"></i><div class="cprizeSpin"><i class="pz pzF"></i><i class="pz pzB"></i><i class="pz pzL"></i><i class="pz pzR"></i><i class="pz pzT"></i><i class="pz pzD"></i></div><img class="pzPortrait" alt=""></div>
<div class="clidWrap"><div class="clid"><i class="clatch"></i></div></div>
</div>
</div>
<div id="caseReveal">Нажми «Открыть»!</div>
<div id="qtyRow" class="row" style="justify-content:center; position:relative; z-index:4;">
<button class="btn qtybtn qon" data-q="1">×1</button>
<button class="btn qtybtn" data-q="5">×5</button>
<button class="btn qtybtn" data-q="10">×10</button>
<button class="btn qtybtn" data-q="100">×100</button>
</div>
<div class="row" style="justify-content:center; position:relative; z-index:4;">
<button class="btn gold" id="btnOpenCase">Открыть — 150 💰</button>
<button class="btn red" id="btnCloseCase">Закрыть</button>
</div>
</div>
</div>
<!-- ===== ДОП. МЕНЮ: НАСТРОЙКИ / РЕЙТИНГ / ТИР-ЛИСТ / ОБНОВЛЕНИЯ / ЭНЦИКЛОПЕДИЯ ===== -->
<div id="infoOv" class="hidden">
<div id="infoBox">
<div id="infoTabs"></div>
<div id="infoBody"></div>
<div class="row" style="justify-content:center; margin-top:12px;">
<button class="btn red" id="btnCloseInfo">Закрыть</button>
</div>
</div>
</div>
<!-- ===== ИНВЕНТАРЬ ===== -->
<div id="invOv" class="hidden">
<div id="invBox">
<div id="invTitle">🎒 Инвентарь</div>
<div id="invBody">
<div class="invEmpty">
<div class="invEmptyIcon">📦</div>
<div class="invEmptyTxt">Здесь пока пусто</div>
<div class="invEmptySub">Инвентарь в разработке — что-то интересное появится позже</div>
</div>
</div>
<div class="row" style="justify-content:center; margin-top:12px;">
<button class="btn red" id="btnCloseInv">Закрыть</button>
</div>
</div>
</div>
<script>
'use strict';
var TILE=32, COLS=20, ROWS=14;
var cv=document.getElementById('cv'), ctx=cv.getContext('2d');
/* ---------- ДАННЫЕ ---------- */
var RARITY={common:{n:'Обычная',cls:'r-common',col:'#8a8f98'}, rare:{n:'Редкая',cls:'r-rare',col:'#3aa0ff'},
  epic:{n:'Эпик',cls:'r-epic',col:'#b44bff'}, legend:{n:'Легендарка',cls:'r-legend',col:'#f2b53a'}, myth:{n:'Мифик',cls:'r-myth',col:'#ff3bd4'}, godly:{n:'Годли',cls:'r-godly',col:'#ffd75e'}};
/* Лимит одинаковых башен в бою (штук на поле) */
var LIMITS={common:4, rare:3, epic:3, legend:2, myth:2, godly:1};
var TOWERS=[ {id:'elf', name:'Эльф', rarity:'common', cost:180,
  lv:[{dmg:3,rate:0.5,range:115}, {dmg:6,rate:0.45,range:128,cost:140}, {dmg:8,rate:0.4,range:142,cost:300}], info:'Стреляет сразу в три цели подарочными стрелами'},
 {id:'snowman', name:'Снеговик', rarity:'rare', cost:420,
  lv:[{dmg:11,rate:0.9,range:120,slow:0.5,slowT:2.2}, {dmg:21,rate:0.85,range:132,slow:0.55,slowT:2.5,cost:320}, {dmg:31,rate:0.8,range:145,slow:0.6,slowT:2.8,cost:640}], info:'Снежки бьют и оставляют ледяные лужи — враги скользят'},
 {id:'nutcracker', name:'Щелкунчик', rarity:'epic', cost:950,
  lv:[{dmg:59,rate:1.4,range:140}, {dmg:102,rate:1.3,range:155,cost:600}, {dmg:146,rate:1.2,range:170,cost:1200}], info:'Щёлкает нубов как орехи, щит Щитовика сносит одним ударом'},
 {id:'santa', name:'Санта', rarity:'legend', cost:2000,
  lv:[{dmg:100,rate:1.2,range:165,splash:85}, {dmg:170,rate:1.1,range:180,splash:95,cost:1300}, {dmg:240,rate:1,range:200,splash:108,cost:2500}], info:'Каждый 15-й залп — двойной подарок: ×2.4 урона'},
 {id:'krampus', name:'Крампус', rarity:'legend', cost:2400,
  lv:[{dmg:112,rate:1.1,range:175,slow:0.6,slowT:2,splash:55,fearCd:10}, {dmg:178,rate:1,range:190,slow:0.65,slowT:2.2,splash:65,fearCd:9,cost:1400}, {dmg:244,rate:0.9,range:210,slow:0.7,slowT:2.5,splash:75,fearCd:8,cost:2800}], info:'Наводит ужас: враги в радиусе пугаются и бегут НАЗАД'},
 {id:'napstablook', name:'Напстаблук', rarity:'common', cost:220,
  lv:[{dmg:5,rate:0.9,range:115,slow:0.35,slowT:1.6}, {dmg:8,rate:0.8,range:125,slow:0.4,slowT:1.8,cost:150}, {dmg:11,rate:0.7,range:140,slow:0.45,slowT:2,cost:300}], info:'Плачет призрачными слезами и тормозит врагов. Ох, как неловко'},
 {id:'flowey', name:'Флауи', rarity:'common', cost:260,
  lv:[{dmg:3,rate:0.5,range:110,multi:2}, {dmg:5,rate:0.45,range:120,multi:2,cost:180}, {dmg:7,rate:0.4,range:135,multi:2,cost:380}], info:'Как поживаешь? Лупит pellet-ами сразу по двум целям'},
 {id:'papyrus', name:'Папирус', rarity:'rare', cost:400,
  lv:[{dmg:19,rate:1.3,range:130,splash:45}, {dmg:36,rate:1.2,range:140,splash:52,cost:300}, {dmg:52,rate:1.1,range:155,splash:62,cost:620}], info:'Махает костями по площади: NYEH HEH HEH!'},
 {id:'alphys', name:'Альфис', rarity:'rare', cost:430,
  lv:[{dmg:7,rate:0.4,range:120}, {dmg:12,rate:0.36,range:132,cost:330}, {dmg:18,rate:0.32,range:148,cost:660}], info:'Научный лазер из Лаборатории. Бешеная скорострельность'},
 {id:'undyne', name:'Андайн', rarity:'epic', cost:850,
  lv:[{dmg:47,rate:1.2,range:160,splash:50}, {dmg:92,rate:1.1,range:175,splash:58,cost:700}, {dmg:136,rate:1,range:195,splash:68,cost:1400}], info:'Копьё угадывает, где враг БУДЕТ. NGAAAHH!'},
 {id:'mettaton', name:'МЕТТАТОН', rarity:'myth', cost:1500,
  lv:[{dmg:26,rate:0.3,range:170,multi:2,discoCd:10,discoDmg:30}, {dmg:35,rate:0.3,range:190,multi:2,discoCd:8.5,discoDmg:30,cost:1000}, {dmg:36,rate:0.3,range:215,multi:3,discoCd:7,discoDmg:50,cost:2000}], info:'ШОУ-ВРЕМЯ! Залпы в такт + ДИСКО-ЗАЛП по всем врагам'},
 {id:'mettaton_neo', name:'МЕТАТТОН НЕО', rarity:'godly', cost:1800, promo:true,
  lv:[{dmg:30,rate:0.3,range:190,multi:3,discoCd:9,discoDmg:60,heelCd:30,heelDmg:250}, {dmg:44,rate:0.3,range:210,multi:3,discoCd:7.5,discoDmg:90,heelCd:30,heelDmg:350,cost:1500}, {dmg:46,rate:0.3,range:240,multi:4,discoCd:6,discoDmg:130,heelCd:30,heelDmg:500,cost:3000}],
  info:'НЕО-ФОРМА! Розовые крылья-пушки, залпы в такт + ДИСКО-ЗАЛП по всем врагам + БРОСОК КАБЛУКА-РАКЕТЫ раз в 30 секунд («ОУ ЕС!»). Только крафт'},
 {id:'spirit', name:'НОВОГОДНИЙ ДУХ', rarity:'godly', cost:1600, promo:true,
  lv:[{dmg:28,rate:0.32,range:185,multi:3,stormCd:11,stormDmg:45,aura:0.1,auraCd:0.9}, {dmg:40,rate:0.32,range:205,multi:3,stormCd:9,stormDmg:70,aura:0.1,auraCd:0.9,cost:1300}, {dmg:55,rate:0.32,range:235,multi:3,stormCd:7.5,stormDmg:100,aura:0.1,auraCd:0.9,cost:2600}],
  info:'НОВОГОДНИЙ ДУХ! Парящий призрак в шапке Санты: залпы снежками по трём целям + ВЬЮГА с заморозкой + АУРА ДУХА: +10% урона и −10% кд всем в радиусе. Только крафт'},
 {id:'sans', name:'Санс', rarity:'legend', cost:2400,
  lv:[{dmg:118,rate:0.95,range:210,slow:0.65,slowT:2.4}, {dmg:188,rate:0.85,range:230,slow:0.7,slowT:2.7,cost:1500}, {dmg:258,rate:0.75,range:260,slow:0.75,slowT:3,cost:3000}], info:'Карма работает медленно, но отсюда никто не уходит, приятель'},
 {id:'asriel', name:'Асриэль', rarity:'legend', cost:2600,
  lv:[{dmg:118,rate:1,range:190,splash:110}, {dmg:202,rate:0.95,range:210,splash:125,cost:1600}, {dmg:285,rate:0.85,range:235,splash:145,cost:3200}], info:'Бог Гипердоли: метеоры заливают болью всю арену'},
 {id:'mango', name:'Манго', rarity:'myth', cost:1488, promo:true,
  lv:[{dmg:300,rate:1,range:180}, {dmg:310,rate:1,range:190,cost:67}, {dmg:340,rate:0.5,range:205,cost:230}, {dmg:367,rate:0.5,range:215,cost:240,mangoCd:13,mangoDmg:367}, {dmg:1488,rate:0.5,range:230,multi:3,cost:1000,mangoCd:13,mangoDmg:500}], info:'Тропический промо-босс: сочный урон и броски МАНГО со взрывом'},
 {id:'noob', name:'Нуб', rarity:'common', cost:80,
  lv:[{dmg:2,rate:0.6,range:105}, {dmg:4,rate:0.55,range:115,cost:70}, {dmg:6,rate:0.5,range:128,cost:150}], info:'Обычный нуб: слабый урон, зато дёшево'},
 {id:'noobgun', name:'Нуб пулемётчик', rarity:'common', cost:220,
  lv:[{dmg:3,rate:0.2,range:120}, {dmg:5,rate:0.18,range:132,cost:160}, {dmg:7,rate:0.16,range:145,cost:330}], info:'Поливает нубов свинцом — сильнее обычного нуба, но уже не безнаказанно'},
 {id:'miner', name:'Нуб минёр', rarity:'rare', cost:380,
  lv:[{dmg:6,rate:1,range:130,mineCd:5,mineDmg:60,mineN:3}, {dmg:9,rate:1,range:140,mineCd:4.5,mineDmg:90,mineN:4,cost:260}, {dmg:12,rate:1,range:150,mineCd:4,mineDmg:130,mineN:5,cost:520}], info:'Ставит на дорогу мины: наехал — БУМ, урон по области'},
 {id:'mason', name:'Нуб строитель', rarity:'rare', cost:420,
  lv:[{dmg:5,rate:1.2,range:110,wallCd:9,wallHp:220}, {dmg:8,rate:1.1,range:120,wallCd:8,wallHp:320,cost:280}, {dmg:11,rate:1,range:130,wallCd:7,wallHp:450,cost:560}], info:'Строит стены на дороге: враг ломает, пока не сломает — не пройдёт'},
 {id:'noobfrozen', name:'Нуб Frozen', rarity:'epic', cost:650,
  lv:[{dmg:8,rate:0.9,range:130,frostCd:6,frostT:2.2}, {dmg:12,rate:0.85,range:142,frostCd:5,frostT:2.8,cost:420}, {dmg:17,rate:0.8,range:155,frostCd:4,frostT:3.5,cost:850}], info:'Раз в несколько секунд вмораживает ближайшего врага намертво'},
 {id:'noobacid', name:'Нуб кислотный', rarity:'rare', cost:300,
  lv:[{dmg:6,rate:0.8,range:115,burn:6,burnT:4}, {dmg:9,rate:0.75,range:127,burn:9,burnT:4.5,cost:220}, {dmg:13,rate:0.7,range:140,burn:13,burnT:5,cost:450}], info:'Кислота разъедает врага: урон постепенно после попадания'},
 {id:'soldat', name:'Солдат', rarity:'rare', cost:400,
  lv:[{dmg:24,rate:1.1,range:135,grenCd:10,grenDmg:60,grenR:55},
      {dmg:38,rate:1,range:148,grenCd:9,grenDmg:95,grenR:62,cost:330},
      {dmg:54,rate:.9,range:162,grenCd:8,grenDmg:135,grenR:70,cost:660}],
  info:'Меткий стрелок, раз в 10 секунд кидает гранату по площади'},
 {id:'hmg', name:'Тяжёлый пулемётчик', rarity:'epic', cost:750,
  lv:[{dmg:5,rate:.14,range:125}, {dmg:8,rate:.12,range:138,cost:520}, {dmg:12,rate:.1,range:152,cost:1050}],
  info:'Очередь без остановки: урон в секунду выше, чем у всех'},
 {id:'grenadier', name:'Гранатомётчик', rarity:'epic', cost:850,
  lv:[{dmg:55,rate:1.35,range:150,splash:60}, {dmg:88,rate:1.25,range:165,splash:70,cost:560}, {dmg:125,rate:1.15,range:180,splash:80,cost:1120}],
  info:'Гранаты бьют по площади — достаётся всей толпе'},
 {id:'saper', name:'Сапёр', rarity:'epic', cost:700,
  lv:[{dmg:0,rate:1,range:140,netCd:7,netN:3,wireDmg:8},
      {dmg:0,rate:1,range:152,netCd:6,netN:4,wireDmg:12,cost:440},
      {dmg:0,rate:1,range:165,netCd:5,netN:5,wireDmg:17,cost:880}],
  info:'Колючая проволока: тормозит врагов и наносит урон, сам не стреляет'},
 {id:'militarybase', name:'Военная база', rarity:'legend', cost:2600,
  lv:[{dmg:0,rate:1,range:160,vehCd:11,vehTier:1},
      {dmg:0,rate:1,range:170,vehCd:10,vehTier:2,cost:1200},
      {dmg:0,rate:1,range:185,vehCd:9,vehTier:3,cost:2400},
      {dmg:0,rate:1,range:200,vehCd:8,vehTier:4,cost:4200}],
  info:'Призывает машины: джип → бронемашина → БТР → ТАНК'},
 {id:'bugnoob', name:'Забаганный нуб', rarity:'common', cost:140,
  lv:[{dmg:3,rate:.55,range:110},{dmg:5,rate:.5,range:120,cost:110},{dmg:8,rate:.45,range:135,cost:240}],
  info:'Стреляет «битыми спрайтами»: разноцветными квадратами-артефактами текстур'},
 {id:'slime', name:'Пиксельный Слизень', rarity:'rare', cost:280,
  lv:[{dmg:5,rate:.7,range:115,burn:7,burnT:4,divK:15,divMax:4,divLife:30},
      {dmg:9,rate:.65,range:127,burn:11,burnT:4.5,divK:15,divMax:4,divLife:30,cost:230},
      {dmg:14,rate:.6,range:140,burn:16,burnT:5,divK:15,divMax:4,divLife:30,cost:460}],
  info:'Плюётся 8-битными кислотными шарами. Каждые 15 убийств делится: мини-копия (до 4, живут 30 с, 50% урона)'},
 {id:'broken', name:'ПОЛОМАННЫЙ', rarity:'epic', cost:800,
  lv:[{dmg:45,rate:1.3,range:145,brokenEvery:5,brokenT:3},
      {dmg:80,rate:1.2,range:160,brokenEvery:5,brokenT:3,cost:560},
      {dmg:115,rate:1.1,range:175,brokenEvery:5,brokenT:3.5,cost:1100}],
  info:'Стреляет перевёрнутыми спрайтами стрелков. Каждый 5-й удар ломает врага: он разворачивается и идёт назад 3 с'},
 {id:'survivor', name:'Выживший с битой', rarity:'common', cost:100,
  lv:[{dmg:18,rate:.8,range:90,knockEvery:4,knockPx:25},
      {dmg:26,rate:.75,range:100,knockEvery:4,knockPx:30,cost:120},
      {dmg:36,rate:.7,range:112,knockEvery:3,knockPx:35,cost:260}],
  info:'Ближний бой битой: каждый 4-й удар отталкивает врага назад на 25 пикселей'},
 {id:'biochem', name:'Биохимик-распылитель', rarity:'rare', cost:220,
  lv:[{dmg:4,rate:3,range:130,goof:1,gooSlow:.09,gooDps:2,gooT:4},
      {dmg:6,rate:2.8,range:145,goof:1,gooSlow:.1,gooDps:3,gooT:4.5,cost:180},
      {dmg:8,rate:2.6,range:160,goof:1,gooSlow:.11,gooDps:4,gooT:5,cost:420}],
  info:'Лужа слизи на 4 сек: замедляет на 9%, урон раз в 0,5 сек'},
 {id:'capsule', name:'Лабораторная Капсула', rarity:'epic', cost:450,
  lv:[{dmg:30,rate:1.3,range:165},
      {dmg:40,rate:1.3,range:180,cost:300},
      {dmg:52,rate:1.3,range:195,cost:650}],
  info:'Метает колбы с реагентом: 30 урона раз в 1,3 сек, радиус 165'},
 {id:'zero', name:'Нулевой Пациент', rarity:'legend', cost:850,
  lv:[{dmg:45,rate:1.2,range:150,poison:15,poisonT:4,infect:1},
      {dmg:60,rate:1.1,range:165,poison:20,poisonT:4,infect:1,cost:400},
      {dmg:80,rate:1,range:180,poison:28,poisonT:5,infect:1,cost:800}],
  info:'Заражает цель: при смерти — взрыв на 80 урона по площади и зомби-союзник (100 ХП)'},
 {id:'omega', name:'Охотник «Омега»', rarity:'myth', cost:1500,
  lv:[{dmg:22,rate:.15,range:220,napalm:300,napalmCd:15,napalmD:50,napalmT:3},
      {dmg:30,rate:.15,range:240,napalm:380,napalmCd:14,napalmD:60,napalmT:3,cost:700},
      {dmg:40,rate:.13,range:260,napalm:460,napalmCd:12,napalmD:75,napalmT:4,cost:1400}],
  info:'Миниган 0,15 сек + напалм раз в 15 сек: 300 урона по области и горение 50/сек на 3 сек'},
 {id:'hypnoob', name:'Гипер нуб', rarity:'common', cost:170,
  lv:[{dmg:4,rate:.5,range:120},{dmg:7,rate:.45,range:132,cost:160},{dmg:10,rate:.4,range:145,cost:340}],
  info:'Слабый урон, зато дёшево: стреляет лазерным пистолетом'},
 {id:'hypcop', name:'Гипер полицейский', rarity:'rare', cost:480,
  lv:[{dmg:13,rate:.8,range:135},{dmg:23,rate:.75,range:150,cost:380},{dmg:36,rate:.7,range:165,cost:760}],
  info:'Средний урон за среднюю цену: метко бьёт пистолетом'},
 {id:'hypeng', name:'Гипер инженер', rarity:'epic', cost:900,
  lv:[{dmg:0,rate:1,range:140,turDmg:13,turRate:.6,turRange:140},
      {dmg:0,rate:1,range:145,turDmg:19,turRate:.55,turRange:147,cost:520},
      {dmg:0,rate:1,range:150,turDmg:25,turRate:.5,turRange:154,cost:1000},
      {dmg:0,rate:1,range:155,turDmg:33,turRate:.46,turRange:160,cost:1800},
      {dmg:0,rate:1,range:160,turDmg:41,turRate:.42,turRange:166,cost:3000}],
  info:'Сам не атакует: рядом стоит турель, которая усиливается с каждым улучшением инженера — всего 5 уровней'},
 {id:'hyplaser', name:'Гипер лазер нуб', rarity:'legend', cost:1900,
  lv:[{dmg:14,rate:.12,range:150},{dmg:24,rate:.11,range:165,cost:900},{dmg:36,rate:.1,range:180,cost:1800}],
  info:'Не прекращая поливает цель красным лазером — урон капает каждые доли секунды'},
 {id:'hypmech', name:'Гипер меха нуб', rarity:'myth', cost:2800,
  lv:[{dmg:120,rate:1.1,range:165,grenCd:60,grenDmg:190,grenR:85},
      {dmg:210,rate:1,range:180,grenCd:60,grenDmg:330,grenR:95,cost:1400},
      {dmg:310,rate:.95,range:195,grenCd:60,grenDmg:480,grenR:105,cost:2800}],
  info:'Сильный урон со средним кд, а раз в минуту пускает ракету: 190/330/480 урона по площади'}];
function T(id){for(var i=0;i<TOWERS.length;i++) if(TOWERS[i].id===id) return TOWERS[i]; return null;}
/* индивидуальные рост (h) и хитбокс (hb) каждой башни — при улучшении не меняются */
var THB={elf:[1,17],snowman:[1.05,18],nutcracker:[1.05,18],santa:[1.2,21],krampus:[1.2,21],napstablook:[.9,15],flowey:[.9,15],papyrus:[1.1,19],alphys:[.95,16],undyne:[1.1,19],mettaton:[1.15,20],mettaton_neo:[1.25,21],spirit:[1.1,19],sans:[1,17],asriel:[1.2,21],mango:[.9,15],noob:[.95,16],noobgun:[1,17],miner:[.95,16],mason:[1,17],noobfrozen:[1,17],noobacid:[1,17],soldat:[1,17],hmg:[1.05,18],grenadier:[1.05,18],saper:[1,17],militarybase:[1.25,22],bugnoob:[.9,15],slime:[.85,14],broken:[1.1,19],survivor:[.95,16],biochem:[1.05,18],capsule:[1.15,20],zero:[1.2,21],omega:[1.3,23],hypmech:[2,30]};
for(var _ti=0;_ti<TOWERS.length;_ti++){var _ta=THB[TOWERS[_ti].id]||[1,17];TOWERS[_ti].h=_ta[0];TOWERS[_ti].hb=_ta[1];}
var VEH={
 1:{name:'Джип',spd:62,life:13,hp:120,range:95,dmg:7,rate:.5},
 2:{name:'Бронемашина',spd:56,life:16,hp:280,range:100,dmg:11,rate:.55},
 3:{name:'БТР',spd:50,life:19,hp:480,range:115,dmg:16,rate:.45},
 4:{name:'ТАНК',spd:38,life:24,hp:950,range:145,dmg:95,rate:2.2,splash:55},
 6:{name:'Зомби-союзник',spd:52,life:22,hp:100,range:26,dmg:8,rate:.7,melee:1}};
var MAPS={
 classic:{name:'Классика', theme:'grass', desc:'Трава, нубы, ностальгия',
  path:[[0,3],[6,3],[6,10],[13,10],[13,4],[19,4]]},
 desert:{name:'Пустыня', theme:'desert', desc:'Песок и зигзаги',
  path:[[10,0],[10,5],[3,5],[3,11],[16,11],[16,7],[19,7]]},
 volcano:{name:'Вулкан', theme:'lava', desc:'Огонь и длинный маршрут',
  path:[[0,7],[4,7],[4,2],[10,2],[10,12],[15,12],[15,6],[19,6]]},
 ice:{name:'Ледник', theme:'ice', desc:'Скользкие льды и развилки',
  path:[[0,2],[7,2],[7,6],[2,6],[2,11],[12,11],[12,4],[19,4]]},
 castle:{name:'Замок', theme:'stone', desc:'Петля вокруг крепости',
  path:[[0,7],[3,7],[3,2],[16,2],[16,11],[10,11],[10,7],[19,7]]},
 night:{name:'Ночной город', theme:'night', desc:'Неон и тёмные переулки',
  path:[[9,0],[9,6],[2,6],[2,12],[17,12],[17,3],[19,3]]},
 space:{name:'Космос', theme:'space', desc:'Долгая орбита вокруг звёзд',
  path:[[0,1],[14,1],[14,7],[5,7],[5,12],[19,12]]},
 maze:{name:'Лабиринт', theme:'maze', desc:'Змейка через всю карту',
  path:[[0,1],[19,1],[19,4],[0,4],[0,7],[19,7],[19,10],[0,10],[0,13],[19,13]]},
 beach:{name:'Пляж', theme:'beach', desc:'Песок, волны и шезлонги',
  path:[[0,6],[5,6],[5,2],[11,2],[11,11],[16,11],[16,6],[19,6]]},
 jungle:{name:'Джунгли', theme:'jungle', desc:'Густая зелень и тропа',
  path:[[0,12],[4,12],[4,3],[8,3],[8,10],[13,10],[13,2],[19,2]]},
 candy:{name:'Конфетная фабрика', theme:'candy', desc:'Сладкий марш-бросок',
  path:[[0,3],[5,3],[5,8],[9,8],[9,2],[14,2],[14,11],[19,11]]},
 toxic:{name:'Отходы', theme:'toxic', desc:'Токсичное болото у реактора',
  path:[[0,11],[6,11],[6,5],[12,5],[12,12],[19,12]]},
 village:{name:'Деревня', theme:'farm', desc:'Поля и просёлочные дороги',
  path:[[0,0],[4,0],[4,13],[10,13],[10,1],[16,1],[16,9],[19,9]]},
 crater:{name:'Вулкан-кратер', theme:'crater', desc:'Кольцо огненной лавы вокруг кратера',
  path:[[0,6],[3,6],[3,12],[9,12],[9,2],[14,2],[14,7],[19,7]]},
 metro:{name:'Метро', theme:'metro', desc:'Туннели между станциями',
  path:[[0,8],[8,8],[8,2],[13,2],[13,11],[19,11]]},
 sky:{name:'Небесный остров', theme:'sky', desc:'Маршрут по парящим островам',
  path:[[0,2],[6,2],[6,9],[12,9],[12,3],[19,3]]},
 lagoon:{name:'Коралловая лагуна', theme:'lagoon', desc:'S-образный фарватер среди рифов',
  path:[[0,12],[5,12],[5,4],[10,4],[10,11],[15,11],[15,5],[19,5]]},
 frost:{name:'Снежная крепость', theme:'frost', desc:'Обход крепостных стен в снегу',
  path:[[0,7],[4,7],[4,2],[9,2],[9,12],[14,12],[14,4],[19,4]]},
 garden:{name:'Ботанический сад', theme:'garden', desc:'Тропинки среди клумб и теплиц',
  path:[[0,3],[7,3],[7,11],[12,11],[12,5],[19,5]]},
 station:{name:'Космическая станция', theme:'station', desc:'Коридоры и шлюзы орбитальной базы',
  path:[[0,10],[10,10],[10,4],[4,4],[4,1],[19,1]]}
};
(function(){var d={classic:1,desert:2,volcano:4,ice:3,castle:4,night:3,space:5,maze:5,beach:2,jungle:3,candy:4,toxic:4,village:2,
crater:4,metro:3,sky:3,lagoon:4,frost:4,garden:2,station:5};
for(var k in d)MAPS[k].diff=d[k];})();
var MODES={
 easy:{name:'Легко', hp:.75, cash:1.25, lives:100, waves:20, desc:'HP x0.75, монет больше'},
 normal:{name:'Нормально', hp:1, cash:1, lives:75, waves:25, desc:'Как в оригинале'},
 hard:{name:'Сложно', hp:1.45, cash:.9, lives:50, waves:30, desc:'HP x1.45, монет меньше'},
 nightmare:{name:'Кошмар', hp:2.2, cash:.8, lives:25, waves:40, desc:'HP x2.2, всего 25 ❤, 40 волн'},
 hardcore:{name:'Хардкор', hp:1.5, cash:1.15, lives:1, waves:30, desc:'Одна жизнь! HP x1.5'},
 rush:{name:'Спринт', hp:1, cash:1.3, lives:75, waves:20, spd:1.6, desc:'Враги на 60% быстрее, монет больше'},
 bossstorm:{name:'Босс-шторм', hp:1.3, cash:1.1, lives:60, waves:25, bossRush:true, desc:'Босс в каждой волне'},
 endless:{name:'Бесконечный', hp:1, cash:1.05, lives:75, waves:0, endless:true, desc:'Волны без конца, рекорды, усиление после 25-й'},
 crowd:{name:'Толпа', hp:1, cash:1.3, lives:75, waves:25, count:1.5, desc:'Врагов в 1,5 раза больше, монет больше'},
 marathon:{name:'Марафон', hp:1, cash:1, lives:75, waves:50, desc:'50 волн — длинное прохождение'},
 gold:{name:'Золотая лихорадка', hp:1.25, cash:2, lives:75, waves:25, desc:'Монет ×2, но враги жирнее'},
 sudden:{name:'Внезапная смерть', hp:1.1, cash:1.1, lives:5, waves:30, desc:'Всего 5 жизней — одна ошибка'}
};
var ENEMY={
 nub:{hp:18, spd:48, r:10, reward:8, dmg:1, col:'#2e9e46'},
 fast:{hp:12, spd:88, r:9, reward:10, dmg:1, col:'#f2b53a'},
 tank:{hp:60, spd:32, r:13, reward:20, dmg:2, col:'#555f8a'},
 armored:{hp:70, spd:34, r:12, reward:22, dmg:2, col:'#8892b0'},
 healer:{hp:60, spd:42, r:11, reward:28, dmg:2, col:'#7ddc4e'},
 boss:{hp:420, spd:24, r:18, reward:120, dmg:8, col:'#c0392b'},
 dash:{hp:26, spd:52, r:10, reward:18, dmg:2, col:'#e07b28'},
 shield:{hp:85, spd:36, r:12, reward:26, dmg:2, col:'#4aa8d8'},
 troll:{hp:110, spd:34, r:13, reward:30, dmg:2, col:'#3f9e5f'},
 duper:{hp:130, spd:38, r:14, reward:34, dmg:2, col:'#9a4fd8'},
 shard:{hp:22, spd:82, r:8, reward:8, dmg:1, col:'#c48ae8'},
 phantom:{hp:95, spd:55, r:11, reward:40, dmg:3, col:'#b8c4ff'},
 tele:{hp:120, spd:46, r:12, reward:38, dmg:2, col:'#c05be8'},
 cmd:{hp:150, spd:40, r:13, reward:48, dmg:3, col:'#e14b3a'},
 mini:{hp:8, spd:66, r:7, reward:5, dmg:1, col:'#6bd45a'},
 kami:{hp:30, spd:72, r:10, reward:24, dmg:6, col:'#ff5b4a'},
 berserk:{hp:70, spd:40, r:11, reward:26, dmg:2, col:'#c23a5a'},
 jugg:{hp:340, spd:26, r:17, reward:70, dmg:4, col:'#7a5230'},
 cocoon:{hp:110, spd:28, r:13, reward:30, dmg:2, col:'#d8e89a'},
 thief:{hp:60, spd:58, r:10, reward:45, dmg:2, col:'#7ddccf'}
};
/* ---------- СОСТОЯНИЕ ---------- */
var S={coins:150, gb:150, owned:['elf','napstablook'], ownCnt:{}, selMap:'classic', selMode:'normal', players:1, rec:{}, promos:[], stats:{kills:0,boss:0,chests:0,wins:0,coins:0}, qdone:{}, inv:{}, cheat:false};
function gainSplit(x){ if(G&&G.coop){ G.coins+=Math.ceil(x/2); G.coins2=(G.coins2||0)+Math.floor(x/2); } else if(G) G.coins+=x; }
function payFor(p,x){ if(!G) return false; if(G.coop&&p===1){ if((G.coins2||0)<x) return false; G.coins2-=x; return true; } if(G.coins<x) return false; G.coins-=x; return true; }
var G=null;
setInterval(function(){ if(S.cheat){ if(S.coins<999999999) S.coins=999999999; if((S.gb||0)<999999999) S.gb=999999999; if(G&&G.coop&&(G.coins2||0)<999999999) G.coins2=999999999; } },500);
/* ---------- НАСТРОЙКИ ---------- */
var OPT={sound:true, music:true, vol:.7, calm:false};
function loadOpt(){ try{ var d=JSON.parse(localStorage.getItem('retroTD_opts_v1'));
  if(d){ for(var k in OPT) if(d[k]!==undefined) OPT[k]=d[k]; } }catch(e){}
  document.body.classList.toggle('calm', !!OPT.calm); }
function saveOpt(){ try{ localStorage.setItem('retroTD_opts_v1', JSON.stringify(OPT)); }catch(e){} }
/* ---------- ФИЗИКА: ЧАСТИЦЫ, ТРЯСКА, ВСПЫШКИ, КРАТЕРЫ ---------- */
var PARTS=[], FLASH=0, CRATERS=[];
function flash(a){ FLASH=Math.min(.5, FLASH+a); }
function part(x,y,vx,vy,life,col,size,o){
  o=o||{};
  if(PARTS.length>420) PARTS.shift();
  PARTS.push({x:x, y:y, vx:vx, vy:vy, t:life, tm:life, col:col, s:size,
    g:o.g===undefined?520:o.g, dr:o.dr===undefined?1.6:o.dr, bo:o.bo||0,
    rot:o.rot||0, vr:o.vr||0, kind:o.kind||'sq', glow:o.glow||0});
}
function sparks(x,y,n,col,pow){
  for(var i=0;i<n;i++){ var a=Math.random()*6.28, v=(pow||160)*(.4+Math.random()*.9);
    part(x,y,Math.cos(a)*v,Math.sin(a)*v-40,.3+Math.random()*.4,col||'#ffd35c',2+Math.random()*2.5,
      {g:640,dr:2.2,kind:'spark',glow:1}); }
}
function smoke(x,y,n,col){
  for(var i=0;i<n;i++){ var a=Math.random()*6.28, v=18+Math.random()*46;
    part(x+(Math.random()*14-7),y+(Math.random()*8-4),Math.cos(a)*v,Math.sin(a)*v-26,
      .6+Math.random()*.7,col||'rgba(110,105,95,.5)',5+Math.random()*7,{g:-36,dr:1.2,kind:'smoke'}); }
}
function debris(x,y,n,col){
  for(var i=0;i<n;i++){ var a=Math.random()*6.28, v=60+Math.random()*180;
    part(x,y,Math.cos(a)*v,Math.sin(a)*v-90-Math.random()*120,.55+Math.random()*.5,col,3+Math.random()*4,
      {g:900,dr:.7,bo:2,rot:Math.random()*6.28,vr:(Math.random()-.5)*16,kind:'chunk'}); }
}
function coinsPop(x,y,n){
  for(var i=0;i<n;i++){ var a=-2.4+Math.random()*1.6, v=80+Math.random()*110;
    part(x,y,Math.cos(a)*v*.8,Math.sin(a)*v-140,.9+Math.random()*.5,'#f2b53a',4,
      {g:760,dr:.6,bo:.45,rot:Math.random()*6.28,vr:6,kind:'coin'}); }
}
function boomFx(x,y,r,big,crater){
  G.fx.push({type:'boom', x:x, y:y, r:r, t:.32});
  sparks(x,y,big?18:10,'#ffd35c',big?240:170);
  sparks(x,y,big?8:4,'#ff7b3a',140);
  smoke(x,y,big?7:4,'rgba(120,112,100,.5)');
  debris(x,y,big?8:5,'#5a5a5a');
  flash(big?.3:.15);
  if(crater){ CRATERS.push({x:x,y:y,r:r*.55,t:5}); if(CRATERS.length>10) CRATERS.shift(); }
}
function updateParts(dt){
  var i,p,dec;
  for(i=CRATERS.length-1;i>=0;i--){ CRATERS[i].t-=dt; if(CRATERS[i].t<=0) CRATERS.splice(i,1); }
  for(i=PARTS.length-1;i>=0;i--){
    p=PARTS[i]; p.t-=dt;
    if(p.t<=0){ PARTS.splice(i,1); continue; }
    p.vy+=p.g*dt;
    dec=Math.min(.9,p.dr*dt); p.vx-=p.vx*dec; p.vy-=p.vy*dec;
    p.x+=p.vx*dt; p.y+=p.vy*dt; p.rot+=p.vr*dt;
    if(p.bo && p.y>426){ p.y=426; p.vy*=-p.bo; p.vx*=.7; p.vr*=.6;
      if(Math.abs(p.vy)<26){ p.vy=0; p.g=0; } }
  }
  if(FLASH>0) FLASH=Math.max(0,FLASH-dt*1.7);
}
function drawParts(){
  var i,p,a,sq;
  for(i=0;i<CRATERS.length;i++){ var cr=CRATERS[i];
    ctx.globalAlpha=Math.min(.38,cr.t*.1); ctx.fillStyle='#000';
    ctx.beginPath(); ctx.ellipse(cr.x,cr.y,cr.r,cr.r*.5,0,0,7); ctx.fill(); }
  ctx.globalAlpha=1;
  for(i=0;i<PARTS.length;i++){
    p=PARTS[i]; a=Math.min(1,p.t/p.tm*2.2);
    if(p.kind==='smoke'){ ctx.globalAlpha=a*.7; ctx.fillStyle=p.col;
      ctx.beginPath(); ctx.arc(p.x,p.y,p.s*(1.7-p.t/p.tm),0,7); ctx.fill(); }
    else if(p.kind==='coin'){ ctx.globalAlpha=a; sq=Math.abs(Math.cos(p.rot*3));
      ctx.fillStyle='#f2b53a'; ctx.beginPath(); ctx.ellipse(p.x,p.y,p.s*sq+1,p.s,0,0,7); ctx.fill();
      ctx.fillStyle='#ffe08a'; ctx.beginPath(); ctx.ellipse(p.x,p.y,(p.s*sq+1)*.5,p.s*.5,0,0,7); ctx.fill(); }
    else if(p.kind==='chunk'){ ctx.globalAlpha=a; ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.rot);
      ctx.fillStyle=p.col; ctx.fillRect(-p.s/2,-p.s*.4,p.s,p.s*.8);
      ctx.fillStyle='rgba(255,255,255,.25)'; ctx.fillRect(-p.s/2,-p.s*.4,p.s,1.5); ctx.restore(); }
    else if(p.kind==='spark'){ ctx.globalAlpha=a; ctx.fillStyle=p.col;
      ctx.fillRect(p.x-p.s,p.y-1,p.s*2,2); ctx.fillRect(p.x-1,p.y-p.s*.7,2,p.s*1.4); }
    else { ctx.globalAlpha=a; ctx.fillStyle=p.col; ctx.fillRect(p.x-p.s/2,p.y-p.s/2,p.s,p.s); }
  }
  ctx.globalAlpha=1;
}
function packSave(){ return {coins:S.coins, gb:S.gb||0, owned:S.owned, ownCnt:S.ownCnt||{}, rec:S.rec||{}, stats:S.stats||{}, qdone:S.qdone||{}, promos:S.promos||[], skins:S.skins||[], skinEq:S.skinEq||{}, inv:S.inv||{}, adone:S.adone||{}, cheat:S.cheat?1:0}; }
function save(){ try{ var old=localStorage.getItem('retroTD_v2'); if(old) localStorage.setItem('retroTD_v2_bak', old);
  localStorage.setItem('retroTD_v2', JSON.stringify(packSave()));
  accPersist(); }catch(e){} }
function applyData(d){ if(d){ S.coins=d.coins||150; S.gb=(d.gb!==undefined)?d.gb:150; S.owned=(d.owned||['elf','napstablook']).filter(function(id){return T(id);}); S.rec=d.rec||{};
    S.stats=d.stats||{kills:0,boss:0,chests:0,wins:0,coins:0}; S.qdone=d.qdone||{}; S.adone=d.adone||{}; S.promos=d.promos||[];
    S.skins=d.skins||[]; S.skinEq=d.skinEq||{}; S.ownCnt=d.ownCnt||{}; S.inv=d.inv||{}; S.cheat=d.cheat===true; if(S.cheat){ S.coins=999999999; S.gb=999999999; } } }
function load(){ try{ if(CURUSER && ACC.users[CURUSER] && ACC.users[CURUSER].data){ applyData(ACC.users[CURUSER].data); return; }
    var d=null, raw=localStorage.getItem('retroTD_v2'); if(!raw) raw=localStorage.getItem('retroTD_v2_bak'); if(!raw) raw=localStorage.getItem('retroTD_v1'); if(raw) d=JSON.parse(raw);
    applyData(d); }catch(e){} }
function waveRecord(){
  if(!G || G.wave<1) return;
  if((S.stats.bestwave||0)<G.wave){ S.stats.bestwave=G.wave; checkQuests(true); }
  S.stats.waveModes=S.stats.waveModes||{}; if(G.wave>(S.stats.waveModes[G.modeKey]||0)) S.stats.waveModes[G.modeKey]=G.wave;
  if(!S.rec[G.mapKey] || G.wave>S.rec[G.mapKey]){ S.rec[G.mapKey]=G.wave; save(); }
}
/* ---------- КВЕСТЫ ---------- */
var QUESTS=[
/* ---- БОЙ ---- */
 {cat:'⚔ Бой', id:'k50',    n:'Первая кровь',        d:'Убей 50 врагов',               stat:'kills', goal:50,     rew:105},
 {cat:'⚔ Бой', id:'k300',   n:'Мясорубка',           d:'Убей 300 врагов',              stat:'kills', goal:300,    rew:350},
 {cat:'⚔ Бой', id:'k1000',  n:'Дезинсектор',         d:'Убей 1000 врагов',             stat:'kills', goal:1000,   rew:840},
 {cat:'⚔ Бой', id:'k2500',  n:'Массовая зачистка',   d:'Убей 2500 врагов',             stat:'kills', goal:2500,   rew:1750},
 {cat:'⚔ Бой', id:'k5000',  n:'Апокалипсис',         d:'Убей 5000 врагов',             stat:'kills', goal:5000,   rew:3500, gb:20},
 {cat:'⚔ Бой', id:'k10000', n:'Легенда боя',         d:'Убей 10000 врагов',            stat:'kills', goal:10000,  rew:6300, gb:30},
/* ---- БОССЫ ---- */
 {cat:'👑 Боссы', id:'b10',   n:'Босс-охотник',          d:'Убей 10 боссов',        stat:'boss', goal:10,  rew:280},
 {cat:'👑 Боссы', id:'b25',   n:'Охотник на охотников',  d:'Убей 25 боссов',        stat:'boss', goal:25,  rew:630},
 {cat:'👑 Боссы', id:'b40',   n:'Убийца легенд',         d:'Убей 40 боссов',        stat:'boss', goal:40,  rew:840, gb:15},
 {cat:'👑 Боссы', id:'b75',   n:'Гроза боссов',          d:'Убей 75 боссов',        stat:'boss', goal:75,  rew:1750, gb:10},
 {cat:'👑 Боссы', id:'b150',  n:'Повелитель арен',       d:'Убей 150 боссов',       stat:'boss', goal:150, rew:4200, gb:25},
/* ---- СУНДУКИ И КЕЙСЫ ---- */
 {cat:'🎁 Сундуки и кейсы', id:'c5',    n:'Расхититель',      d:'Собери 5 сундуков',    stat:'chests', goal:5,    rew:175},
 {cat:'🎁 Сундуки и кейсы', id:'c25',   n:'Искатель сокровищ',d:'Собери 25 сундуков',   stat:'chests', goal:25,   rew:630},
 {cat:'🎁 Сундуки и кейсы', id:'c60',   n:'Магнат сундуков',  d:'Собери 60 сундуков',   stat:'chests', goal:60,   rew:1400, gb:5},
 {cat:'🎁 Сундуки и кейсы', id:'case1', n:'Первый дроп',      d:'Открой 1 кейс',        stat:'cases',  goal:1,    rew:140},
 {cat:'🎁 Сундуки и кейсы', id:'case10',n:'Гэмблер',          d:'Открой 10 кейсов',     stat:'cases',  goal:10,   rew:560, gb:5},
 {cat:'🎁 Сундуки и кейсы', id:'case50',n:'Казино «Ретро»',   d:'Открой 50 кейсов',     stat:'cases',  goal:50,   rew:2450, gb:20},
/* ---- ПОБЕДЫ ---- */
 {cat:'🏆 Победы', id:'w3',   n:'Герой',          d:'Победи в 3 играх',   stat:'wins', goal:3,   rew:560},
 {cat:'🏆 Победы', id:'w10',  n:'Ветеран',        d:'Победи в 10 играх',  stat:'wins', goal:10,  rew:1400, gb:5},
 {cat:'🏆 Победы', id:'w25',  n:'Непобедимый',    d:'Победи в 25 играх',  stat:'wins', goal:25,  rew:3150, gb:15},
 {cat:'🏆 Победы', id:'w50',  n:'Легенда арены',  d:'Победи в 50 играх',  stat:'wins', goal:50,  rew:7000, gb:40},
 {cat:'🏆 Победы', id:'w100', n:'Гроссмейстер',   d:'Победи в 100 играх', stat:'wins', goal:100, rew:14000, gb:80},
/* ---- ЭКОНОМИКА ---- */
 {cat:'💰 Экономика', id:'m5k',   n:'Богач',            d:'Заработай 5000 монет',    stat:'coins', goal:5000,   rew:7,  curGb:true},
 {cat:'💰 Экономика', id:'m20k',  n:'Тяжёлый кошелёк',  d:'Заработай 20000 монет',   stat:'coins', goal:20000,  rew:18,  curGb:true},
 {cat:'💰 Экономика', id:'m100k', n:'Монетный двор',    d:'Заработай 100000 монет',  stat:'coins', goal:100000, rew:42,  curGb:true},
 {cat:'💰 Экономика', id:'m250k', n:'Золотая лихорадка',d:'Заработай 250000 монет',  stat:'coins', goal:250000, rew:84, curGb:true},
/* ---- СТРОИТЕЛЬСТВО ---- */
 {cat:'🔨 Строительство', id:'t10', n:'Строитель',        d:'Построй 10 башен',      stat:'towers', goal:10,  rew:140},
 {cat:'🔨 Строительство', id:'t50', n:'Инженер',          d:'Построй 50 башен',      stat:'towers', goal:50,  rew:490},
 {cat:'🔨 Строительство', id:'t150',n:'Генплан',          d:'Построй 150 башен',     stat:'towers', goal:150, rew:1260, gb:5},
 {cat:'🔨 Строительство', id:'u5',  n:'Апгрейд!',         d:'Сделай 5 улучшений',    stat:'ups',    goal:5,   rew:210},
 {cat:'🔨 Строительство', id:'u30', n:'Прокачка',         d:'Сделай 30 улучшений',   stat:'ups',    goal:30,  rew:700},
 {cat:'🔨 Строительство', id:'u100',n:'Мастер улучшений', d:'Сделай 100 улучшений',  stat:'ups',    goal:100, rew:1750, gb:10},
/* ---- ОБОРОНА ---- */
 {cat:'🌊 Оборона', id:'wv10',  n:'Разогрев',          d:'Пройди 10 волн (суммарно)',      stat:'waves',    goal:10, rew:210},
 {cat:'🌊 Оборона', id:'wv50',  n:'Волнорез',          d:'Пройди 50 волн (суммарно)',      stat:'waves',    goal:50, rew:840},
 {cat:'🌊 Оборона', id:'wv150', n:'Держатель обороны', d:'Пройди 150 волн (суммарно)',     stat:'waves',    goal:150, rew:2100, gb:10},
 {cat:'🌊 Оборона', id:'wv400', n:'Эпоха волн',        d:'Пройди 400 волн (суммарно)',     stat:'waves',    goal:400, rew:4900, gb:20},
 {cat:'🌊 Оборона', id:'bw10',  n:'Дальний рубеж',     d:'Дойди до волны 10 за одну игру', stat:'bestwave', goal:10, rew:280},
 {cat:'🌊 Оборона', id:'bw50',  n:'За краем',          d:'Дойди до волны 50 за одну игру', stat:'bestwave', goal:50, rew:2800, gb:15},
/* ---- ОБЩИЙ ПРОГРЕСС ---- */
 {cat:'🎮 Общий прогресс', id:'ab5',  n:'Тяжёлая артиллерия', d:'Используй 5 способностей',   stat:'abs',    goal:5,   rew:175},
 {cat:'🎮 Общий прогресс', id:'ab20', n:'Спецоперации',       d:'Используй 20 способностей',  stat:'abs',    goal:20,  rew:630, gb:5},
 {cat:'🎮 Общий прогресс', id:'ab75', n:'Тактик-маньяк',      d:'Используй 75 способностей',  stat:'abs',    goal:75,  rew:2100, gb:15},
 {cat:'🎮 Общий прогресс', id:'cb5',  n:'Комбо-стартер',      d:'Набери комбо x5',            stat:'combo',  goal:5,   rew:140},
 {cat:'🎮 Общий прогресс', id:'cb15', n:'Комбо-мания',        d:'Набери комбо x15',           stat:'combo',  goal:15,  rew:1050, gb:5},
 {cat:'🎮 Общий прогресс', id:'cb30', n:'Комбо-легенда',      d:'Набери комбо x30',           stat:'combo',  goal:30,  rew:2800, gb:10},
 {cat:'🎮 Общий прогресс', id:'g5',   n:'Новобранец',         d:'Сыграй 5 игр',               stat:'games',  goal:5,   rew:210},
 {cat:'🎮 Общий прогресс', id:'g25',  n:'Хардкорщик',         d:'Сыграй 25 игр',              stat:'games',  goal:25,  rew:1050, gb:5},
 {cat:'🎮 Общий прогресс', id:'g100', n:'Живущая игрой',      d:'Сыграй 100 игр',             stat:'games',  goal:100, rew:3500, gb:25}
];
function questRewTxt(q){
  if(q.curGb) return '+'+q.rew+' \uD83C\uDF6E';
  if(q.gb) return '+'+q.rew+' \uD83D\uDCB0 · +'+q.gb+' \uD83C\uDF6E';
  return '+'+q.rew+' \uD83D\uDCB0';
}
function renderQuests(){
  var ql=document.getElementById('questList'); if(!ql) return;
  ql.innerHTML='';
  var dn=0; QUESTS.forEach(function(q){ if(S.qdone[q.id]) dn++; });
  var sm=document.createElement('div'); sm.className='qsummary';
  sm.textContent='Выполнено: '+dn+' из '+QUESTS.length;
  ql.appendChild(sm);
  var lastCat=null;
  QUESTS.forEach(function(q){
    if(q.cat!==lastCat){ lastCat=q.cat;
      var h=document.createElement('div'); h.className='qcat'; h.textContent=q.cat; ql.appendChild(h); }
    var done=S.qdone[q.id];
    var v=Math.min(q.goal, (S.stats&&S.stats[q.stat])||0);
    var d=document.createElement('div');
    d.className='questitem'+(done?' done':'');
    d.innerHTML='<div class="qicon">'+(done?'\u2705':'\uD83C\uDFAF')+'</div>'+
      '<div class="qmain"><div class="qname">'+esc(q.n)+'<small>'+questRewTxt(q)+'</small></div>'+
      '<div class="qdesc">'+esc(q.d)+'</div>'+
      '<div class="qbar"><i style="width:'+Math.round(v/q.goal*100)+'%;"></i></div>'+
      '<div class="qnum"><span>'+(done?'Выполнено':'Прогресс: '+v+' / '+q.goal)+'</span>'+
      '<span>'+(done?'Награда получена':'')+'</span></div></div>';
    ql.appendChild(d);
  });
}
/* ---------- ДОСТИЖЕНИЯ ---------- */
function mapWon(k){ return ((S.stats.winMaps||{})[k]||0)>0; }
var ACHIEVEMENTS=[
/* ---- РЕЖИМЫ ---- */
 {cat:'🎮 Режимы', id:'hard1',  n:'Хардкор — легенда',       d:'Победи в режиме «Хардкор» (одна жизнь!)',  cur:function(){return [(S.stats.winModes||{}).hardcore||0,1];}},
 {cat:'🎮 Режимы', id:'hard5',  n:'Мистер Хардкор',          d:'Победи в «Хардкоре» 5 раз',                 rew:10000, gb:40,  cur:function(){return [(S.stats.winModes||{}).hardcore||0,5];}},
 {cat:'🎮 Режимы', id:'night',  n:'Кошмарный сон',           d:'Победи в режиме «Кошмар»',                  rew:5000,  gb:25,  cur:function(){return [(S.stats.winModes||{}).nightmare||0,1];}},
 {cat:'🎮 Режимы', id:'sprint', n:'Спринтер',                d:'Победи в режиме «Спринт»',                  rew:2000,  gb:10,  cur:function(){return [(S.stats.winModes||{}).rush||0,1];}},
 {cat:'🎮 Режимы', id:'bstorm', n:'Гроза боссов',            d:'Победи в режиме «Босс-шторм»',              rew:4000,  gb:20,  cur:function(){return [(S.stats.winModes||{}).bossstorm||0,1];}},
 {cat:'🎮 Режимы', id:'sudden', n:'Абсолютная точность',     d:'Победи в режиме «Внезапная смерть» (5 жизней)', rew:3500, gb:15, cur:function(){return [(S.stats.winModes||{}).sudden||0,1];}},
 {cat:'🎮 Режимы', id:'mara',   n:'Марафонец',               d:'Пройди все 50 волн «Марафона»',             rew:6000,  gb:25,  cur:function(){return [(S.stats.winModes||{}).marathon||0,1];}},
 {cat:'🎮 Режимы', id:'crowd',  n:'Один против толпы',       d:'Победи в режиме «Толпа»',                   rew:3000,  gb:15,  cur:function(){return [(S.stats.winModes||{}).crowd||0,1];}},
 {cat:'🎮 Режимы', id:'gold',   n:'Золотой магнат',          d:'Победи в режиме «Золотая лихорадка»',       rew:3000,  gb:15,  cur:function(){return [(S.stats.winModes||{}).gold||0,1];}},
 {cat:'🎮 Режимы', id:'end30',  n:'Бесконечность не предел', d:'Дойди до 30-й волны в «Бесконечном»',       rew:4000,  gb:20,  cur:function(){return [(S.stats.waveModes||{}).endless||0,30];}},
 {cat:'🎮 Режимы', id:'end50',  n:'За гранью',               d:'Дойди до 50-й волны в «Бесконечном»',       rew:10000, gb:50,  cur:function(){return [(S.stats.waveModes||{}).endless||0,50];}},
 {cat:'🎮 Режимы', id:'godretro', n:'Бог ретро',             d:'Победи в «Хардкоре» на карте сложности 5★', rew:15000, gb:100, cur:function(){var h=((S.stats.winModes||{}).hardcore||0)>0; var f=false; Object.keys(MAPS).forEach(function(k){ if(MAPS[k].diff>=5 && mapWon(k)) f=true; }); return [h&&f?1:0,1];}},
/* ---- КАРТЫ ---- */
 {cat:'🗺 Карты',  id:'map5',   n:'Штурмовик',               d:'Победи на карте сложности 5★',              rew:2500,  gb:10,  cur:function(){var n=0; Object.keys(MAPS).forEach(function(k){ if(MAPS[k].diff>=5 && mapWon(k)) n=1; }); return [n,1];}},
 {cat:'🗺 Карты',  id:'maps10', n:'Путешественник',          d:'Победи на 10 разных картах',                rew:5000,  gb:20,  cur:function(){return [Object.keys(S.stats.winMaps||{}).length,10];}},
 {cat:'🗺 Карты',  id:'mapsall',n:'Картограф',               d:'Победи на всех 20 картах',                  rew:20000, gb:75,  cur:function(){return [Object.keys(S.stats.winMaps||{}).length,Object.keys(MAPS).length];}},
/* ---- ПРОГРЕСС ---- */
 {cat:'📊 Прогресс', id:'w30',  n:'Тридцатая волна',         d:'Дойди до 30-й волны в любой игре',          rew:1500,          cur:function(){return [S.stats.bestwave||0,30];}},
 {cat:'📊 Прогресс', id:'w50',  n:'Полтинник',               d:'Дойди до 50-й волны в любой игре',          rew:5000,  gb:25,  cur:function(){return [S.stats.bestwave||0,50];}},
 {cat:'📊 Прогресс', id:'k100g',n:'Резня',                   d:'Убей 100 врагов за одну игру',              rew:1200,          cur:function(){return [S.stats.maxKill||0,100];}},
 {cat:'📊 Прогресс', id:'k300g',n:'Геноцид',                 d:'Убей 300 врагов за одну игру',              rew:4000,  gb:15,  cur:function(){return [S.stats.maxKill||0,300];}},
 {cat:'📊 Прогресс', id:'alltw',n:'Коллекционер башен',      d:'Открой все башни в коллекции',              rew:10000, gb:50,  cur:function(){return [(S.owned||[]).length,TOWERS.length];}},
 {cat:'📊 Прогресс', id:'allinv',n:'Пакет материалов',       d:'Собери все коллекционные предметы',         rew:5000,  gb:25,  cur:function(){return [Object.keys(S.inv||{}).length,Object.keys(INV_ITEMS).length];}},
/* ---- СЕКРЕТЫ ---- */
 {cat:'⚗ Секреты', id:'mn',    n:'Ты создал легенду',       d:'Скрафти МЕТАТТОНА НЕО',                     rew:2000,  gb:10,  cur:function(){return [(S.stats.craft||{}).mettaton_neo||0,1];}},
 {cat:'⚗ Секреты', id:'spir',  n:'Дух рождества',           d:'Скрафти Спирита',                           rew:2000,  gb:10,  cur:function(){return [(S.stats.craft||{}).spirit||0,1];}},
 {cat:'⚗ Секреты', id:'promo', n:'Секретный код',           d:'Активируй промокод МЕТАЛ',                  rew:500,           cur:function(){return [(S.promos||[]).indexOf('МЕТАЛ')>=0?1:0,1];}}
];
function checkAch(inGame){
  if(!S.adone) S.adone={};
  if(!S.stats) S.stats={};
  var ch=false;
  ACHIEVEMENTS.forEach(function(a){
    if(S.adone[a.id]) return;
    var c=a.cur();
    if(c[0]>=c[1]){
      S.adone[a.id]=1; ch=true;
      if(inGame && G && G.fx){
        addFx(320,190,'\uD83C\uDFC6 ДОСТИЖЕНИЕ: '+a.n,'#ffd35c');
        beep(980,.15,'square',.06); setTimeout(function(){ beep(1320,.2,'square',.06); },150);
      }
    }
  });
  if(ch) save();
}
function renderAchTab(body){
  var ql=document.createElement('div'); ql.id='achList'; body.appendChild(ql);
  renderAch();
  var dn=0; ACHIEVEMENTS.forEach(function(a){ if((S.adone||{})[a.id]) dn++; });
  if((S.aseen||0)!==dn){ S.aseen=dn; save(); }
}
function renderAch(){
  if(!S.stats) S.stats={};
  var ql=document.getElementById('achList'); if(!ql) return; ql.innerHTML='';
  var dn=0; ACHIEVEMENTS.forEach(function(a){ if((S.adone||{})[a.id]) dn++; });
  var sm=document.createElement('div'); sm.className='qsummary';
  sm.textContent='Открыто: '+dn+' из '+ACHIEVEMENTS.length+' достижений';
  ql.appendChild(sm);
  var lastCat=null;
  ACHIEVEMENTS.forEach(function(a){
    if(a.cat!==lastCat){ lastCat=a.cat;
      var h=document.createElement('div'); h.className='qcat'; h.textContent=a.cat; ql.appendChild(h); }
    var done=!!(S.adone||{})[a.id];
    var c=a.cur(); var pct=Math.min(100,Math.round(c[0]/c[1]*100));
    var d=document.createElement('div'); d.className='questitem'+(done?' done':'');
    d.innerHTML='<div style="font-size:26px;">'+(done?'\uD83C\uDFC6':'\uD83D\uDD12')+'</div>'+
      '<div style="flex:1; min-width:0;"><div style="font-weight:bold; color:'+(done?'#7ee3ff':'#e8e2c8')+';">'+esc(a.n)+'</div>'+
      '<div style="font-size:12px; color:#9a94b8;">'+esc(a.d)+'</div>'+
      '<div class="qbar"><i style="width:'+pct+'%;"></i></div></div>'+
      '<div style="text-align:right; font-size:12px; white-space:nowrap;"><b style="color:#ffd35c;">'+c[0]+'/'+c[1]+'</b><br>'+      (done?'<br><b style="color:#2e9e46;">\u2713 ПОЛУЧЕНО</b>':'')+'</div>';
    ql.appendChild(d);
  });
}
function checkQuests(inGame){
  if(!S.stats) S.stats={kills:0,boss:0,chests:0,wins:0,coins:0,towers:0,ups:0,abs:0,waves:0,cases:0,bestwave:0,combo:0,games:0};
  var ch=false;
  QUESTS.forEach(function(q){
    if(S.qdone[q.id]) return;
    if((S.stats[q.stat]||0)>=q.goal){
      S.qdone[q.id]=1; ch=true;
      if(q.curGb) S.gb+=q.rew; else S.coins+=q.rew;
      if(q.gb) S.gb+=q.gb;
      if(inGame && G && G.fx){
        addFx(320,150,'\u2728 КВЕСТ: '+q.n+' — НАГРАДА!','#7ee3ff');
        beep(880,.15,'square',.06); setTimeout(function(){ beep(1180,.2,'square',.06); },150);
      }
    }
  });
  if(ch) save();
  checkAch(inGame);
}
/* ---------- ЗВУК ---------- */
var AC=null;
var VOICES=0;
function beep(f,d,type,vol){
  if(!OPT.sound) return;
  try{ if(!AC) AC=new (window.AudioContext||window.webkitAudioContext)();
    if(AC.state==='suspended') AC.resume();
    if(VOICES>18) return;
    var t=AC.currentTime, v=(vol||.05)*OPT.vol;
    var o=AC.createOscillator(), g=AC.createGain(), lp=AC.createBiquadFilter();
    o.type=type||'sine'; o.frequency.value=f*(1+(Math.random()*.02-.01));
    lp.type='lowpass'; lp.frequency.value=Math.min(9500, Math.max(700, f*4)); lp.Q.value=.6;
    g.gain.setValueAtTime(.0001, t);
    g.gain.exponentialRampToValueAtTime(Math.max(.0002,v), t+.009);
    g.gain.exponentialRampToValueAtTime(Math.max(.0002,v*.45), t+d*.45);
    g.gain.exponentialRampToValueAtTime(.0001, t+d);
    o.connect(lp); lp.connect(g); g.connect(AC.destination);
    o.start(t); o.stop(t+d+.02);
    VOICES++; o.onended=function(){ VOICES=Math.max(0,VOICES-1); };
  }catch(e){}
}
function boom(vol){
  if(!OPT.sound) return;
  try{ if(!AC) AC=new (window.AudioContext||window.webkitAudioContext)();
    var len=Math.floor(AC.sampleRate*0.35), buf=AC.createBuffer(1,len,AC.sampleRate), d=buf.getChannelData(0);
    for(var i=0;i<len;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/len,2.2);
    var s=AC.createBufferSource(); s.buffer=buf;
    var f=AC.createBiquadFilter(); f.type='lowpass'; f.frequency.value=520;
    var g=AC.createGain(); g.gain.value=(vol||.1)*OPT.vol;
    s.connect(f); f.connect(g); g.connect(AC.destination); s.start();
  }catch(e){}
}
/* ----- СТИЛИ ВЫСТРЕЛОВ: СНАРЯДЫ, ЦВЕТА И ЗВУКИ ПО СЕМЕЙСТВАМ ----- */
var SHOTFAM={scout:'bullet',bob:'bullet',digger:'thud',shouter:'wave',snow:'snow',guard:'bullet',shed:'gold',
 sniper:'laser',pyro:'flame',rocker:'magic',ice:'snow',duo:'arrow',flash:'zap',gren:'pop',elite:'bullet',
 tesla:'zap',crus:'thud',harpoon:'arrow',engi:'bullet',plasma:'laser',mage:'magic',heavy:'pop',necro:'skull',noob:'bullet',noobgun:'bullet',miner:'pop',mason:'thud',noobfrozen:'snow',noobacid:'laser',
 rspl:'magic',goldshed:'gold',dark:'magic',crimson:'magic',pistol:'bullet',mason:'thud',lumber:'knock',
 chef:'ball',postman:'paper',school:'paper',garden:'pellet',chimney:'flame',athlete:'ball',sailor:'ball',
 lamp:'laser',crossbow:'arrow',flamer:'flame',miner:'pop',tankman:'pop',ranger:'arrow',bomber:'pop',
 shocker:'zap',smog:'flame',welder:'laser',jumper:'ball',trapper:'hiss',priest:'magic',warden:'hiss',
 rail:'laser',cryo:'snow',paladin:'magic',assassin:'arrow',hacker:'laser',orbital:'laser',hydra:'magic',
 storm:'zap',valkyrie:'magic',duelist:'arrow',reaper:'skull',cyber:'laser',goldpyro:'flame',snowking:'snow',
 elf:'arrow',snowman:'snow',nutcracker:'bullet',krampus:'thud',napstablook:'pellet',flowey:'pellet',
 papyrus:'bone',alphys:'laser',undyne:'arrow',mettaton:'disc',sans:'bone',asriel:'magic',bugnoob:'bullet',slime:'pellet',broken:'thud'};
SHOTFAM['hypnoob']='laser';SHOTFAM['hypcop']='bullet';SHOTFAM['hypeng']='zap';SHOTFAM['hyplaser']='laser';SHOTFAM['hypmech']='pop';
var ASTYLE={
 scout:{sh:'shot',c:'255,255,255',s:3,tr:8},
 bob:{sh:'shot',c:'255,190,120',s:4},
 guard:{sh:'needle',c:'225,232,255'},
 shed:{sh:'coin',c:'255,215,90'},
 goldshed:{sh:'star',c:'255,225,110',s:1.2},
 elite:{sh:'diamond',c:'220,230,255'},
 pistol:{sh:'shot',c:'255,245,200',s:2.2,tr:12},
 engi:{sh:'saw',c:'190,210,255'},
 flash:{sh:'zap',c:'255,240,150'},
 nutcracker:{sh:'shell',c:'220,190,120'},
 jumper:{sh:'ball',c:'255,140,190'},
 sniper:{sh:'laser',c:'255,80,70'},
 lamp:{sh:'beam',c:'255,230,90'},
 welder:{sh:'spark',c:'255,170,60'},
 plasma:{sh:'plasma',c:'120,180,255'},
 alphys:{sh:'laser',c:'110,255,140'},
 rail:{sh:'rail',c:'185,240,255'},
 hacker:{sh:'glitch',c:'130,255,180'},
 orbital:{sh:'beam',c:'255,205,110'},
 mettaton:{sh:'disc',c:'255,90,180'},
 elf:{sh:'arrow',c:'125,220,110'},
 crossbow:{sh:'arrow',c:'200,170,110'},
 ranger:{sh:'arrow',c:'95,210,75',s:1.3},
 duo:{sh:'dual',c:'255,220,130'},
 assassin:{sh:'star',c:'195,195,215',s:1.1},
 undyne:{sh:'spear',c:'120,210,255'},
 snow:{sh:'snow',c:'190,235,255'},
 ice:{sh:'icicle',c:'150,220,255'},
 snowman:{sh:'snowball',c:'255,255,255',s:1.1},
 snowking:{sh:'crystal',c:'160,225,255',s:1.3},
 cryo:{sh:'shard',c:'140,215,255'},
 sans:{sh:'bone',c:'245,245,245'},
 papyrus:{sh:'bone',c:'255,160,60'},
 mage:{sh:'orb',c:'150,90,255'},
 storm:{sh:'bolt',c:'110,200,255'},
 hydra:{sh:'tri',c:'140,110,255'},
 valkyrie:{sh:'comet',c:'255,230,150'},
 paladin:{sh:'cross',c:'255,220,120'},
 priest:{sh:'ring',c:'255,245,190'},
 asriel:{sh:'star',c:'255,120,90'},
 dark:{sh:'void',c:'150,60,255'},
 crimson:{sh:'shard',c:'255,60,90'},
 rspl:{sh:'bubble',c:'255,150,255'},
 rocker:{sh:'note',c:'200,90,255'},
 pyro:{sh:'flame',c:'255,140,60'},
 flamer:{sh:'flame',c:'255,175,95',s:1.35},
 chimney:{sh:'smoke',c:'205,205,215'},
 goldpyro:{sh:'flame',c:'255,200,80'},
 smog:{sh:'smoke',c:'160,185,165'},
 school:{sh:'paper',c:'250,245,220'},
 postman:{sh:'paper',c:'235,235,250'},
 athlete:{sh:'ball',c:'250,250,250'},
 sailor:{sh:'ball',c:'45,50,65'},
 chef:{sh:'egg',c:'255,240,180'},
 necro:{sh:'skull',c:'190,220,255'},
 reaper:{sh:'slash',c:'120,255,140'},
 napstablook:{sh:'tear',c:'190,220,255'},
 flowey:{sh:'seed',c:'140,255,120'},
 garden:{sh:'leaf',c:'150,240,120'},
 crus:{sh:'rock',c:'180,170,150'},
 mason:{sh:'brick',c:'200,120,90'},
 digger:{sh:'rock',c:'165,120,65'},
 krampus:{sh:'coal',c:'60,60,65'},
 shouter:{sh:'wave',c:'255,120,120'},
 noob:{sh:'shot',c:'205,170,130',s:3},
 noobgun:{sh:'shot',c:'150,150,165',s:3.6,tr:10},
 miner:{sh:'shard',c:'210,210,220'},
 noobfrozen:{sh:'snowball',c:'215,235,255'},
 noobacid:{sh:'bubble',c:'150,255,120'},
 soldat:{sh:'shot',c:'215,220,150',s:2.8},
 hmg:{sh:'shot',c:'255,230,120',s:1.7,tr:16},
 grenadier:{sh:'nade',c:'90,90,95'},
 saper:{sh:'spark',c:'255,110,90'},
 militarybase:{sh:'ring',c:'120,255,170'},
 bugnoob:{sh:'pellet',c:'120,230,100'},
 slime:{sh:'blob',c:'120,255,180'},
 broken:{sh:'wave',c:'170,170,185'},
 survivor:{sh:'slash',c:'225,185,120'},
 biochem:{sh:'flask',c:'120,255,140'},
 capsule:{sh:'flask',c:'205,120,255'},
 zero:{sh:'shard',c:'100,235,120'},
 omega:{sh:'shot',c:'255,215,0',s:1.8,tr:18},
 mango:{sh:'comet',c:'255,150,50'},
  hypnoob:{sh:'zap',c:'120,255,220',s:1.6},
 hypcop:{sh:'shot',c:'255,240,180',s:2.2,tr:10},
 hypeng:{sh:'zap',c:'150,255,150',s:1.4},
 hyplaser:{sh:'beam',c:'255,60,60',s:1.4},
 hypmech:{sh:'shot',c:'255,170,60',s:2.4,tr:14},
 santa:{sh:'gift',c:'220,70,70'}};
function shootSfx(id){
  if(!OPT.sound) return;
  var k=SHOTFAM[id]||'bullet';
  if(k==='bullet') beep(520,.06,'triangle',.02);
  else if(k==='gold') beep(740,.07,'triangle',.022);
  else if(k==='laser') beep(1300,.09,'sine',.02);
  else if(k==='disc') beep(980,.12,'sine',.02);
  else if(k==='arrow') beep(820,.05,'sine',.02);
  else if(k==='snow') beep(300,.12,'sine',.022);
  else if(k==='bone') beep(190,.09,'triangle',.03);
  else if(k==='tear'||k==='pellet') beep(460,.07,'sine',.018);
  else if(k==='flame') boom(.02);
  else if(k==='paper') beep(900,.05,'sine',.014);
  else if(k==='ball') beep(280,.09,'triangle',.025);
  else if(k==='pop') beep(160,.1,'triangle',.03);
  else if(k==='thud') beep(120,.12,'triangle',.032);
  else if(k==='knock') beep(240,.07,'triangle',.028);
  else if(k==='skull') beep(150,.16,'sine',.03);
  else if(k==='magic') beep(940,.13,'sine',.02);
  else if(k==='zap') beep(1500,.06,'sine',.016);
  else if(k==='hiss') boom(.015);
  else if(k==='wave'){ beep(300,.2,'sine',.026); setTimeout(function(){ beep(240,.22,'sine',.02); },70); }
}
/* ---------- МУЗЫКА (чиптюн-петля) ---------- */
function midiHz(n){ return 440*Math.pow(2,(n-69)/12); }
var MUSIC={timer:null, step:0,
  notes:[0,7,12,7,3,10,15,10,5,12,17,12,3,10,14,10],
  mi:0, md:0,
  lead:[[64,1],[64,1],[64,2],[64,1],[64,1],[64,2],[64,1],[67,1],[60,1],[62,1],[64,4],
        [65,1],[65,1],[65,1],[65,1],[65,1],[64,1],[64,1],[64,2],[64,1],[62,1],[62,1],[64,1],[62,2],[67,2],
        [64,1],[64,1],[64,2],[64,1],[64,1],[64,2],[64,1],[67,1],[60,1],[62,1],[64,4],
        [65,1],[65,1],[65,1],[65,1],[65,1],[64,1],[64,1],[64,2],[64,1],[62,1],[62,1],[64,1],[62,2],[55,1],[60,4]]};
function musicStart(){
  if(!OPT.music||MUSIC.timer) return;
  try{ if(!AC) AC=new (window.AudioContext||window.webkitAudioContext)();
    if(AC.state==='suspended') AC.resume();
    MUSIC.step=0; MUSIC.mi=0; MUSIC.md=0;
    MUSIC.timer=setInterval(function(){
      if(!OPT.music||!OPT.sound){ musicStop(); return; }
      if(G && (G.paused || G.state==='over' || G.state==='won')) return;
      if(G){ /* боевая петля */
        if(MUSIC.step%2===0){
          var n=MUSIC.notes[(MUSIC.step/2)%16], root=((MUSIC.step/2)<16)?110:87.31;
          beep(root*Math.pow(2,n/12),.22,'triangle',.018);
          if((MUSIC.step/2)%4===0) beep(root/2,.3,'square',.014);
          if((MUSIC.step/2)%8===6) beep(root*2,.12,'square',.007);
        }
      } else { /* новогодняя тема меню: Jingle Bells, чиптюн */
        if(MUSIC.md<=0){
          var ev=MUSIC.lead[MUSIC.mi%MUSIC.lead.length]; MUSIC.mi++; MUSIC.md=ev[1];
          if(ev[0]) beep(midiHz(ev[0]), Math.min(.9,.24*ev[1]), 'square', .03);
        } else MUSIC.md--;
        if(MUSIC.step%2===0){
          var bass=[48,55,48,55,41,48,55,48][Math.floor(MUSIC.step/2)%8];
          beep(midiHz(bass), .38, 'triangle', .022);
        }
        if(MUSIC.step%4===0) beep(midiHz(88), .25, 'triangle', .012);
        else if(MUSIC.step%8===2) beep(midiHz(91), .16, 'triangle', .006);
      }
      MUSIC.step++;
    },250);
  }catch(e){}
}
function musicStop(){ if(MUSIC.timer){ clearInterval(MUSIC.timer); MUSIC.timer=null; } }
/* ---------- МЕНЮ ---------- */
function esc(s){ var d=document.createElement('div'); d.textContent=s; return d.innerHTML; }
function buildMenu(){
  if(S.cheat){ S.coins=999999999; S.gb=999999999; }
  document.getElementById('menuCoins').textContent=S.cheat?'∞':S.coins;
  document.getElementById('menuGb').textContent=S.cheat?'∞':S.gb;
  refreshUserUI();
  var ml=document.getElementById('mapList'); ml.innerHTML='';
  Object.keys(MAPS).forEach(function(k){
    var m=MAPS[k];
    var b=document.createElement('button'); b.className='mapcard'+(S.selMap===k?' sel':'');
    var th=THEMES[m.theme];
    b.innerHTML='<div class="prev"><canvas width="320" height="224"></canvas></div>'+
      '<div class="mname">'+esc(m.name)+'</div>'+
      '<div class="stars">Сложность: '+'\u2605'.repeat(m.diff)+'\u2606'.repeat(5-m.diff)+'</div>'+
      '<div class="mdesc">'+esc(m.desc)+'</div>';
    if(!BGC[k]) BGC[k]=makeBG(m);
    b.querySelector('canvas').getContext('2d').drawImage(BGC[k],0,0,320,224);
    b.onclick=function(){ S.selMap=k; buildMenu(); beep(600,.06,'square',.03); };
    ml.appendChild(b);
  });
  var cl=document.getElementById('caseList');
  if(cl) CASES.forEach(function(cs){
    var b=document.createElement('button');
    b.className='casecard';
    b.setAttribute('data-case',cs.id);
    b.style.setProperty('--cc',cs.col);
    b.style.setProperty('--cd',shadeHex(cs.col,-70));
    b.innerHTML='<span class="cstage"><span class="cglow"></span>'+
      '<span class="crate"><span class="cbeam"></span><span class="cbody"></span>'+
      '<span class="clid"><i class="clatch"></i></span></span></span>'+
      '<span class="cname">'+esc(cs.name)+'</span><span class="cprice">'+cs.price+(cs.cur==='gb'?' 🍪':' 💰')+'</span>'+
      '<span class="cbars">'+barsHTML(cs)+'</span>';
    b.onclick=function(){ openOverlay(cs); beep(700,.06,'square',.04); };
    cl.appendChild(b);
  });
  var mol=document.getElementById('modeList'); mol.innerHTML='';
  Object.keys(MODES).forEach(function(k){
    var m=MODES[k];
    var b=document.createElement('button'); b.className='modebtn'+(S.selMode===k?' sel':'');
    b.innerHTML='<b>'+esc(m.name)+'</b><br><small>'+esc(m.desc)+' · волн: '+(m.endless?'∞':m.waves)+'</small>';
    b.onclick=function(){ S.selMode=k; buildMenu(); beep(500,.06,'square',.03); };
    mol.appendChild(b);
  });
  var pl=document.createElement('button');
  pl.className='modebtn'+(S.players===2?' sel':'');
  pl.innerHTML='<b>👥 '+((S.players||1)===2?'ИГРОКОВ: 2':'ИГРОКОВ: 1')+'</b><br><small>P1 — мышь · P2 — стрелки, цифры и Enter</small>';
  pl.onclick=function(){ S.players=(S.players||1)===2?1:2; save(); buildMenu(); beep(600,.06,'square',.03); };
  mol.appendChild(pl);
  var recTxt=(S.rec&&S.rec[S.selMap])?('Рекорд «'+MAPS[S.selMap].name+'»: волна '+S.rec[S.selMap]):'Рекорд на этой карте пока не поставлен';
  document.getElementById('recLine').textContent=recTxt;
  renderQuests();
  S.skinEq=S.skinEq||{}; S.skins=S.skins||[];
  if(!document.getElementById('casesScreen').classList.contains('hidden')) renderCasesScreen();
  updatePromoLine();
}
/* ---------- ПРОМОКОДЫ ---------- */
var PROMOS={
 'МЕТАЛ':{tower:'mettaton', coins:10000, msg:'10 000 монет и МЕТТАТОН добавлены! \u2B50'},
 'ДЕНЬГИ':{skin:'goldmango', msg:'Скин «ГОЛД МАНГО» добавлен и надет! Кричит ДЕНЬГИ! 🥭💰'}
};
function updatePromoLine(){
  var el=document.getElementById('promoDone'); if(!el) return;
  var done=(S.promos||[]).filter(function(c){return PROMOS[c];});
  if(!done.length){ el.textContent='Найдено кодов: 0 из '+Object.keys(PROMOS).length; return; }
  el.textContent='Активированы: '+done.join(', ')+' ('+done.length+' из '+Object.keys(PROMOS).length+')';
}
function tryPromo(){
  var inp=document.getElementById('promoInput'), msg=document.getElementById('promoMsg');
  var code=(inp.value||'').trim().toUpperCase();
  if(!code){ msg.textContent='Введи код.'; return; }
  S.promos=S.promos||[];
  if(S.promos.indexOf(code)>=0){ msg.textContent='Код «'+code+'» уже активирован.'; return; }
  var p=PROMOS[code];
  if(!p){ msg.textContent='Неизвестный код. Проверь написание!'; beep(160,.12,'square',.04); return; }
  S.promos.push(code);
  if(p.tower && S.owned.indexOf(p.tower)<0) S.owned.push(p.tower);
  if(p.skin && S.skins.indexOf(p.skin)<0){ S.skins.push(p.skin);
    S.skinEq=S.skinEq||{};
    if(S.owned.indexOf(SKIN_DEFS[p.skin].tower)>=0) S.skinEq[SKIN_DEFS[p.skin].tower]=p.skin; }
  if(p.coins) S.coins+=p.coins;
  if(p.gb) S.gb+=p.gb;
  checkAch();
  save(); buildMenu();
  msg.textContent='\u2713 Активирован: '+p.msg;
  beep(900,.1,'square',.05); setTimeout(function(){ beep(1200,.08,'square',.04); },110);
}
(function(){
  var bp=document.getElementById('btnPromo'); if(bp) bp.onclick=tryPromo;
  var pi=document.getElementById('promoInput');
  if(pi) pi.addEventListener('keydown', function(e){ if(e.key==='Enter') tryPromo(); });
})();
/* ---------- ДОП. МЕНЮ: НАСТРОЙКИ / РЕЙТИНГ / ТИР-ЛИСТ / ОБНОВЛЕНИЯ / ЭНЦИКЛОПЕДИЯ ---------- */
var DESCR={
 scout:'Первый, кого ставят в каждой партии. Стреляет простыми пулями, зато не подводит.',
 farm:'Маленькая ферма: каждые 8 секунд даёт монеты. Ставь рано — окупится к пятой волне.',
 bob:'Быстрый нуб с пистолетом. Стреляет часто, но по чуть-чуть.',
 digger:'Бьёт лопатой по земле — удар задевает всех врагов рядом с целью.',
 shouter:'Кричит так громко, что нубы вязнут на месте. Чистое замедление без урона.',
 snow:'Кидает снежки: небольшой урон и устойчивое замедление.',
 guard:'Надёжный охранник с дубинкой — средние статы за скромные деньги.',
 shed:'Легенда канала. Дальняя стрельба и крепкий урон на любой карте.',
 sniper:'Бьёт через всю карту с огромным уроном. Идеален против танков и боссов.',
 pyro:'Швыряет зажигательные бомбы: урон по площади.',
 rocker:'Ракеты с большим радиусом взрыва. Рабочая лошадка середины партии.',
 ice:'Вечная мерзлота: сильно тормозит врагов и подтачивает их уроном.',
 duo:'Два ствола, двойной залп — двойная скорость урона.',
 medic:'Возвращает жизни базе каждые несколько секунд.',
 flash:'Молниеносные пистолеты: экстремальная скорострельность.',
 gren:'Гранаты по толпе: средний урон и радиус.',
 elite:'Качает гантели и качает цифры: крепкий одиночный урон.',
 mini:'Пулемёт с длинными очередями — мелкий урон, но без остановки.',
 tesla:'Молния прыгает по цепочке врагов. Отлично против волн нубов.',
 crus:'Рыцарский молот: тяжёлый удар по площади.',
 harpoon:'Пробивает насквозь несколько врагов одной линией.',
 engi:'Печатает монеты как акционерное общество. Лучшая экономика после хакера.',
 plasma:'Залп из трёх плазменных стволов — стабильный поток урона.',
 mage:'Ледяная нова: замедляет и взрывает область вокруг цели.',
 heavy:'Град свинца: скорострельный миниган против больших толп.',
 necro:'Яд добивает сам: после удара враг умирает ещё несколько секунд.',
 rspl:'Стоп-тайм по кругу: периодически замораживает врагов вокруг себя.',
 goldshed:'Золотая классика: тот же дальний бой, но со скорострельностью боссов.',
 dark:'Тёмный палач: огромный урон по площади.',
 crimson:'Время стёрто: замораживает врагов мощным станом.',
 pistol:'Верный пистолет: самый дешёвый старт в игре.',
 mason:'Кидает кирпичи: дёшево и с небольшим уроном по площади.',
 lumber:'Топор по площади: дешёвый крю для ранних толп.',
 chef:'Швыряет тарелки: сытный урон по одной цели.',
 postman:'Разносит монеты между волнами. Скромно, зато рано.',
 school:'Кидает бумажки: слабый, но самый дешёвый стрелок после пистолетчика.',
 garden:'Поливает нубов: слабый урон и мягкое замедление.',
 chimney:'Поджигает сажей: поджог дожигает врагов после удара.',
 athlete:'Мяч с отскоком: небольшой урон по площади за копейки.',
 sailor:'Двойная пушка юнги: двойной залп за скромные деньги.',
 drum:'Бодрит башни рядом: бафф урона в радиусе.',
 lamp:'Свет режет тьму: дешёвый урон по площади.',
 crossbow:'Пробивной болт прошивает линию врагов.',
 flamer:'Короткий огонь: поджог и сплошной поток по ближней зоне.',
 miner:'Заряды в земле: тяжёлый урон по площади.',
 tankman:'Тяжёлая пушка: большой урон и радиус взрыва.',
 ranger:'Дальний бой: бьёт дальше большинства, урон растёт с уровнями.',
 captain:'Вдохновляет отряд: бафф урона соседним башням.',
 bomber:'Бомбы веером: урон по площади с хорошей скорострельностью.',
 shocker:'Дуга по цепочке: молния перепрыгивает между врагами.',
 smog:'Ослепляет дымом: замедление и урон без взрыва.',
 welder:'Искры жгут: поджог и неплохой урон вплотную.',
 jumper:'Прыгает и бьёт: одиночный урон с хорошим темпом.',
 trapper:'Ловушки и петли: сильно тормозит врагов на месте.',
 priest:'Сильное лечение: возвращает по несколько жизней за тик.',
 warden:'Щит и меч: крепкий одиночный урон за среднюю цену.',
 rail:'Прошивает линию: пробивает 5–7 врагов подряд с огромным уроном.',
 cryo:'Морозный шквал: сильнейшее замедление в игре.',
 paladin:'Святой молот: тяжёлый урон по площади против толп.',
 assassin:'Точный удар в спину: огромный урон по одной цели.',
 hacker:'Фармит монеты: лучшая экономика в игре. Ставь как можно раньше.',
 orbital:'Луч с орбиты: сокрушительный урон по большой площади.',
 hydra:'Три ствола: тройной залп каждые полсекунды.',
 storm:'Молнии и ветер: цепь до 7 врагов и замедление.',
 valkyrie:'Аура силы: сильнейший бафф урона соседним башням.',
 duelist:'Мастер рапиры: быстрые точные удары.',
 reaper:'Собирает урожай душ: сокрушительный урон по площади с ядом.',
 cyber:'Стальная очередь: безумная скорострельность, до десяти выстрелов в секунду.',
 goldpyro:'Золотое пламя: поджог и большой радиус взрыва.',
 snowking:'Вечная зима: мощный урон по площади и почти полное замедление.',
 elf:'Ловкий эльф с луком: дешёвый и быстрый стрелок из новогоднего кейса.',
 snowman:'Снеговик кидает снежки: стабильное замедление и неплохой урон.',
 nutcracker:'Щелкунчик: тяжёлый одиночный удар — щёлкает нубов как орехи.',
 santa:'Санта швыряет подарки: большой взрыв по площади. Пряничный магнат.',
 krampus:'Крампус: страшный урон по площади плюс замедление. Тёмный дух кейса.',
 napstablook:'Призрачный слоняшка. Ему неловко, но он честно замедляет врагов слезами.',
 flowey:'Жёлтый цветочек: «Как поживаешь?» Лупит pellet-ами по паре целей сразу.',
 papyrus:'Великий ПАПИРУС! Гоняет врагов костями с уроном по площади.',
 alphys:'Учёная из Лаборатории. Холодный лазер, тёплое сердце.',
 undyne:'ГРОЗНАЯ АНДАЙН. Её копья бьют с упреждением — идеально по толпам.',
 mettaton:'ЗВЕЗДА ПОДЗЕМЕЛЬЯ! Мифик. Залпы бьют в такт, а раз в несколько секунд он взрывает сцену ДИСКО-ЗАЛПОМ по всем врагам рядом. Даётся только по коду МЕТАЛ.',
 sans:'SANS. Карма работает медленно, но никто не уходит. Легенда.',
 asriel:'Бог Гипердоли. Метеоры боли заливают всю арену. Финальный босс по урону.',
 mango:'Тропический промо-босс урона: 1488 за башню, а с 4-й фазы ещё и броски МАНГО со взрывом. Даётся только по коду МАНГО.'
};
var ENEMY_INFO={
 nub:{n:'Нуб', d:'Обычный нуб в зелёной футболке. Идёт медленно, умирает охотно. Основная пехота всех волн.',
   tip:'Любой стрелок справляется. С 3-й волны к ним подмешиваются быстрые.'},
 fast:{n:'Быстрый нуб', d:'Нуб на жёлтой футболке: вдвое быстрее остальных, но тощий.',
   tip:'Проскакивает мимо медленных башен. Держи пару скорострельных у поворотов.'},
 tank:{n:'Танк', d:'Толстокожий нуб в тяжёлой толстовке: много HP, медленный. Бьёт базу на 2 жизни.',
   tip:'Нужен крупный урон: снайпер, ракетчик, минёр.'},
 armored:{n:'Бронированный', d:'Нуб в броне: весь получаемый урон режется до 45%. Сами по себе не быстрые.',
   tip:'Яд и поджог идут мимо брони — некромант, огнемётчик и трубач справляются лучше всего.'},
 healer:{n:'Лекарь', d:'Хиллер в белом: каждые 2,5 секунды лечит соседей на +12 HP в радиусе вокруг себя.',
   tip:'Убивай лекарей первыми, иначе волна станет бессмертной.'},
 boss:{n:'Босс', d:'Босс каждые 5 волн: 420 базовых HP и удар по базе на 8 жизней. За победу дают 120+ монет. Боссы разные: Король нубов, Ледяной колосс, Мех-босс, Тёмный властелин, Токсичный гигант и Золотой идол — каждый 5-я волна приносит следующий вид.',
   tip:'Авиаудар 💥 напрямую по боссу решает исход. Ставь стан-башни у финала маршрута.'},
 dash:{n:'Рывок', d:'Оранжевый спринтер: каждые 3 секунды бросается вперёд и мчится вдвое быстрее обычного.',
   tip:'Стан-башня сбивает рывок на месте, а замедление не даст ему убежать.'},
 shield:{n:'Щитовик', d:'Носит энергетический щит: он гасит часть урона и медленно восстанавливается со временем.',
   tip:'Яд и поджог бьют щит напрямую — некромант и огнемётчик вскрывают его быстрее всех.'},
 troll:{n:'Тролль', d:'Зелёный здоровяк: каждую секунду восстанавливает 5% здоровья, пока жив.',
   tip:'Реген не спасёт от сплеша — ракетчик и минёр не дают ему лечиться.'},
 duper:{n:'Дупликатор', d:'Фиолетовый близнец: при смерти распадается на двух быстрых Осколков.',
   tip:'Убивай его подальше от базы, иначе Осколки проскочат остаток пути с разгону.'},
 shard:{n:'Осколок', d:'Маленький кусочек Дупликатора: шустрый и мелкий, но слабый.',
   tip:'Нужна скорострельность: сплеш и цепные молнии сносят их пачками.'},
 phantom:{n:'Фантом', d:'Полупрозрачный дух: раз в цикл уходит в неуязвимую фазу — урон, яд и поджог проходят мимо.',
   tip:'Бей в окна между фазами: фаза держится меньше секунды с половиной, потом дух снова уязвим.'},
 tele:{n:'Телепорт', d:'Фиолетовый портальщик: каждые 6,5 секунд прыгает вперёд по маршруту.',
   tip:'Держи башни вдоль всей трассы — он не уважает «зоны финального рывка».'},
 cmd:{n:'Командир', d:'Нуб с красным флагом: каждые 2 секунды ускоряет соседей на 45%.',
   tip:'Приоритетная цель вместе с лекарем: пока жив — вся волна бегает как ошпаренная.'},
 mini:{n:'Мини-нуб', d:'Карликовый нуб: крошечный, шустрый и слабый по одиночке, зато идёт пачками и забивает маршруты толпой.',
   tip:'Скорострельные башни и сплеш счищают толпу быстрее, чем точечный урон.'},
 kami:{n:'Камикадзе', d:'Красный рваный нуб с петардой: несётся к базе и при прорыве вышибает сразу 6 жизней — втрое злее обычного.',
   tip:'Не давай дойти: ставь стан и замедление ближе к финалу маршрута.'},
 berserk:{n:'Берсерк', d:'Малиновый с боевым раскрасом: чем меньше остаётся здоровья, тем быстрее он бежит — добей, а не «доруби пополам».',
   tip:'Огневая мощь одним ударом: ракеты, мины и авиаудар не оставляют ему шанса разогнаться.'},
 jugg:{n:'Джаггернаут', d:'Гора мяса в каске: 340 HP и полная неуязвимость к замедлению — лужи, сети и ледяные башни на него не действуют.',
   tip:'Замедление не работает, но стан и чистый урон работают. Ставь расчёт на пушечный сплеш.'},
 cocoon:{n:'Кокон', d:'Ватный кокон с личинками: медленный и толстый, а при смерти лопается на двух быстрых Осколках.',
   tip:'Убивай его в начале маршрута, чтобы Осколкам оставалось меньше бежать.'},
 thief:{n:'Вор-призрак', d:'Полупрозрачный вор в маске: уходит в фазу и проходит сквозь снаряды, а каждые 4 секунды тащит монеты из твоего кармана.',
   tip:'Сбивай его в момент фазы — между прыжками он уязвим. Чем дольше живёт, тем беднее ты.'}
};
function buildXmas(){
  var box=document.getElementById('xmasSnow');
  if(!box||box.childElementCount) return;
  var reduce=false;
  try{ reduce=window.matchMedia('(prefers-reduced-motion: reduce)').matches; }catch(e){}
  if(reduce) return;
  for(var i=0;i<56;i++){
    var f=document.createElement('span');
    f.className='xm-flake';
    var sz=(3+Math.random()*4).toFixed(1);
    f.style.left=(Math.random()*100).toFixed(1)+'%';
    f.style.width=sz+'px'; f.style.height=sz+'px';
    f.style.opacity=(.35+Math.random()*.5).toFixed(2);
    f.style.animationDuration=(7+Math.random()*8).toFixed(1)+'s';
    f.style.animationDelay=(-Math.random()*15).toFixed(1)+'s';
    box.appendChild(f);
  }
}
function buildMenuExtra(){
  var mex=document.getElementById('menuExtra'); mex.innerHTML='';
  [{k:'music', n:'🎵 Музыка', c:'mb-music', tgl:true},
   {k:'quests', n:'🎯 Квесты', c:'mb-quests'},
   {k:'ach',    n:'🏆 Достижения', c:'mb-ach'},
   {k:'cases',  n:'🎁 Кейсы',  c:'mb-cases'},
   {k:'inv',    n:'🎒 Инвентарь', c:'mb-inv'},
   {k:'craft',  n:'⚒ Крафт',      c:'mb-craft'},
   {k:'settings', n:'⚙ Настройки', c:'mb-settings'},
   {k:'rating', n:'🏆 Рейтинг', c:'mb-rating'},
   {k:'tier', n:'📊 Тир-лист', c:'mb-tier'},
   {k:'log', n:'📜 Обновления', c:'mb-log'},
   {k:'towers', n:'🗼 Башни', c:'mb-towers'},
   {k:'account', n:'👤 Аккаунт', c:'mb-account'},
   {k:'players', n:'👥 Игроки', c:'mb-players'},
   {k:'trades', n:'🔄 Трейды', c:'mb-trades'},
   {k:'copyright', n:'⚖ Права', c:'mb-cp'},{k:'enc', n:'📖 Башни и враги', c:'mb-enc'}].forEach(function(it){
    var m=it.n.match(/^(\S+)\s+(.*)$/);
    var b=document.createElement('button'); b.className='btn mbtn '+it.c;
    b.innerHTML='<span class="mico">'+m[1]+'</span><span>'+m[2]+'</span>';
    b.title=m[2];
    b.onclick=function(){
      if(it.k==='music'){
        OPT.music=!OPT.music; saveOpt();
        b.classList.toggle('off', !OPT.music);
        b.title=OPT.music?'Музыка включена':'Музыка выключена';
        if(OPT.music){ musicStart(); } else { musicStop(); }
        beep(OPT.music?880:330,.09,'square',.04);
        return;
      }
      if(it.k==='cases'){ showCasesScreen(); beep(760,.06,'square',.04); }
      else if(it.k==='inv'){ showInv(); beep(760,.06,'square',.04); }
      else openInfo(it.k);
    };
    if(it.k==='music' && !OPT.music) b.classList.add('off');
    if(it.k==='quests'){
      var dn=0; QUESTS.forEach(function(q){ if(S.qdone[q.id]) dn++; });
      var nb=dn-(S.qseen||0);
      if(nb>0) b.innerHTML+='<span class="qbadge" title="Новых выполненных квестов: '+nb+'">'+nb+'</span>';
    }
    if(it.k==='ach'){
      var adn=0; ACHIEVEMENTS.forEach(function(a){ if((S.adone||{})[a.id]) adn++; });
      var anb=adn-(S.aseen||0);
      if(anb>0) b.innerHTML+='<span class="qbadge" title="Новых достижений: '+anb+'">'+anb+'</span>';
    }
    if(it.k==='trades'){
      var tn=0; try{ tn=tradesIncoming().length; }catch(e){}
      if(tn>0) b.innerHTML+='<span class="qbadge" title="Входящих трейдов: '+tn+'">'+tn+'</span>';
    }
    mex.appendChild(b);
  });
}
var INFO_TABS=[
 {id:'quests',   n:'🎯 Квесты',    r:renderQuestsTab},
 {id:'ach',      n:'🏆 Достижения', r:renderAchTab},
 {id:'settings', n:'⚙ Настройки', r:renderSettings},
 {id:'rating',   n:'🏆 Рейтинг',   r:renderRating},
 {id:'tier',     n:'📊 Тир-лист',  r:renderTier},
 {id:'log',      n:'📜 Обновления',r:renderLog},
 {id:'copyright', n:'⚖ Авторские права', r:renderCopyright},
 {id:'enc',      n:'📖 Башни и враги', r:renderEnc},
 {id:'craft',    n:'⚒ Крафт',      r:renderCraftTab},
 {id:'towers',   n:'🗼 Башни',     r:renderTowersTab},
 {id:'trades',  n:'🔄 Трейды',   r:renderTrades},
 {id:'account',  n:'👤 Аккаунт',   r:renderAccountTab},
 {id:'players',  n:'👥 Игроки',     r:renderPlayers}
];
function renderCopyright(body){
  body.innerHTML =
   '<div class="cpDoc">'+
     '<div class="cpBig">© 2026 RETRO TOWER DEFENSE</div>'+
     '<div class="cpSub">Tower Defense Multiverse · Все права защищены</div>'+
     '<h3>Права автора</h3>'+
     '<p>Игра RETRO TOWER DEFENSE — оригинальное авторское произведение. Исходный код, дизайн интерфейса, игровые механики, графика, тексты и внутриигровые названия защищены как объект авторского права. Копирование, распространение и изменение игры целиком или частично без разрешения автора не допускаются.</p>'+
     '<h3>Фанатский контент</h3>'+
     '<div class="cpNote">Некоторые башни и персонажи игры — фанатские отсылки к игре UNDERTALE (МЕТТАТОН, Санс, Папирус, Андайн, Альфис). UNDERTALE и её персонажи принадлежат своим правообладателям. Игра создана из любви к первоисточнику и не претендует на связь с официальными продуктами.</div>'+
     '<h3>Публикация</h3>'+
     '<p>Игра готовится к публикации на платформе Яндекс Игры; при размещении действуют правила этой платформы.</p>'+
     '<h3>Контакты правообладателя</h3>'+
     '<p>Вопросы об использовании игры и материалов — [почта].</p>'+
     '<p style="color:#8f96c9; margin-top:14px;">© 2026 · RETRO TOWER DEFENSE · v9.25</p>'+
   '</div>';
}
function renderQuestsTab(body){
  var ql=document.createElement('div'); ql.id='questList'; body.appendChild(ql);
  renderQuests();
  var dn=0; QUESTS.forEach(function(q){ if(S.qdone[q.id]) dn++; });
  if((S.qseen||0)!==dn){ S.qseen=dn; save(); }
}
var curInfoTab='settings';
function openInfo(tab){
  curInfoTab=tab||curInfoTab;
  var tb=document.getElementById('infoTabs'); tb.innerHTML='';
  INFO_TABS.forEach(function(t){
    var b=document.createElement('button'); b.className='btn'+(t.id===curInfoTab?' gold':'');
    b.textContent=t.n;
    b.onclick=function(){ curInfoTab=t.id; openInfo(); };
    tb.appendChild(b);
  });
  var body=document.getElementById('infoBody');
  body.innerHTML='';
  for(var i=0;i<INFO_TABS.length;i++) if(INFO_TABS[i].id===curInfoTab){ INFO_TABS[i].r(body); break; }
  document.getElementById('infoOv').classList.remove('hidden');
  beep(660,.07,'square',.04);
}
function closeInfo(){ document.getElementById('infoOv').classList.add('hidden'); buildMenu(); }
/* ----- КРАФТ ----- */
var CRAFT_RECIPES=[
 {out:'mettaton_neo', mats:[['tw','mettaton',2],['tw','alphys',1],['it','metal',5],['it','gear',5],['it','flesh',1],['it','energy',3]]},
 {out:'spirit', mats:[['tw','santa',1],['tw','elf',1],['tw','nutcracker',1],['tw','krampus',1],['tw','snowman',1],['it','energy',2]]}
];
function craftHave(m){
  if(m[0]==='tw'){ if(S.ownCnt&&S.ownCnt[m[1]]) return S.ownCnt[m[1]]; return S.owned.indexOf(m[1])>=0?1:0; }
  return (S.inv&&S.inv[m[1]])||0;
}
function craftSets(r){
  var min=999;
  r.mats.forEach(function(m){ min=Math.min(min, Math.floor(craftHave(m)/m[2])); });
  return min;
}
function matName(m){ if(m[0]==='tw'){ var t=T(m[1]); return t?t.name:m[1]; } var it=INV_ITEMS[m[1]]; return it?it.n:m[1]; }
function matIcon(m){ if(m[0]==='tw') return '🗼'; var it=INV_ITEMS[m[1]]; return it?it.icon:'❔'; }
function renderCraftTab(body){
  var wrap=document.createElement('div'); wrap.id='craftWrap'; body.appendChild(wrap);
  var head=document.createElement('div'); head.className='panel';
  head.innerHTML='<b style="color:#ffd75e;">⚒ МАСТЕРСКАЯ</b><div style="font-size:12px; margin-top:4px;">Собирай материалы за победы и объединяй башни в легендарные формы. Списанные башни и материалы уходят без возврата монет.</div>';
  wrap.appendChild(head);
  CRAFT_RECIPES.forEach(function(r){
    var t=T(r.out); if(!t) return;
    var sets=craftSets(r);
    var card=document.createElement('div'); card.className='invcard r-godly'; card.style.textAlign='left';
    var rows=r.mats.map(function(m){
      var have=craftHave(m), ok=have>=m[2];
      return '<div style="display:flex; justify-content:space-between; gap:8px; font-size:13px; margin:3px 0;">'+
        '<span>'+matIcon(m)+' '+matName(m)+'</span>'+
        '<span style="color:'+(ok?'#7de37d':'#ff6b6b')+'; white-space:nowrap;">'+have+' / '+m[2]+'</span></div>';
    }).join('');
    card.innerHTML='<div style="display:flex; justify-content:space-between; align-items:baseline;">'+
      '<b style="color:#ffd75e;">'+esc(t.name)+'</b>'+
      '<span class="rarityTag" style="color:'+RARITY[t.rarity].col+'">'+RARITY[t.rarity].n+'</span></div>'+
      '<div style="font-size:12px; margin:6px 0;">'+esc(t.info||'')+'</div>'+
      '<div class="panel" style="margin:8px 0; padding:6px 8px;">'+rows+'</div>';
    var btn=document.createElement('button');
    btn.className='btn gold'; btn.style.width='100%';
    btn.textContent=sets>0?'⚒ СОБРАТЬ':'Недостаточно материалов';
    btn.disabled=sets<=0;
    btn.onclick=function(){ doCraft(r); };
    card.appendChild(btn);
    if(sets>1){
      var more=document.createElement('div'); more.style.cssText='font-size:11px; margin-top:5px; color:#8a8f98;';
      more.textContent='Хватает на '+sets+' комплект(а)';
      card.appendChild(more);
    }
    wrap.appendChild(card);
  });
}
function doCraft(r){
  if(craftSets(r)<1){ beep(220,.1,'square',.05); return; }
  r.mats.forEach(function(m){
    if(m[0]==='tw'){
      S.ownCnt=S.ownCnt||{};
      var left=(S.ownCnt[m[1]]||(S.owned.indexOf(m[1])>=0?1:0))-m[2];
      if(left>0){ S.ownCnt[m[1]]=left; }
      else { delete S.ownCnt[m[1]]; var i2=S.owned.indexOf(m[1]); if(i2>=0) S.owned.splice(i2,1); }
    } else {
      S.inv[m[1]]=(S.inv[m[1]]||0)-m[2]; if(S.inv[m[1]]<=0) delete S.inv[m[1]];
    }
  });
  if(S.owned.indexOf(r.out)<0){ S.owned.push(r.out); S.ownCnt=S.ownCnt||{}; S.ownCnt[r.out]=1; }
  else { S.ownCnt[r.out]=(S.ownCnt[r.out]||1)+1; }
  S.stats.craft=S.stats.craft||{}; S.stats.craft[r.out]=(S.stats.craft[r.out]||0)+1; checkAch();
  save(); buildMenu();
  var t=T(r.out);
  showBanner(t.name+' создан! ⚒');
  beep(880,.1,'square',.05); setTimeout(function(){ beep(1320,.16,'square',.05); },110);
  openInfo('craft');
}
/* ----- ИНВЕНТАРЬ ----- */
function showInv(){
  var body=document.getElementById('invBody'), keys=Object.keys(S.inv||{}).filter(function(k){return S.inv[k]>0;});
  if(!keys.length){
    body.innerHTML='<div class="invEmpty"><div class="invEmptyIcon">📦</div><div class="invEmptyTxt">Здесь пока пусто</div>'+
      '<div class="invEmptySub">Побеждайте в режимах — за победу с шансом падают коллекционные предметы</div></div>';
  }else{
    var h='<div class="invGrid">';
    keys.forEach(function(k){
      var it=INV_ITEMS[k]; if(!it) return;
      h+='<div class="invItem"><div class="invItemIcon">'+it.icon+'</div>'+
        '<div class="invItemName">'+it.n+'</div><div class="invItemCnt">×'+S.inv[k]+'</div>'+
        '<div class="invItemDesc">'+it.desc+'</div></div>';
    });
    h+='</div><div class="invHint">Шанс за победу — 🦯 Палка: легко 30% · нормально 50% · сложно 65% · кошмар и хардкор 80% · спринт и босс-шторм 90%</div>'+
       '<div class="invHint" style="margin-top:4px;">Шанс за победу — 🔩 Металл: легко 10% · нормально 20% · сложно 45% · кошмар и хардкор 50% · спринт и босс-шторм 55%</div>'+
       '<div class="invHint" style="margin-top:4px;">Шанс за победу — ⚙️ Шестерёнка: легко 5% · нормально 10% · сложно 25% · кошмар и хардкор 30% · спринт и босс-шторм 45%</div>'+ '<div class="invHint" style="margin-top:4px;">Шанс за победу — 🪵 Дерево: легко 10% · нормально 10% · сложно 35% · кошмар и хардкор 40% · спринт и босс-шторм 55%</div>'+ '<div class="invHint" style="margin-top:4px;">Шанс за победу — ⚡ Энергия: легко 1% · нормально 5% · сложно 10% · кошмар и хардкор 15% · спринт и босс-шторм 25%</div>'+ '<div class="invHint" style="margin-top:4px;">Шанс за победу — 🧴 Пластик: легко 10% · нормально 20% · сложно 45% · кошмар и хардкор 50% · спринт и босс-шторм 55%</div>'+'<div class="invHint" style="margin-top:4px;">Шанс за победу — 🔗 Ржавый металл: легко 20% · нормально 15% · сложно 35% · кошмар и хардкор 40% · спринт и босс-шторм 45%</div>'+'<div class="invHint" style="margin-top:4px;">Шанс за победу — 🧵 Ткань: легко 10% · нормально 20% · сложно 45% · кошмар и хардкор 50% · спринт и босс-шторм 55%</div>'+'<div class="invHint" style="margin-top:4px;">Шанс за победу — 🥩 Безумная плоть: легко 10% · нормально 10% · сложно 15% · кошмар и хардкор 20% · спринт и босс-шторм 25%</div>';
    body.innerHTML=h;
  }
  document.getElementById('invOv').classList.remove('hidden');
  body.scrollTop=0;
}
document.getElementById('btnCloseInv').onclick=function(){
  document.getElementById('invOv').classList.add('hidden');
  beep(440,.06,'square',.04);
};
/* ----- НАСТРОЙКИ ----- */
function renderSettings(body){
  body.innerHTML='<h2 style="margin-top:0;">Настройки</h2>'+
   '<div class="optWrap">'+
    '<label class="optRow"><span><b>Звук</b><br><small>Ретро-бипы: кнопки, выстрелы, кейсы</small></span>'+
      '<input type="checkbox" id="optSound"'+(OPT.sound?' checked':'')+'></label>'+
    '<label class="optRow"><span><b>Громкость</b><br><small>Общая громкость звуков</small></span>'+
      '<input type="range" id="optVol" min="0" max="100" value="'+Math.round(OPT.vol*100)+'" style="width:130px;"></label>'+
    '<label class="optRow"><span><b>Музыка</b><br><small>Чиптюн-петля во время боя</small></span>'+
      '<input type="checkbox" id="optMusic"'+(OPT.music?' checked':'')+'></label>'+
        '<label class="optRow"><span><b>Спокойный режим</b><br><small>Меньше мигания и лучей — для уставших глаз</small></span>'+
      '<input type="checkbox" id="optCalm"'+(OPT.calm?' checked':'')+'></label>'+
   '</div>'+
   '<div style="margin-top:14px;">'+
    '<button class="btn red" id="btnWipe">🗑 Сбросить прогресс</button>'+
    '<small style="color:#aeb4e8; display:block; margin-top:6px;">Сотрёт монеты, коллекцию башен и все рекорды. Отменить нельзя.</small>'+
   '</div>';
  document.getElementById('optSound').onchange=function(){ OPT.sound=this.checked; saveOpt(); beep(700,.07,'square',.05); };
  document.getElementById('optVol').oninput=function(){ OPT.vol=this.value/100; saveOpt(); };
  document.getElementById('optVol').onchange=function(){ beep(800,.08,'square',.05); };
  document.getElementById('optMusic').onchange=function(){ OPT.music=this.checked; saveOpt();
    if(OPT.music) musicStart(); else musicStop(); };
  document.getElementById('optCalm').onchange=function(){ OPT.calm=this.checked;
    document.body.classList.toggle('calm', OPT.calm); saveOpt(); };
  document.getElementById('btnWipe').onclick=function(){
    if(!confirm('Точно сбросить весь прогресс? Монеты, коллекция и рекорды исчезнут.')) return;
    try{ localStorage.removeItem('retroTD_v1'); localStorage.removeItem('retroTD_v2'); localStorage.removeItem('retroTD_v2_bak'); localStorage.removeItem('retroTD_opts_v1'); }catch(e){}
    S.coins=150; S.gb=150; S.owned=['elf','napstablook']; S.rec={}; S.stats={kills:0,boss:0,chests:0,wins:0,coins:0}; S.qdone={}; S.adone={}; S.skins=[]; S.skinEq={}; S.cheat=false;
    OPT={sound:true, music:true, vol:.7, calm:false};
    document.body.classList.remove('calm');
    saveOpt(); buildMenu(); openInfo('settings');
  };
}
/* ----- РЕЙТИНГ ----- */
function renderRating(body){
  var rows='', any=false;
  Object.keys(MAPS).forEach(function(k){
    var r=(S.rec&&S.rec[k])?S.rec[k]:null;
    if(r) any=true;
    rows+='<tr><td>'+esc(MAPS[k].name)+'</td><td><b>'+(r?('волна '+r):'—')+'</b></td></tr>';
  });
  body.innerHTML='<h2 style="margin-top:0;">Твои рекорды</h2>'+
   (any?'':'<div class="statline" style="margin-bottom:10px;">Рекорды пока пустые — сыграй хотя бы одну партию, и волнам конец будет здесь.</div>')+
   '<table class="ratTable"><tr><th>Карта</th><th>Рекорд</th></tr>'+rows+'</table>'+
   '<div class="statline" style="margin-top:12px;">Рекорд — самая высокая волна, до которой ты дошла или дошёл на карте. Бесконечный режим обновляет его каждый раз.</div>';
}
/* ---------- ПРОФИЛИ ИГРОКОВ И ОБЩИЙ РЕЙТИНГ ---------- */
function profileScore(d){
  d=d||{};
  var st=d.stats||{}, rec=d.rec||{}, best=st.bestwave||0, k;
  for(k in rec) if(rec[k]>best) best=rec[k];
  var wins=st.wins||0, kills=st.kills||0;
  return {best:best, wins:wins, kills:kills, pts:Math.round(best*50+wins*200+kills/10)};
}
/* ---------- АВАТАРЫ ---------- */
var AVATARS=[
  {e:'👾', n:'Инвойсер'},
  {e:'🦊', n:'Лисёнок'},
  {e:'🐸', n:'Жаба'},
  {e:'🤖', n:'Робот'},
  {e:'💀', n:'Череп'},
  {e:'🎃', n:'Тыква'},
  {e:'🐧', n:'Пингвин'},
  {e:'🐙', n:'Осьминог'},
  {e:'🦉', n:'Сова'},
  {e:'🐝', n:'Пчела'},
  {e:'🐲', n:'Дракон', lock:{kills:1000, label:'1000 убийств'}},
  {e:'👑', n:'Корона', lock:{wave:50, label:'волна 50+'}},
  {e:'🏆', n:'Кубок', lock:{wins:10, label:'10 побед'}},
  {e:'💎', n:'Алмаз', lock:{quests:'all', label:'все квесты'}}
];
function avatarLocked(i,d){
  var a=AVATARS[i]; if(!a||!a.lock) return false;
  d=d||packSave(); var st=d.stats||{};
  if(a.lock.kills) return (st.kills||0)<a.lock.kills;
  if(a.lock.wins) return (st.wins||0)<a.lock.wins;
  if(a.lock.wave) return (st.bestwave||0)<a.lock.wave;
  if(a.lock.quests==='all'){ var q=0; QUESTS.forEach(function(qq){ if((d.qdone||{})[qq.id]) q++; }); return q<QUESTS.length; }
  return false;
}
function avatarGet(nick){ var u=nick&&ACC.users[nick]; return u&&typeof u.av==='string'?u.av:null; }
function avatarHTML(nick,size,av){
  var n=String(nick||'?'), h=0, i;
  for(i=0;i<n.length;i++) h=(h*31+n.charCodeAt(i))>>>0;
  var hues=[2,22,42,80,120,165,200,225,262,290,318,340];
  var bg='hsl('+hues[h%hues.length]+',58%,44%)';
  var inner=(av&&typeof av==='string')?av:esc(n.charAt(0).toUpperCase());
  return '<span style="display:inline-flex;align-items:center;justify-content:center;flex:0 0 auto;width:'+size+'px;height:'+size+'px;border-radius:12px;background:'+bg+';color:#fff;font-weight:bold;font-size:'+Math.round(size*(av?0.62:0.52))+'px;border:2px solid rgba(255,255,255,.25);box-shadow:0 2px 6px rgba(0,0,0,.4);vertical-align:middle;">'+inner+'</span>';
}
function renderPlayers(body){
  var list=[], k;
  for(k in ACC.users){
    var u=ACC.users[k];
    list.push({n:k, guest:!!u.guest, s:profileScore(u.data)});
  }
  list.sort(function(a,b){ return b.s.pts-a.s.pts || b.s.best-a.s.best || b.s.kills-a.s.kills; });
  var html='<h2 style="margin-top:0;">\u2503 Профиль игрока</h2>';
  var cur=CURUSER?profileScore(packSave()):null;
  var myPlace=null, i;
  for(i=0;i<list.length;i++) if(CURUSER===list[i].n) myPlace=i+1;
  var PST='display:inline-block;text-align:center;background:rgba(20,26,44,.9);border:1px solid #3a4160;border-radius:8px;padding:5px 7px;';
  if(CURUSER){
    var ownedN=(S.owned||[]).length, towersN=TOWERS.length, qn=0;
    QUESTS.forEach(function(q){ if((S.qdone||{})[q.id]) qn++; });
    var st=S.stats||{};
    html+='<div style="display:flex;gap:14px;align-items:center;background:rgba(10,14,26,.6);border:2px solid #ffd76a;border-radius:12px;padding:12px 14px;margin-bottom:6px;flex-wrap:wrap;">'+
      '<span id="avBigBtn" title="Сменить аватар" style="cursor:pointer;">'+avatarHTML(CURUSER,56,avatarGet(CURUSER))+'</span>'+
      '<div style="min-width:150px;"><div style="font-size:19px;font-weight:bold;color:#ffd76a;">'+esc(CURUSER)+'</div>'+
      '<div style="font-size:13px;color:#aeb4e8;">'+(ACC.users[CURUSER].guest?'гостевой профиль':'аккаунт с паролем')+(myPlace?(' · место в рейтинге: '+myPlace+' из '+list.length):'')+'</div>'+
      '<div style="margin-top:6px;"><button class="btn" id="avEditBtn" type="button" style="font-size:12px;padding:5px 10px;">🖼 Сменить аватар</button></div></div>'+
      '<div style="display:grid;grid-template-columns:repeat(4,minmax(88px,1fr));gap:6px;flex:1;min-width:280px;">'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+cur.pts+'</div><div style="font-size:11px;color:#aeb4e8;">очков</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+cur.best+'</div><div style="font-size:11px;color:#aeb4e8;">лучшая волна</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+cur.wins+'</div><div style="font-size:11px;color:#aeb4e8;">побед</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+cur.kills+'</div><div style="font-size:11px;color:#aeb4e8;">убийств</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+ownedN+'/'+towersN+'</div><div style="font-size:11px;color:#aeb4e8;">башен открыто</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+qn+'/'+QUESTS.length+'</div><div style="font-size:11px;color:#aeb4e8;">квестов</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+(st.chests||0)+'</div><div style="font-size:11px;color:#aeb4e8;">сундуков</div></div>'+
      '<div style="'+PST+'"><div style="font-size:16px;font-weight:bold;color:#ffd76a;">'+(st.boss||0)+'</div><div style="font-size:11px;color:#aeb4e8;">боссов повержено</div></div>'+
      '</div></div>';
  } else {
    html+='<div class="statline" style="margin-bottom:10px;">Вы играете без профиля: войдите через «👤 Аккаунт», чтобы попасть в рейтинг.</div>';
  }
  html+='<h3 style="color:#ffd76a;margin:16px 0 4px;">\ud83c\udfc6 Общий рейтинг</h3>';
  if(!list.length){
    html+='<div class="statline">Профилей пока нет — откройте «👤 Аккаунт» и создайте первый.</div>';
  } else {
    var medals=['\ud83e\udd47','\ud83e\udd48','\ud83e\udd49'];
    html+='<div style="display:flex;gap:8px;font-size:12px;color:#8f97c4;padding:2px 10px 4px;">'+
      '<span style="width:36px;flex:0 0 auto;">Место</span><span style="flex:1;min-width:120px;">Профиль</span>'+
      '<span style="width:58px;text-align:right;">Очки</span><span style="width:60px;text-align:right;">Волна</span>'+
      '<span style="width:58px;text-align:right;">Победы</span><span style="width:70px;text-align:right;">Убийства</span></div>';
    for(i=0;i<list.length;i++){
      var it=list[i], mine=(CURUSER===it.n);
      html+='<div style="display:flex;align-items:center;gap:8px;padding:7px 10px;margin:5px 0;border-radius:10px;border:2px solid '+(mine?'#ffd76a':'#333c58')+';background:'+(mine?'rgba(255,215,106,.10)':'rgba(10,14,26,.55)')+'">'+
        '<span style="width:36px;flex:0 0 auto;font-weight:bold;">'+(i<3?medals[i]:(i+1))+'</span>'+
        avatarHTML(it.n,28,avatarGet(it.n))+
        '<span style="flex:1;min-width:120px;"><b>'+esc(it.n)+'</b>'+(it.guest?' <span style="font-size:11px;color:#8f97c4;">(гость)</span>':'')+(mine?' <span style="font-size:11px;color:#ffd76a;">\u2190 вы</span>':'')+'</span>'+
        '<span style="width:58px;text-align:right;font-weight:bold;color:#ffd76a;">'+it.s.pts+'</span>'+
        '<span style="width:60px;text-align:right;">'+it.s.best+'</span>'+
        '<span style="width:58px;text-align:right;">'+it.s.wins+'</span>'+
        '<span style="width:70px;text-align:right;">'+it.s.kills+'</span>'+
        (mine?'':'<span style="flex:0 0 auto;"><button class="btn" style="padding:4px 8px;font-size:12px;background:#2f6fd1;" data-trwith="'+esc(it.n)+'">🔄 Обмен</button></span>')+'</div>';
    }
  }
  html+='<div class="statline" style="margin-top:12px;">Рейтинг собирает все профили, созданные в этом браузере — игра работает без сервера. Очки = лучшая волна \u00d7 50 + победы \u00d7 200 + убийства \u00f7 10. Код-сейв из раздела «\ud83d\udc64 Аккаунт» переносит профиль на другое устройство: вставьте его там, и игрок появится в местном рейтинге.</div>';
  body.innerHTML=html;
  var avb=document.getElementById('avEditBtn'); if(avb) avb.onclick=showAvatarPicker;
  var avb2=document.getElementById('avBigBtn'); if(avb2) avb2.onclick=showAvatarPicker;
  Array.prototype.forEach.call(body.querySelectorAll('[data-trwith]'), function(bt){
    bt.onclick=function(){ tradePreset(bt.getAttribute('data-trwith')); };
  });
}
/* ---------- ВЫБОР АВАТАРА ---------- */
function showAvatarPicker(){
  if(!CURUSER||!ACC.users[CURUSER]) return;
  var old=document.getElementById('avOv'); if(old) old.remove();
  var ov=document.createElement('div'); ov.id='avOv';
  ov.innerHTML='<div id="avBox"><div id="avTitle">🖼 Аватар игрока</div><div id="avGrid"></div>'+
    '<div id="avHint">Нажмите на аватар, чтобы выбрать. Часть аватаров открывается за прогресс: убийства, волны, победы и квесты.</div>'+
    '<div style="text-align:center;"><button class="btn" id="avClose" type="button">Готово</button></div></div>';
  document.body.appendChild(ov);
  var data=packSave();
  function paint(){
    var g=document.getElementById('avGrid'), h='', cur=ACC.users[CURUSER].av;
    h+='<div class="avcell'+(cur?'':' sel')+'" data-i="-1"><span class="avbig" style="font-weight:bold;font-size:24px;line-height:40px;display:inline-block;color:#ffd76a;">'+esc(CURUSER.charAt(0).toUpperCase())+'</span><div class="avname">Первая буква</div></div>';
    AVATARS.forEach(function(a,i){
      var lk=avatarLocked(i,data);
      h+='<div class="avcell'+(cur===a.e?' sel':'')+(lk?' locked':'')+'" data-i="'+i+'">'+
        (lk?'<span class="avlock">🔒</span>':'')+
        '<span class="avbig" style="display:inline-block;line-height:40px;">'+a.e+'</span>'+
        '<div class="avname">'+a.n+'</div>'+(lk?'<div class="avlockname">нужно: '+esc(a.lock.label)+'</div>':'')+'</div>';
    });
    g.innerHTML=h;
    Array.prototype.forEach.call(g.querySelectorAll('.avcell'),function(c){
      c.onclick=function(){
        var i=+c.getAttribute('data-i');
        if(i<0){ ACC.users[CURUSER].av=null; }
        else{
          if(avatarLocked(i,data)){ beep(220,.09,'square',.05); return; }
          ACC.users[CURUSER].av=AVATARS[i].e;
        }
        accPersist(); refreshUserUI(); beep(880,.07,'square',.04); paint();
      };
    });
  }
  paint();
  document.getElementById('avClose').onclick=function(){
    ov.remove(); beep(500,.06,'square',.04);
    if(!document.getElementById('infoOv').classList.contains('hidden')) openInfo(curInfoTab);
  };
}
/* ----- ТИР-ЛИСТ ----- */
function effDps(t){
  var lv=t.lv[t.lv.length-1];
  if(lv.inc || lv.heal || lv.buff) return null;
  var dps=(lv.dmg*(lv.multi||1))/lv.rate;
  var m=1;
  if(lv.chain) m*=1+(lv.chain-1)*.5;
  if(lv.pierce) m*=1+lv.pierce*.5;
  if(lv.splash) m*=lv.splash>=80?1.7:(lv.splash>=45?1.4:1.2);
  if(lv.poison) dps+=lv.poison;
  if(lv.burn) dps+=lv.burn;
  return dps*m;
}
function totalCost(t){ var c=t.cost, i; for(i=1;i<t.lv.length;i++) c+=(t.lv[i].cost||0); return c; }
var SUPPORT_TIER={militarybase:'S', saper:'A', miner:'B', mason:'C'};
function tierNote(id){
  var t=T(id), lv=t.lv[t.lv.length-1], val='', cost=totalCost(t);
  if(lv.vehCd) val=VEH[lv.vehTier].name.toLowerCase()+' каждые '+lv.vehCd+'с за '+cost+' 💰';   else if(lv.turDmg) val='турель: '+lv.turDmg+' урона каждые '+lv.turRate+'с';
  else if(lv.netCd) val='сети: '+lv.netN+' шт. каждые '+lv.netCd+'с за '+cost+' 💰';
  else if(lv.mineCd) val='мины: '+lv.mineN+' шт. по '+lv.mineDmg+' урона за '+cost+' 💰';
  else if(lv.wallCd) val='стены '+lv.wallHp+' ХП каждые '+lv.wallCd+'с за '+cost+' 💰';
  else if(lv.inc) val=(lv.inc/lv.rate).toFixed(1)+' 💰/с за '+cost+' 💰';
  else if(lv.heal) val='+'+lv.heal+' ❤/'+lv.rate+'с за '+cost+' 💰';
  else if(lv.buff) val='+'+Math.round(lv.buff*100)+'% урона рядом за '+cost+' 💰';
  return val;
}
function renderTier(body){
  var rarOrder=['common','rare','epic','legend','myth'];
  var res={};
  CASES.forEach(function(cs){
    if(cs.type==='skin') return;
    rarOrder.forEach(function(r){
      var pool=TOWERS.filter(function(t){return t.rarity===r && !t.promo && cs.pool.indexOf(t.id)>=0;});
      if(!pool.length) return;
      var ws=0,j; for(j=0;j<pool.length;j++) ws+=(cs.weights&&cs.weights[pool[j].id])||0;
      pool.forEach(function(t){
        var w=(cs.weights&&cs.weights[t.id])||0;
        var p=cs.chances[r]*(ws>0?w/ws:1/pool.length);
        if(p<=0) return;
        var o=Math.log(0.1)/Math.log(1-p);
        var rec={p:p,o:o,cost:o*cs.price,cur:cs.cur,src:cs.name};
        if(!res[t.id]||o<res[t.id].o) res[t.id]=rec;
      });
    });
  });
  if(res.mettaton) res.mettaton={p:0,o:30,cost:0,cur:'',src:'промокод МЕТАЛ',extra:'или кейс «Андертеил» — 0,7%'};
  CRAFT_RECIPES.forEach(function(r){
    var t=T(r.out); if(!t) return;
    var sum=0, parts=r.mats.map(function(m){
      if(m[0]!=='tw') return '';
      var srec=res[m[1]];
      sum+=(srec?srec.o:0)*m[2];
      return (m[2]>1?m[2]+'× ':'')+matName(m);
    }).filter(Boolean);
    res[r.out]={p:0,o:sum,cost:0,cur:'',src:'Крафт: '+parts.join(' + ')+' + материалы'};
  });
  if(res.mettaton_neo) res.mettaton_neo.o=1000; /* S-тир: вершина крафта, промокодовый МЕТАТТОН его не удешевляет */
  TOWERS.forEach(function(t){ if(t.promo && !res[t.id]) res[t.id]={p:0,o:99999,cost:0,cur:'',src:'промокод — код недоступен'}; });
  function tierOf(o){ return o>=600?'S':o>=150?'A':o>=60?'B':o>=20?'C':'D'; }
  var tiers={S:[],A:[],B:[],C:[],D:[]};
  TOWERS.forEach(function(t){
    var ob=res[t.id]; if(!ob) return;
    tiers[tierOf(ob.o)].push({t:t,ob:ob});
  });
  Object.keys(tiers).forEach(function(k){ tiers[k].sort(function(a,b){return a.ob.o-b.ob.o;}); });
  var tname={S:'НЕРЕАЛЬНО',A:'ОХОТА',B:'ГРИНД',C:'РАЗГОН',D:'ЛЕГКО'};
  var thint={S:'крафт от мификов или сотни кейсов',A:'несколько сотен открытий',B:'десятки-сотня открытий',C:'быстро добывается',D:'падает почти сразу'};
  function pct(x){ var v=(x*100).toFixed(2).replace(/0+$/,'').replace(/\.$/,''); return v.replace('.',',')+'%'; }
  var rows=['S','A','B','C','D'].map(function(tl){
    var chips=tiers[tl].map(function(it){
      var t=it.t, ob=it.ob;
      var line=ob.src;
      if(ob.p>0) line+=' · '+pct(ob.p)+' · ~'+Math.round(ob.o)+' откр.';
      if(ob.extra) line+=' ('+ob.extra+')';
      line+=' · '+RARITY[t.rarity].n;
      var owned=((S.ownCnt&&S.ownCnt[t.id]>0)||(S.owned&&S.owned.indexOf(t.id)>=0));
      return '<span class="tchip" style="border-left-color:'+RARITY[t.rarity].col+';">'+esc(t.name)+(owned?' <b style="color:#7de37d;">✓</b>':'')+
        '<small>'+esc(line)+'</small></span>';
    }).join('');
    return '<div class="tierRow"><div class="tierLabel lb-'+tl+'"><span class="tbig">'+tl+'</span><span class="tsub">'+tname[tl]+'</span><span class="tcnt">'+tiers[tl].length+' башен · '+thint[tl]+'</span></div>'+
      '<div class="tierChips">'+(chips||'<small style="color:#8a8f98;">пусто</small>')+'</div></div>';
  }).join('');
  body.innerHTML='<h2 style="margin-top:0;">Тир-лист получения башен</h2>'+
   '<div class="statline" style="margin-bottom:10px;">Строки — сложность добычи: от S (почти недостижимо) до D (падает сразу). Процент на плитке — шанс за одно открытие кейса, «~N откр.» — сколько открытий в среднем нужно до 90% вероятности. ✓ — башня уже в коллекции, цвет полоски — редкость.</div>'+
   '<div class="tierRows">'+rows+'</div>';
}
/* ----- МЕНЮ БАШЕН ----- */
var TWR_F='all', TWR_S='rarity';
function renderTowersTab(body){
  var RORD={common:0, rare:1, epic:2, legend:3, myth:4, godly:5};
  var list=TOWERS.slice();
  if(TWR_F!=='all') list=list.filter(function(t){ return t.rarity===TWR_F; });
  if(TWR_S==='rarity') list.sort(function(a,b){ return RORD[a.rarity]-RORD[b.rarity] || a.cost-b.cost; });
  else if(TWR_S==='dps') list.sort(function(a,b){ var da=effDps(a), db=effDps(b); return (db===null?-2:db)-(da===null?-2:da); });
  else list.sort(function(a,b){ return a.cost-b.cost; });
  var counts={}, ownc={};
  TOWERS.forEach(function(t){ counts[t.rarity]=(counts[t.rarity]||0)+1; if(S.owned.indexOf(t.id)>=0) ownc[t.rarity]=(ownc[t.rarity]||0)+1; });
  var totOwn=TOWERS.filter(function(t){ return S.owned.indexOf(t.id)>=0; }).length;
  var F=[['all','Все',TOWERS.length,totOwn],['common','Обычные',counts.common||0,ownc.common||0],
    ['rare','Редкие',counts.rare||0,ownc.rare||0],['epic','Эпик',counts.epic||0,ownc.epic||0],
    ['legend','Легендарки',counts.legend||0,ownc.legend||0],['myth','Мифики',counts.myth||0,ownc.myth||0],
    ['godly','Годли',counts.godly||0,ownc.godly||0]];
  var fbar=F.map(function(f){ return '<button class="btn'+(TWR_F===f[0]?' gold':'')+'" data-twf="'+f[0]+'">'+f[1]+' ('+f[2]+'/'+f[3]+')</button>'; }).join('');
  var S2=[['rarity','🔗 По редкости'],['dps','⚔ По ДПС'],['cost','💰 По стоимости']];
  var sbar=S2.map(function(s){ return '<button class="btn'+(TWR_S===s[0]?' gold':'')+'" data-tws="'+s[0]+'">'+s[1]+'</button>'; }).join('');
  var cards=list.map(function(t){
    var own=S.owned.indexOf(t.id)>=0, d=effDps(t), lim=t.limit||LIMITS[t.rarity]||99;
    return '<div class="twrCard '+RARITY[t.rarity].cls+(own?'':' locked')+'" style="border-left:6px solid '+RARITY[t.rarity].col+';">'+
      '<b>'+esc(t.name)+(own?'':' 🔒')+'</b>'+
      '<span class="rarityTag" style="color:'+RARITY[t.rarity].col+';">'+RARITY[t.rarity].n+' · цена '+t.cost+' 💰</span>'+
      '<span class="twrDps">'+(d===null?'Поддержка/экономика':'ДПС: '+(Math.round(d*10)/10)+' ур/с')+' · лимит '+lim+' шт.</span>'+
      (own?'<span class="twrOwn">✔ в коллекции</span>':'<span class="twrNo">нет в коллекции</span>')+
      '<span class="twrDesc">'+esc(DESCR[t.id]||t.info||'')+'</span>'+
    '<div class="twrActs" data-twr="'+t.id+'"></div>'+
    '</div>';
  }).join('');
  body.innerHTML='<h2 style="margin-top:0;">🗼 Башни ('+TOWERS.length+')</h2>'+
    '<div class="twrBar">'+fbar+'</div>'+
    '<div class="twrBar">'+sbar+'</div>'+
    '<div class="encGrid">'+cards+'</div>';
  Array.prototype.forEach.call(body.querySelectorAll('[data-twf]'), function(b){
    b.onclick=function(){ TWR_F=b.getAttribute('data-twf'); renderTowersTab(body); beep(700,.05,'square',.03); };
  });
  Array.prototype.forEach.call(body.querySelectorAll('[data-tws]'), function(b){
    b.onclick=function(){ TWR_S=b.getAttribute('data-tws'); renderTowersTab(body); beep(700,.05,'square',.03); };
  });
  Array.prototype.forEach.call(body.querySelectorAll('[data-twr]'), function(box){
    var tid=box.getAttribute('data-twr'); if(S.owned.indexOf(tid)<0) return;
    var t=null; TOWERS.forEach(function(x){ if(x.id===tid) t=x; }); if(!t) return;
    var cnt=(S.ownCnt&&S.ownCnt[t.id])||1;
    var sks=towerSkins(t.id).filter(function(sd){ return S.skins.indexOf(sd.id)>=0; });
    if(sks.length){
      var cur=SKIN_DEFS[S.skinEq[t.id]];
      var sb=document.createElement('button'); sb.className='skinbtn'+(cur?' on':'');
      sb.textContent=cur?('Скин: '+cur.name+' — снять'):('Скин: '+sks[0].name+' — надеть');
      sb.onclick=function(){
        if(S.skinEq[t.id]) delete S.skinEq[t.id]; else S.skinEq[t.id]=sks[0].id;
        save(); renderTowersTab(body); buildMenu(); beep(700,.06,'square',.03);
      };
      box.appendChild(sb);
    }
    if(cnt>1){
      var sb2=document.createElement('button'); sb2.className='skinbtn';
      sb2.textContent='Продать ×1 (+'+Math.round(t.cost*.6)+' 💰)';
      sb2.onclick=function(){
        S.ownCnt[t.id]=(S.ownCnt[t.id]||cnt)-1; if(S.ownCnt[t.id]<=1) delete S.ownCnt[t.id];
        S.coins+=Math.round(t.cost*.6); save(); renderTowersTab(body); buildMenu(); beep(300,.1,'square',.04);
      };
      box.appendChild(sb2);
    }
  });
}
/* ---------- ТРЕЙДЫ ---------- */
var TDPRESET=null;
function tradesLoad(){ try{ var d=JSON.parse(localStorage.getItem('retroTD_trades_v1')); if(d&&d.list) return d.list; }catch(e){} return []; }
function tradesSaveList(list){ try{ localStorage.setItem('retroTD_trades_v1', JSON.stringify({list:list})); }catch(e){} }
function tradesIncoming(){ if(!CURUSER) return []; return tradesLoad().filter(function(t){ return t.to===CURUSER && t.status==='pending'; }); }
function tradeName(kind,id){ if(kind==='tw'){ var t=T(id); return t?t.name:id; } if(kind==='it'){ var it2=INV_ITEMS[id]; return it2?it2.n:id; } return kind==='coins'?'Монеты':'Пряники'; }
function tradeIcon(kind,id){ if(kind==='tw') return '🗼'; if(kind==='it'){ var it2=INV_ITEMS[id]; return it2?it2.icon:'📦'; } return kind==='coins'?'💰':'🍪'; }
function tradeSideChips(side){
  var out=[], k;
  if(!side) return '';
  for(k in (side.tw||{})) if(side.tw[k]>0) out.push('<span class="tchip" style="border-left-color:'+(T(k)?RARITY[T(k).rarity].col:'#888')+';">'+tradeIcon('tw',k)+' '+esc(tradeName('tw',k))+' ×'+side.tw[k]+'</span>');
  for(k in (side.it||{})) if(side.it[k]>0) out.push('<span class="tchip">'+tradeIcon('it',k)+' '+esc(tradeName('it',k))+' ×'+side.it[k]+'</span>');
  if((side.coins||0)>0) out.push('<span class="tchip">💰 '+side.coins+'</span>');
  if((side.gb||0)>0) out.push('<span class="tchip">🍪 '+side.gb+'</span>');
  return out.length?out.join(' '):'<i style="color:#8f97c4;">пусто</i>';
}
function packHave(d,kind,id){
  if(kind==='tw') return (d.ownCnt&&d.ownCnt[id])||(d.owned.indexOf(id)>=0?1:0);
  if(kind==='it') return (d.inv&&d.inv[id])||0;
  return kind==='coins'?(d.coins||0):(d.gb||0);
}
function packMaxOffer(d,kind,id){ return kind==='tw'?Math.max(0,packHave(d,kind,id)-1):packHave(d,kind,id); }
function packTake(d,kind,id,n){
  var have=packHave(d,kind,id);
  if(n>have) return false;
  if(kind==='coins'){ d.coins=have-n; return true; }
  if(kind==='gb'){ d.gb=have-n; return true; }
  if(kind==='tw'){
    d.ownCnt=d.ownCnt||{};
    var left=have-n;
    if(left>0){ d.ownCnt[id]=left; }
    else { delete d.ownCnt[id]; var i=d.owned.indexOf(id); if(i>=0) d.owned.splice(i,1); }
    return true;
  }
  d.inv=d.inv||{};
  d.inv[id]=have-n; if(d.inv[id]<=0) delete d.inv[id];
  return true;
}
function packGive(d,kind,id,n){
  if(kind==='coins'){ d.coins=(d.coins||0)+n; return; }
  if(kind==='gb'){ d.gb=(d.gb||0)+n; return; }
  if(kind==='tw'){
    d.ownCnt=d.ownCnt||{};
    if(d.owned.indexOf(id)<0){ d.owned.push(id); d.ownCnt[id]=n; }
    else d.ownCnt[id]=(d.ownCnt[id]||1)+n;
    return;
  }
  d.inv=d.inv||{}; d.inv[id]=(d.inv[id]||0)+n;
}
function tradeCleanSide(s){
  var o={tw:{},it:{},coins:0,gb:0}, k;
  for(k in (s.tw||{})) if(Math.floor(s.tw[k])>0) o.tw[k]=Math.floor(s.tw[k]);
  for(k in (s.it||{})) if(Math.floor(s.it[k])>0) o.it[k]=Math.floor(s.it[k]);
  o.coins=Math.max(0,Math.floor(Number(s.coins)||0));
  o.gb=Math.max(0,Math.floor(Number(s.gb)||0));
  return o;
}
function tradeSideCount(s){ var n=0,k; s=tradeCleanSide(s);
  for(k in s.tw) n++; for(k in s.it) n++;
  if(s.coins>0) n++; if(s.gb>0) n++;
  return n; }
function tradeCreate(give, want, to){
  if(!CURUSER||!ACC.users[CURUSER]) return 'Сначала войдите в аккаунт';
  if(!to||to===CURUSER) return 'Выберите получателя';
  if(!ACC.users[to]) return 'Нет такого игрока';
  var rd=ACC.users[to].data;
  if(!rd) return 'У '+to+' пустой профиль — войдите в него хотя бы раз';
  give=tradeCleanSide(give||{}); want=tradeCleanSide(want||{});
  if(tradeSideCount(give)<1) return 'В поле «Даю» пусто';
  if(tradeSideCount(want)<1) return 'В поле «Хочу» пусто';
  var sd=ACC.users[CURUSER].data||packSave(), k;
  for(k in give.tw) if(give.tw[k]>packMaxOffer(sd,'tw',k)) return 'Последняя копия не отдаётся: '+tradeName('tw',k);
  for(k in give.it) if(give.it[k]>packHave(sd,'it',k)) return 'Мало предметов: '+tradeName('it',k);
  if(give.coins>packHave(sd,'coins')) return 'Недостаточно монет';
  if(give.gb>packHave(sd,'gb')) return 'Недостаточно пряников';
  for(k in want.tw) if(want.tw[k]>packMaxOffer(rd,'tw',k)) return 'У '+to+' нет столько: '+tradeName('tw',k);
  for(k in want.it) if(want.it[k]>packHave(rd,'it',k)) return 'У '+to+' мало: '+tradeName('it',k);
  if(want.coins>packHave(rd,'coins')) return 'У '+to+' нет столько монет';
  if(want.gb>packHave(rd,'gb')) return 'У '+to+' нет столько пряников';
  var list=tradesLoad();
  list.push({id:'t'+Date.now().toString(36)+Math.random().toString(36).slice(2,7), from:CURUSER, to:to,
    give:give, want:want, status:'pending', ts:Date.now()});
  tradesSaveList(list);
  buildMenu();
  return null;
}
function tradeFind(id){ var list=tradesLoad(), i; for(i=0;i<list.length;i++) if(list[i].id===id) return list[i]; return null; }
function tradeAccept(id){
  if(!CURUSER) return 'Сначала войдите в аккаунт';
  var t=tradeFind(id);
  if(!t) return 'Трейд не найден';
  if(t.status!=='pending') return 'Трейд уже обработан';
  if(t.to!==CURUSER) return 'Это не ваш трейд';
  var A=ACC.users[t.from], B=ACC.users[t.to], k;
  if(!A||!A.data||!B||!B.data){ t.status='gone'; var l1=tradesLoad(); tradesSaveList(l1); buildMenu(); openInfo('trades'); return 'Один из профилей удалён — трейд закрыт'; }
  var sd=A.data, rd=B.data;
  for(k in (t.give.tw||{})) if((t.give.tw[k])>packHave(sd,'tw',k)) return 'У отправителя больше нет: '+tradeName('tw',k);
  for(k in (t.give.it||{})) if((t.give.it[k])>packHave(sd,'it',k)) return 'У отправителя больше нет: '+tradeName('it',k);
  if((t.give.coins||0)>packHave(sd,'coins')) return 'У отправителя не хватает монет';
  if((t.give.gb||0)>packHave(sd,'gb')) return 'У отправителя не хватает пряников';
  for(k in (t.want.tw||{})) if((t.want.tw[k])>packHave(rd,'tw',k)) return 'У вас больше нет: '+tradeName('tw',k);
  for(k in (t.want.it||{})) if((t.want.it[k])>packHave(rd,'it',k)) return 'У вас больше нет: '+tradeName('it',k);
  if((t.want.coins||0)>packHave(rd,'coins')) return 'У вас не хватает монет';
  if((t.want.gb||0)>packHave(rd,'gb')) return 'У вас не хватает пряников';
  for(k in (t.give.tw||{})) packTake(sd,'tw',k,t.give.tw[k]);
  for(k in (t.give.it||{})) packTake(sd,'it',k,t.give.it[k]);
  if(t.give.coins) packTake(sd,'coins','',t.give.coins);
  if(t.give.gb) packTake(sd,'gb','',t.give.gb);
  for(k in (t.want.tw||{})) packTake(rd,'tw',k,t.want.tw[k]);
  for(k in (t.want.it||{})) packTake(rd,'it',k,t.want.it[k]);
  if(t.want.coins) packTake(rd,'coins','',t.want.coins);
  if(t.want.gb) packTake(rd,'gb','',t.want.gb);
  for(k in (t.give.tw||{})) packGive(rd,'tw',k,t.give.tw[k]);
  for(k in (t.give.it||{})) packGive(rd,'it',k,t.give.it[k]);
  if(t.give.coins) packGive(rd,'coins','',t.give.coins);
  if(t.give.gb) packGive(rd,'gb','',t.give.gb);
  for(k in (t.want.tw||{})) packGive(sd,'tw',k,t.want.tw[k]);
  for(k in (t.want.it||{})) packGive(sd,'it',k,t.want.it[k]);
  if(t.want.coins) packGive(sd,'coins','',t.want.coins);
  if(t.want.gb) packGive(sd,'gb','',t.want.gb);
  t.status='accepted'; t.fin=Date.now();
  tradesSaveList(tradesLoad());
  if(CURUSER===t.to) applyData(rd); else if(CURUSER===t.from) applyData(sd);
  accPersist(); buildMenu();
  return null;
}
function tradeClose(id, st){
  var t=tradeFind(id), list=tradesLoad(), i;
  if(!t) return 'Трейд не найден';
  if(t.status!=='pending') return 'Трейд уже обработан';
  if(st==='cancelled' && t.from!==CURUSER) return 'Отменить может только отправитель';
  if(st==='declined' && t.to!==CURUSER) return 'Отклонить может только получатель';
  t.status=st; t.fin=Date.now();
  tradesSaveList(list); buildMenu();
  return null;
}
function tradeCard(t, dir){
  var other=(dir==='in')?t.from:t.to;
  var stl={pending:'⏳ Ожидает',accepted:'✅ Принят',declined:'❌ Отклонён',cancelled:'✖️ Отменён',gone:'🕳 Закрыт'}[t.status]||t.status;
  var dt=new Date(t.ts), ds=('0'+dt.getDate()).slice(-2)+'.'+('0'+(dt.getMonth()+1)).slice(-2)+' '+('0'+dt.getHours()).slice(-2)+':'+('0'+dt.getMinutes()).slice(-2);
  var h='<div class="panel" style="padding:10px 12px;margin-bottom:10px;">'+
    '<div style="display:flex;align-items:center;gap:8px;margin-bottom:6px;">'+avatarHTML(other,24,avatarGet(other))+
    '<b>'+esc(other)+'</b><span style="color:#8f97c4;font-size:12px;">'+ds+'</span>'+
    '<span style="margin-left:auto;font-size:12px;">'+stl+'</span></div>'+
    '<div style="font-size:13px;margin:3px 0;"><span style="color:#7de37d;font-weight:bold;">Получите: </span>'+tradeSideChips(dir==='in'?t.give:t.want)+'</div>'+
    '<div style="font-size:13px;margin:3px 0;"><span style="color:#ff9a5a;font-weight:bold;">Отдадите: </span>'+tradeSideChips(dir==='in'?t.want:t.give)+'</div>';
  if(t.status==='pending'){
    if(dir==='in') h+='<div style="margin-top:8px;display:flex;gap:8px;">'+
      '<button class="btn gold" style="padding:6px 14px;font-size:14px;" data-tacc="'+t.id+'">✅ Принять</button>'+
      '<button class="btn" style="padding:6px 14px;font-size:14px;background:#a33;" data-tdec="'+t.id+'">❌ Отклонить</button></div>';
    else h+='<div style="margin-top:8px;"><button class="btn" style="padding:6px 14px;font-size:14px;background:#a33;" data-tcan="'+t.id+'">✖️ Отменить</button></div>';
  }
  return h+'</div>';
}
/* ---------- ТРЕЙДЫ: ФОРМА v2 ---------- */
var TRDRAFT=null, TRSRCH={g:'',w:''};
function trNewSide(){ return {tw:{},it:{},coins:0,gb:0}; }
function trDraftReset(){ TRDRAFT={give:trNewSide(),want:trNewSide()}; TRSRCH={g:'',w:''}; }
function trRar(r){ return ({common:0,rare:1,epic:2,legend:3,myth:4,godly:5})[r]||0; }
function trSelPack(){
  var s=document.getElementById('tradeTo');
  var u=s&&s.value?ACC.users[s.value]:null;
  return u?u.data:null;
}
function tradePicker(cols, who, key, pack){
  var rows=cols.slice().sort(function(a,b){
    var d=trRar(b.rarity)-trRar(a.rarity);
    return d!==0?d:a.name.localeCompare(b.name,'ru');
  });
  var h='<input class="tpsrch" data-tpsrch="'+who+'" placeholder="🔍 Поиск…" value="'+esc(TRSRCH[who]||'')+'">'+
    '<div class="tplist" id="tplist'+who+'">';
  if(!rows.length) h+='<div style="color:#8f97c4;font-size:13px;padding:6px;">пусто</div>';
  rows.forEach(function(r){
    var maxN=Math.max(0,Math.min(999999,packMaxOffer(pack,key,r.id)));
    var mc=RARITY[r.rarity]?RARITY[r.rarity].col:'#888';
    h+='<div class="tprow" data-tprow="'+esc(r.name.toLowerCase())+'" style="border-left-color:'+mc+';">'+
      '<span class="tpnm">'+r.icon+' '+esc(r.name)+'</span>'+
      '<button class="tpbtn" data-tpk="'+who+'|'+key+'|'+r.id+'|-" title="убрать">−</button>'+
      '<span class="tpqty" data-tq="'+who+'|'+key+'|'+r.id+'">0</span>'+
      '<button class="tpbtn" data-tpk="'+who+'|'+key+'|'+r.id+'|+" title="добавить"'+'>+</button>'+
      '<button class="tpbtn tpall" data-tpk="'+who+'|'+key+'|'+r.id+'|M" title="взять всё">MAX</button>'+
      '<span class="tpof">из '+maxN+'</span></div>';
  });
  return h+'</div>';
}
function trMoneyHTML(who, fld, label, maxV){
  maxV=Math.max(0,Math.floor(Number(maxV)||0));
  return '<div class="tpmoney"><span>'+label+' <i style="color:#8f97c4;">есть '+maxV.toLocaleString('ru-RU')+'</i></span>'+
    '<button class="tpbtn tpall" data-tm="'+who+'|'+fld+'">MAX</button>'+
    '<input type="number" class="tpin" min="0" step="1" value="0" data-tnum="'+who+fld+'" data-tmax="'+maxV+'"></div>';
}
function trSideHTML(who, tw, it, pack){
  return tradePicker(tw,who,'tw',pack)+tradePicker(it,who,'it',pack)+
    trMoneyHTML(who,'coins','💰 Монеты',packHave(pack,'coins'))+
    trMoneyHTML(who,'gb','🍪 Пряники',packHave(pack,'gb'));
}
function updateTradeSummary(wrap){
  var sum=document.getElementById('trSum'); if(!sum) return;
  var to=trCurSel();
  var g=tradeCleanSide(TRDRAFT.give), w=tradeCleanSide(TRDRAFT.want);
  var ok=to&&tradeSideCount(g)>0&&tradeSideCount(w)>0;
  sum.innerHTML='<div class="trsumbox">'+
    '<div><span style="color:#7de37d;font-weight:bold;">🫴 Даю:</span> '+tradeSideChips(g)+'</div>'+
    '<div><span style="color:#ffd76a;font-weight:bold;">🙏 Хочу'+(to?' (у '+esc(to)+')':'')+':</span> '+tradeSideChips(w)+'</div></div>';
  var btn=document.getElementById('tradeSend');
  if(btn) btn.disabled=!ok;
}
function trCurSel(){ var s=document.getElementById('tradeTo'); return s?s.value:null; }
function trRefresh(wrap){
  if(!wrap) wrap=document.getElementById('tradeWrap');
  if(!wrap) return;
  wrap.querySelectorAll('[data-tq]').forEach(function(sp){
    var p=sp.getAttribute('data-tq').split('|');
    var side=TRDRAFT[p[0]==='g'?'give':'want'];
    sp.textContent=side[p[1]][p[2]]||0;
  });
  var pack=trSelPack();
  wrap.querySelectorAll('[data-tpk]').forEach(function(b){
    var p=b.getAttribute('data-tpk').split('|');
    var side=TRDRAFT[p[0]==='g'?'give':'want'];
    var maxN=pack?Math.max(0,packMaxOffer(pack,p[1],p[2])):0;
    var cur=side[p[1]][p[2]]||0;
    var sign=p[3];
    if(sign==='+') b.disabled=cur>=maxN||maxN<1;
    else if(sign==='-') b.disabled=cur<1;
    else if(sign==='M') b.disabled=maxN<1;
  });
  updateTradeSummary(wrap);
}
function renderTradeForm(wrap, body){
  trDraftReset();
  var to=TDPRESET&&(ACC.users[TDPRESET])?TDPRESET:null;
  TDPRESET=null;
  var myTw=S.owned.map(function(id){ var t=T(id); return t?{id:id,name:t.name,rarity:t.rarity,icon:'🗼'}:null; }).filter(Boolean);
  var myIt=Object.keys(S.inv||{}).filter(function(k){ return S.inv[k]>0&&INV_ITEMS[k]; }).map(function(k){ return {id:k,name:INV_ITEMS[k].n,rarity:'common',icon:INV_ITEMS[k].icon}; });
  var rd=to?ACC.users[to].data:null;
  var oTw=rd?rd.owned.map(function(id){ var t=T(id); return t?{id:id,name:t.name,rarity:t.rarity,icon:'🗼'}:null; }).filter(Boolean):[];
  var oIt=rd?Object.keys(rd.inv||{}).filter(function(k){ return rd.inv[k]>0&&INV_ITEMS[k]; }).map(function(k){ return {id:k,name:INV_ITEMS[k].n,rarity:'common',icon:INV_ITEMS[k].icon}; }):[];
  var html='<div class="panel"><h2 style="border-bottom:none;margin:0 0 8px;">➕ Новый трейд</h2>'+
    '<div style="display:flex;align-items:center;gap:8px;margin-bottom:10px;flex-wrap:wrap;">Кому: '+
    '<select id="tradeTo" style="background:#10162c;color:#fff;border:2px solid #000;padding:6px 8px;font-family:inherit;font-size:14px;max-width:220px;">'+
    '<option value="">— выберите игрока —</option>'+
    Object.keys(ACC.users).filter(function(u){ return u!==CURUSER; }).map(function(u){ return '<option value="'+esc(u)+'"'+(u===to?' selected':'')+'>'+esc(u)+'</option>'; }).join('')+
    '</select><span id="tradeErr" style="color:#ff7a7a;font-size:13px;"></span></div>'+
    '<div style="display:flex;gap:14px;flex-wrap:wrap;align-items:flex-start;">'+
    '<div style="flex:1;min-width:280px;"><div class="tphead" style="color:#7de37d;">🫴 Даю<button class="tpclr" data-trclr="g" type="button">сбросить</button></div>'+
      '<div id="tpbodyG">'+trSideHTML('g',myTw,myIt,S)+'</div></div>'+
    '<div style="flex:1;min-width:280px;"><div class="tphead" style="color:#ffd76a;"><span id="tpwho">🙏 Хочу'+(to?' (у '+esc(to)+')':'')+'</span><button class="tpclr" data-trclr="w" type="button">сбросить</button></div>'+
      '<div id="tpbodyW">'+(rd?trSideHTML('w',oTw,oIt,rd):'<div style="color:#8f97c4;font-size:13px;">выберите игрока выше — появится его коллекция</div>')+'</div></div>'+
    '</div>'+
    '<div id="trSum" style="margin-top:10px;"></div>'+
    '<div style="margin-top:8px;"><button class="btn gold" id="tradeSend" style="padding:8px 20px;">📤 Отправить предложение</button> '+
    '<span style="color:#8f97c4;font-size:12px;">последняя копия башни не отдаётся и не запрашивается</span></div></div>';
  var fp=document.createElement('div'); fp.innerHTML=html; wrap.appendChild(fp.firstChild);
  wrap.addEventListener('click', function(e){
    var el=e.target;
    while(el&&el!==wrap&&!(el.hasAttribute&&(el.hasAttribute('data-tpk')||el.hasAttribute('data-tm')||el.hasAttribute('data-trclr')))) el=el.parentNode;
    if(!el||el===wrap) return;
    var pack;
    if(el.hasAttribute('data-tpk')){
      var p=el.getAttribute('data-tpk').split('|');
      var side=TRDRAFT[p[0]==='g'?'give':'want'];
      pack=(p[0]==='g')?S:trSelPack();
      if(!pack) return;
      var maxN=Math.max(0,packMaxOffer(pack,p[1],p[2]));
      var cur=side[p[1]][p[2]]||0;
      var v=(p[3]==='+')?cur+1:(p[3]==='M'?maxN:cur-1);
      v=Math.max(0,Math.min(maxN,v));
      if(v) side[p[1]][p[2]]=v; else delete side[p[1]][p[2]];
      trRefresh(wrap);
      return;
    }
    if(el.hasAttribute('data-tm')){
      var pm=el.getAttribute('data-tm').split('|');
      var inp=wrap.querySelector('[data-tnum="'+pm[0]+pm[1]+'"]');
      if(inp){ var mx=Number(inp.getAttribute('data-tmax'))||0; inp.value=mx; TRDRAFT[pm[0]==='g'?'give':'want'][pm[1]]=mx; trRefresh(wrap); }
      return;
    }
    if(el.hasAttribute('data-trclr')){
      var cw=el.getAttribute('data-trclr');
      TRDRAFT[cw==='g'?'give':'want']=trNewSide();
      wrap.querySelectorAll('[data-tnum]').forEach(function(inp){
        if(inp.getAttribute('data-tnum').charAt(0)===cw) inp.value=0;
      });
      trRefresh(wrap);
      return;
    }
  });
  wrap.addEventListener('input', function(e){
    var t=e.target;
    if(t.hasAttribute&&t.hasAttribute('data-tnum')){
      var a=t.getAttribute('data-tnum'), who=a.charAt(0), fld=a.slice(1);
      var maxV=Number(t.getAttribute('data-tmax'))||0;
      var v=Math.max(0,Math.min(maxV,Math.floor(Number(t.value)||0)));
      if(String(v)!==String(t.value).trim()) t.value=v;
      TRDRAFT[who==='g'?'give':'want'][fld]=v;
      updateTradeSummary(wrap);
    }
    if(t.hasAttribute&&t.hasAttribute('data-tpsrch')){
      var w2=t.getAttribute('data-tpsrch');
      TRSRCH[w2]=t.value;
      var list=document.getElementById('tplist'+w2);
      if(list){
        var q=t.value.toLowerCase();
        list.querySelectorAll('[data-tprow]').forEach(function(r){
          r.style.display=r.getAttribute('data-tprow').indexOf(q)>=0?'':'none';
        });
      }
    }
  });
  var sel=document.getElementById('tradeTo');
  sel.onchange=function(){
    TRDRAFT.want=trNewSide();
    var u=sel.value?ACC.users[sel.value]:null;
    var bw=document.getElementById('tpbodyW');
    var hw=document.getElementById('tpwho');
    if(hw) hw.textContent='🙏 Хочу'+(sel.value?' (у '+sel.value+')':'');
    if(u&&u.data){
      var nTw=u.data.owned.map(function(id){ var t=T(id); return t?{id:id,name:t.name,rarity:t.rarity,icon:'🗼'}:null; }).filter(Boolean);
      var nIt=Object.keys(u.data.inv||{}).filter(function(k){ return u.data.inv[k]>0&&INV_ITEMS[k]; }).map(function(k){ return {id:k,name:INV_ITEMS[k].n,rarity:'common',icon:INV_ITEMS[k].icon}; });
      bw.innerHTML=trSideHTML('w',nTw,nIt,u.data);
    } else bw.innerHTML='<div style="color:#8f97c4;font-size:13px;">выберите игрока выше — появится его коллекция</div>';
    var ws=document.getElementById('tpbodyW');
    if(ws&&TRSRCH.w){
      ws.querySelectorAll('[data-tpsrch]').forEach(function(sin){
        sin.value=TRSRCH.w;
        var lst=sin.parentNode.querySelector('.tplist');
        if(lst){ var q=TRSRCH.w.toLowerCase();
          lst.querySelectorAll('[data-tprow]').forEach(function(r){ r.style.display=r.getAttribute('data-tprow').indexOf(q)>=0?'':'none'; });
        }
      });
    }
    trRefresh(wrap);
  };
  var send=document.getElementById('tradeSend');
  send.onclick=function(){
    var tsel=trCurSel();
    var err=tradeCreate(TRDRAFT.give,TRDRAFT.want,tsel);
    var eEl=document.getElementById('tradeErr');
    if(err){ if(eEl) eEl.textContent=err; beep(220,.12,'square',.05); }
    else { showBanner('Трейд отправлен игроку '+tsel+' 🔄'); beep(760,.1,'square',.05); openInfo('trades'); }
  };
  trRefresh(wrap);
}
function tradePreset(nick){ TDPRESET=nick; openInfo('trades'); }
function renderTrades(body){
  trDraftReset();
  var wrap=document.createElement('div'); wrap.id='tradeWrap'; body.appendChild(wrap);
  var html='<h2 style="margin-top:0;">🔄 Трейды</h2>'+
    '<div class="panel" style="padding:12px;">Обмен башнями, предметами и валютой между игроками этого браузера. Соберите предложение слева (что даёте) и справа (что хотите взамен) — сводка внизу покажет сделку целиком. Второй игрок увидит её во «Входящих», когда войдёт в игру.</div>';
  if(!CURUSER||!ACC.users[CURUSER]){ wrap.innerHTML=html+'<div class="panel">Войдите в аккаунт, чтобы торговать.</div>'; return; }
  var all=tradesLoad(), inc=tradesIncoming();
  var mine=all.filter(function(t){ return t.from===CURUSER&&t.status==='pending'; });
  var hist=all.filter(function(t){ return (t.from===CURUSER||t.to===CURUSER)&&t.status!=='pending'; }).slice(-12).reverse();
  html+='<div class="panel"><h2 style="border-bottom:none;margin:0 0 8px;">📥 Входящие ('+inc.length+')</h2>';
  if(!inc.length) html+='<div style="color:#8f97c4;">Новых предложений нет</div>';
  inc.forEach(function(t){ html+=tradeCard(t,'in'); });
  html+='</div><div class="panel"><h2 style="border-bottom:none;margin:0 0 8px;">📤 Исходящие ('+mine.length+')</h2>';
  if(!mine.length) html+='<div style="color:#8f97c4;">Вы ещё ничего не предложили</div>';
  mine.forEach(function(t){ html+=tradeCard(t,'out'); });
  html+='</div>';
  wrap.innerHTML=html;
  renderTradeForm(wrap, body);
  if(hist.length){
    var hh='<div class="panel"><h2 style="border-bottom:none;margin:0 0 8px;">🗂 История</h2>';
    hist.forEach(function(t){ hh+=tradeCard(t, t.to===CURUSER?'in':'out'); });
    hh+='<div style="margin-top:8px;"><button class="tpclr" id="trHistClear" type="button">🗑 очистить историю</button></div>';
    var hd=document.createElement('div'); hd.innerHTML=hh+'</div>';
    wrap.appendChild(hd.firstChild);
    var hc=document.getElementById('trHistClear');
    if(hc) hc.onclick=function(){ tradesSaveList(tradesLoad().filter(function(t){ return t.from!==CURUSER&&t.to!==CURUSER; })); beep(300,.08,'square',.05); openInfo('trades'); };
  }
  wrap.querySelectorAll('[data-tacc]').forEach(function(b){ b.onclick=function(){ var e=tradeAccept(b.getAttribute('data-tacc'));
    if(e) showBanner(e); else { showBanner('Трейд принят! ✅'); beep(880,.12,'square',.05); } openInfo('trades'); }; });
  wrap.querySelectorAll('[data-tdec]').forEach(function(b){ b.onclick=function(){ tradeClose(b.getAttribute('data-tdec'),'declined'); openInfo('trades'); }; });
  wrap.querySelectorAll('[data-tcan]').forEach(function(b){ b.onclick=function(){ tradeClose(b.getAttribute('data-tcan'),'cancelled'); openInfo('trades'); }; });
}
/* ----- ОБНОВЛЕНИЯ ----- */
var CHANGELOG=[
{v:'9.26', date:'27.12.2025', title:'Гипер-кейс и гипер-башни', text:'Появился Гипер-кейс за 650 монет и пять гипер-башен: Гипер нуб (обычный, лазерный пистолет), Гипер полицейский (редкий, пистолет), Гипер инженер (эпик, ставит рядом турель с 5 уровнями улучшений), Гипер лазер нуб (легендарка, непрерывный красный лазер) и Гипер меха нуб (мифик: сильный урон и ракета по площади раз в минуту).'},
{v:'9.25.1', date:'27.12.2025', title:'Скин ГОЛД МАНГО', text:'Промокод ДЕНЬГИ выдаёт золотой скин для Манго: тело из блестящего золота, голова как была, вместо МАНГО! — крик ДЕНЬГИ! со звоном монет.'},
{v:'9.25', date:'27.12.2025', title:'Авторские права', text:'В меню и вкладках появился раздел Авторские права: права автора, фанатский контент, публикация и контакты правообладателя. Внизу главного меню и на экране входа — строка копирайта со ссылкой на раздел.'},
{v:'9.24', date:'27.12.2025', title:'Чистое меню', text:'Кнопка Смена игрока убрана из меню — выход и вход в профиль теперь во вкладке Аккаунт.'},
  {v:'9.23', date:'27.12.2025', title:'Трейды 2.0', text:'Форма трейда переделана: выбор предметов больше не сбрасывается при каждом клике, списки ищутся по названию и отсортированы по редкости, кнопка MAX берёт всё доступное, внизу живая сводка предложения, историю можно очистить'},{v:'9.22', date:'27.12.2025', title:'Трейды', text:'Система обмена между игроками: вкладка и кнопка меню с счётчиком входящих. Предлагайте башни, коллекционные предметы, монеты и пряники, запрашивайте что-то взамен; вторая сторона принимает, отклоняет — отправитель может отменить. Последняя копия башни не отдаётся'},{v:'9.19', date:'27.12.2025', title:'Достижения', text:'Новая вкладка Достижения в меню: 26 наград за режимы (включая Хардкор), карты, волны, крафт и секреты. Прогресс-бары, награды монетами и пряниками, бейдж новых достижений на кнопке меню'},{v:'9.21', date:'27.12.2025', title:'Тир-лист: МЕТАТТОН НЕО в S', text:'МЕТАТТОН НЕО закреплён в S-тире тир-листа получения — формула больше не занижает его из-за промокодового МЕТАТТОНа'},{v:'9.20', date:'27.12.2025', title:'Энергия в крафте', text:'Рецепт МЕТАТТОНА НЕО теперь требует 3⚡ Энергии — самого редкого трофея с поля боя. Крафт: 2 МЕТТАТОНа + Альфис + 5 металла + 5 шестерёнок + 1 безумная металлическая плоть + 3 энергии'},
  {v:'9.18', date:'27.12.2025', title:'Аватары и профиль', text:'Выбор аватара: 14 значков, часть открывается за прогресс (1000 убийств, волна 50+, 10 побед, все квесты). Аватар виден в меню, профиле и рейтинге и переносится код-сейвом. В профиле и аккаунте — статус и дата регистрации'},
{v:'9.17', date:'27.12.2025', title:'Профили и рейтинг', text:'Вкладка Игроки: визитка со статистикой (очки, лучшая волна, победы, убийства, башни, квесты, сундуки, боссы) и общий рейтинг всех профилей браузера с медалями'},
{v:'9.16', date:'26.12.2025', title:'Управление аккаунтом', text:'Новая вкладка Аккаунт в меню: смена пароля, удаление аккаунта с двойным подтверждением и код-сейв — перенос прогресса на другое устройство через копируемый код'},
{v:'9.15', date:'26.12.2025', title:'Регистрация', text:'Экран входа и регистрации: у каждого игрока свой прогресс — монеты, коллекция, рекорды, квесты и инвентарь. Гостевой режим, автовход последнего игрока и кнопка смены игрока в меню.'},
  {v:'9.14', date:'26.12.2025', title:'Чистое меню', text:'Панель Твои башни убрана с главного экрана — все башни теперь в отдельном меню. Кнопки скинов и продажи дубликатов переехали в карточки меню Башни'},
  {v:'9.13', date:'26.12.2025', title:'Меню башен', text:'Новая вкладка Башни в меню: все 35 башен с фильтром по редкости и сортировкой по редкости, ДПС и стоимости. В карточке цена, урон в секунду, лимит на поле и отметка коллекции'},
  {v:'9.12', date:'26.12.2025', title:'Лимиты башен', text:'У каждой башни свой лимит на поле: обычные 4, редкие и эпики 3, легендарки и мифики 2, годли 1. Счётчик X/Y в магазине боя, красный контур и надпись ЛИМИТ при попытке превысить'},
  {v:'9.11', date:'26.12.2025', title:'Живые характеристики', text:'Панель башни обновляется в бою каждый кадр: урон и перезарядка показывают числа с аурой духа (55\u219261\u2744), включая способности'},
  {v:'9.10', date:'26.12.2025', title:'Индикаторы ауры духа', text:'Усиленные духом башни видно в бою: ледяной ореол и плашка ❄+10%⚡ над башней, строка АУРА ДЕЙСТВУЕТ в панели башни'},
  {v:'9.9', date:'26.12.2025', title:'Аура Новогоднего духа', text:'Пассивка АУРА ДУХА: +10% урона и −10% кд всем башням в радиусе духа. Ледяное кольцо ауры на поле'},
  {v:'9.8', date:'26.12.2025', title:'Промокод ДУХ', text:'Новый код ДУХ: НОВОГОДНИЙ ДУХ бесплатно в коллекцию, без крафта и материалов'},
  {v:'9.7', date:'26.12.2025', title:'НОВОГОДНИЙ ДУХ', text:'Новый годли-крафт: Санта + Эльф + Щелкунчик + Крампус + Снеговик + 2 Энергии. Парящий дух с ВЬЮГОЙ и заморозкой'},
  {v:'9.6', date:'26.12.2025', title:'Пакет улучшений 10x', text:'CRT-эффект, приоритет цели, скорость x5, пульсация постройки'},
  {v:'9.5', title:'Баланс МЕТАТТОНА НЕО', text:'МЕТАТТОН НЕО перебалансирован: он был в десятки раз сильнее мификов. Теперь это вершина игры, но в разумных пределах — урон 30/44/46, залпы ×3/×3/×4, ДИСКО-ЗАЛП 60/90/130, каблук-ракета 250/350/500'},
  {v:'9.4', title:'Каблук-ракета', text:'Каблук МЕТАТТОНА НЕО теперь летит как ракета: по прямой, вдвое быстрее, с огненным выхлопом и розовым следом. Перезарядка сокращена до 30 секунд'},
  {v:'9.3', title:'Каблук стал заметнее', text:'Розовый каблук МЕТАТТОНА НЕО теперь крупнее и светится: свечение по контуру, искры-звёздочки по орбите и розовый искристый след в полёте'},
  {v:'9.2', title:'Каблук НЕО', text:'МЕТАТТОН НЕО получил вторую способность: раз в минуту он запускает розовый каблук в ближайшего врага — урон по площади и крик «ОУ ЕС!»'},
  {v:'9.1', date:'26.12.2025', title:'Новый облик МЕТАТТОНА НЕО', text:'МЕТАТТОН НЕО перерисован по канону: тёмный корпус, розовые крылья, пушка на левой руке, сердце на груди, серые бедра и розовые сапоги на каблуках'},
  {v:'9.0', date:'26.12.2025', title:'Починка вкладок', text:'Исправлено слияние вкладок в информационном окне: «Обновления», «Башни и враги» и «Крафт» снова открываются по отдельности. «Лист обновлений» больше не падает и показывает записи всех версий, стили мастерской восстановлены'},
  {v:'8.8', date:'26.12.2025', title:'МЕТТАТОН ослаблен до уровня Омеги', text:'МЕТТАТОН выровнен по силе с Охотником «Омега»: урон 155/230/300 → 26/35/36, залп ×2/×2/×3, ДИСКО-ЗАЛП 135/205/290 → 30/30/50. Заодно починен ДИСКО-ЗАЛП МЕТАТТОНА НЕО — раньше он не срабатывал в бою, и уточнён шанс обычных башен в кейсе «Андертеил» (84%)'},
  {v:'8.9', date:'26.12.2025', title:'Промокод на 700 000 монет', text:'Новый промокод 123456789987654321 — даёт 700 000 монет. Активировать в меню промокодов, один раз на сейв.'},
  {v:'8.7', date:'26.12.2025', title:'МЕТТАТОН в кейсе «Андертеил»', text:'МЕТТАТОН теперь падает из кейса «Андертеил» с шансом 0,5% (Асриэль — прежние 0,2%). Выбор внутри редкости стал взвешенным.'},
  {v:'8.6', date:'26.12.2025', title:'Крафт: МЕТАТТОН НЕО', text:'В меню появилась кнопка ⚒ Крафт. Первый рецепт: МЕТАТТОН НЕО (годли) = 2 МЕТТАТОНа + Альфис + 5 металла + 5 шестерёнок + 1 безумная металлическая плоть'},
  {v:'8.5', date:'26.12.2025', title:'Починка солдата', text:'Исправлен сбой кадра у скина Пехотинец 1916: у винтовки не был задан цвет ствола, из-за чего бой падал при надетом скине. Выскакивающая надпись (сбой кадра) в бою убрана — ошибки теперь только в консоли.'},
  {v:'8.4', date:'26.12.2025', title:'Андайн', text:'Башня Унди переименована в Андайн — имя обновлено в карточке башни, энциклопедии, скинах и кейсе героев.'},
  {v:'8.3', date:'26.12.2025', title:'Индивидуальные рост и хитбоксы', text:'У каждой башни теперь свои размер и круговой хитбокс: маленькие вроде Слизня и Манго компактные, Санта, Военная база и Омега крупнее. При улучшении башни больше не растут. Клик, наведение и обводки учитывают персональный хитбокс.'},
  {v:'8.2', date:'26.12.2025', title:'Круглые хитбоксы', text:'Обводка выделенной башни и призрака при установке теперь круглая вместо квадратной. Сама механика установки и выбора башен всегда считалась по кругу — теперь и визуал совпадает с ней.'},
  {v:'v8.1 — Редкости стали реже', d:['🎁 Шансы редких башен во всех кейсах снова урезаны примерно вдвое: редкие ×0,5–0,7, эпики ×0,5–0,6, легендарки ×0,3–0,4, мифики ×0,4','➕ Высвободившийся шанс уходит обычным башням (в военном кейсе — редким), шансы на карточках кейсов и в таблице дропа обновлены','🎯 Кейс скинов не тронут: там все находки эпик-редкости']},
  {v:'v8.0 — Безумная металлическая плоть', d:['🥩 Новый коллекционный предмет за победы: Безумная металлическая плоть, стакается в инвентаре', '📊 Плоть: легко 10% · нормально 10% · сложно 15% · кошмар и хардкор 20% · спринт и босс-шторм 25%', '🎒 Всего в коллекции теперь девять предметов: палка, металл, шестерёнка, дерево, энергия, пластик, ржавый металл, ткань и плоть']},
  {v:'v7.9 — Ржавый металл и Ткань', d:['🔗 Два новых коллекционных предмета за победы: Ржавый металл и Ткань, оба стакаются в инвентаре', '📊 Ржавый металл: легко 20% · нормально 15% · сложно 35% · кошмар и хардкор 40% · спринт и босс-шторм 45%', '📊 Ткань: легко 10% · нормально 20% · сложно 45% · кошмар и хардкор 50% · спринт и босс-шторм 55%', '🎒 Всего в коллекции уже восемь предметов: палка, металл, шестерёнка, дерево, энергия, пластик, ржавый металл и ткань']},
  {v:'v7.8 — Пластик в коллекцию', d:['🧴 Шестой коллекционный предмет — Пластик: выпадает за победы и стакается в инвентаре', '📊 Шансы Пластика по режимам: легко 10% · нормально 20% · сложно 45% · кошмар и хардкор 50% · спринт и босс-шторм 55%', '🎁 Все шесть предметов выпадают независимо — на одной победе может повезти по всем сразу']},
  {v:'v7.7 — Энергия в коллекцию', d:['⚡ Пятый коллекционный предмет — Энергия: самый редкий трофей, выпадает за победы и стакается в инвентаре', '📊 Шансы Энергии по режимам: легко 1% · нормально 5% · сложно 10% · кошмар и хардкор 15% · спринт и босс-шторм 25%', '🎁 Все пять предметов выпадают независимо — на одной победе может повезти по всем сразу']},
  {v:'v7.6 — Дерево в коллекцию', d:['🪵 Четвёртый коллекционный предмет — Дерево: выпадает за победы и стакается в инвентаре, как остальные трофеи', '📊 Шансы Дерева по режимам: легко 10% · нормально 10% · сложно 35% · кошмар и хардкор 40% · спринт и босс-шторм 55%', '🎁 Все четыре предмета выпадают независимо — на одной победе может повезти по всем сразу']},
  {v:'v7.5 — Шестерёнка в коллекцию', d:['⚙️ Третий коллекционный предмет — Шестерёнка: самая редкая из трёх, выпадает за победы и стакается в инвентаре', '📊 Шансы Шестерёнки по режимам: легко 5% · нормально 10% · сложно 25% · кошмар и хардкор 30% · спринт и босс-шторм 45%', '🎁 Все три предмета выпадают независимо — на одной победе может повезти по всем сразу']},
  {v:'v7.4 — Металл в коллекцию', d:['🔩 Второй коллекционный предмет — Металл: за победу с шансом падает в инвентарь и стакается, как Палка', '📊 Шансы Металла по режимам: легко 10% · нормально 20% · сложно 45% · кошмар и хардкор 50% · спринт и босс-шторм 55%', '🎁 За одну победу могут выпасть сразу оба предмета — шансы считаются отдельно для каждого']},
  {v:'v7.3 — Коллекционная палка', d:['🦯 За победу в режиме с шансом выпадает коллекционный предмет — Палка — и стакается в инвентаре: ×2, ×3 и далее', '📊 Шансы по режимам: легко 30% · нормально 50% · сложно 65% · кошмар и хардкор 80% · спринт и босс-шторм 90%', '🎒 Инвентарь ожил: предметы показываются карточками со счётчиком и описанием, количество сохраняется между сессиями']},
  {v:'v7.2 — Инвентарь', d:['🎒 В меню появилась отдельная кнопка «Инвентарь» — её собственное окно, отдельное от настроек и квестов', '📦 Пока в инвентаре пусто — заготовка под будущие механики (предметы, добыча с врагов и т. п.)']},
  {v:'v7.1 — Краски в меню', d:['🎨 Логотип и заголовки панелей получили радужный градиент с плавным переливом, у каждой панели меню — своя цветная полоса', '🎯 Кнопки меню покрашены каждая в свой цвет: квесты — оранжевые, кейсы — зелёные, рейтинг — золотые, тир-лист — фиолетовые, энциклопедия — бирюзовые', '⚔ Боевой HUD стал цветным: монеты — золотая плашка, жизни — красная, волна — синяя, у полосы волны бегут полоски', '💥 Авиаудар — оранжевая кнопка, ремонт — розово-красная, карточки магазина светятся цветом редкости при наведении, Улучшить пульсирует золотом']},
  {v:'v7.1 — Новогодняя музыка', d:['🎵 В главном меню теперь играет новогодняя чиптюн-мелодия «Jingle Bells»: ретро-мелодия, бас и колокольчики в 8-битном стиле', '🎹 Кнопка «Музыка» в меню — включить или выключить, музыка запускается по первому клику', '⚔ В бою осталась прежняя боевая тема, при паузе и завершении боя она затихает'], },
   {v:'v7.0 — Мультиоткрытие кейсов', d:['📦 Теперь кейсы можно открывать пачками: ×5, ×10 и ×100 одним кликом — цена умножается, дубликаты стакаются как обычно', '📋 После пачки показывается итоговая сводка: каждая выпавшая башня со счётчиком ×N, меткой «НОВОЕ!» и цветом редкости, список отсортирован от редчайшего', '✨ Праздничный эффект и вспышка срабатывают по самой редкой находке в пачке, а статистика кейсов и квесты считают все открытия сразу']},
  {v:'v6.9 — Костюмы по роду войск', d:['🎖 Цвет наряда прокачки больше не зависит от редкости: у пулемётчика — оливковая форма и стальные наплечники, у магов и волшебников — свои одеяния', '✨ Палитра подобрана каждой башне по её роли: военные — хаки и олива, лаборатория — белые халаты с цветом реагента, полиция — тёмно-синий, пираты и мясник — свои цвета', '🎨 Силуэты уникальны как раньше: фасоны плащей, наплечников и головных уборов остались своими у каждой башни']},
  {v:'v6.8 — Искры вместо орбит', d:['✨ Летающие сферы и фигуры возле особых башен убраны — вместо них поднимаются светящиеся искры-светлячки в цвете редкости', '✨ Стиль искр у каждой башни свой: скорость подъёма, разлёт, высота полёта и форма искры (четырёхлучевая звёздочка, плюс-искра или мягкий огонёк)', '🎨 Искры мерцают индивидуально и плавно тают к верхней точке — геометрические фигуры возле башен больше не повторяются']},
  {v:'v6.7 — Непрозрачность починена', d:['🛠 Исправлен баг прозрачности: цвет ауры собирался из rgb-строки с хекс-суффиксом — цвет был битым и обрывал отрисовку башни, теперь прозрачность задаётся честным rgba', '✅ Все башни, ауры, наплечники и плащи снова рисуются полностью — ничего не исчезает и не мерцает']},
  {v:'v6.6 — Свой облик прокачки у каждой башни', d:['✨ У каждой башни свой неповторимый набор на прокачку: фасон наплечников (6), фасон плаща (10), головной убор (12), стиль ауры под ногами (6) — совпадений ноль', '✨ У особых башен (Слизень, Манго, ПОЛОМАННЫЙ, забаганный нуб и UT-персонажи) — свой стиль искр: скорость подъёма, разлёт, высота и форма искры (звёздочка, плюс, огонёк)', '🎨 Цвет акцентов и темп пульса ауры подобраны отдельно для каждой башни'],},
  {v:'v6.5 — Вид растёт с уровнем', d:['✨ Каждая башня меняет внешность при прокачке в бою: на 2-м уровне — наплечники и знак ранга в цвете редкости, на 3-м — плащ, шипы и головной убор (свой у каждого персонажа)', '🌀 Особые спрайты (слизень, манго и другие) получают ауру и поднимающиеся искры-светлячки по уровню', '⭐ Уровень башни теперь виден с одного взгляда: звёзды под ногами дополнил нарядом']},
  {v:'v6.4 — Свой выстрел у каждой башни', d:['🎆 У всех башен уникальные снаряды: добавлено 34 новые формы — монеты, звёзды, пилы, копья, капли, колбы, подарки и другие', '🎨 Ни у одной пары башен больше не совпадают форма, цвет и размер выстрела', '🧟 Башни-новички и зомби-кейс получили собственные снаряды вместо серой заглушки']},
  {v:'v6.3 — Стаки без компенсации', d:['📦 Дубликаты из кейсов больше не дают монет — копии стакаются: на карточке башни счётчик ×N','💰 Продажа копий: кнопка на карточке башни продаёт лишний экземпляр за 60% её стоимости','🧪 Лабораторная Капсула перепрофилирована: метает колбы с реагентом (30 урона раз в 1,3 сек, радиус 165) — Громилы в игре больше нет','🔕 Нулевой Пациент: убраны мигалки зомби (кольцо, вспышки на врагах, надпись) — взрыв и спавн работают тихо']},
  {v:'v6.1 — Лужи вдвое слабее', d:['🧪 Биохимик-распылитель: лужа слизи ослаблена ещё вдвое — замедление 9% вместо 18%, урон 2 ХП/с вместо 4 (на улучшениях 10/11% и 3/4 ХП/с)','⏱️ Длительность лужи и прямое попадание не тронуты: лужа живёт 4 сек, выстрел раз в 3 сек, прямое попадание 4/6/8 урона']},
  {v:'v6.0 — Биохимик вдвое слабее', d:['🧪 Биохимик-распылитель: все характеристики урезаны вдвое — выстрел раз в 3 сек, прямое попадание 4 урона, лужа замедляет на 18% и снимает 4 ХП/с (на улучшениях 2,8/2,6 сек, 6/8 урона, 20/23%)','🔧 Исправлено: цифры нерфа v5.9 в прошлой версии не применились к характеристикам — теперь Биохимик ослаблен честно от реальных значений, а Капсула получила обещанный нерф: Громила 180 ХП, 25 урона, выходит раз в 13 сек']},
  {v:'v5.9 — Нерф зомби-башен', d:['🧪 Биохимик: выстрел реже (1,8 с вместо 1,5 с), замедление лужи 28% вместо 35%, урон лужи 5/с вместо 8/с','💪 Капсула: Громила выходит раз в 13 сек вместо 10, ослаблен до 180 ХП и 25 урона (было 250/35)','⚡ Громила чуть медленнее: скорость 30 и жизнь 25 с вместо 34 и 30 с']},
  {v:'v5.8 — Зомби-кейс', d:['🧟 Новый зомби-кейс: Выживший с битой, Биохимик-распылитель, Лабораторная Капсула, Нулевой Пациент и Охотник «Омега»','🔨 Выживший: каждый 4-й удар отталкивает врага назад на 25 пикселей','🧪 Биохимик: лужа слизи на 4 сек — замедление 35% и урон каждые 0,5 сек','💪 Капсула: выпускает Громилу (250 ХП), который идёт по дороге навстречу врагам','☣️ Нулевой Пациент: при смерти заражённого — взрыв на 80 урона и зомби-союзник (100 ХП)','🔥 Омега: миниган 0,15 сек и напалм раз в 15 сек — 300 урона и горение 50/сек на 3 сек','⚔️ Враги теперь атакуют Громилу и зомби-союзников']},
  {v:'v5.7 — Полное меню и порядок в журнале', d:['🔧 Исправлен сбой, из-за которого меню обрывалось после карт: режимы, строка рекорда и коллекция башен снова на месте.','📚 Журнал обновлений пересобран в правильном порядке от v2.0 до v5.7.','🎁 Подтверждён нерф шансов кейсов: редкие ×0,5, эпики ×0,4, легендарки ×0,3, мифики ×0,25.']},
  {v:'v5.6 — Значок квестов и цветные вкладки', d:['🎯 На кнопке «Квесты» теперь пульсирует значок с числом новых выполненных заданий — гаснет, как только квесты открыли.','🎨 Вкладки внутри окон (настройки, рейтинг, тир-лист и остальные) окрашены в цвет своей кнопки меню: активная подсвечивается своим оттенком.','✨ Кнопки «Квесты» и «Кейсы» получили свои цвета: красный для заданий, бирюзовый для кейсов.']},
  {v:'v5.5 — Квесты и кейсы по кнопкам', d:['🧹 Панели «Квесты» и «Кейсы» убраны из главного меню — оно стало заметно короче.','🎯 Новая кнопка «🎯 Квесты» открывает все 47 заданий во вкладке общего окна, прогресс и автонаграды работают как раньше.','🎁 Кнопка «🎁 Кейсы» открывает отдельный экран кейсов: все 6 кейсов с шансами и ценами.','🔧 Код меню больше не воскрешает убранные панели после обновлений.']},
  {v:'v5.4 — Нарядные кнопки', d:['🎨 Кнопки меню сверху получили свой цвет и стиль под название: настройки — сталь, рейтинг — золото, тир-лист — фиолет, обновления — пергамент, башни и враги — зелень.','✨ У кнопок объёмный градиент, свечение при наведении и подпрыгивающая иконка.']},
  {v:'v5.3 — Кейсы на отдельной кнопке', d:['🎁 Сетка кейсов ушла из главного меню на кнопку «🎁 Кейсы» — открывается отдельный экран с шансами и ценами.']},
  {v:'v5.2 — Строгие кейсы', d:['🎁 Редкие и выше башни теперь падают из кейсов в 2 и более раза реже: редкие ×0,5, эпики ×0,4, легендарки ×0,3, мифики ×0,25.','➕ Освободившийся шанс уходит обычным башням (в военном кейсе — редким), шансы на карточках кейсов теперь совпадают с реальными.','🔧 Если сумма шансов не сходится в 100%, недобор больше не уходит легендарке — его получает самый частый тир.']},
  {v:'v5.1 — Дорогая валюта', d:['💰 Награда за игру в меню урезана: за убийство 2 монеты вместо 4, за победу за волну 18 вместо 30.','🍪 Пряники стали дефицитом: за волну 1–3 вместо 2–6, за победу 6–14 вместо 10–30, за поражение — вдвое меньше.','🎁 Возврат за дубликат из кейса снижен: 25% цены (минимум 10 монет) вместо 40% (минимум 25).','🎯 Награды квестов урезаны на 30%.']},
  {v:'v5.0 — Тяжёлая экономика', d:['💰 Монеты стало получать сложнее: награда за врагов -35%, бонус за волну -40%, сундуки -40%.','🏭 Экономические башни (Ферма, Инженер, Хакер, Почтальон и другие) приносят на 30% меньше монет.','🔥 Комбо-бонус за быстрые убийства снижен: 2 монеты за серию вместо 3.']},
  {v:'v4.8 — Новый год в меню', d:['🎄 Меню нарядилось к празднику: на фоне выросли ёлки с гирляндами, огоньками и подарками.','❄️ По меню падает снег, сверху натянута светящаяся гирлянда, внизу намело сугробы. Игра в бою не изменилась.','🧘 В спокойном режиме снегопад и мигание огоньков отключаются.']},
  {v:'v4.7 — Разные башни', d:['🎭 У каждой башни свой облик: Нуб — синяя футболка и бита, Нуб пулемётчик — кепка и минигун, Нуб Frozen — ледяная корона, Нуб кислотный — очки и распылитель.','🧷 Щелкунчик перекрашен в синий мундир, Гранатомётчик — в оливково-жёлтый, Минёр — в оранжевую робу с фонариком: башни больше не путаются.','🛡️ Скины башен теперь берутся из одного общего списка — облик держится в бою, магазине и коллекции и не слетает при обновлениях.']},
  {v:'v4.6 — Разные боссы', d:['👑 Боссы на волнах больше не близнецы: теперь шесть видов — Король нубов, Ледяной колосс, Мех-босс, Тёмный властелин, Токсичный гигант и Золотой идол.','🧊 У каждого свой цвет, шлем и лицо: ледяные шипы, антенна с маячком, рога, противогаз, большая корона с ореолом.','📈 Каждый следующий вид чуть крупнее предыдущего, в режиме «Босс-шторм» виды чередуются случайно.']},
  {v:'v4.5 — Нерф титанов', d:['⚖️ Урон МЕГДАТТОНА уменьшен вдвое: 80/115/150 за выстрел (~2045 ур/с на максималке).','🥭 Манго на 5-й фазе: 3 выстрела по 744 (~4460 ур/с), бросок манго на 500 остался.','🧱 Нубы стали как в Roblox: синяя футболка и зелёные штаны, быстрый нуб — в жёлтом.']},
  {v:'v4.4 — Тир-лист и объём', d:['📊 Тир-лист переписан: списки больше не зашиты, башни берутся из актуального набора, тройная защита от падения.','🎨 Объёмная графика: градиенты на блочных фигурах, мягкие тени, сапоги и пояс врагам, трава и камни на картах.','📜 В лист обновлений добавлены все пропущенные версии.']},
  {v:'v4.3 — Манго 2.0', d:['🥭 Манго переработан: 5 фаз (300 → 310 → 340 → 367 → залп по 1488), бросок манго с криком «МАНГО!» каждые 13 с.','💸 Цены: покупка 1488 💰, улучшения 67 / 230 / 240 / 1000. В магазине цена вместо «промо».','🤖 Спрайт — роблокс-персонаж с троллфейсом, без плиты под ногами.']},
  {v:'v4.2 — Манго в бою', d:['✅ Починен спавн Манго: промо-башня теперь появляется в магазине боя, если код активирован.','🎁 Из кейсов Манго по-прежнему не выпадает — только по промокоду.','🔊 Добавлен звук броска и взрыва манго.']},
  {v:'v4.1 — Свои выстрелы и новый звук', d:['🔇 Звук переписан: мягкая атака, фильтры и лимит голосов — выстрелы больше не режут слух.','🔫 У каждой башни свой снаряд и звук: лазеры, стрелы, кости, снежки, пламя, черепа, письма и мячи.','🚫 Тряска экрана убрана полностью — вместе с галочкой в настройках.']},
  {v:'v4.0 — Большой ребаланс', d:['⚖️ Ослаблены самые сильные обычные башни: Скаут, Боб-стрелок, Охранник, Пистолетчик, Школьник и Эльф.','🎯 Подрезаны редкие чемпионы: Снайпер, Рейнджер, Стражник, Прыгун, Альфис, Флеш-боец, Элитный нуб, Огнемётчик и Шедленский.','💰 Теперь дешёвые башни не перекрывают эпики и легенды — редкость снова значит больше.']},
  {v:'v3.9 — Чистый кейс и новый мифик', d:['🎄 Новогодние башни теперь выпадают только из новогоднего кейса — из остальных наборов они убраны.','❄️ Заморозка удалена из игры: остались авиаудар 💥 и ремонт ❤️.','⭐ МЕТТАТОН стал настоящим мификом: до 4600 урона в секунду и мощный ДИСКО-ЗАЛП.','🎅 Санта больше не замораживает: двойной подарок теперь чистый ×2.4 урона.']},
  {v:'v3.8 — Живые спрайты Андертеила', d:['🎭 Все 8 героев кейса «Андертеил» получили уникальные спрайты: призрак Напстаблука, цветок Флауи, Папирус с шарфом, Альфис в очках и халате, Андайн с копьём и нашивкой, МЕТТАТОН на колесе, Санс в толстовке и Асриэль с рожками.','✨ У каждого свои поза, детали и неон — враги больше не путают их с обычными башнями.']},
  {v:'v3.7 — МЕТТАТОН: мифик и ДИСКО-ЗАЛП', d:['⭐ МЕТТАТОН теперь мифик — 2% из кейса «Андертеил», урон 60→150, залп до ×3.','💥 Новая способность ДИСКО-ЗАЛП: раз в 6,5–9с бьёт по всем врагам в радиусе с неоновой волной.','🌈 Новая редкость «Мифик» с розовой рамкой в инвентаре.']},
  {v:'v3.6 — Кейс «Андертеил»', d:['💀 Новый кейс: 8 героев Подземелья — Напстаблук, Флауи, Папирус, Альфис, Андайн, МЕТТАТОН и легендарки Санс с Асриэлем.','🎁 Шанс легендарки 8%, цена 500 монет. Дубликаты возвращают монеты как у остальных кейсов.']},
  {v:'v3.5 — Квесты ×47', d:['\uD83C\uDFAF Квестов теперь 47: бой, боссы, сундуки и кейсы, победы, экономика, строительство, оборона и общий прогресс.','\uD83D\uDD04 Новые счётчики: постройка и улучшение башен, способности, пройденные волны, открытые кейсы, лучшая волна и максимальное комбо.','\uD83D\uDCD1 Задания разбиты по категориям, сверху — счётчик выполненных.']},
  {v:'v3.4 — Квесты', d:['\uD83C\uDFAF В меню появились квесты: убийства врагов и боссов, сундуки, победы и заработанные монеты.','\uD83D\uDCB0 Награда за выполненный квест начисляется автоматически, прогресс сохраняется.']},
  {v:'v3.3 — Особые механики башен', d:['💥 Минёр ставит мины на дороге: враг наступил — взрыв по площади. С уровнем мин больше и они мощнее.','🕸️ Ловчий раскидывает сети на пути: попавшийся враг вязнет почти полностью (slow до 86%).','🪓 Дровосек: вихрь топора раз в 8–12 сек — урон по кругу и отбрасывание врагов назад по маршруту.','🍳 Повар лупит сковородой: оглушает всех рядом и бьёт больно.','✨ Паладин: святое кольцо — вспышка урона по радиусу.','😈 Крампус наводит ужас: обычные враги в панике разворачиваются и бегут назад (босс невосприимчив).','⛄ Снеговик: снежки оставляют ледяные лужи на дороге — враги скользят.','🌰 Щелкунчик: его удар сносит щит Щитовика одним махом.','🎅 Санта: каждый 15-й залп — двойной подарок: ×2.4 урона и заморозка попадания.','🧝 Эльф: стреляет сразу в три цели.']},
  {v:'v3.2 — Каменщик и багфиксы', d:['🧱 Каменщик теперь строит баррикады на дороге: враги останавливаются и разгрызают стену, при обрушении она бьёт по площади. HP и перезарядка растут с уровнем.','🐛 Исправлено двойное списание вспышки урона у врагов (анимация попадания мигала слишком быстро).','📋 В панели башни теперь показываются характеристики баррикад Каменщика.']},
  {v:'v3.1 — Качество жизни', d:['🎵 Чиптюн-музыка во время боя: включается после первого клика, кнопка 🎵 в HUD и настройках.','👻 Призрак башни: под курсором видна полупрозрачная башня с радиусом — зелёная рамка можно, красная нельзя.','🔊 Живые звуки взрывов вместо писка: смерти врагов, боссы и авиаудар гремят по-настоящему.','📊 Прогресс-бар волны в панели боя.','⏸ Автопауза при переключении вкладки.','🌗 Виньетка по краям поля — глубина картинки.']},
  {v:'v3.1 — Восемь режимов', d:['👹 Кошмар: HP x2.2, всего 25 ❤ и 40 волн — для ветеранов.','💀 Хардкор: одна жизнь на 30 волн. Одна ошибка — и всё.','⚡ Спринт: враги бегут на 60% быстрее, зато монет больше.','👑 Босс-шторм: босс в каждой волне.']},
  {v:'v3.0 — Восемь новых нубов', d:['🟠 Рывок: каждые 3 сек бросается вперёд (×2.6 скорости), стан сбивает его на месте.','🔵 Щитовик: щит гасит урон и восстанавливается — яд и поджог вскрывают его напрямую.','🟢 Тролль: каждую секунду регенерирует 5% HP — добивай сплешем.','🟣 Дупликатор: при смерти распадается на двух Осколков.','👻 Фантом: раз в цикл неуязвим — бей в окна между фазами.','💜 Телепорт: каждые 6,5 сек прыгает вперёд по маршруту.','🚩 Командир: каждые 2 сек ускоряет соседей на 45%.','❄️ Заморозка починена: теперь держит и врагов, заспавнившихся во время действия.']},
  {v:'v2.9 — Карты в деталях', d:['🖼 Настоящие мини-превью на карточках карт: дорожка, декор и база.','⭐ Сложность карт 1–5 звёзд: крепче враги, богаче награды.','🍪 На сложных картах больше пряников за волну и победу.']},
  {v:'v2.8 — Горячие клавиши', d:['⌨ Управление с клавиатуры: 1–9 — выбор башни в магазине, Space — старт/скип волны или пауза в бою, P — пауза, F — заморозка, A — авиаудар, R — ремонт, V — скорость, U — улучшить, Del — продать. Работает и в русской раскладке.']},
  {v:'v2.7 — Новогоднее обновление', d:['🎄 Новогодний кейс за новую валюту — пряники 🍪 (100 🍪 за открытие).','5 праздничных башен: Эльф, Снеговик, Щелкунчик, Санта и Крампус.','Пряники капают за каждую пройденную волну (+3 🍪), за победу (+15 🍪) и даже за поражение (до 30 🍪).','Дубликат из новогоднего кейса возвращает пряники.']},
  {v:'v2.6 — Меню на все случаи жизни', d:['⚙ Раздел «Настройки»: звук, громкость, тряска экрана, спокойный режим.','🏆 Рейтинг: рекорды по всем 13 картам.','📊 Тир-лист всех 70 башен с расчётом урона за монету.','📖 Энциклопедия: описания всех башен и врагов со статами.']},
  {v:'v2.5 — Бесконечность не предел', d:['♾ Бесконечный режим: волны без конца, после 25-й враги усиливаются на 9% за волну.','АВТО-СКИП между волнами и скорость x3.','Кнопка паузы ⏸.']},
  {v:'v2.4 — Способности и сундуки', d:['❄️ Заморозка: все враги замирают на 3 секунды.','💥 Авиаудар: выбери точку на карте, 90+ урона по области.','❤️ Ремонт базы: +6 жизней.','Сундуки появляются каждые 3 волны: монеты, жизни или бесплатное улучшение.','Комбо за быстрые убийства добавляет бонус к награде.']},
  {v:'v2.3 — Кейсы и коллекция', d:['5 кейсов с башнями: от «Блока новичка» до «Легендарного блока».','Дубликат возвращает часть цены кейса монетами (минимум 25 💰).','Коллекция выросла до 70 башен четырёх редкостей.']},
  {v:'v2.2 — Карты и режимы', d:['13 карт: Классика, Пустыня, Вулкан, Ледник, Замок, Ночной город, Космос, Лабиринт, Пляж, Джунгли, Конфетная фабрика, Отходы, Деревня.','4 режима: Легко, Нормально, Сложно и Бесконечный.','Рекорды волн сохраняются по картам.']},
  {v:'v2.1 — Физика и сокрушительность', d:['Частицы: искры, обломки, монеты, дым.','Тряска экрана, вспышки и кратеры от взрывов.','Битые враги разлетаются на блоки.']},
  {v:'v2.0 — RETRO TOWER DEFENSE', d:['Первый релиз: волны нубов, боссы каждые 5 волн, магазин башен, улучшения и продажа.']}
];
function renderLog(body){
  body.innerHTML='<h2 style="margin-top:0;">Лист обновлений</h2>'+CHANGELOG.map(function(v){
    var name=v.title ? (v.v+' — '+v.title) : v.v;
    var lines=v.d ? v.d.map(esc).join('<br>') : esc(v.text||'');
    return '<div class="chv">'+(v.date?'<small style="color:#8a93b8;">'+esc(v.date)+'</small> ':'')+'<b>'+esc(name)+'</b><span>'+lines+'</span></div>';
  }).join('');
}
/* ----- ЭНЦИКЛОПЕДИЯ ----- */
function statLine(lv, prev){
  var a=[];
  if(lv.dmg) a.push('урон '+lv.dmg);
  if(lv.rate) a.push(lv.inc||lv.heal?('тик '+lv.rate+'с'):('перезарядка '+lv.rate+'с'));
  if(lv.range) a.push('радиус '+lv.range);
  if(lv.multi) a.push('×'+lv.multi+' залп');
  if(lv.splash) a.push('взрыв '+lv.splash);
  if(lv.wallHp) a.push('баррикада '+lv.wallHp+' HP, раз в '+lv.wallCd+'с');
  if(lv.chain) a.push('цепь ×'+lv.chain);
  if(lv.slow) a.push('замедл. −'+Math.round(lv.slow*100)+'% на '+lv.slowT+'с');
  if(lv.knockEvery) a.push('отталкивание: каждый '+lv.knockEvery+'-й удар −'+lv.knockPx+' пикс');
  if(lv.goof) a.push('лужа слизи: замедл. −'+Math.round(lv.gooSlow*100)+'%, '+lv.gooDps+' урона/с');
  if(lv.infect) a.push('заражение: взрыв 80 урона + зомби');
  if(lv.napalm) a.push('НАПАЛМ: '+lv.napalm+' по области раз в '+lv.napalmCd+'с');
  if(lv.burn) a.push('поджог '+lv.burn+'/с ('+lv.burnT+'с)');
  if(lv.poison) a.push('яд '+lv.poison+'/с ('+lv.poisonT+'с)');
  if(lv.pierce) a.push('пробитие ×'+lv.pierce);
  if(lv.stun) a.push('стан '+lv.stun+'с');
  if(lv.discoDmg) a.push('ДИСКО-ЗАЛП: '+lv.discoDmg+' по всем раз в '+lv.discoCd+'с');
  if(lv.heelDmg) a.push('БРОСОК КАБЛУКА: '+lv.heelDmg+' по площади раз в '+lv.heelCd+'с («ОУ ЕС!»)');
  if(lv.stormDmg) a.push('ВЬЮГА: '+lv.stormDmg+' по всем раз в '+lv.stormCd+'с (заморозка)');
  if(lv.aura) a.push('АУРА ДУХА: +'+Math.round(lv.aura*100)+'% урона и −'+Math.round((1-lv.auraCd)*100)+'% кд соседям');
  if(lv.mangoDmg) a.push('БРОСОК МАНГО: '+lv.mangoDmg+' по площади раз в '+lv.mangoCd+'с');
  if(lv.buff) a.push('+'+Math.round(lv.buff*100)+'% урона соседям');
  if(lv.heal) a.push('+'+lv.heal+' ❤');
  if(lv.inc) a.push('+'+lv.inc+' 💰');
  return a.join(' · ');
}
function renderEnc(body){
  var cards=TOWERS.map(function(t){
    var own=S.owned.indexOf(t.id)>=0;
    var lvls=t.lv.map(function(lv, i){
      return '<li><b>Ур.'+(i+1)+'</b> — '+esc(statLine(lv))+
        (i>0&&t.lv[i].cost?' <small style="color:#ffd35c;">· апгрейд '+t.lv[i].cost+' 💰</small>':'')+'</li>';
    }).join('');
    return '<div class="invcard '+RARITY[t.rarity].cls+(own?'':' locked')+'" style="text-align:left;">'+
      '<b>'+esc(t.name)+(own?'':' 🔒')+'</b>'+esc(DESCR[t.id]||t.info)+
      '<span class="rarityTag" style="color:'+RARITY[t.rarity].col+';">'+RARITY[t.rarity].n+' · цена '+t.cost+' 💰</span>'+
      '<ul class="encStats">'+lvls+'</ul></div>';
  }).join('');
  var eCards=Object.keys(ENEMY).map(function(k){
    var e=ENEMY[k], inf=ENEMY_INFO[k];
    return '<div class="invcard" style="text-align:left; border-left:6px solid '+e.col+';">'+
      '<b>'+esc(inf.n)+'</b>'+esc(inf.d)+
      '<span class="rarityTag" style="color:#aeb4e8;">HP '+e.hp+' · скорость '+e.spd+' · награда '+e.reward+' 💰 · −'+e.dmg+' ❤ базе</span>'+
      '<ul class="encStats"><li><b style="color:#ffd35c;">Совет:</b> '+esc(inf.tip)+'</li></ul></div>';
  }).join('');
  body.innerHTML='<h2 style="margin-top:0;">Энциклопедия</h2>'+
   '<h3 style="margin:6px 0 8px;">Башни ('+TOWERS.length+')</h3><div class="encGrid">'+cards+'</div>'+
   '<h3 style="margin:16px 0 8px;">Враги</h3><div class="encGrid">'+eCards+'</div>';
}
document.getElementById('btnCloseInfo').onclick=closeInfo;
document.addEventListener('visibilitychange', function(){
  if(document.hidden && G && !G.paused && G.state!=='over' && G.state!=='won')
    document.getElementById('btnPause').click();
});
window.addEventListener('keydown', function(e){ if(e.key==='Escape'){
  if(!document.getElementById('infoOv').classList.contains('hidden')) closeInfo(); } });
/* ---------- КЕЙСЫ ---------- */
var CASES=[
 {id:'ny', name:'Новогодний кейс', price:100, cur:'gb', col:'#2e9e46',
  chances:{common:.823, rare:.115, epic:.052, legend:.010},
  pool:['elf','snowman','nutcracker','santa','krampus'],
  desc:'обычная 82% · редкая 12% · эпик 5% · легендарка 1%'},
 {id:'undertale', name:'Кейс «Андертеил»', price:500, col:'#2a1a4a',
  chances:{common:.840, rare:.100, epic:.044, legend:.009, myth:.007},
  pool:['napstablook','flowey','papyrus','alphys','undyne','sans','asriel','mettaton'],
  weights:{mettaton:.5, asriel:.2},
  desc:'обычная 84% · редкая 10% · эпик 4% · легендарка 1% · мифик 0,7% (МЕТТАТОН 0,5% · Асриэль 0,2%)'},
 {id:'noob', name:'Нуб-кейс', price:75, col:'#7a7a8c',
  chances:{common:.855, rare:.125, epic:.020},
  pool:['noob','noobgun','miner','mason','noobfrozen','noobacid'],
  desc:'обычная 86% · редкая 13% · эпик 2%'},
 {id:'military', name:'Военный кейс', price:300, col:'#4a5f3a',
  chances:{rare:.823, epic:.155, legend:.022},
  pool:['soldat','hmg','grenadier','saper','militarybase'],
  desc:'редкая 82% · эпик 16% · легендарка 2%'},
 {id:'skins', name:'Кейс скинов', price:150, col:'#2f6fd1', type:'skin',
  chances:{epic:1},
  pool:['police','trooper1916','butcher'],
  desc:'Полиция · Пехотинец 1916 · Билли Бутчер — эпик 100%'},
 {id:'bug', name:'БАГ-кейс', price:200, col:'#39ff14',
  chances:{common:.88, rare:.085, epic:.035},
  pool:['bugnoob','slime','broken'],
  desc:'Забаганный нуб 88% · Пиксельный Слизень 9% · ПОЛОМАННЫЙ 3%'},
 {id:'zombie', name:'Зомби-кейс', price:400, col:'#3f7d3a',
  chances:{common:.705, rare:.215, epic:.065, legend:.012, myth:.003},
  pool:['survivor','biochem','capsule','zero','omega'],
  desc:'Выживший 71% · Биохимик 21% · Капсула 7% · Пациент 1% · Омега 0,3%'},
 {id:'hyper', name:'Гипер-кейс', price:650, col:'#ffb02e',
  chances:{common:.55, rare:.28, epic:.12, legend:.04, myth:.01},
  pool:['hypnoob','hypcop','hypeng','hyplaser','hypmech'],
  desc:'Гипер нуб 55% · Гипер полицейский 28% · Гипер инженер 12% · Гипер лазер нуб 4% · Гипер меха нуб 1%'}
];
var curCase=CASES[0], caseBusy=false;
var caseQty=1;
function openBtnLabel(){
  var cs=curCase, n=caseQty, tot=cs.price*n;
  return (n>1?'Открыть ×'+n+' — ':'Открыть — ')+tot+(cs.cur==='gb'?' 🍪':' 💰');
}
function setQty(n){
  if(caseQty===n) {}
  caseQty=n;
  var bs=document.querySelectorAll('#qtyRow .qtybtn');
  for(var i=0;i<bs.length;i++) bs[i].classList.toggle('qon', bs[i].getAttribute('data-q')==String(n));
  document.getElementById('btnOpenCase').textContent=openBtnLabel();
}
(function(){
  var bs=document.querySelectorAll('#qtyRow .qtybtn');
  for(var i=0;i<bs.length;i++){ (function(b){
    b.onclick=function(){ setQty(parseInt(b.getAttribute('data-q'),10)); beep(500,.05,'square',.03); };
  })(bs[i]); }
})();
function rollRarity(cs){ var r=Math.random(), acc=0, order=['common','rare','epic','legend','myth'], i, best='common';
  for(i=0;i<order.length;i++){ if((cs.chances[order[i]]||0)>(cs.chances[best]||0)) best=order[i]; acc+=(cs.chances[order[i]]||0); if(r<acc) return order[i]; }
  return best; }
function barsHTML(cs){
  var order=['common','rare','epic','legend','myth'], out='', tot=0, i;
  for(i=0;i<order.length;i++) tot+=(cs.chances[order[i]]||0);
  if(!tot) return '';
  for(i=0;i<order.length;i++){
    var w=(cs.chances[order[i]]||0)/tot*100;
    if(w>0) out+='<i style="width:'+w.toFixed(1)+'%; background:'+RARITY[order[i]].col+';"></i>';
  }
  return out;
}
function burst(n, rar){
  var ov=document.getElementById('overlay'), cols=[RARITY[rar].col, curCase.col, '#ffffff'], i;
  for(i=0;i<n;i++){
    var d=document.createElement('i'); d.className='cfly';
    var a=Math.random()*Math.PI*2, r=80+Math.random()*150;
    d.style.setProperty('--tx', Math.round(Math.cos(a)*r)+'px');
    d.style.setProperty('--ty', Math.round(Math.sin(a)*r-60)+'px');
    d.style.setProperty('--rot', Math.round(Math.random()*720-360)+'deg');
    d.style.background=cols[i%3];
    if(i%2) d.style.width=d.style.height='7px';
    ov.appendChild(d);
    (function(el){ setTimeout(function(){ el.remove(); },1100); })(d);
  }
}
var PORT_C={};
function makeTowerPortrait(tid, skinId){
  var key=tid+(skinId?':'+skinId:'');
  if(PORT_C[key]) return PORT_C[key];
  var def=T(tid);
  /* 1. Рисуем на большом холсте с запасом — ничего не срезается */
  var big=document.createElement('canvas');
  big.width=220; big.height=220;
  var octx=ctx;
  ctx=big.getContext('2d');
  ctx.imageSmoothingEnabled=false;
  var fake={id:tid, c:0, r:0, lv:0, rec:0, aimA:0, lastTgt:0, isClone:false};
  var oldEq=null, hadEq=false;
  if(skinId){ hadEq=!!(S.skinEq&&S.skinEq[def.id]); oldEq=hadEq?S.skinEq[def.id]:null;
    S.skinEq=S.skinEq||{}; S.skinEq[def.id]=skinId; }
  ctx.save();
  ctx.translate(110,110);
  ctx.scale(2/(def.h||1), 2/(def.h||1));
  ctx.translate(-16,-16);
  try{ drawTower(fake); }catch(e){}
  ctx.restore();
  if(skinId){ if(hadEq) S.skinEq[def.id]=oldEq; else delete S.skinEq[def.id]; }
  ctx=octx;
  /* 2. Замеряем реальные границы спрайта (только плотные пиксели, свечения не считаем) */
  var bd=big.getContext('2d').getImageData(0,0,220,220).data;
  var minX=220,minY=220,maxX=-1,maxY=-1;
  for(var yy=0;yy<220;yy++){ for(var xx=0;xx<220;xx++){
    if(bd[(yy*220+xx)*4+3]>140){
      if(xx<minX)minX=xx; if(xx>maxX)maxX=xx;
      if(yy<minY)minY=yy; if(yy>maxY)maxY=yy;
    } } }
  if(maxX<0){ minX=80; minY=80; maxX=140; maxY=140; }
  var w=maxX-minX+1, hh=maxY-minY+1;
  /* 3. Вписываем в 92x92 целиком: ни голова, ни ноги не обрежутся */
  var k=Math.min(84/w, 84/hh, 3);
  var c=document.createElement('canvas'); c.width=92; c.height=92;
  var cc=c.getContext('2d'); cc.imageSmoothingEnabled=false;
  var sx=Math.max(0,minX-4), sy=Math.max(0,minY-4),
      sw=Math.min(220-sx,w+8), sh=Math.min(220-sy,hh+8);
  cc.drawImage(big, sx, sy, sw, sh, (92-sw*k)/2, (92-sh*k)/2, sw*k, sh*k);
  PORT_C[key]=c.toDataURL();
  return PORT_C[key];
}
function openOverlay(cs){
  curCase=cs;
  var box=document.getElementById('caseBox');
  document.getElementById('caseTitle').textContent='КЕЙС «'+cs.name.toUpperCase()+'»';
  box.style.setProperty('--cc',cs.col);
  box.style.setProperty('--cd',shadeHex(cs.col,-70));
  box.setAttribute('data-case',cs.id);
  box.style.removeProperty('--pz');
  box.classList.remove('opened','shaking','fever','flashed');
  var pp0=box.querySelector('.pzPortrait'); if(pp0) pp0.removeAttribute('src');
  document.getElementById('btnOpenCase').textContent=openBtnLabel();
  document.getElementById('overlay').classList.remove('hidden');
  document.getElementById('caseReveal').textContent='Нажми «Открыть»!';
}
function openCase(){
  if(caseBusy) return;
  var cs=curCase, box=document.getElementById('caseBox'),
      rl=document.getElementById('caseReveal');
  var n=caseQty, tot=cs.price*n;
  var curMoney=(cs.cur==='gb')?S.gb:S.coins;
  if(curMoney<tot){ rl.textContent=(cs.cur==='gb')?'Не хватает пряников! Нужно '+tot+' 🍪':'Не хватает монет! Нужно '+tot+' 💰'; return; }
  if(!S.cheat){ if(cs.cur==='gb') S.gb-=tot; else S.coins-=tot; }
  caseBusy=true;
  box.classList.remove('opened','fever','flashed');
  rl.textContent='Крутим'+(n>1?' ×'+n:'')+'...';
  box.classList.add('shaking');
  var clicks=0, sh=setInterval(function(){
    beep(160+Math.random()*140,.05,'square',.03);
    if(++clicks>=(n>1?9:5)) clearInterval(sh);
  },150);
  var isSkin=(cs.type==='skin');
  var order=['common','rare','epic','legend','myth'], best='common';
  function pickOne(){
    var rar=rollRarity(cs), drop=null, k;
    if(isSkin){
      var spool=[];
      for(k in SKIN_DEFS){ var sd=SKIN_DEFS[k];
        if(sd.rarity===rar && (!cs.pool||cs.pool.indexOf(sd.id)>=0)) spool.push(sd); }
      if(!spool.length) for(k in SKIN_DEFS){ var sd2=SKIN_DEFS[k];
        if(!cs.pool||cs.pool.indexOf(sd2.id)>=0) spool.push(sd2); }
      if(!spool.length) return null;
      drop=spool[Math.floor(Math.random()*spool.length)];
    } else {
      var NY_POOL=['elf','snowman','nutcracker','santa','krampus'];
      var pool=TOWERS.filter(function(t){return t.rarity===rar && !t.promo && (cs.pool?cs.pool.indexOf(t.id)>=0:NY_POOL.indexOf(t.id)<0);});
      var ws=0,j; for(j=0;j<pool.length;j++) ws+=(cs.weights&&cs.weights[pool[j].id])||0;
      if(ws>0){ var rr=Math.random()*ws; for(j=0;j<pool.length;j++){ rr-=(cs.weights&&cs.weights[pool[j].id])||0; if(rr<0){ drop=pool[j]; break; } } }
      if(!drop) drop=pool[Math.floor(Math.random()*pool.length)];
    }
    if(drop && order.indexOf(rar)>order.indexOf(best)) best=rar;
    return drop;
  }
  if(n===1){
    var drop=pickOne();
    if(!drop){ if(cs.cur==='gb') S.gb+=tot; else S.coins+=tot; caseBusy=false; clearInterval(sh);
      box.classList.remove('shaking'); rl.textContent='Возврат монет.'; return; }
    var rar=drop.rarity;
    var dup=isSkin ? S.skins.indexOf(drop.id)>=0 : S.owned.indexOf(drop.id)>=0;
    if(isSkin){ if(!dup){ S.skins.push(drop.id); S.skinEq=S.skinEq||{}; S.skinEq[drop.tower]=drop.id; } }
    else if(!dup){ S.owned.push(drop.id); S.ownCnt=S.ownCnt||{}; S.ownCnt[drop.id]=1; }
    else if(!isSkin){ S.ownCnt=S.ownCnt||{}; S.ownCnt[drop.id]=(S.ownCnt[drop.id]||1)+1; }
    S.stats.cases=(S.stats.cases||0)+1; checkQuests(true); save();
    setTimeout(function(){
      clearInterval(sh);
      box.classList.remove('shaking');
      box.classList.add('opened','flashed');
      box.style.setProperty('--pz', RARITY[rar].col);
      var pp=box.querySelector('.pzPortrait');
      if(pp) pp.src=makeTowerPortrait(isSkin?drop.tower:drop.id, isSkin?drop.id:null);
      burst(rar==='myth'?46:(rar==='legend'?34:(rar==='epic'?26:16)), rar);
      if(rar==='myth'||rar==='legend'||rar==='epic') box.classList.add('fever');
      beep(700,.12,'square',.05); beep(1050,.18,'square',.05);
      setTimeout(function(){
        save(); buildMenu();
        rl.innerHTML='<div class="card '+RARITY[rar].cls+'" style="background:'+RARITY[rar].col+'22;">'+
          '<img class="pzImg" src="'+makeTowerPortrait(isSkin?drop.tower:drop.id, isSkin?drop.id:null)+'">'+
          (dup?(isSkin?'ДУБЛИКАТ СКИНА':'ДУБЛИКАТ ×'+(S.ownCnt&&S.ownCnt[drop.id]||1)):(isSkin?'НОВЫЙ СКИН!':'НОВАЯ БАШНЯ!'))+'<br>'+esc(drop.name)+
          '<br><span style="color:'+RARITY[rar].col+'; font-size:13px;">'+RARITY[rar].n+
          (isSkin?' · '+esc(T(drop.tower).name):'')+'</span></div>';
        beep(dup?200:900,.25,'square',.05); if(!dup) beep(1200,.3,'square',.05);
        caseBusy=false;
        document.getElementById('btnOpenCase').textContent=openBtnLabel();
      },650);
    },900);
  } else {
    var agg={}, i, empty=false;
    for(i=0;i<n;i++){
      var d=pickOne();
      if(!d){ empty=true; break; }
      var wasDup=isSkin ? S.skins.indexOf(d.id)>=0 : S.owned.indexOf(d.id)>=0;
      if(isSkin){ if(!wasDup){ S.skins.push(d.id); S.skinEq=S.skinEq||{}; S.skinEq[d.tower]=d.id; } }
      else if(!wasDup){ S.owned.push(d.id); S.ownCnt=S.ownCnt||{}; S.ownCnt[d.id]=1; }
      else { S.ownCnt=S.ownCnt||{}; S.ownCnt[d.id]=(S.ownCnt[d.id]||1)+1; }
      var rec=agg[d.id];
      if(!rec) agg[d.id]={drop:d, cnt:1, isNew:!wasDup};
      else { rec.cnt++; if(!wasDup) rec.isNew=true; }
    }
    if(empty){ if(cs.cur==='gb') S.gb+=tot; else S.coins+=tot; caseBusy=false; clearInterval(sh);
      box.classList.remove('shaking'); rl.textContent='Возврат монет.'; return; }
    S.stats.cases=(S.stats.cases||0)+n; checkQuests(true); save();
    var anyNew=false, items=[], id;
    for(id in agg){ var r0=agg[id]; items.push(r0); if(r0.isNew) anyNew=true; }
    items.sort(function(a,b){
      var ra=order.indexOf(a.drop.rarity), rb=order.indexOf(b.drop.rarity);
      if(ra!==rb) return rb-ra;
      return b.cnt-a.cnt;
    });
    setTimeout(function(){
      clearInterval(sh);
      box.classList.remove('shaking');
      box.classList.add('opened','flashed');
      box.style.setProperty('--pz', RARITY[best].col);
      burst(best==='myth'?46:(best==='legend'?34:(best==='epic'?26:16)), best);
      if(best==='myth'||best==='legend'||best==='epic') box.classList.add('fever');
      beep(700,.12,'square',.05); if(anyNew) beep(1200,.3,'square',.05);
      setTimeout(function(){
        save(); buildMenu();
        var rows='', j;
        for(j=0;j<items.length;j++){
          var it=items[j], R=RARITY[it.drop.rarity];
          rows+='<div class="sumrow"><span class="sdot" style="background:'+R.col+'"></span>'+
            '<img class="sumPz" src="'+makeTowerPortrait(isSkin?it.drop.tower:it.drop.id, isSkin?it.drop.id:null)+'">'+
            '<span class="sname">'+esc(it.drop.name)+'</span>'+
            '<span class="sxd">×'+it.cnt+'</span>'+
            (it.isNew?'<span class="snew">НОВОЕ!</span>':'')+
            '<span class="srar" style="color:'+R.col+'">'+R.n+(isSkin?' · '+esc(T(it.drop.tower).name):'')+'</span></div>';
        }
        rl.innerHTML='<div class="sumhdr">ИТОГ ×'+n+':</div><div class="caseSum">'+rows+'</div>';
        caseBusy=false;
        document.getElementById('btnOpenCase').textContent=openBtnLabel();
      },650);
    },900);
  }
}
document.getElementById('btnOpenCase').onclick=openCase;
document.getElementById('btnCloseCase').onclick=function(){
  if(caseBusy) return;
  document.getElementById('caseBox').classList.remove('opened','shaking','fever','flashed');
  var pp1=document.getElementById('caseBox').querySelector('.pzPortrait'); if(pp1) pp1.removeAttribute('src');
  document.getElementById('overlay').classList.add('hidden');
  document.getElementById('btnOpenCase').textContent=openBtnLabel();
};
/* ---------- СКИНЫ НА БАШНИ ---------- */
var SKIN_DEFS={
  police:{id:'police', name:'Полиция', tower:'militarybase', rarity:'epic',
    pal:['#2a3a7a','policecap','pistol','shades'],
    desc:'Строгая синяя форма, фуражка с бляхой и жезл порядка'},
  trooper1916:{id:'trooper1916', name:'Пехотинец 1916', tower:'soldat', rarity:'epic',
    pal:['#5f6b45','brodie','rifle1916','w1916'],
    desc:'Каска Броди, шинель, патронташ и винтовка со штыком'},
  butcher:{id:'butcher', name:'Билли Бутчер', tower:'hmg', rarity:'epic',
    pal:['#1c1c22','butchhair','bigmini','butch'],
    desc:'Чёрный плащ, щетина и дымящаяся сигара'},
  goldmango:{id:'goldmango', name:'ГОЛД МАНГО', tower:'mango', rarity:'legend',
    pal:['#f2b53a','panama','none','shades'],
    desc:'Тело из чистого золота, а голова как была. Вместо «МАНГО!» кричит «ДЕНЬГИ!»'}
};
function drawSkinExtra(id,cx,cy,body){
  if(id==='trooper1916'){
    ctx.save(); ctx.translate(cx,cy-6); ctx.rotate(-.28);
    ctx.fillStyle='#6b4a2a'; ctx.fillRect(-10,-2.5,20,5);
    ctx.fillStyle='rgba(255,255,255,.18)'; ctx.fillRect(-10,-2.5,20,1.2);
    ctx.restore();
    ctx.fillStyle='#c8a24a';
    for(var i=0;i<5;i++){ ctx.fillRect(cx-9+i*4.2, cy-9.6+i*1.25, 2.6, 2.2); }
    for(var s2=0;s2<2;s2++){ var lx=s2?cx+1:cx-6;
      ctx.fillStyle='#7a6a4a';
      for(var b=0;b<3;b++) ctx.fillRect(lx,cy+4.5+b*2.4,5,1.5);
      ctx.fillStyle='rgba(0,0,0,.25)'; ctx.fillRect(lx,cy+6.5+b,5,1); }
  } else if(id==='butcher'){
    ctx.fillStyle='rgba(28,24,18,.6)'; ctx.fillRect(cx-6,cy-16,12,2.6);
    ctx.fillStyle='rgba(28,24,18,.4)'; ctx.fillRect(cx-5,cy-14,10,1.6);
    ctx.fillRect(cx-6.5,cy-19,1.6,5); ctx.fillRect(cx+5,cy-19,1.6,5);
    ctx.fillStyle='#5a3a22'; ctx.fillRect(cx-8.5,cy-14,5.5,2);
    ctx.fillStyle='rgba(255,255,255,.2)'; ctx.fillRect(cx-8.5,cy-14,5.5,.8);
    var gl=(performance.now()%500<250)?'255,120,40':'180,60,20';
    ctx.fillStyle='rgba('+gl+',.95)'; ctx.fillRect(cx-9.3,cy-14,1.3,2);
    ctx.fillStyle='rgba(90,90,90,.3)'; ctx.fillRect(cx-9.8,cy-15.4,2.4,2.4);
  }
}
function towerSkins(tid){
  var out=[], k; for(k in SKIN_DEFS) if(SKIN_DEFS[k].tower===tid) out.push(SKIN_DEFS[k]); return out;
}
/* ---------- КАРТА: ФОН ---------- */
function distSeg(px,py,ax,ay,bx,by){
  var dx=bx-ax, dy=by-ay, L2=dx*dx+dy*dy;
  var t=L2? Math.max(0,Math.min(1,((px-ax)*dx+(py-ay)*dy)/L2)) :0;
  var x=ax+dx*t, y=ay+dy*t; return Math.hypot(px-x,py-y);
}
function pathPx(map){ if(!map) return []; if(map._ppx) return map._ppx;
  map._ppx=map.path.map(function(p){ return {x:p[0]*TILE+TILE/2, y:p[1]*TILE+TILE/2}; });
  return map._ppx; }
function distToPath(x,y,map){
  var pts=pathPx(map), m=1e9;
  for(var i=0;i<pts.length-1;i++) m=Math.min(m, distSeg(x,y,pts[i].x,pts[i].y,pts[i+1].x,pts[i+1].y));
  return m;
}
var THEMES={
 grass:{a:'#5da745', b:'#529a3e', path:'#8a7a5a', path2:'#7a6b4e', deco:'#3f7a30'},
 desert:{a:'#d9c07f', b:'#cbb571', path:'#9a8656', path2:'#8a784c', deco:'#b09b58'},
 lava:{a:'#4a3b3b', b:'#403434', path:'#6b5a55', path2:'#5c4c48', deco:'#7a2e1e'},
 ice:{a:'#a8d8e8', b:'#97c9dc', path:'#cfe8f2', path2:'#b8d8e8', deco:'#4d7f96'},
 stone:{a:'#7d7f8a', b:'#6f717c', path:'#a5a2b8', path2:'#8f8ca6', deco:'#55566a'},
 night:{a:'#23244a', b:'#1c1d3c', path:'#3c3f6e', path2:'#333663', deco:'#f2b53a'},
 space:{a:'#141433', b:'#0e0e28', path:'#4a3f77', path2:'#3d3264', deco:'#b44bff'},
 maze:{a:'#6d5e8c', b:'#5f5080', path:'#9a8cc0', path2:'#8a7cb2', deco:'#463a5e'},
 beach:{a:'#f0d8a0', b:'#e6c98c', path:'#e8b878', path2:'#d6a562', deco:'#57c2d8'},
 jungle:{a:'#3e7a35', b:'#346b2c', path:'#8a6f4a', path2:'#7a5f3e', deco:'#245420'},
 candy:{a:'#f7a8c4', b:'#ef97b6', path:'#a86bb8', path2:'#9758a8', deco:'#8a4b8f'},
 toxic:{a:'#6a7a3a', b:'#5c6c30', path:'#7d8f4a', path2:'#6d7f3c', deco:'#7ddc4e'},
 farm:{a:'#c2a858', b:'#b39848', path:'#d8c078', path2:'#c6ac60', deco:'#8a7a3a'},
 crater:{a:'#3a2b2b', b:'#312424', path:'#5c4642', path2:'#4d3a37', deco:'#ff7b3a'},
 metro:{a:'#4a5560', b:'#414b55', path:'#787f88', path2:'#6a7078', deco:'#ffd35c'},
 sky:{a:'#a8c8f0', b:'#9abde8', path:'#e8f0f8', path2:'#d4e4f2', deco:'#ffffff'},
 lagoon:{a:'#6ec8c0', b:'#5eb8b2', path:'#e8d8a8', path2:'#d6c690', deco:'#ff8a9a'},
 frost:{a:'#dceef8', b:'#cfe2f0', path:'#b0c8d8', path2:'#9cb4c8', deco:'#88a8c8'},
 garden:{a:'#78c05a', b:'#68b04e', path:'#c8b088', path2:'#b89e74', deco:'#e85a7a'},
 station:{a:'#8a92a0', b:'#7c8492', path:'#5a6470', path2:'#4e5864', deco:'#7df9ff'}
};
function cssCol(c){ if(typeof c==='string'&&/^[0-9a-fA-F]{6}$/.test(c))return '#'+c; return c; }
function shadeHex(h,amt){ if(typeof h==='string'&&/^[0-9a-fA-F]{6}$/.test(h))h='#'+h; if(!h||h[0]!=='#')return h; var n=parseInt(h.slice(1),16);
  var rr=Math.max(0,Math.min(255,((n>>16)&255)+amt)), gg=Math.max(0,Math.min(255,((n>>8)&255)+amt)),
      bb=Math.max(0,Math.min(255,(n&255)+amt));
  return 'rgb('+rr+','+gg+','+bb+')'; }
function drawDeco(g,th,x,y,big){
  function blk(bx,by,w,h,col){ g.fillStyle=col; g.fillRect(bx,by,w,h);
    g.fillStyle='rgba(255,255,255,.25)'; g.fillRect(bx,by,w,1.5);
    g.fillStyle='rgba(0,0,0,.28)'; g.fillRect(bx,by+h-1.5,w,1.5); }
  g.fillStyle='rgba(0,0,0,.2)'; g.beginPath(); g.ellipse(x,y+1,8,3,0,0,7); g.fill();
  switch(th){
    case 'grass': if(big){ blk(x-7,y-26,14,26,'#6b4a2a'); blk(x-13,y-42,26,17,'#3f8a30');
        blk(x-9,y-47,18,6,'#4d9c3a'); blk(x-4,y-35,8,5,'#4d9c3a'); }
      else { blk(x-6,y-9,12,9,'#4d9c3a'); blk(x-4,y-13,8,5,'#5cb44a'); } break;
    case 'jungle': blk(x-6,y-32,12,32,'#5a3a1f'); blk(x-15,y-44,30,14,'#2f7a26');
      blk(x-10,y-50,20,6,'#3a9430'); blk(x+6,y-26,10,4,'#57d977'); break;
    case 'desert': if(big){ blk(x-4,y-20,8,20,'#4d9c3a'); blk(x-11,y-14,7,7,'#4d9c3a');
        blk(x+4,y-11,7,7,'#4d9c3a'); blk(x-4,y-24,8,5,'#5cb44a'); }
      else { blk(x-6,y-5,12,6,'#b09b58'); } break;
    case 'lava': g.fillStyle='#5c2015'; g.fillRect(x-10,y-4,20,7);
      g.fillStyle='#ff7b3a'; g.fillRect(x-8,y-3,16,5);
      g.fillStyle='#ffd35c'; g.fillRect(x-4,y-2,8,3); break;
    case 'ice': if(big){ blk(x-5,y-18,10,18,'#bfeaff'); blk(x-3,y-25,6,8,'#dff4ff');
        blk(x-5,y-3,10,3,'#8fc8e0'); }
      else { g.fillStyle='rgba(255,255,255,.75)'; g.fillRect(x-7,y-1,14,2);
        g.fillStyle='rgba(120,180,210,.4)'; g.fillRect(x-5,y-4,10,3); } break;
    case 'stone': blk(x-6,y-24,12,24,'#8a8c9a'); blk(x-8,y-26,16,4,'#6f7180');
      blk(x-4,y-16,3,3,'#3a3a4a'); blk(x+2,y-16,3,3,'#3a3a4a'); blk(x-4,y-8,3,3,'#3a3a4a'); break;
    case 'night': blk(x-5,y-26,10,26,'#16173a'); blk(x-4,y-21,8,5,'#f2b53a');
      blk(x-4,y-12,8,5,'#7ee3ff'); blk(x-4,y-3,8,3,'#e14b3b'); break;
    case 'space': g.fillStyle='rgba(180,75,255,.25)'; g.beginPath(); g.arc(x,y-9,12,0,7); g.fill();
      g.fillStyle='#b44bff'; g.beginPath(); g.arc(x,y-9,7,0,7); g.fill();
      g.fillStyle='#d9a6ff'; g.beginPath(); g.arc(x-2,y-11,3,0,7); g.fill(); break;
    case 'maze': blk(x-9,y-20,18,20,'#3a7a30'); blk(x-9,y-20,18,4,'#4d9c3a');
      blk(x-9,y-9,18,3,'#2c6322'); blk(x-2,y-20,3,14,'#2c6322'); break;
    case 'beach': if(big){ blk(x-3,y-26,6,26,'#8a6a3a'); blk(x-13,y-32,26,8,'#3a9430');
        blk(x-9,y-39,18,7,'#4d9c3a'); }
      else { g.fillStyle='#e86a8a'; g.beginPath(); g.arc(x,y-3,3.5,0,7); g.fill();
        g.fillStyle='#fff'; g.beginPath(); g.arc(x-1,y-4,1.5,0,7); g.fill(); } break;
    case 'candy': blk(x-3,y-22,6,22,'#e86a8a'); g.strokeStyle='#fff'; g.lineWidth=5;
      g.beginPath(); g.arc(x,y-22,6,3.4,6.2); g.stroke();
      g.strokeStyle='#e86a8a'; g.lineWidth=2; g.beginPath(); g.arc(x,y-22,6,3.4,6.2); g.stroke(); break;
    case 'toxic': blk(x-8,y-16,16,16,'#5a7a3a'); blk(x-8,y-19,16,5,'#7ddc4e');
      blk(x-5,y-10,10,4,'#3a5a2a'); g.fillStyle='#7ddc4e'; g.fillRect(x-6,y+2,12,3); break;
    case 'farm': blk(x-10,y-13,20,12,'#d8b04a'); blk(x-10,y-13,20,2,'#e8c468');
      blk(x-10,y-7,20,2,'#c69a38'); blk(x-10,y-2,20,2,'#b88a30'); break;
    case 'crater': blk(x-8,y-8,16,8,'#5c4642'); g.fillStyle='#ff7b3a';
      g.fillRect(x-6,y-6,12,4); blk(x-12,y-5,5,5,'#4a3835'); break;
    case 'metro': blk(x-9,y-11,18,11,'#2f3841'); blk(x-7,y-9,14,4,'#ffd35c');
      blk(x-2,y-4,4,4,'#565f68'); break;
    case 'sky': blk(x-8,y-10,16,10,'#f0f8ff'); blk(x-8,y-10,16,2,'#d0e0f0');
      blk(x-5,y-14,10,4,'#a8d8e8'); break;
    case 'lagoon': g.fillStyle='#ff8a9a'; g.fillRect(x-7,y-6,6,6);
      g.fillRect(x+1,y-4,5,4); g.fillStyle='#ffd6ea'; g.fillRect(x-5,y-4,2,2); break;
    case 'frost': blk(x-9,y-7,18,7,'#e8f2fa'); blk(x-9,y-9,18,3,'#ffffff');
      blk(x-4,y-14,8,6,'#c8d8e4'); break;
    case 'garden': blk(x-8,y-12,16,12,'#6ba84e'); blk(x-5,y-16,10,5,'#e85a7a');
      blk(x+4,y-6,4,4,'#ffd35c'); break;
    case 'station': blk(x-10,y-8,20,8,'#5a6470'); blk(x-8,y-6,16,4,'#7df9ff');
      blk(x-2,y-12,5,4,'#8a92a0'); break;
  }
}
function makeBG(map){
  var c=document.createElement('canvas'); c.width=640; c.height=448;
  var g=c.getContext('2d'), th=THEMES[map.theme];
  var rnd=function(s){ var x=Math.sin(s*127.1+13.7)*43758.5453; return x-Math.floor(x); };
  var r,q;
  for(r=0;r<ROWS;r++)for(q=0;q<COLS;q++){
    var sh=Math.round((rnd(q*13.7+r*7.3)-.5)*26);
    g.fillStyle=shadeHex((r+q)%2?th.a:th.b, sh); g.fillRect(q*TILE,r*TILE,TILE,TILE);
    g.fillStyle='rgba(255,255,255,.12)';
    g.beginPath(); g.arc(q*TILE+16,r*TILE+16,4,0,7); g.fill();
    g.fillStyle='rgba(0,0,0,.15)';
    g.beginPath(); g.arc(q*TILE+17,r*TILE+17,4,0,7); g.fill();
  }
  /* мелкие пятна текстуры */
  for(r=0;r<180;r++){
    var px=rnd(r*3.7)*640, py=rnd(r*9.1)*448, ps=2+rnd(r*5.3)*4;
    g.globalAlpha=.09;
    g.fillStyle=rnd(r*1.9)<.5?'#000':'#fff';
    g.fillRect(px,py,ps,ps);
  }
  g.globalAlpha=1;
  if(map.theme!=='space' && map.theme!=='lava'){
    for(var gt=0;gt<130;gt++){
      var gx=rnd(gt*11.3)*640, gy=rnd(gt*4.7)*448, gv=rnd(gt*2.9);
      g.globalAlpha=.32;
      g.strokeStyle=gv<.5?shadeHex(th.a,-42):shadeHex(th.b,26);
      g.lineWidth=1.2; g.beginPath();
      g.moveTo(gx,gy); g.lineTo(gx-2+rnd(gt*6.1)*4, gy-4-rnd(gt*8.2)*4);
      g.moveTo(gx+2,gy); g.lineTo(gx+1+rnd(gt*5.5)*3, gy-3-rnd(gt*7.7)*4);
      g.stroke();
    }
    g.globalAlpha=1;
  }
  for(var pe=0;pe<60;pe++){
    var px2=rnd(pe*13.1)*640, py2=rnd(pe*2.3)*448, pr=1+rnd(pe*4.9)*2;
    g.globalAlpha=.2;
    g.fillStyle=rnd(pe*3.7)<.5?'#000':'#fff';
    g.beginPath(); g.arc(px2,py2,pr,0,7); g.fill();
  }
  g.globalAlpha=1;
  if(map.theme==='lava'){ for(var i=0;i<10;i++){ g.fillStyle=th.deco; g.globalAlpha=.5;
    g.fillRect(Math.random()*600,Math.random()*420,60,18); g.globalAlpha=1; } }
  else if(map.theme==='space'){ for(var i=0;i<26;i++){ g.fillStyle=Math.random()<.5?'#fff':'#7ee3ff';
    g.globalAlpha=.35+Math.random()*.4; g.fillRect(Math.random()*620,Math.random()*420,3,3); } g.globalAlpha=1; }
  else if(map.theme==='night'){ for(var i=0;i<14;i++){ g.fillStyle=th.deco; g.globalAlpha=.7;
    g.fillRect(Math.random()*600,Math.random()*420,8,6); } g.globalAlpha=1; }
  else if(map.theme==='candy'){ for(var i=0;i<16;i++){ g.fillStyle=Math.random()<.5?'#fff':'#8a4b8f';
    g.globalAlpha=.5; g.beginPath(); g.arc(Math.random()*620,Math.random()*420,4,0,7); g.fill(); } g.globalAlpha=1; }
  else if(map.theme==='ice'){ for(var i=0;i<8;i++){ g.fillStyle='rgba(255,255,255,.5)';
    g.beginPath(); g.arc(Math.random()*600,Math.random()*400,14+Math.random()*10,0,7); g.fill(); } }
  else if(map.theme==='stone'){ for(var i=0;i<12;i++){ g.strokeStyle='rgba(0,0,0,.2)'; g.lineWidth=1.5;
    g.beginPath(); var cx2=Math.random()*620, cy2=Math.random()*420;
    g.moveTo(cx2,cy2); g.lineTo(cx2+Math.random()*20-10, cy2+Math.random()*14-7); g.stroke(); } }
  var pts=pathPx(map);
  g.lineCap='round'; g.lineJoin='round';
  g.strokeStyle='rgba(0,0,0,.85)'; g.lineWidth=TILE+8;
  g.beginPath(); g.moveTo(pts[0].x,pts[0].y);
  for(var i2=1;i2<pts.length;i2++) g.lineTo(pts[i2].x,pts[i2].y);
  g.stroke();
  g.strokeStyle=shadeHex(th.path,-28); g.lineWidth=TILE+2;
  g.beginPath(); g.moveTo(pts[0].x,pts[0].y);
  for(var i5=1;i5<pts.length;i5++) g.lineTo(pts[i5].x,pts[i5].y);
  g.stroke();
  g.strokeStyle=th.path; g.lineWidth=TILE-6;
  g.beginPath(); g.moveTo(pts[0].x,pts[0].y);
  for(var i3=1;i3<pts.length;i3++) g.lineTo(pts[i3].x,pts[i3].y);
  g.stroke();
  g.save(); g.translate(0,-2);
  g.strokeStyle='rgba(255,255,255,.07)'; g.lineWidth=TILE-8;
  g.beginPath(); g.moveTo(pts[0].x,pts[0].y);
  for(var i8=1;i8<pts.length;i8++) g.lineTo(pts[i8].x,pts[i8].y);
  g.stroke(); g.restore();
  g.strokeStyle=th.path2; g.lineWidth=3; g.setLineDash([8,10]);
  g.beginPath(); g.moveTo(pts[0].x,pts[0].y);
  for(var i4=1;i4<pts.length;i4++) g.lineTo(pts[i4].x,pts[i4].y);
  g.stroke(); g.setLineDash([]);
  g.fillStyle='rgba(0,0,0,.15)';
  for(var i6=0;i6<70;i6++){
    var nx=rnd(i6*7.7)*640, ny=rnd(i6*3.1)*448, near=1e9;
    for(var s2=0;s2<pts.length-1;s2++) near=Math.min(near, distSeg(nx,ny,pts[s2].x,pts[s2].y,pts[s2+1].x,pts[s2+1].y));
    if(near<TILE*.7) g.fillRect(nx,ny,3,2);
  }
  for(var i7=0;i7<50;i7++){
    var mx=rnd(i7*5.3)*640, my2=rnd(i7*8.8)*448, near3=1e9;
    for(var s3=0;s3<pts.length-1;s3++) near3=Math.min(near3, distSeg(mx,my2,pts[s3].x,pts[s3].y,pts[s3+1].x,pts[s3+1].y));
    if(near3<TILE*.7){ g.fillStyle='rgba(255,255,255,.1)'; g.fillRect(mx,my2,2.5,2.5); }
  }
  /* декорации вдали от дороги */
  var decoCount={grass:14,desert:12,lava:12,ice:12,stone:12,night:14,space:10,maze:16,beach:12,jungle:16,candy:12,toxic:10,farm:14}[map.theme]||12;
  var placed=[];
  for(var d=0; d<decoCount*6 && placed.length<decoCount; d++){
    var dx2=24+rnd(d*3.3+7)*592, dy2=34+rnd(d*5.1+3)*390, near2=1e9;
    for(s2=0;s2<pts.length-1;s2++) near2=Math.min(near2, distSeg(dx2,dy2,pts[s2].x,pts[s2].y,pts[s2+1].x,pts[s2+1].y));
    if(near2<46) continue;
    var ok=true;
    for(var q2=0;q2<placed.length;q2++) if(Math.hypot(placed[q2][0]-dx2,placed[q2][1]-dy2)<46) ok=false;
    if(!ok) continue;
    placed.push([dx2,dy2]);
    drawDeco(g,map.theme,dx2,dy2, d%3===0);
  }
  /* старт: красный указатель; финиш: зелёная база */
  var sp=pts[0], ep=pts[pts.length-1];
  g.fillStyle='#e14b3b'; g.fillRect(sp.x-14,sp.y-26,28,22);
  g.fillStyle='#fff'; g.font='bold 12px PT Sans'; g.textAlign='center';
  g.fillText('СТАРТ',sp.x,sp.y-11);
  g.fillStyle='rgba(0,0,0,.3)'; g.fillRect(sp.x-14,sp.y-4,28,4);
  g.fillStyle='#39b54a'; g.fillRect(ep.x-16,ep.y-24,32,24);
  g.fillStyle='#2c8a38'; g.fillRect(ep.x-16,ep.y-4,32,4);
  g.fillStyle='#fff'; g.font='bold 12px PT Sans';
  g.fillText('БАЗА',ep.x,ep.y-10);
  g.fillStyle='#ffd35c'; g.fillRect(ep.x-2,ep.y-34,3,12);
  g.fillStyle='#e14b3b'; g.beginPath();
  g.moveTo(ep.x+1,ep.y-34); g.lineTo(ep.x+13,ep.y-30); g.lineTo(ep.x+1,ep.y-26); g.closePath(); g.fill();
  g.textAlign='left';
  return c;
}
var BGC={};
/* ---------- ИГРА ---------- */
function startGame(){
  var map=MAPS[S.selMap], mode=MODES[S.selMode];
  if(S.players===2){ mode=Object.assign({},mode); mode.hp=+(mode.hp*1.55).toFixed(2); }
  if(!BGC[S.selMap]) BGC[S.selMap]=makeBG(map);
  G={mapKey:S.selMap, map:map, mode:mode, modeKey:S.selMode, coop:S.players===2, coins:300, coins2:300, crossX:9, crossY:6, sel2:null, lives:mode.lives, wave:0, maxWave:mode.waves||Infinity,
     enemies:[], towers:[], walls:[], mines:[], nets:[], puddles:[], vehicles:[], bullets:[], fx:[], state:'idle', interT:0, queue:[], spawnT:0, spawnIdx:0,
     speed:1, auto:false, selShop:null, selTower:null, kills:0,
     ab:{strike:0,heal:0}, aiming:false, aimX:320, aimY:224, combo:0, comboT:0, chest:null, paused:false};
  PARTS=[]; FLASH=0; CRATERS=[];
  S.stats.games=(S.stats.games||0)+1; checkQuests(false);
  document.getElementById('btnSpeed').textContent='x1';
  document.getElementById('menuScreen').classList.add('hidden');
  document.getElementById('gameScreen').classList.remove('hidden');
  document.getElementById('chkAuto').checked=false;
  buildShop(); hideTowerPanel(); showBanner('<b>'+esc(map.name)+' · '+esc(mode.name)+(G.coop?' · НА ДВОИХ':'')+'</b><br>'+(G.coop?'P1 — мышь (карточка → поле) · P2 — цифры, стрелки, Enter':'Ставь башни и жми «НАЧАТЬ»'));
}
function makeWave(w){
  var list=[], count=Math.round((5+Math.round(w*1.7))*(G.mode.count||1)), i;
  for(i=0;i<count;i++){
    var t='nub';
    if(w>=3 && i%4===3) t='fast';
    if(w>=7 && i%6===5) t='tank';
    if(w>=9 && i%8===7) t='armored';
    if(w>=12 && i%9===8) t='healer';
    if(w>=10 && i%7===6) t='dash';
    if(w>=13 && i%9===8) t='shield';
    if(w>=16 && i%10===9) t='troll';
    if(w>=18 && i%11===10) t='duper';
    if(w>=21 && i%12===11) t='phantom';
    if(w>=24 && i%13===12) t='tele';
    if(w>=27 && i%14===13) t='cmd';
    if(w>=6 && i%3===2) t='mini';
    if(w>=14 && i%9===8) t='kami';
    if(w>=17 && i%8===7) t='berserk';
    if(w>=20 && i%11===10) t='jugg';
    if(w>=23 && i%10===9) t='cocoon';
    if(w>=27 && i%12===11) t='thief';
    list.push(t);
  }
  if(w%5===0) for(i=0;i<Math.floor(w/5);i++) list.push('boss');
  if(w>=30 && w%10===0) for(i=0;i<Math.floor(w/10);i++) list.push('boss');
  if(G.mode.bossRush) list.push('boss');
  return list;
}
function spawnChest(){
  for(var i=0;i<250;i++){
    var c=Math.floor(Math.random()*COLS), r=Math.floor(Math.random()*ROWS);
    if(canBuild(c,r)){ G.chest={c:c, r:r}; return; }
  }
}
function collectChest(){
  var r=Math.random(), cx=G.chest.c*TILE+16, cy=G.chest.r*TILE+10;
  if(r<.5){ var c=Math.round((70+G.wave*8)*0.6*(.8+Math.random()*.7)); gainSplit(c); addFx(cx,cy-12,'+'+c+' 💰','#ffd35c'); }
  else if(r<.8){ G.lives=Math.min(G.mode.lives, G.lives+3); addFx(cx,cy-12,'+3 ❤','#7ee3ff'); }
  else{
    var pool=G.towers.filter(function(t){return t.lv<2;});
    if(pool.length){ var tw2=pool[Math.floor(Math.random()*pool.length)]; tw2.lv++;
      addFx(cx,cy-12,'УЛУЧШЕНО!','#f2b53a'); }
    else{ var c2=Math.round((70+G.wave*8)*0.6); gainSplit(c2); addFx(cx,cy-12,'+'+c2+' 💰','#ffd35c'); }
  }
  if(r<.5) S.stats.coins=(S.stats.coins||0)+c;
  S.stats.chests=(S.stats.chests||0)+1;
  checkQuests(true);
  sparks(cx,cy+4,14,'#ffd35c',140); coinsPop(cx,cy,6);
  beep(880,.12,'square',.05); setTimeout(function(){ beep(1180,.18,'square',.05); },110);
  G.chest=null;
}
function doStrike(mx,my){
  G.aiming=false; G.ab.strike=35; updAB();
  S.stats.abs=(S.stats.abs||0)+1; checkQuests(true);
  boomFx(mx,my,85,true,true); flash(.25); boom(.22);
  beep(140,.4,'sawtooth',.07); beep(60,.5,'square',.05);
  for(var j=G.enemies.length-1;j>=0;j--){ var e=G.enemies[j];
    if(Math.hypot(e.x-mx,e.y-my)<=95) damage(e, 90+G.wave*6, mx, my); }
}
function useAB(k){
  if(!G || G.state==='over' || G.state==='won') return;
  if(G.ab[k]>0){ beep(150,.1,'sawtooth',.04); return; }
  if(k==='strike'){
    if(G.aiming){ G.aiming=false; document.getElementById('banner').classList.add('hidden'); }
    else{ G.aiming=true; showBanner('💥 Кликни по карте — авиаудар'); }
    updAB(); return;
  }
  G.ab[k]=AB[k].cd;
  S.stats.abs=(S.stats.abs||0)+1; checkQuests(true);
  if(k==='heal'){ G.lives=Math.min(G.mode.lives, G.lives+6); addFx(320,60,'+6 ❤','#7ee3ff'); beep(700,.2,'triangle',.05); }
  updAB();
}
var AB={ strike:{cd:35, name:'💥'}, heal:{cd:30, name:'❤️'} };
function updAB(){
  ['strike','heal'].forEach(function(k){
    var b=document.getElementById('ab'+k.charAt(0).toUpperCase()+k.slice(1));
    if(!b || !G) return;
    var cd=Math.max(0,Math.ceil(G.ab[k]));
    b.disabled=cd>0;
    b.classList.toggle('aim', k==='strike'&&G.aiming);
    b.textContent=AB[k].name+(cd>0?' '+cd+'с':' ✓');
  });
}
function beginWave(){
  if(!G || (G.state!=='idle' && G.state!=='inter')) return;
  var bonus=0;
  if(G.state==='inter') bonus=Math.floor(G.interT*4);
  G.wave++; gainSplit(bonus);
  G.queue=makeWave(G.wave); G.spawnIdx=0; G.spawnT=0; G.state='wave';
  hideTowerPanel(); hideMsg(); document.getElementById('banner').classList.add('hidden');
  if(G.wave%3===0 && !G.chest) spawnChest();
  if(G.mode.endless && G.wave%10===0) showBanner('<b style="color:#f2b53a;">ОСОБАЯ ВОЛНА '+G.wave+'!</b><br>Усиленный напор нубов');
  if(bonus) addFx(560,30,'+'+bonus+' 💰 бонус','#ffd35c');
  beep(700,.12,'square',.05);
}
function showMsg(html){ var m=document.getElementById('msg'); m.innerHTML=html; m.classList.remove('hidden'); }
function hideMsg(){ document.getElementById('msg').classList.add('hidden'); }
function showBanner(html){ var b=document.getElementById('banner'); b.innerHTML=html; b.classList.remove('hidden'); }
function twTip(t){
  var lv=t.lv[0], s=[];
  if(lv.dmg) s.push('урон '+lv.dmg);
  if(lv.rate&&lv.dmg) s.push('перезарядка '+lv.rate+'с');
  if(lv.range) s.push('радиус '+lv.range);
  if(lv.multi) s.push('залп x'+lv.multi);
  if(lv.slow) s.push('замедление '+Math.round((1-lv.slow)*100)+'%');
  if(lv.splash) s.push('урон по площади');
  if(lv.inc) s.push('+'+lv.inc+' монет каждые '+lv.rate+'с');
  if(lv.heal) s.push('ремонт базы');
  if(lv.poison) s.push('яд');
  if(lv.burn) s.push('поджог');
  if(lv.buff) s.push('усиление соседей');
  if(lv.aura) s.push('аура духа');
  var out=t.name+' — '+RARITY[t.rarity].n;
  if(t.info) out+='\n'+t.info;
  if(s.length) out+='\n'+s.join(' · ');
  out+='\nЦена: '+(t.cost?t.cost+' \uD83D\uDCB0':'промо-код');
  return out;
}
function buildShop(){
  var shop=document.getElementById('shop'); shop.innerHTML='';
  TOWERS.forEach(function(t,idx){ if(t.promo && S.owned.indexOf(t.id)<0) return;
    var own=S.owned.indexOf(t.id)>=0;
    var lim=t.limit||LIMITS[t.rarity]||99, cnt=0;
    if(G) for(var ci=0;ci<G.towers.length;ci++) if(G.towers[ci].id===t.id && !G.towers[ci].isClone) cnt++;
    var b=document.createElement('button');
    var nobuy=own && G && NET.pw()<t.cost;
    b.className='twbtn'+(own?' '+RARITY[t.rarity].cls:' own-no')+(G&&G.selShop===t.id?' sel':'')+(nobuy?' cantbuy':'')+(own&&G&&cnt>=lim?' limhit':'');
    var lims=(G? ' \u00b7 '+cnt+'/'+lim : '');
    b.innerHTML='<i class="hk">'+(idx+1)+'</i>'+esc(t.name)+
      '<small class="pr'+(nobuy?' no':'')+'">'+(t.cost?t.cost+' \uD83D\uDCB0':'промо')+lims+'</small>';
    b.title=twTip(t);
    if(own&&G&&cnt>=lim) b.title+='\nЛимит достигнут: '+lim+' шт. на поле';
    if(!own) b.title+='\nОткрой эту башню в кейсе или за промокод';
    b.onclick=function(){
      if(!own){ b.title=twTip(t)+'\nОткрой эту башню в кейсе или за промокод'; return; }
      if(G.selShop===t.id){ G.selShop=null; } else { G.selShop=t.id; G.selTower=null; hideTowerPanel(); }
      buildShop(); beep(800,.05,'square',.03);
    };
    shop.appendChild(b);
  });
}
function hideTowerPanel(){ document.getElementById('towerPanel').classList.remove('show'); G&&(G.selTower=null); }
function showTowerPanel(tw){
  var def=T(tw.id), lv=def.lv[tw.lv], nxt=def.lv[tw.lv+1];
  document.getElementById('tpName').textContent=def.name+' (ур. '+(tw.lv+1)+')';
  var pips=document.getElementById('tpLv'); if(pips){ var pi=''; for(var pi2=0;pi2<def.lv.length;pi2++) pi+=(pi2<=tw.lv?'\u25CF':'\u25CB'); pips.textContent=pi; }
  var am=(tw.auraMul||1), ac=(tw.auraCdMul===undefined)?1:tw.auraCdMul;
  var au=am>1.001||ac<0.999;
  function eD(x){ return au? x+'\u2192'+(Math.round(x*am*10)/10)+'\u2744' : ''+x; }
  function eR(x){ return au? x+'\u2192'+(Math.round(x*ac*100)/100)+'\u0441\u2744' : x+'\u0441'; }
  var s = lv.dmg ? 'урон '+eD(lv.dmg)+' · перезарядка '+eR(lv.rate) : 'поддержка';
  if(lv.range && lv.dmg) s+=' · радиус '+lv.range;
  if(lv.range && !lv.dmg) s+=' · радиус ауры '+lv.range;
  if(lv.inc) s+=' · +'+lv.inc+' монет каждые '+lv.rate+'с';
  if(lv.multi) s+=' · залп x'+lv.multi;
  if(lv.slow) s+=' · замедление '+Math.round((1-lv.slow)*100)+'% на '+lv.slowT+'с';
  if(lv.poison) s+=' · яд '+lv.poison+'/с ('+lv.poisonT+'с)';
  if(lv.heal) s+=' · +'+lv.heal+' ❤ каждые '+lv.rate+'с';
  if(lv.stun) s+=' · стоп-тайм каждые '+lv.stun+'с';
  if(lv.discoDmg) s+=' · ДИСКО-ЗАЛП: '+eD(lv.discoDmg)+' по всем врагам раз в '+eR(lv.discoCd);
  if(lv.heelDmg) s+=' · БРОСОК КАБЛУКА: '+eD(lv.heelDmg)+' по площади раз в '+eR(lv.heelCd)+' («ОУ ЕС!»)';
  if(lv.stormDmg) s+=' · ВЬЮГА: '+eD(lv.stormDmg)+' по всем врагам раз в '+eR(lv.stormCd)+' (заморозка)';
  if(lv.aura) s+=' · АУРА ДУХА: +'+Math.round(lv.aura*100)+'% урона и −'+Math.round((1-lv.auraCd)*100)+'% кд соседям';
  if(lv.mangoDmg) s+=' · бросок МАНГО: '+eD(lv.mangoDmg)+' по площади раз в '+eR(lv.mangoCd);
  if(lv.burn) s+=' · поджог '+lv.burn+'/с ('+lv.burnT+'с)';
  if(lv.buff) s+=' · усиление соседей +'+Math.round(lv.buff*100)+'%';
  if(lv.grenDmg) s+=' · граната '+eD(lv.grenDmg)+' по площади раз в '+eR(lv.grenCd);
  if(lv.wireDmg) s+=' · проволока: замедление и '+lv.wireDmg+' урона/с';
  if(lv.vehCd) s+=' · призыв: '+VEH[lv.vehTier].name+' каждые '+lv.vehCd+'с';   if(lv.turDmg) s+=' · турель: '+lv.turDmg+' урона';
  if(tw.auraMul && tw.auraMul>1.001) s+=' · ❄ АУРА ДЕЙСТВУЕТ: +'+Math.round((tw.auraMul-1)*100)+'% урона'+((tw.auraCdMul!==undefined&&tw.auraCdMul<0.999)?', −'+Math.round((1-tw.auraCdMul)*100)+'% кд':'');
  document.getElementById('tpStats').textContent=s;
  var PRI={first:'🎯 Первый', strong:'💪 Сильный', near:'📍 Ближний'};
  var bp=document.getElementById('btnPri');
  if(bp){ bp.textContent=PRI[tw.pri||'first'];
    bp.style.display=(lv.dmg?'':'none');
    bp.onclick=function(){ tw.pri=tw.pri==='first'?'strong':(tw.pri==='strong'?'near':'first');
      beep(500,.06,'square',.04); showTowerPanel(tw); }; }
  var bu=document.getElementById('btnUp');
  bu.textContent=nxt? 'Улучшить — '+nxt.cost+' 💰':'МАКС';
  bu.disabled=!nxt || G.coins<nxt.cost;
  bu.onclick=function(){ if(nxt && G.coins>=nxt.cost){ G.coins-=nxt.cost; tw.lv++; S.stats.ups=(S.stats.ups||0)+1; checkQuests(true); beep(900,.15,'square',.05); showTowerPanel(tw); } };
  var back=Math.floor((def.cost+def.lv.slice(0,tw.lv).reduce(function(a,l){return a+(l.cost||0);},0))*.6);
  var bs=document.getElementById('btnSell'); bs.textContent='Продать +'+back+' \uD83D\uDCB0';
  bs.onclick=function(){
    if(G.coop&&tw.own===1){G.coins2+=back;}else{G.coins+=back;} G.towers.splice(G.towers.indexOf(tw),1); beep(200,.2,'square',.05); hideTowerPanel();
  };
  var btc=document.getElementById('btnTpClose'); if(btc) btc.onclick=hideTowerPanel;
  document.getElementById('towerPanel').classList.add('show');
}
/* ---------- РАЗМЕЩЕНИЕ ---------- */
function cellOf(mx,my){ return {c:Math.floor(mx/TILE), r:Math.floor(my/TILE)}; }
function buildGrid(map){
  if(map._bgrid) return map._bgrid;
  var gr=new Uint8Array(COLS*ROWS), c, r, i, pts=pathPx(map);
  for(r=0;r<ROWS;r++) for(c=0;c<COLS;c++){
    var cx=c*TILE+16, cy=r*TILE+16, m=1e9;
    if(cx<14||cy<14||cx>626||cy>434){ gr[r*COLS+c]=0; continue; }
    for(i=0;i<pts.length-1;i++) m=Math.min(m, distSeg(cx,cy,pts[i].x,pts[i].y,pts[i+1].x,pts[i+1].y));
    gr[r*COLS+c]=(m>=42)?1:0;
  }
  map._bgrid=gr; return gr;
}
function canBuild(c,r){
  c=Math.floor(c); r=Math.floor(r);
  var cx=c*TILE+16, cy=r*TILE+16;
  if(cx<14||cy<14||cx>626||cy>434) return false;
  if(!buildGrid(G.map)[r*COLS+c]) return false;
  if(G.chest && Math.hypot(cx-(G.chest.c*TILE+16), cy-(G.chest.r*TILE+16))<24) return false;
  for(var i=0;i<G.towers.length;i++)
    if(Math.hypot(cx-(G.towers[i].c*TILE+16), cy-(G.towers[i].r*TILE+16))<24) return false;
  return true;
}
function tryPlace(c,r,p){
  p=p||0;
  var def=T(G.selShop); if(!def) return false;
  var lim=def.limit||LIMITS[def.rarity]||99;
  var cnt=0; for(var li=0;li<G.towers.length;li++) if(G.towers[li].id===def.id && !G.towers[li].isClone) cnt++;
  if(cnt>=lim){ beep(150,.15,'sawtooth',.05); addFx(c*TILE+16, r*TILE+6, 'ЛИМИТ '+cnt+'/'+lim+' 🗼', '#ff6b6b'); return false; }
  var wal=(G.coop&&p===1)?G.coins2:G.coins;
  if(wal<def.cost || !canBuild(c,r)) { beep(150,.15,'sawtooth',.05); return false; }
  if(G.coop&&p===1){G.coins2-=def.cost;}else{G.coins-=def.cost;}
  G.towers.push({id:def.id, c:c, r:r, lv:0, cd:0, farmT:0, stunT:0, own:p});
  S.stats.towers=(S.stats.towers||0)+1; checkQuests(true);
  sparks(c*TILE+16, r*TILE+24, 8, '#cfcfcf', 80);
  smoke(c*TILE+16, r*TILE+20, 2, 'rgba(150,140,120,.45)');
  beep(500,.1,'square',.05);
  return true;
}
cv.addEventListener('pointermove', function(e){
  if(!G) return;
  var rect=cv.getBoundingClientRect();
  G.aimX=(e.clientX-rect.left)/rect.width*640; G.aimY=(e.clientY-rect.top)/rect.height*448;
  var mx=G.aimX, my=G.aimY;
  if(mx>=0 && my>=0 && mx<=640 && my<=448){ G.hoverC=(mx-16)/TILE; G.hoverR=(my-16)/TILE; }
  else { G.hoverC=-1; G.hoverR=-1; }
});
cv.addEventListener('pointerleave', function(){ if(G){ G.hoverC=-1; G.hoverR=-1; } });
cv.addEventListener('pointerdown', function(e){
  if(!G || !document.getElementById('overlay').classList.contains('hidden') || document.getElementById('msg').classList.contains('hidden')===false) return;
  var rect=cv.getBoundingClientRect();
  var mx=(e.clientX-rect.left)/rect.width*640, my=(e.clientY-rect.top)/rect.height*448;
  if(G.chest && Math.hypot(mx-(G.chest.c*TILE+16), my-(G.chest.r*TILE+16))<22){ if(NET.role==='guest'){ NET.act('ch',{}); } else collectChest(); return; }
  if(G.aiming){ if(NET.role==='guest'){ NET.act('st',{x:mx,y:my}); G.aiming=false; document.getElementById('banner').classList.add('hidden'); updAB(); } else doStrike(mx,my); return; }
  var bestT=null, bestD=Infinity;
  for(var i=0;i<G.towers.length;i++){
    var tdd=Math.hypot(mx-(G.towers[i].c*TILE+16), my-(G.towers[i].r*TILE+16));
    var _tcd=T(G.towers[i].id)||{}, _tb=_tcd.hb||18; if(G.towers[i].isClone) _tb=_tb*.6;
    if(tdd<_tb && tdd<bestD){ bestD=tdd; bestT=G.towers[i]; }
  }
  if(bestT){ G.selTower=bestT; G.selShop=null; showTowerPanel(bestT); buildShop(); return; }
  if(G.selShop){ if(NET.role==='guest'){ NET.gBuild((mx-16)/TILE,(my-16)/TILE); } else if(tryPlace((mx-16)/TILE,(my-16)/TILE,0)){ buildShop(); } }
  else { hideTowerPanel(); }
});
/* ---------- БОЙ ---------- */
function spawnEnemy(type){
  var pts=pathPx(G.map), e=ENEMY[type];
  var hs=1+0.28*(G.wave-1);
  if(G.mode.endless && G.wave>25) hs*=Math.pow(1.09, G.wave-25);
  var hpS=hs*G.mode.hp*(1+.06*(MAPS[G.mapKey].diff-1));
  G.enemies.push({type:type, hp:e.hp*hpS, max:e.hp*hpS, r:e.r, seg:0, t:0, x:pts[0].x, y:pts[0].y,
    spd:e.spd*(G.mode.spd||1), stun:0, wob:Math.random()*6.28, slowF:1, slowT:0, poisonD:0, poisonT:0, burnD:0, burnT:0, ox:0, oy:0, flash:0,
    dashT:3, dashOn:0, shV:0, shMax:0, shT:0, rgT:0, phT:4, tpT:6.5, buffT:2, spdT:0, _hpS:hpS});
  var ne=G.enemies[G.enemies.length-1];
  if(type==='boss'){ ne.bvar=G.mode.bossRush?Math.floor(Math.random()*BOSSV.length):(Math.floor((G.wave-1)/5)%BOSSV.length); }
  if(type==='shield'){ ne.shMax=Math.round(45*hpS); ne.shV=ne.shMax; }
}
function enemyTarget(e){ /* прогресс по маршруту */
  return e.seg*10000+e.t;
}
function update(dt){
  if(!G || G.paused) return;
  for(var ab in G.ab) if(G.ab[ab]>0) G.ab[ab]-=dt;
  if(G.comboT>0){ G.comboT-=dt; if(G.comboT<=0) G.combo=0; }
  for(var wI=G.walls.length-1;wI>=0;wI--){ var wl=G.walls[wI];
    wl.life-=dt; if(wl.hitT>0) wl.hitT-=dt;
    if(wl.life<=0){ if(wl.hp>0) debris(wl.x,wl.y,5,'#b0704a'); G.walls.splice(wI,1); }
  }
  for(wI=G.puddles.length-1;wI>=0;wI--){ var pd=G.puddles[wI]; pd.life-=dt;
    if(pd.dot){ pd.tk=(pd.tk||0)+dt;
      if(pd.tk>=.5){ pd.tk-=.5;
        for(var kk=G.enemies.length-1;kk>=0;kk--){ var pe2=G.enemies[kk];
          if(Math.hypot(pe2.x-pd.x,pe2.y-pd.y)<pd.r){ pe2.hp-=pd.dot*.5; pe2.flash=.15; if(pe2.hp<=0) damage(pe2,0,undefined,undefined); } } } }
    if(pd.life<=0) G.puddles.splice(wI,1); }
  for(wI=G.nets.length-1;wI>=0;wI--){ var nt0=G.nets[wI]; nt0.life-=dt; if(nt0.shk>0) nt0.shk-=dt; if(nt0.life<=0) G.nets.splice(wI,1); }
  for(wI=G.mines.length-1;wI>=0;wI--){ var mn0=G.mines[wI]; if(mn0.arm>0) mn0.arm-=dt; }
  var i,j,k, pts=pathPx(G.map);
  if(G.state==='wave'){
    G.spawnT-=dt;
    if(G.spawnT<=0 && G.spawnIdx<G.queue.length){
      spawnEnemy(G.queue[G.spawnIdx]); G.spawnIdx++;
      G.spawnT=Math.max(.35, .9-G.wave*.015);
    }
  }
  if(G.state==='inter'){
    G.interT-=dt;
    if(G.interT<=0) beginWave();
  }
  /* враги */
  for(i=G.enemies.length-1;i>=0;i--){
    var e=G.enemies[i];
    if(e.poisonT>0 && !e.phase){ e.poisonT-=dt; e.hp-=e.poisonD*dt;
      if(e.hp<=0){ damage(e,0,e.x,e.y); continue; } }
    if(e.burnT>0 && !e.phase){ e.burnT-=dt; e.hp-=e.burnD*dt;
      if(e.hp<=0){ damage(e,0,e.x,e.y); continue; } }
    if(e.slowT>0) e.slowT-=dt;
    if(e.type==='jugg'){ e.slowT=0; e.slowF=1; } /* джаггернаут не замедляется */
    if(e.flash>0) e.flash-=dt;
    if(e.hitT>0) e.hitT-=dt*5;
    if(e.type==='healer'){
      e.hcd=(e.hcd===undefined?2.5:e.hcd)-dt;
      if(e.hcd<=0){ e.hcd=2.5;
        for(var h=0;h<G.enemies.length;h++){ var he=G.enemies[h];
          if(he!==e && he.hp<he.max && Math.hypot(he.x-e.x,he.y-e.y)<=75){
            he.hp=Math.min(he.max, he.hp+12); addFx(he.x,he.y-10,'+12','#7ddc4e'); } }
        G.fx.push({type:'ring', x:e.x, y:e.y, r:75, t:.4});
        beep(500,.08,'triangle',.02);
      }
    }
    if(e.type==='shield'){ e.shT-=dt; if(e.shT<=0){ e.shT=3; if(e.shV>0 && e.shV<e.shMax) e.shV=Math.min(e.shMax,e.shV+e.shMax*.22); } }
    if(e.type==='troll'){ e.rgT-=dt; if(e.rgT<=0){ e.rgT=1; if(e.hp<e.max && e.hp>0){ e.hp=Math.min(e.max,e.hp+e.max*.05); addFx(e.x,e.y-12,'+реген','#3f9e5f'); } } }
    if(e.type==='phantom'){ e.phT-=dt; if(e.phT<=0){ if(e.phase){ e.phase=false; e.phT=4; } else { e.phase=true; e.phT=1.6; G.fx.push({type:'ring',x:e.x,y:e.y,r:26,t:.4}); beep(300,.15,'sine',.03); } } }
    if(e.type==='tele' && e.stun<=0){ e.tpT-=dt; if(e.tpT<=0){ e.tpT=6.5; e.t+=.22; while(e.t>=1 && e.seg<pts.length-2){ e.t-=1; e.seg++; } G.fx.push({type:'ring',x:e.x,y:e.y,r:22,t:.35}); beep(980,.12,'triangle',.03); } }
    if(e.type==='cmd'){ e.buffT-=dt; if(e.buffT<=0){ e.buffT=2; var hb=false; for(var h2=0;h2<G.enemies.length;h2++){ var hc=G.enemies[h2]; if(hc!==e && Math.hypot(hc.x-e.x,hc.y-e.y)<=80){ hc.spdT=1.2; hb=true; } } if(hb){ G.fx.push({type:'ring',x:e.x,y:e.y,r:80,t:.4}); beep(440,.1,'sawtooth',.03); } } }
    if(e.type==='thief'){ e.phT-=dt; if(e.phT<=0){ if(e.phase){ e.phase=false; e.phT=5; } else { e.phase=true; e.phT=1.2; G.fx.push({type:'ring',x:e.x,y:e.y,r:22,t:.35}); beep(340,.12,'sine',.03); } }
      e.stT=(e.stT===undefined?4:e.stT)-dt;
      if(e.stT<=0){ e.stT=4; var stl=Math.min(G.coins, 6+G.wave);
        if(stl>0){ if(G.coop){G.coins2-=Math.ceil(stl/2);G.coins-=Math.floor(stl/2);}else{G.coins-=stl;} addFx(e.x,e.y-14,'кража -'+stl+' 💰','#7ddccf'); beep(620,.1,'sine',.03); } } }
    if(e.type==='dash'){ e.dashT-=dt; if(e.dashT<=0){ e.dashT=3; e.dashOn=.7; G.fx.push({type:'ring',x:e.x,y:e.y,r:16,t:.3}); } }
    if(e.dashOn>0) e.dashOn-=dt;
    if(e.spdT>0) e.spdT-=dt;
    if(e.blockT>0) e.blockT-=dt;
    if(e.fearT>0) e.fearT-=dt;
    if(G.puddles.length){ for(k=0;k<G.puddles.length;k++){ var pd2=G.puddles[k]; if(Math.hypot(e.x-pd2.x,e.y-pd2.y)<pd2.r){ e.slowF=Math.min(e.slowF||1, pd2.sl||.55); e.slowT=Math.max(e.slowT||0,.4); } } }
    if(G.nets.length){ for(k=0;k<G.nets.length;k++){ var nt2=G.nets[k]; if(Math.hypot(e.x-nt2.x,e.y-nt2.y)<16){ e.slowF=Math.min(e.slowF||1,.14); e.slowT=Math.max(e.slowT||0,2.2); nt2.shk=.3; if(nt2.wire){ e.hp-=nt2.wireD*dt; e.flash=Math.max(e.flash,.06); if(Math.random()<.08) sparks(e.x,e.y-8,1,'#b04040',40); if(e.hp<=0) damage(e,0); } } } }
    if(G.mines.length && e.stun<=0){ for(k=G.mines.length-1;k>=0;k--){ var mn1=G.mines[k]; if(mn1.arm>0) continue; if(Math.hypot(e.x-mn1.x,e.y-mn1.y)<16){ G.mines.splice(k,1); boomFx(mn1.x,mn1.y,46,true,false); boom(.12); beep(90,.25,'sawtooth',.06); for(j=G.enemies.length-1;j>=0;j--){ var ve=G.enemies[j]; if(Math.hypot(ve.x-mn1.x,ve.y-mn1.y)<=46+ve.r) damage(ve, mn1.dmg, mn1.x, mn1.y); } } } }
    if(G.walls.length && e.stun<=0 && !e.phase){
      for(k=0;k<G.walls.length;k++){
        var wl3=G.walls[k];
        if(wl3.hp>0 && Math.hypot(e.x-wl3.x, e.y-wl3.y)<17){
          e.blockT=.18; wl3.hp-=(9+e.max*.002)*dt; wl3.hitT=.25;
          if(Math.random()<.35) sparks(e.x-6, e.y-14, 1, '#cfa06a', 60);
          if(wl3.hp<=0){
            wl3.life=0; G.fx.push({type:'ring', x:wl3.x, y:wl3.y, r:42, t:.4});
            debris(wl3.x, wl3.y, 9, '#b0704a'); smoke(wl3.x, wl3.y, 3, 'rgba(150,120,90,.5)');
            beep(150,.2,'sawtooth',.05); boom(.12); for(var wq3=0;wq3<G.enemies.length;wq3++){ var we3=G.enemies[wq3];
              if(Math.hypot(we3.x-wl3.x, we3.y-wl3.y)<42) damage(we3, 8+wl3.max*.12, wl3.x, wl3.y); }
          }
          break;
        }
      }
      for(var kv=0;kv<G.vehicles.length;kv++){ var vv2=G.vehicles[kv];
        if(vv2.hp>0 && Math.hypot(e.x-vv2.x, e.y-vv2.y)<16){
          e.blockT=.18; vv2.hp-=(9+e.max*.002)*dt;
          if(Math.random()<.35) sparks(vv2.x-6, vv2.y-10, 1, '#cfa06a', 60);
          if(vv2.hp<=0){ boomFx(vv2.x,vv2.y,26,true,false); debris(vv2.x,vv2.y,7,'#555f4a'); beep(150,.2,'sawtooth',.05); G.vehicles.splice(kv,1); kv--; }
          break;
        }
      }
    }
    if(e.stun>0){ e.stun-=dt; }
    else if(e.blockT>0){ /* упёрся в баррикаду */ }
    else{
      if(!(e.seg>=0)){ e.seg=0; e.t=0; }
      if(e.seg>pts.length-2){ e.seg=pts.length-2; }
      if(!pts[e.seg] || !pts[e.seg+1]){ continue; }
      if(!isFinite(e.t)) e.t=0;
      var seg=pts[e.seg], nx=pts[e.seg+1];
      var dx=nx.x-seg.x, dy=nx.y-seg.y, L=Math.hypot(dx,dy);
      var spm=(e.slowT>0?e.slowF:1)*(e.dashOn>0?2.6:1)*(e.spdT>0?1.45:1);
      if(e.type==='berserk') spm*=(1+(1-Math.max(0,e.hp)/e.max)*1.3);
      if(e.fearT>0){ e.t-=e.spd*spm*dt/L; if(e.t<0){ if(e.seg>0){ e.seg--; e.t+=1; } else e.t=0; } }
      else e.t+=e.spd*spm*dt/L;
      if(e.t>=1){ e.t-=1; e.seg++;
        if(e.seg>=pts.length-1){
          G.lives-=ENEMY[e.type].dmg; G.enemies.splice(i,1); beep(120,.3,'sawtooth',.06);
          if(G.lives<=0){ G.lives=0; gameOver(); return; }
          continue;
        }
        seg=pts[e.seg]; nx=pts[e.seg+1]; dx=nx.x-seg.x; dy=nx.y-seg.y; L=Math.hypot(dx,dy);
      }
      e.wob+=dt*8;
      var kdec=Math.max(0,1-6*dt);
      e.ox*=kdec; e.oy*=kdec;
      e.x=seg.x+dx*e.t + Math.cos(e.wob)*3 + e.ox;
      e.y=seg.y+dy*e.t + Math.sin(e.wob*1.3)*3 + e.oy;
    }
  }
  /* башни */
  for(i=0;i<G.towers.length;i++){
    var tw=G.towers[i], def=T(tw.id), lv=def.lv[tw.lv];
    var cx=tw.c*TILE+16, cy=tw.r*TILE+16;
    if(tw.rec) tw.rec=Math.max(0,tw.rec-dt*5);
    if(tw.muz) tw.muz-=dt;
    if(tw.giftT!==undefined) tw.giftT-=dt;
    var mul=1; if(tw.isClone) mul*=.5; var auraC=1;
    if(!lv.inc && !lv.heal && !lv.buff){
      for(k=0;k<G.towers.length;k++){
        if(k===i) continue;
        var od=T(G.towers[k].id).lv[G.towers[k].lv];
        if(od.buff && Math.hypot(cx-(G.towers[k].c*TILE+16), cy-(G.towers[k].r*TILE+16))<=od.range) mul+=od.buff;
      if(od.aura && Math.hypot(cx-(G.towers[k].c*TILE+16), cy-(G.towers[k].r*TILE+16))<=od.range){ mul*=(1+od.aura); auraC*=od.auraCd; }
      }
    }
    tw.auraMul=mul; tw.auraCdMul=auraC;
    if(lv.inc){
      tw.farmT-=dt;
      if(tw.farmT<=0){ tw.farmT=lv.rate; var inc=Math.round(lv.inc*G.mode.cash*0.7); if(tw.own===1){G.coins2+=inc;}else{G.coins+=inc;} addFx(cx,cy-14,'+'+inc,'#ffd35c'); }
      continue;
    }
    if(lv.heal){
      tw.healT=(tw.healT||0)-dt;
      if(tw.healT<=0){ tw.healT=lv.rate;
        if(G.lives<G.mode.lives){ G.lives=Math.min(G.mode.lives, G.lives+lv.heal);
          addFx(cx,cy-14,'+'+lv.heal+' ❤','#7ee3ff'); beep(600,.08,'triangle',.03); }
      }
      continue;
    }
    if(tw.id==='mason' && lv.wallHp){
      tw.wallT=(tw.wallT===undefined?6:tw.wallT)-dt;
      if(tw.wallT<=0){
        var wOwn=false;
        for(k=0;k<G.walls.length;k++) if(G.walls[k].own===tw) wOwn=true;
        if(wOwn){ tw.wallT=2; }
        else{
          var bp=null, bProg=-1;
          for(k=0;k<pts.length-1;k++){
            var A2=pts[k], B2=pts[k+1], ddx2=B2.x-A2.x, ddy2=B2.y-A2.y, L2b=ddx2*ddx2+ddy2*ddy2||1;
            var tt2=Math.max(0,Math.min(1,((cx-A2.x)*ddx2+(cy-A2.y)*ddy2)/L2b));
            var px2=A2.x+ddx2*tt2, py2=A2.y+ddy2*tt2;
            if(Math.hypot(px2-cx,py2-cy)<=lv.range && k+tt2>bProg){ bProg=k+tt2; bp={x:px2,y:py2}; }
          }
          if(bp){
            var wc2=Math.floor(bp.x/TILE), wr2=Math.floor(bp.y/TILE), busy=false;
            for(k=0;k<G.walls.length;k++) if(G.walls[k].c===wc2 && G.walls[k].r===wr2) busy=true;
            if(!busy){
              G.walls.push({c:wc2, r:wr2, x:wc2*TILE+16, y:wr2*TILE+16, hp:lv.wallHp, max:lv.wallHp, life:20, hitT:0, own:tw});
              G.fx.push({type:'ring', x:bp.x, y:bp.y, r:26, t:.4});
              sparks(bp.x, bp.y-6, 6, '#cfa06a', 70);
              beep(240,.12,'square',.045);
              tw.wallT=lv.wallCd*auraC;
            } else tw.wallT=2.5;
          } else tw.wallT=3;
        }
      }
    }
    if(tw.id==='miner' && lv.mineCd){
      tw.mineT=(tw.mineT===undefined?3:tw.mineT)-dt;
      if(tw.mineT<=0){
        var mnOwn=0; for(k=0;k<G.mines.length;k++) if(G.mines[k].own===tw) mnOwn++;
        if(mnOwn>=lv.mineN){ tw.mineT=3; }
        else{
          var mp=null, mProg=-1;
          for(k=0;k<pts.length-1;k++){
            var A3=pts[k], B3=pts[k+1], ddx3=B3.x-A3.x, ddy3=B3.y-A3.y, L3=(ddx3*ddx3+ddy3*ddy3)||1;
            var t3=Math.max(0,Math.min(1,((cx-A3.x)*ddx3+(cy-A3.y)*ddy3)/L3));
            var px3=A3.x+ddx3*t3, py3=A3.y+ddy3*t3;
            if(Math.hypot(px3-cx,py3-cy)<=lv.range && k+t3>mProg){ mProg=k+t3; mp={x:px3,y:py3}; }
          }
          if(mp){
            var mBusy=false;
            for(k=0;k<G.mines.length;k++) if(Math.hypot(G.mines[k].x-mp.x,G.mines[k].y-mp.y)<20) mBusy=true;
            if(!mBusy){
              G.mines.push({x:mp.x,y:mp.y,dmg:lv.mineDmg,arm:.6,own:tw});
              G.fx.push({type:'ring',x:mp.x,y:mp.y,r:14,t:.35});
              sparks(mp.x,mp.y,3,'#8a5433',60); beep(180,.1,'square',.03);
              tw.mineT=lv.mineCd*auraC;
            } else tw.mineT=2;
          } else tw.mineT=3;
        }
      }
    }
    if(tw.id==='trapper' && lv.netCd){
      tw.netT=(tw.netT===undefined?2:tw.netT)-dt;
      if(tw.netT<=0){
        var ntOwn=0; for(k=0;k<G.nets.length;k++) if(G.nets[k].own===tw) ntOwn++;
        if(ntOwn>=lv.netN){ tw.netT=3; }
        else{
          var np=null, nProg=-1;
          for(k=0;k<pts.length-1;k++){
            var A4=pts[k], B4=pts[k+1], ddx4=B4.x-A4.x, ddy4=B4.y-A4.y, L4=(ddx4*ddx4+ddy4*ddy4)||1;
            var t4=Math.max(0,Math.min(1,((cx-A4.x)*ddx4+(cy-A4.y)*ddy4)/L4));
            var px4=A4.x+ddx4*t4, py4=A4.y+ddy4*t4;
            if(Math.hypot(px4-cx,py4-cy)<=lv.range && k+t4>nProg){ nProg=k+t4; np={x:px4,y:py4}; }
          }
          if(np){
            var nBusy=false;
            for(k=0;k<G.nets.length;k++) if(Math.hypot(G.nets[k].x-np.x,G.nets[k].y-np.y)<20) nBusy=true;
            if(!nBusy){
              G.nets.push({x:np.x,y:np.y,life:9,shk:0,own:tw});
              G.fx.push({type:'ring',x:np.x,y:np.y,r:16,t:.35});
              beep(340,.1,'triangle',.03);
              tw.netT=lv.netCd*auraC;
            } else tw.netT=2;
          } else tw.netT=3;
        }
      }
    }
    if(tw.id==='saper' && lv.netCd){
      tw.netT=(tw.netT===undefined?2:tw.netT)-dt;
      if(tw.netT<=0){
        var sOwn=0; for(k=0;k<G.nets.length;k++) if(G.nets[k].own===tw) sOwn++;
        if(sOwn>=lv.netN){ tw.netT=3; }
        else{
          var wp9=null, wProg=-1;
          for(k=0;k<pts.length-1;k++){
            var A9=pts[k], B9=pts[k+1], ddx9=B9.x-A9.x, ddy9=B9.y-A9.y, L9=(ddx9*ddx9+ddy9*ddy9)||1;
            var t9=Math.max(0,Math.min(1,((cx-A9.x)*ddx9+(cy-A9.y)*ddy9)/L9));
            var px9=A9.x+ddx9*t9, py9=A9.y+ddy9*t9;
            if(Math.hypot(px9-cx,py9-cy)<=lv.range && k+t9>wProg){ wProg=k+t9; wp9={x:px9,y:py9}; }
          }
          if(wp9){
            var wBusy=false;
            for(k=0;k<G.nets.length;k++) if(Math.hypot(G.nets[k].x-wp9.x,G.nets[k].y-wp9.y)<20) wBusy=true;
            if(!wBusy){
              G.nets.push({x:wp9.x,y:wp9.y,life:12,shk:0,own:tw,wire:true,wireD:lv.wireDmg});
              G.fx.push({type:'ring',x:wp9.x,y:wp9.y,r:16,t:.35});
              sparks(wp9.x,wp9.y,4,'#b8b8b8',60); beep(300,.12,'square',.03);
              tw.netT=lv.netCd*auraC;
            } else tw.netT=2;
          } else tw.netT=3;
        }
      }
    }
    if(tw.id==='militarybase' && lv.vehCd){
      tw.vehT=(tw.vehT===undefined?4:tw.vehT)-dt;
      if(tw.vehT<=0){
        tw.vehT=lv.vehCd*auraC;
        if(G.vehicles.length<4){
          var vs=VEH[lv.vehTier];
          G.vehicles.push({tier:lv.vehTier, seg:0, t:0, x:pts[0].x, y:pts[0].y, cd:.3, aimA:0, life:vs.life, hp:vs.hp, max:vs.hp, spd:vs.spd});
          G.fx.push({type:'ring',x:pts[0].x,y:pts[0].y,r:22,t:.4});
          sparks(pts[0].x,pts[0].y,6,'#ffd35c',90); beep(160,.3,'sawtooth',.05);
        }
      }
    }
        if(tw.id==='hypeng' && lv.turDmg){
      tw.turT=(tw.turT===undefined?1.2:tw.turT)-dt;
      tw.turMuz=Math.max(0,(tw.turMuz||0)-dt);
      var tgE=null, tgP=-1;
      for(var tq=0;tq<G.enemies.length;tq++){ var te2=G.enemies[tq];
        var td2=Math.hypot(te2.x-cx,te2.y-cy); if(td2<=lv.turRange){ var pr=enemyTarget(te2); if(pr>tgP){ tgP=pr; tgE=te2; } } }
      if(tgE){
        tw.turA=Math.atan2(tgE.y-cy,tgE.x-cx);
        if(tw.turT<=0){ tw.turT=lv.turRate*auraC;
          var tscL=1+tw.lv*.12;
          var tx=cx+23+Math.cos(tw.turA)*17*tscL, ty=tw.r*TILE+18+Math.sin(tw.turA)*17*tscL;
          tw.turMuz=.09;
          var bdx=tgE.x-tx, bdy=tgE.y-ty, bl=Math.hypot(bdx,bdy)||1, bspd=420;
          G.bullets.push({x:tx,y:ty,tgt:tgE,spd:bspd,dmg:lv.turDmg,kind:'shot',own:tw,
            st:{sh:'zap',c:'140,230,255',s:1.4},rot:Math.random()*6.28,
            slow:0,slowT:0,poison:0,poisonT:0,burn:0,burnT:0,pierce:0,hit:[],
            knockEvery:0,knockPx:25,goo:0,gooT:4,gooDps:0,gooSlow:.35,infect:0,
            vx:bdx/bl*bspd, vy:bdy/bl*bspd, trail:8});
          G.fx.push({type:'ring',x:tx,y:ty,r:7,t:.18,col:'#9fdcff'});
          shootSfx('hypeng');
        }
      }
    }
    if(tw.id==='hypmech' && lv.grenDmg){
      tw.grT=(tw.grT===undefined?20:tw.grT)-dt;
      if(tw.grT<=0){
        tw.grT=lv.grenCd*auraC;
        var gc=null, gmd=1e9;
        for(var gj=G.enemies.length-1;gj>=0;gj--){ var ge2=G.enemies[gj];
          var gd2=Math.hypot(ge2.x-cx,ge2.y-cy); if(gd2<=lv.range && gd2<gmd){ gmd=gd2; gc=ge2; } }
        if(gc){
          addFx(gc.x,gc.y-26,'РАКЕТА!','#ff9a3c'); beep(110,.35,'sawtooth',.06);
          G.fx.push({type:'ring',x:gc.x,y:gc.y,r:lv.grenR,t:.5,col:'#ff9a3c'});
          sparks(gc.x,gc.y,10,'#ff9a3c',120);
          for(gj=G.enemies.length-1;gj>=0;gj--){ var ge3=G.enemies[gj];
            if(Math.hypot(ge3.x-gc.x,ge3.y-gc.y)<=lv.grenR) damage(ge3, lv.grenDmg, gc.x, gc.y); }
        } else tw.grT=2;
      }
    }
    if(tw.id==='omega' && lv.napalm){
      tw.napT=(tw.napT===undefined?6:tw.napT)-dt;
      if(tw.napT<=0){
        tw.napT=lv.napalmCd*auraC;
        var oc=null, omd=1e9;
        for(var oj=G.enemies.length-1;oj>=0;oj--){ var oe2=G.enemies[oj];
          var od2=Math.hypot(oe2.x-cx,oe2.y-cy); if(od2<=lv.range && od2<omd){ omd=od2; oc=oe2; } }
        if(oc){
          G.fx.push({type:'ring',x:oc.x,y:oc.y,r:60,t:.5,col:'#ff7a2a'});
          addFx(oc.x,oc.y-26,'НАПАЛМ!','#ff7a2a'); beep(90,.4,'sawtooth',.06);
          for(oj=G.enemies.length-1;oj>=0;oj--){ var oe3=G.enemies[oj];
            if(Math.hypot(oe3.x-oc.x,oe3.y-oc.y)<=60){
              oe3.burnD=Math.max(oe3.burnD||0,lv.napalmD); oe3.burnT=Math.max(oe3.burnT||0,lv.napalmT);
              damage(oe3, lv.napalm, oc.x, oc.y);
            } }
        }
      }
    }
    if(tw.id==='lumber' && lv.whirlCd){
      tw.whirlT=(tw.whirlT===undefined?5:tw.whirlT)-dt;
      if(tw.whirlT<=0){
        tw.whirlT=lv.whirlCd*auraC; var wHit=0;
        for(j=G.enemies.length-1;j>=0;j--){ var le=G.enemies[j];
          if(Math.hypot(le.x-cx,le.y-cy)<=lv.range){
            damage(le, lv.whirlDmg, cx, cy);
            if(le.type!=='boss'){ le.t-=.3; while(le.t<0){ if(le.seg>0){ le.seg--; le.t+=1; } else { le.t=0; break; } } }
            wHit++;
          } }
        if(wHit){ G.fx.push({type:'ring',x:cx,y:cy,r:lv.range,t:.5}); beep(160,.2,'sawtooth',.05); }
      }
    }
    if(tw.id==='chef' && lv.panCd){
      tw.panT=(tw.panT===undefined?4:tw.panT)-dt;
      if(tw.panT<=0){
        tw.panT=lv.panCd*auraC; var pHit=0;
        for(j=G.enemies.length-1;j>=0;j--){ var pe=G.enemies[j];
          if(Math.hypot(pe.x-cx,pe.y-cy)<=lv.range*.8){
            damage(pe, lv.panDmg, cx, cy); pe.stun=Math.max(pe.stun,.8); pHit++;
          } }
        if(pHit){ G.fx.push({type:'ring',x:cx,y:cy,r:lv.range*.8,t:.4}); beep(680,.12,'square',.05); }
      }
    }
    if(tw.id==='paladin' && lv.holyCd){
      tw.holyT=(tw.holyT===undefined?4:tw.holyT)-dt;
      if(tw.holyT<=0){
        tw.holyT=lv.holyCd*auraC; var hHit=0;
        for(j=G.enemies.length-1;j>=0;j--){ var he2=G.enemies[j];
          if(Math.hypot(he2.x-cx,he2.y-cy)<=lv.range*.85){ damage(he2, lv.holyDmg, cx, cy); hHit++; } }
        if(hHit){ G.fx.push({type:'ring',x:cx,y:cy,r:lv.range*.85,t:.55}); sparks(cx,cy-10,8,'#ffe08a',140); beep(880,.25,'triangle',.05); }
      }
    }
    if((tw.id==='mettaton'||tw.id==='mettaton_neo') && lv.discoCd){
      tw.discoT=(tw.discoT===undefined?lv.discoCd-3:tw.discoT)-dt;
      if(tw.discoT<=0){
        tw.discoT=lv.discoCd*auraC; var dHit=0;
        for(j=G.enemies.length-1;j>=0;j--){ var de=G.enemies[j];
          if(Math.hypot(de.x-cx,de.y-cy)<=lv.range){ damage(de, lv.discoDmg, cx, cy); de.flash=.3; dHit++; } }
        if(dHit){ G.fx.push({type:'ring',x:cx,y:cy,r:lv.range,t:.6,col:'#ff3bd4'}); sparks(cx,cy-12,14,'#ff3bd4',170); beep(440,.3,'square',.06); beep(660,.25,'sawtooth',.05); }
      }
    }
    if(tw.id==='mettaton_neo' && lv.heelCd){
      tw.heelT=(tw.heelT===undefined?lv.heelCd-15:tw.heelT)-dt;
      if(tw.heelT<=0){
        tw.heelT=lv.heelCd*auraC; var ht=null, htd=1e9;
        for(j=G.enemies.length-1;j>=0;j--){ var he2=G.enemies[j];
          var hd2=Math.hypot(he2.x-cx,he2.y-cy); if(hd2<=lv.range && hd2<htd){ htd=hd2; ht=he2; } }
        if(ht){
          G.bullets.push({x:cx,y:cy-16,tx:ht.x,ty:ht.y,tgt:ht,spd:640,dmg:lv.heelDmg,splash:85,kind:'bomb',heel:true,rocket:true,h:0,vz:0,grav:0,tt:0,rot:0,stun:0});
          addFx(cx,cy-42,'ОУ ЕС!','#ff5ce0');
          beep(880,.12,'square',.06); beep(1170,.3,'sawtooth',.05);
        }
      }
    }
    if(tw.id==='spirit' && lv.stormCd){
      tw.stormT=(tw.stormT===undefined?lv.stormCd-4:tw.stormT)-dt;
      if(tw.stormT<=0){
        tw.stormT=lv.stormCd*auraC; var sHit=0;
        for(j=G.enemies.length-1;j>=0;j--){ var sw2=G.enemies[j];
          if(Math.hypot(sw2.x-cx,sw2.y-cy)<=lv.range){ damage(sw2, lv.stormDmg, cx, cy); sw2.flash=.3; sw2.slowF=Math.min(sw2.slowF||1,.4); sw2.slowT=Math.max(sw2.slowT||0,2.5); sHit++; } }
        if(sHit){ G.fx.push({type:'ring',x:cx,y:cy,r:lv.range,t:.6,col:'#9fe8ff'}); sparks(cx,cy-12,12,'#9fe8ff',150); beep(660,.3,'sine',.05); beep(880,.25,'triangle',.04); }
      }
    }
    if(tw.id==='krampus' && lv.fearCd){
      tw.fearCd2=(tw.fearCd2===undefined?4:tw.fearCd2)-dt;
      if(tw.fearCd2<=0){
        tw.fearCd2=lv.fearCd; var fHit=0;
        for(j=G.enemies.length-1;j>=0;j--){ var fe=G.enemies[j];
          if(fe.type!=='boss' && Math.hypot(fe.x-cx,fe.y-cy)<=lv.range){ fe.fearT=1.6; fHit++; } }
        if(fHit){ G.fx.push({type:'ring',x:cx,y:cy,r:lv.range,t:.5}); beep(95,.4,'sawtooth',.06); }
      }
    }
    if(tw.id==='mango' && lv.mangoCd){
      tw.mangoT=(tw.mangoT===undefined?lv.mangoCd-4:tw.mangoT)-dt;
      if(tw.mangoT<=0){
        tw.mangoT=lv.mangoCd*auraC; var mt=null, mtd=1e9;
        for(j=G.enemies.length-1;j>=0;j--){ var me2=G.enemies[j];
          var md2=Math.hypot(me2.x-cx,me2.y-cy); if(md2<=lv.range && md2<mtd){ mtd=md2; mt=me2; } }
        if(mt){
          G.bullets.push({x:cx,y:cy-14,tx:mt.x,ty:mt.y,tgt:mt,spd:250,dmg:lv.mangoDmg,splash:70,kind:'bomb',mango:true,h:0,vz:.5*1000*1.05,grav:1000,tt:0,rot:Math.random()*6.28,stun:0});
          if(((S.skinEq||{})['mango']==='goldmango')){
            addFx(cx,cy-34,'ДЕНЬГИ!','#ffd35c');
            beep(1568,.07,'square',.05);
            setTimeout(function(){ beep(2093,.07,'square',.045); },70);
            setTimeout(function(){ beep(2637,.09,'square',.04); },150);
          } else {
            addFx(cx,cy-34,'МАНГО!','#ffb13a');
            beep(520,.16,'square',.06); beep(390,.22,'triangle',.05);
          }
        }
      }
    }
    if(lv.divK && !tw.isClone){
      tw.divT=(tw.divT===undefined?1:tw.divT)-dt;
      if(tw.divT<=0){ tw.divT=1;
        if((tw.divCnt||0)>=lv.divK){
          var dirs=[[1,0],[-1,0],[0,1],[0,-1]], di;
          for(di=0;di<4;di++){
            var nc=tw.c+dirs[di][0], nr=tw.r+dirs[di][1];
            if(canBuild(nc,nr)){
              if((tw.clones||0)>=lv.divMax) break;
              G.towers.push({id:'slime',c:nc,r:nr,lv:tw.lv,cd:0,isClone:true,life:lv.divLife,parent:tw});
              tw.clones=(tw.clones||0)+1; tw.divCnt=0;
              G.fx.push({type:'ring',x:nc*TILE+16,y:nr*TILE+16,r:18,t:.4,col:'#7ef29a'});
              sparks(nc*TILE+16,nr*TILE+16,6,'#7ef29a',70);
              beep(520,.15,'square',.04);
              break;
            }
          }
        }
      }
    }
    if(lv.stun){
      tw.stunT-=dt;
      if(tw.stunT<=0){
        tw.stunT=lv.stun; var hitAny=false;
        for(j=0;j<G.enemies.length;j++){ var en=G.enemies[j];
          if(Math.hypot(en.x-cx,en.y-cy)<=lv.range){ en.stun=Math.max(en.stun,1.2); hitAny=true; } }
        if(hitAny){ G.fx.push({type:'ring', x:cx, y:cy, r:lv.range, t:.5}); beep(150,.35,'triangle',.05); }
      }
    }
    if(tw.id==='soldat' && lv.grenCd){
      tw.grenT=(tw.grenT===undefined?lv.grenCd-4:tw.grenT)-dt;
      if(tw.grenT<=0){
        tw.grenT=lv.grenCd*auraC; var gn=null, gP=-1;
        for(j=0;j<G.enemies.length;j++){ var ge=G.enemies[j];
          if(Math.hypot(ge.x-cx,ge.y-cy)<=lv.range){ var gp=enemyTarget(ge); if(gp>gP){ gP=gp; gn=ge; } } }
        if(gn){
          G.fx.push({type:'ring',x:gn.x,y:gn.y,r:lv.grenR,t:.45});
          sparks(gn.x,gn.y,10,'#ffd35c',150); beep(120,.25,'sawtooth',.06); boom(.12);
          for(j=G.enemies.length-1;j>=0;j--){ var ge2=G.enemies[j];
            if(Math.hypot(ge2.x-gn.x,ge2.y-gn.y)<=lv.grenR) damage(ge2, lv.grenDmg, gn.x, gn.y); }
        }
      }
    }
    if(tw.id==='noobfrozen' && lv.frostCd){
      tw.frostT2=(tw.frostT2===undefined?4:tw.frostT2)-dt;
      if(tw.frostT2<=0){
        tw.frostT2=lv.frostCd; var fn=null, fPro=-1;
        for(j=0;j<G.enemies.length;j++){ var fe=G.enemies[j];
          if(Math.hypot(fe.x-cx,fe.y-cy)<=lv.range){ var pp=enemyTarget(fe); if(pp>fPro){ fPro=pp; fn=fe; } } }
        if(fn){ fn.stun=Math.max(fn.stun,lv.frostT);
          G.fx.push({type:'ring',x:cx,y:cy,r:lv.range,t:.5,col:'#9fd8ff'});
          G.fx.push({type:'ring',x:fn.x,y:fn.y,r:20,t:.6,col:'#9fd8ff'});
          sparks(fn.x,fn.y,8,'#9fd8ff',80); beep(760,.25,'triangle',.05); }
      }
    }
    if(tw.life!==undefined){ tw.life-=dt; if(tw.life<=0){ sparks(cx,cy,8,'#7ef29a',90); if(tw.parent) tw.parent.clones=Math.max(0,(tw.parent.clones||1)-1); G.towers.splice(i,1); i--; continue; } }
    if(lv.buff || tw.id==='saper'){ continue; }
    var pri=tw.pri||'first', best=null, bestP=pri==='near'?Infinity:-1;
    for(j=0;j<G.enemies.length;j++){
      var e2=G.enemies[j];
      if(Math.hypot(e2.x-cx,e2.y-cy)<=lv.range){
        if(pri==='strong'){ if(best===null||e2.hp>bestP){ bestP=e2.hp; best=e2; } }
        else if(pri==='near'){ var nd2=Math.hypot(e2.x-cx,e2.y-cy); if(nd2<bestP){ bestP=nd2; best=e2; } }
        else { var p=enemyTarget(e2); if(p>bestP){ bestP=p; best=e2; } }
      }
    }
    if(best){
      var tA=Math.atan2(best.y-cy,best.x-cx);
      if(tw.aimA===undefined) tw.aimA=tA;
      var dA=tA-tw.aimA; if(dA>Math.PI) dA-=2*Math.PI; if(dA<-Math.PI) dA+=2*Math.PI;
      tw.aimA+=dA*Math.min(1,dt*14); tw.lastTgt=performance.now();
    }
    tw.cd-=dt; if(tw.cd>0) continue;
    if(best){
      tw.cd=lv.rate*auraC; var gift=(tw.id==='santa'&&(tw.giftT===undefined||tw.giftT<=0)); if(gift) tw.giftT=15;
      tw.rec=1; tw.muz=.09;
      if(lv.chain){
        var targets=[best], cur=best;
        for(k=0;k<lv.chain-1;k++){
          var nb=null, nd=70;
          for(j=0;j<G.enemies.length;j++){ var ec=G.enemies[j];
            if(targets.indexOf(ec)<0){ var d=Math.hypot(ec.x-cur.x,ec.y-cur.y); if(d<nd){ nd=d; nb=ec; } } }
          if(!nb) break; targets.push(nb); cur=nb;
        }
        var bx=cx,by=cy;
        for(k=0;k<targets.length;k++){
          sparks(targets[k].x,targets[k].y,4,'#7ee3ff',120);
          damage(targets[k], lv.dmg*mul, cx, cy);
          var tk=targets[k];
          if(lv.slow){ tk.slowF=Math.min(tk.slowF||1,lv.slow); tk.slowT=Math.max(tk.slowT||0,lv.slowT); }
          if(lv.poison){ tk.poisonD=Math.max(tk.poisonD||0,lv.poison); tk.poisonT=Math.max(tk.poisonT||0,lv.poisonT); }
          if(lv.burn){ tk.burnD=Math.max(tk.burnD||0,lv.burn); tk.burnT=Math.max(tk.burnT||0,lv.burnT); }
          G.fx.push({type:'bolt', x1:bx, y1:by, x2:tk.x, y2:tk.y, t:.12});
          bx=targets[k].x; by=targets[k].y;
        }
        beep(1100,.06,'sawtooth',.03);
      } else if(lv.splash){
        var bdd=Math.hypot(best.x-cx,best.y-cy), bT=Math.max(.4,Math.min(1.2,bdd/260*1.8));
        var bomSpd=Math.max(140,Math.min(430,bdd/bT));
        G.bullets.push({x:cx,y:cy,tx:best.x,ty:best.y,tgt:best,spd:bomSpd,dmg:lv.dmg*mul*(gift?2.4:1),splash:lv.splash,
          slow:lv.slow||0,slowT:lv.slowT||0,poison:lv.poison||0,poisonT:lv.poisonT||0,
          burn:lv.burn||0,burnT:lv.burnT||0,kind:'bomb',
          h:0, vz:.5*1000*bT, grav:1000, tt:0, rot:Math.random()*6.28, stun:0, pud:def.id==='snowman'?1:0});
        if(gift){ G.fx.push({type:'ring',x:best.x,y:best.y,r:26,t:.4}); beep(760,.2,'triangle',.05); }
        beep(220,.08,'square',.04);
      } else {
        var shots=lv.multi||1, m;
        var elfTg=[best];
        if(def.id==='elf'){
          elfTg=[]; var cand=[];
          for(j=0;j<G.enemies.length;j++){ var ef2=G.enemies[j]; if(Math.hypot(ef2.x-cx,ef2.y-cy)<=lv.range) cand.push(ef2); }
          cand.sort(function(p1,p2){ return (enemyTarget(p2)-enemyTarget(p1)) || (p1.hp-p2.hp); });
          elfTg=cand.slice(0,3); if(!elfTg.length) elfTg=[best];
          shots=elfTg.length;
        }
        for(m=0;m<shots;m++){
          var bt=(elfTg[m]||best);
          var bdx=bt.x-cx+(Math.random()*16-8), bdy=bt.y-cy+(Math.random()*12-6),
              bl=Math.hypot(bdx,bdy)||1, bspd=lv.pierce?760:340;
          G.bullets.push({x:cx+(Math.random()*10-5),y:cy+(Math.random()*8-4),tgt:bt,spd:bspd,dmg:lv.dmg*mul,kind:'shot',own:tw,
          st:(ASTYLE[def.id]||null), rot:Math.random()*6.28,
            slow:lv.slow||0,slowT:lv.slowT||0,poison:lv.poison||0,poisonT:lv.poisonT||0,
            burn:lv.burn||0,burnT:lv.burnT||0, pierce:lv.pierce||0, hit:[],
            knockEvery:lv.knockEvery||0, knockPx:lv.knockPx||25, goo:lv.goof||0, gooT:lv.gooT||4, gooDps:lv.gooDps||0, gooSlow:lv.gooSlow||.35, infect:lv.infect||0,
            vx:bdx/bl*bspd, vy:bdy/bl*bspd,
            trail: lv.pierce? '190,220,255' : (lv.burn? '255,150,80' : (lv.poison? '150,240,120' : (lv.slow? '170,230,255':'255,255,255')))});
          if(def.id==='elf') sparks(bt.x,bt.y,2,'#7ddc6e',80);
        }
        sparks(cx,cy-6,3,'#ffe9a8',70);
        shootSfx(def.id);
        if(def.id==='rail'){
          var ra=Math.atan2(best.y-cy,best.x-cx);
          G.fx.push({type:'beam', x1:cx+Math.cos(ra)*10, y1:cy-8+Math.sin(ra)*10,
            x2:cx+Math.cos(ra)*lv.range, y2:cy-8+Math.sin(ra)*lv.range, t:.22});
          }
      }
    }
  }
  /* машины военной базы: сами едут на врагов */
  for(i=G.vehicles.length-1;i>=0;i--){
    var v=G.vehicles[i], vs=VEH[v.tier];
    v.life-=dt;
    if(v.life<=0){ boomFx(v.x,v.y,34,true,false); boom(.12); debris(v.x,v.y,8,'#555f4a'); beep(120,.25,'sawtooth',.05); G.vehicles.splice(i,1); continue; }
    /* выбор цели: приоритетная в радиусе огня или ближайшая для погони */
    var vt=null, vtp=-1, bestD=Infinity, near=null;
    for(j=0;j<G.enemies.length;j++){ var we=G.enemies[j];
      var dq=Math.hypot(we.x-v.x,we.y-v.y);
      if(dq<bestD){ bestD=dq; near=we; }
      if(dq<=vs.range){ var vp=enemyTarget(we); if(vp>vtp){ vtp=vp; vt=we; } }
    }
    if(vt){
      /* враг в радиусе: стоим и бьём */
      v.aimA=Math.atan2(vt.y-v.y,vt.x-v.x);
      v.cd-=dt;
      if(v.cd<=0){
        v.cd=vs.rate;
        if(vs.melee){ damage(vt,vs.dmg); sparks(vt.x,vt.y-8,5,v.tier===6?'#7ee36a':'#ffd35c',80); beep(110,.08,'square',.03); } else if(vs.splash){
          G.bullets.push({x:v.x,y:v.y-8,tx:vt.x,ty:vt.y,tgt:vt,spd:380,dmg:vs.dmg,splash:vs.splash,kind:'bomb',h:0,vz:.5*1000*.9,grav:1000,tt:0,rot:Math.random()*6.28,stun:0});
          beep(150,.12,'square',.04);
        } else {
          var vdx=vt.x-v.x, vdy=vt.y-v.y, vl=Math.hypot(vdx,vdy)||1;
          G.bullets.push({x:v.x,y:v.y-8,tgt:vt,spd:340,dmg:vs.dmg,kind:'shot',st:null,rot:Math.random()*6.28,hit:[],vx:vdx/vl*340,vy:vdy/vl*340,trail:'220,255,220'});
          beep(480,.06,'square',.03);
        }
        sparks(v.x,v.y-6,2,'#ffd35c',60);
      }
    } else if(near){
      /* врагов в радиусе нет: едем к ближайшему врагу */
      var dxE=near.x-v.x, dyE=near.y-v.y, dL=Math.hypot(dxE,dyE)||1;
      if(dL>26){
        v.x+=dxE/dL*vs.spd*dt; v.y+=dyE/dL*vs.spd*dt;
        v.aimA=Math.atan2(dyE,dxE);
      }
      v.cd=Math.max(0,v.cd-dt);
    } else {
      /* врагов нет: стоим на месте */
      v.cd=Math.max(0,v.cd-dt);
    }
    /* не выезжаем за карту */
    if(v.x<12) v.x=12; if(v.x>628) v.x=628;
    if(v.y<12) v.y=12; if(v.y>436) v.y=436;
  }
  /* пули: физика дуг для бомб, пробитие для болтов */
  for(i=G.bullets.length-1;i>=0;i--){
    var b=G.bullets[i];
    if(b.kind==='bomb'){
      if(b.tgt && G.enemies.indexOf(b.tgt)>=0){ b.tx=b.tgt.x; b.ty=b.tgt.y; }
      var ddx=b.tx-b.x, ddy=b.ty-b.y, dd=Math.hypot(ddx,ddy)||1;
      var stp=b.spd*dt;
      if(dd<=stp){ b.x=b.tx; b.y=b.ty; }
      else { b.x+=ddx/dd*stp; b.y+=ddy/dd*stp; }
      b.tt+=dt;
      if(b.rocket){ b.rot=Math.atan2(ddy,ddx); }
      else { b.h+=b.vz*dt; b.vz-=b.grav*dt; b.rot+=dt*9; }
      if(b.tt>.06 && b.tt%.05<dt) part(b.x, b.y-b.h*.55, (Math.random()-.5)*24, (Math.random()-.5)*24,
        .32, b.heel?(Math.random()<.5?'#ff5ce0':'#ff9ae8'):(Math.random()<.5?'#ff9a5a':'#ffb87a'), b.heel?3.2:2.5, {g:-60,dr:2,kind:'smoke'});
      if(b.rocket && b.tt%.03<dt) part(b.x-Math.cos(b.rot)*13, b.y-Math.sin(b.rot)*13,
        -Math.cos(b.rot)*(110+Math.random()*40)+(Math.random()-.5)*26, -Math.sin(b.rot)*(110+Math.random()*40)+(Math.random()-.5)*26,
        .3, Math.random()<.4?'#ffd35c':(Math.random()<.5?'#ff5ce0':'#ff9ae8'), 3, {dr:2,kind:'spark',glow:1});
      var grounded=b.h<=0;
      if(grounded){ b.h=0; b.vz=0; }
      if((grounded && dd<10) || dd<6){
        G.bullets.splice(i,1);
        boomFx(b.tx,b.ty,b.splash,b.splash>70,b.splash>60);
        for(j=G.enemies.length-1;j>=0;j--){
          var ee=G.enemies[j];
          if(Math.hypot(ee.x-b.tx, ee.y-b.ty)<=b.splash+ee.r){
            if(b.slow){ ee.slowF=Math.min(ee.slowF||1,b.slow); ee.slowT=Math.max(ee.slowT||0,b.slowT); }
            if(b.poison){ ee.poisonD=Math.max(ee.poisonD||0,b.poison); ee.poisonT=Math.max(ee.poisonT||0,b.poisonT); }
            if(b.burn){ ee.burnD=Math.max(ee.burnD||0,b.burn); ee.burnT=Math.max(ee.burnT||0,b.burnT); }
            damage(ee, b.dmg, b.tx, b.ty, b.crack);
          }
        }
        if(b.stun) for(j=G.enemies.length-1;j>=0;j--){ var es2=G.enemies[j]; if(Math.hypot(es2.x-b.tx, es2.y-b.ty)<=b.splash+es2.r) es2.stun=Math.max(es2.stun,b.stun); }
        if(b.pud) G.puddles.push({x:b.tx,y:b.ty,life:4,r:30});
        beep(120,.2,'sawtooth',.05);
      }
      continue;
    }
    var tg=b.tgt;
    if(tg && G.enemies.indexOf(tg)<0) tg=b.tgt=null;
    if(tg){ var dx2=tg.x-b.x, dy2=tg.y-b.y, d2=Math.hypot(dx2,dy2)||1;
      b.vx=dx2/d2*b.spd; b.vy=dy2/d2*b.spd; }
    b.x+=b.vx*dt; b.y+=b.vy*dt;
    b.life=(b.life===undefined?1.1:b.life)-dt;
    if(b.life<=0 || b.x<-20 || b.x>660 || b.y<-20 || b.y>468){ G.bullets.splice(i,1); continue; }
    for(j=G.enemies.length-1;j>=0;j--){
      var en2=G.enemies[j];
      if(b.hit.indexOf(en2)>=0) continue;
      if(Math.hypot(en2.x-b.x,en2.y-b.y)<en2.r+5){
        if(b.slow){ en2.slowF=Math.min(en2.slowF||1,b.slow); en2.slowT=Math.max(en2.slowT||0,b.slowT); }
        if(b.poison){ en2.poisonD=Math.max(en2.poisonD||0,b.poison); en2.poisonT=Math.max(en2.poisonT||0,b.poisonT); }
        if(b.burn){ en2.burnD=Math.max(en2.burnD||0,b.burn); en2.burnT=Math.max(en2.burnT||0,b.burnT); }
        if(b.stun){ en2.stun=Math.max(en2.stun,b.stun); }
        damage(en2, b.dmg, b.x, b.y, b.crack);
        if(b.goo) G.puddles.push({x:en2.x, y:en2.y, life:b.gooT||4, r:34, sl:b.gooSlow||.35, dot:b.gooDps||0, tk:0});
        if(b.infect) en2.infect=1;
        if(b.knockEvery && b.own && en2.type!=='boss'){
          b.own.kn=(b.own.kn||0)+1;
          if(b.own.kn%b.knockEvery===0){
            var kbl=Math.hypot(b.vx,b.vy)||1;
            en2.ox-=b.vx/kbl*(b.knockPx||25); en2.oy-=b.vy/kbl*(b.knockPx||25)*.6;
            en2.flash=.4; G.fx.push({type:'ring',x:en2.x,y:en2.y,r:16,t:.3,col:'#c9a05a'}); beep(120,.12,'square',.04);
          }
        }
        if(b.own && b.own.id==='broken' && en2.type!=='boss'){
          b.own.bkn=(b.own.bkn||0)+1;
          if(b.own.bkn%(T('broken').lv[b.own.lv].brokenEvery||5)===0){
            en2.fearT=Math.max(en2.fearT||0, T('broken').lv[b.own.lv].brokenT||3);
            en2.flash=.45;
            G.fx.push({type:'ring',x:en2.x,y:en2.y,r:18,t:.4,col:'#8a3b3b'});
            beep(160,.2,'square',.05);
          }
        }
        if(b.pierce>0){
          b.pierce--; b.hit.push(en2);
          var nb=null, nd=100, dv=Math.hypot(b.vx,b.vy)||1;
          for(k=0;k<G.enemies.length;k++){ var ec=G.enemies[k];
            if(b.hit.indexOf(ec)>=0) continue;
            var ex=ec.x-b.x, ey=ec.y-b.y;
            if((ex*b.vx+ey*b.vy)/dv>0){ var de=Math.hypot(ex,ey); if(de<nd){ nd=de; nb=ec; } } }
          b.tgt=nb;
        } else G.bullets.splice(i,1);
        break;
      }
    }
  }
  for(i=G.fx.length-1;i>=0;i--){ G.fx[i].t-=dt; if(G.fx[i].t<=0) G.fx.splice(i,1); }
  updateParts(dt);
}
function damage(e,dmg,sx,sy,crack){
  if(e.type==='armored' && dmg>0) dmg*=.45;
  if(e.phase && dmg>0){ e.flash=.08; sparks(e.x,e.y-10,2,'#b8c4ff',50); return; }
  if(e.type==='shield' && dmg>0 && e.shV>0){
    if(crack){ e.shV=0; G.fx.push({type:'ring',x:e.x,y:e.y,r:26,t:.4}); sparks(e.x,e.y-8,10,'#9ad8ff',120); beep(520,.18,'square',.06); }
    else{
      var ab=Math.min(e.shV,dmg); e.shV-=ab; dmg-=ab; sparks(e.x,e.y-8,4,'#9ad8ff',60);
      if(e.shV<=0) G.fx.push({type:'ring',x:e.x,y:e.y,r:22,t:.35});
    }
  }
  e.hp-=dmg; e.flash=.13; e.hitT=1;
  if(dmg>=1) G.fx.push({type:'txt', x:e.x+(Math.random()*10-5), y:e.y-16, txt:''+Math.round(dmg),
    col:(dmg>=40?'#ff9a5a':'#fff'), t:.55, sz:11});
  if(sx!==undefined){
    var ddx=e.x-sx, ddy=e.y-sy, dd=Math.hypot(ddx,ddy);
    if(dd>1){ var kb=Math.min(7, 1.2+dmg*.09);
      e.ox+=ddx/dd*kb; e.oy+=ddy/dd*kb*.6; }
  }
  sparks(e.x,e.y-8,3,'#ffdf6b',90);
  if(e.hp<=0){
    var idx=G.enemies.indexOf(e); if(idx>=0) G.enemies.splice(idx,1);
    var rew=Math.round(ENEMY[e.type].reward*(1+.05*G.wave)*G.mode.cash*(1+.07*(MAPS[G.mapKey].diff-1))*0.65);
    G.combo++; G.comboT=2.5; if((S.stats.combo||0)<G.combo){ S.stats.combo=G.combo; checkQuests(true); }
    rew+=Math.min(G.combo,15)*2;
    gainSplit(rew); G.kills++;
    for(var sk=0;sk<G.towers.length;sk++){ var st=G.towers[sk], sd=T(st.id), sl=sd?sd.lv[st.lv]:null;
      if(sl&&sl.divK&&!st.isClone&&Math.hypot(e.x-(st.c*TILE+16),e.y-(st.r*TILE+16))<=sl.range) st.divCnt=(st.divCnt||0)+1; }
    S.stats.kills=(S.stats.kills||0)+1;
    if(e.type==='boss') S.stats.boss=(S.stats.boss||0)+1;
    S.stats.coins=(S.stats.coins||0)+rew;
    checkQuests(true);
    addFx(e.x,e.y,'+'+rew,'#ffd35c');
    if(G.combo>=4) addFx(e.x, e.y-16, 'КОМБО x'+G.combo, '#ff9a5a');
    debris(e.x,e.y,e.type==='boss'?14:7,ENEMY[e.type].col);
    debris(e.x,e.y,3,'#f0c27a');
    coinsPop(e.x,e.y,e.type==='boss'?8:4);
    smoke(e.x,e.y,3,'rgba(80,80,80,.4)');
    boom(e.type==='boss'?.22:.07);
    if(e.type==='boss'){ boomFx(e.x,e.y,60,true,true); beep(90,.5,'sawtooth',.06); }
    else { boomFx(e.x,e.y,22,false,false); }
    if(e.infect){
      boomFx(e.x,e.y,46,true,false); beep(70,.35,'sawtooth',.06);
      for(var zi=G.enemies.length-1;zi>=0;zi--){ var ze=G.enemies[zi];
        if(Math.hypot(ze.x-e.x,ze.y-e.y)<=70){ ze.hp-=80; if(ze.hp<=0) damage(ze,0,undefined,undefined); } }
      if(G.vehicles.length<8){ var zv=VEH[6];
        G.vehicles.push({tier:6, seg:0, t:0, x:e.x, y:e.y, cd:.3, aimA:0, life:zv.life, hp:zv.hp, max:zv.hp, spd:zv.spd});
      }
    }
    if(e.type==='duper'){
      for(var si=0;si<2;si++){
        G.enemies.push({type:'shard', hp:ENEMY.shard.hp*(e._hpS||1), max:ENEMY.shard.hp*(e._hpS||1), r:ENEMY.shard.r, seg:e.seg, t:e.t,
          x:e.x+(si?7:-7), y:e.y, spd:ENEMY.shard.spd*(G.mode.spd||1), stun:0, wob:Math.random()*6.28, slowF:1, slowT:0,
          poisonD:0, poisonT:0, burnD:0, burnT:0, ox:0, oy:0, flash:.2,
          dashT:3, dashOn:0, shV:0, shMax:0, shT:0, rgT:0, phT:4, tpT:6.5, buffT:2, spdT:0, _hpS:(e._hpS||1)});
      }
      addFx(e.x,e.y-20,'×2 ОСКОЛКА!','#c48ae8'); beep(220,.2,'square',.04);
    }
    if(e.type==='cocoon'){
      for(var si2=0;si2<2;si2++){
        G.enemies.push({type:'shard', hp:ENEMY.shard.hp*(e._hpS||1), max:ENEMY.shard.hp*(e._hpS||1), r:ENEMY.shard.r, seg:e.seg, t:e.t,
          x:e.x+(si2?7:-7), y:e.y, spd:ENEMY.shard.spd*(G.mode.spd||1), stun:0, wob:Math.random()*6.28, slowF:1, slowT:0,
          poisonD:0, poisonT:0, burnD:0, burnT:0, ox:0, oy:0, flash:.2,
          dashT:3, dashOn:0, shV:0, shMax:0, shT:0, rgT:0, phT:4, tpT:6.5, buffT:2, spdT:0, _hpS:(e._hpS||1)});
      }
      addFx(e.x,e.y-20,'КОКОН ЛОПНУЛ!','#d8e89a'); beep(190,.22,'triangle',.04);
    }
  }
}
function addFx(x,y,txt,col){ G.fx.push({type:'txt', x:x, y:y, txt:txt, col:col, t:.9}); }
function checkWaveEnd(){
  if(!G) return;
  if(G.state==='wave' && G.spawnIdx>=G.queue.length && G.enemies.length===0){
    document.getElementById('banner').classList.add('hidden');
    if(G.aiming){ G.aiming=false; updAB(); }
    waveRecord();
    if(G.maxWave!==Infinity && G.wave>=G.maxWave){ winGame(); return; }
    var bonus=Math.round((40+G.wave*(G.mode.endless?18:12))*0.6); var wcoins=Math.round(bonus*G.mode.cash*(1+.07*(MAPS[G.mapKey].diff-1))); gainSplit(wcoins); S.stats.waves=(S.stats.waves||0)+1; S.stats.coins=(S.stats.coins||0)+wcoins; checkQuests(true);
    addFx(320,60,'+'+Math.round(bonus*G.mode.cash)+' 💰 за волну','#ffd35c');
    S.gb+=1+Math.ceil(MAPS[G.mapKey].diff/4); save();
    G.state='inter'; G.interT=8;
    if(G.auto){ G.interT=.4; }
  }
}
function gameOver(){
  G.state='over';
  waveRecord();
  S.stats.maxKill=Math.max(S.stats.maxKill||0,G.kills);
  var earn=Math.round(G.kills*2+G.wave*(G.mode.endless?10:0)); var gbEarn=Math.min(15,G.wave); S.coins+=earn; S.gb+=gbEarn; S.stats.coins=(S.stats.coins||0)+earn; checkQuests(); save();
  showMsg('<h2 style="color:#e14b3b;">OOF! ПОРАЖЕНИЕ</h2><div>'+(G.maxWave===Infinity?('Волна '+G.wave):('Волна '+G.wave+' из '+G.maxWave))+' · убийств: '+G.kills+
    '<br>Заработано: '+earn+' 💰 · Пряники: +'+gbEarn+' 🍪</div><button class="btn green" id="btnMenu1">В МЕНЮ</button>');
  document.getElementById('btnMenu1').onclick=toMenu;
  beep(100,.7,'sawtooth',.08);
}
var INV_ITEMS={
  stick:{n:'Палка', icon:'🦯', rar:'common', desc:'Коллекционная палка. Достаётся за победы: чем сложнее режим, тем выше шанс выпадения'},
  metal:{n:'Металл', icon:'🔩', rar:'common', desc:'Кусок металла с поля боя. Достаётся за победы: шанс растёт вместе со сложностью режима'},
  gear:{n:'Шестерёнка', icon:'⚙️', rar:'common', desc:'Шестерёнка с поверженного врага. Самая редкая из трофеев: на лёгком режиме почти не выпадает'},
  wood:{n:'Дерево', icon:'🪵', rar:'common', desc:'Крепкая доска с поля боя. Достаётся за победы: шанс заметно растёт в сложных режимах'},
  energy:{n:'Энергия', icon:'⚡', rar:'common', desc:'Сгусток энергии с поля боя. Самый редкий трофей: почти не выпадает на лёгких режимах'},
  plastic:{n:'Пластик', icon:'🧴', rar:'common', desc:'Лист пластика с поля боя. Достаётся за победы: в сложных режимах выпадает почти каждая вторая победа'},
  rust:{n:'Ржавый металл', icon:'🔗', rar:'common', desc:'Ржавая пластина с поля боя. Любопытный трофей: на лёгком режиме выпадает чаще, чем на нормальном'},
  cloth:{n:'Ткань', icon:'🧵', rar:'common', desc:'Лоскут ткани с поля боя. Достаётся за победы: в сложных режимах выпадает почти каждая вторая'},
  flesh:{n:'Безумная металлическая плоть', icon:'🥩', rar:'common', desc:'Живой кусок металлической плоти с поля боя. Жуткий трофей: на лёгких режимах почти не выпадает, в сложных — охотнее'}};
function dropChance(mk){
  return {easy:.3, normal:.5, hard:.65, nightmare:.8, hardcore:.8, rush:.9, bossstorm:.9}[mk]||0;
}
function metalChance(mk){
  return {easy:.1, normal:.2, hard:.45, nightmare:.5, hardcore:.5, rush:.55, bossstorm:.55}[mk]||0;
}
function gearChance(mk){
  return {easy:.05, normal:.1, hard:.25, nightmare:.3, hardcore:.3, rush:.45, bossstorm:.45}[mk]||0;
}
function woodChance(mk){
  return {easy:.1, normal:.1, hard:.35, nightmare:.4, hardcore:.4, rush:.55, bossstorm:.55}[mk]||0;
}
function energyChance(mk){
  return {easy:.01, normal:.05, hard:.1, nightmare:.15, hardcore:.15, rush:.25, bossstorm:.25}[mk]||0;
}
function plasticChance(mk){
  return {easy:.1, normal:.2, hard:.45, nightmare:.5, hardcore:.5, rush:.55, bossstorm:.55}[mk]||0;
}
function rustChance(mk){
  return {easy:.2, normal:.15, hard:.35, nightmare:.4, hardcore:.4, rush:.45, bossstorm:.45}[mk]||0;
}
function clothChance(mk){
  return {easy:.1, normal:.2, hard:.45, nightmare:.5, hardcore:.5, rush:.55, bossstorm:.55}[mk]||0;
}
function fleshChance(mk){
  return {easy:.1, normal:.1, hard:.15, nightmare:.2, hardcore:.2, rush:.25, bossstorm:.25}[mk]||0;
}
function winGame(){
  G.state='won';
  var drop='';
  [{k:'stick', f:dropChance},{k:'metal', f:metalChance},{k:'gear', f:gearChance},{k:'wood', f:woodChance},{k:'energy', f:energyChance},{k:'plastic', f:plasticChance},{k:'rust', f:rustChance},{k:'cloth', f:clothChance},{k:'flesh', f:fleshChance}].forEach(function(dd){
    var ch=dd.f(S.selMode);
    if(Math.random()<ch){
      S.inv[dd.k]=(S.inv[dd.k]||0)+1;
      var it=INV_ITEMS[dd.k];
      drop+='<div style="margin-top:8px; padding:8px 12px; border:2px solid #ffd76a; border-radius:8px; background:rgba(255,215,106,.12); color:#ffd76a; font-weight:bold;">🎁 Коллекционный предмет: '+it.icon+' <b>'+it.n+'</b> ×1 <span style="font-weight:normal; color:#cfc7ae;">(шанс '+Math.round(ch*100)+'% сработал!)</span></div>';
    }
  });
  G.state='won';
  S.stats.wins=(S.stats.wins||0)+1;
  S.stats.winModes=S.stats.winModes||{}; S.stats.winModes[G.modeKey||S.selMode]=(S.stats.winModes[G.modeKey||S.selMode]||0)+1;
  S.stats.winMaps=S.stats.winMaps||{}; S.stats.winMaps[G.mapKey]=(S.stats.winMaps[G.mapKey]||0)+1;
  S.stats.maxKill=Math.max(S.stats.maxKill||0,G.kills);
  var earn=Math.round(G.kills*2+G.wave*18*(1+.07*(MAPS[G.mapKey].diff-1))); S.coins+=earn; S.gb+=6+2*MAPS[G.mapKey].diff;
  S.stats.coins=(S.stats.coins||0)+earn; checkQuests(true); save();
  showMsg('<h2 style="color:#f2b53a;">ПОБЕДА! 🏆</h2><div>Убийств: '+G.kills+' · Заработано: '+earn+' 💰 · Пряники: +'+(6+2*MAPS[G.mapKey].diff)+' 🍪</div>'+drop+
    '<button class="btn green" id="btnMenu2">В МЕНЮ</button>');
  document.getElementById('btnMenu2').onclick=toMenu;
  beep(800,.15,'square',.06); setTimeout(function(){ beep(1000,.2,'square',.06); },160);
}
function toMenu(){
  G=null;
  document.getElementById('gameScreen').classList.add('hidden');
  document.getElementById('menuScreen').classList.remove('hidden');
  buildMenu();
}
/* ---------- ОТРИСОВКА ---------- */
function rgbaStr(c,a){ var m=/rgb\((\d+),(\d+),(\d+)\)/.exec(c);
  return m?'rgba('+m[1]+','+m[2]+','+m[3]+','+a+')':c; }
function hexShade(c,amt){
  if(!c||c[0]!=='#')return c;
  var n=parseInt(c.slice(1),16),
    r=Math.max(0,Math.min(255,((n>>16)&255)+amt)),
    g=Math.max(0,Math.min(255,((n>>8)&255)+amt)),
    b=Math.max(0,Math.min(255,(n&255)+amt));
  return 'rgb('+r+','+g+','+b+')';
}
var _blkGrads={};
function blkGrad(col,w,h){
  col=col||'#2b2b2b';
  var k=col+'|'+Math.round(w)+'|'+Math.round(h), gr=_blkGrads[k];
  if(!gr){ gr=ctx.createLinearGradient(0,0,0,h);
    gr.addColorStop(0, shadeHex(col,26));
    gr.addColorStop(.45, col);
    gr.addColorStop(1, shadeHex(col,-34));
    _blkGrads[k]=gr; }
  return gr;
}
function drawBlocky(x,y,w,h,col,dark){
  ctx.fillStyle=dark||'rgba(0,0,0,.35)'; ctx.fillRect(x+2,y+2,w,h);
  ctx.fillStyle='#000'; ctx.fillRect(x-1,y-1,w+2,h+2);
  ctx.save(); ctx.translate(x,y);
  ctx.fillStyle=blkGrad(col,w,h); ctx.fillRect(0,0,w,h);
  ctx.fillStyle='rgba(255,255,255,.34)'; ctx.fillRect(0,0,w,2); ctx.fillRect(0,0,2,h);
  ctx.fillStyle='rgba(0,0,0,.28)'; ctx.fillRect(0,h-2,w,2); ctx.fillRect(w-2,2,2,h-2);
  ctx.restore();
}
function drawStudBlock(x,y,w,h,col){
  ctx.fillStyle=col; ctx.fillRect(x,y,w,h);
  ctx.fillStyle='rgba(255,255,255,.3)'; ctx.fillRect(x,y,w,2);
  ctx.fillStyle='rgba(0,0,0,.3)'; ctx.fillRect(x,y+h-2,w,2); ctx.fillRect(x+w-2,y,2,h);
  ctx.fillStyle='rgba(0,0,0,.4)'; ctx.beginPath(); ctx.arc(x+w/2+1,y+h/2+1,4,0,7); ctx.fill();
  ctx.fillStyle=hexShade(col,45); ctx.beginPath(); ctx.arc(x+w/2-1,y+h/2-1,4,0,7); ctx.fill();
  ctx.fillStyle=hexShade(col,12); ctx.beginPath(); ctx.arc(x+w/2,y+h/2,4,0,7); ctx.fill();
  ctx.fillStyle='rgba(255,255,255,.4)'; ctx.beginPath(); ctx.arc(x+w/2-1,y+h/2-2,1.5,0,7); ctx.fill();
}
/* [цвет формы, шляпа, оружие, лицо] */
var SKIN={
 soldat:['#4a5f3a','helmet','rifle'], hmg:['#3f4a5f','helmet','bigmini'],
 grenadier:['#b5a23a','helmet','rocket'], saper:['#6b5a3a','hardhat','trap'],
 militarybase:['#3f4a3a','tankhelmet','tankgun','visor'],
 scout:['#3a7bd5','cap','rifle'], farm:['#2e9e46','straw','none','field'],
 bob:['#4fb3e8','bandana','pistol'], digger:['#c86a2a','hardhat','pick'],
 shouter:['#8f4bd1','none','mega'], snow:['#bfe6ff','ushanka','frost'],
 guard:['#465a7a','peaked','pistol'], shed:['#8a6f4a','shedroof','shotgun'],
 sniper:['#3d5a3d','beret','sniper'], pyro:['#d97b2a','helmet','flame'],
 rocker:['#6b6b6b','helmet','rocket'], ice:['#7ee3ff','icrown','frost'],
 duo:['#e14b3b','bandana','dual'], medic:['#f2f2f2','medcap','medic'],
 flash:['#f2d43a','goggles','dual'], gren:['#5a7a3a','helmet','nade'],
 elite:['#26262e','none','revolver','shades'], mini:['#c0392b','bandana','mini'],
 tesla:['#3a3a5a','coil','tesla'], crus:['#a8a8b8','bucket','sword'],
 harpoon:['#3a6b8a','sailor','harpoon'], engi:['#d98a2a','hardhat','wrench'],
 plasma:['#b44bff','none','plasma','visor'], mage:['#7a4bb8','wizard','staff'],
 heavy:['#555f6b','none','bigmini','visor'], necro:['#2a3a2a','hood','skullstaff','shadow'],
 rspl:['#7a4bd1','starhalo','starfist'], goldshed:['#f2b53a','shedroof','shotgun'],
 dark:['#3a2a4a','horns','darkstaff','shadow'], crimson:['#8a1a1a','crown','fist'],
 pistol:['#8a6a3a','cowboy','revolver'], mason:['#7a7a7a','hardhat','trowel'],
 lumber:['#b03a2a','none','axe'], chef:['#f2f2f2','chefhat','pan'],
 postman:['#3a6bd1','cap','pistol','bag'], school:['#4a8a4a','none','sling'],
 garden:['#4a9a4a','panama','can'], chimney:['#2a2a2a','tophat','brush'],
 athlete:['#e14b3b','headband','bat'], sailor:['#3a5f8f','sailorhat','mega'],
 drum:['#c0392b','drumhat','drum'], lamp:['#5a5a6a','tophat','lantern'],
 crossbow:['#5a4a3a','hood','xbow'], flamer:['#b85a2a','goggles','flame'],
 miner:['#d9661e','lamped','pick'], tankman:['#5f6b4a','tankhelmet','tankgun'],
 ranger:['#4a5f3a','beret','sniper'], captain:['#2a4a6b','peaked','saber'],
 bomber:['#6b5a2a','flightcap','nade'], shocker:['#f2d43a','coil','tesla'],
 smog:['#7a7a7a','none','smog','gasmask'], welder:['#8a4a2a','none','weldtorch','weld'],
 jumper:['#4ab35a','spring','none'], trapper:['#6b5a3a','panama','trap'],
 priest:['#e8e8e8','halo','cross'], warden:['#8a8a9a','feather','spear'],
 rail:['#3a4a6b','none','rail','visor'], cryo:['#7ec8e8','icrown','frost'],
 paladin:['#e8d88a','bucket','hammer'], assassin:['#2a2a3a','hood','dagger','shadow'],
 hacker:['#2e9e46','hood','laptop','shades'], orbital:['#4a4a8a','orb','laser'],
 hydra:['#3a8a6b','horns','trigun'], storm:['#3a6bd1','wizard','stormstaff'],
 valkyrie:['#d8d8e8','winged','spear'], duelist:['#8a2a5a','plume','saber'],
 reaper:['#3a3a3a','hood','scythe','shadow'], cyber:['#c8c8d8','none','plasma','visor'],
 goldpyro:['#f2b53a','helmet','flame'], snowking:['#aee6ff','icrown','icestaff'],
 elf:['#2e9e46','elfhat','xbow'], snowman:['#e8f4ff','ushanka','frost'],
 nutcracker:['#2a4a6b','peaked','saber'], santa:['#c0392b','santahat','nade'],
 krampus:['#2a2a2a','horns','scythe','shadow'],
  noob:['#2a5bd7','none','bat'],
 noobgun:['#e8b13a','cap','bigmini'],
 noobfrozen:['#8fd4ff','icrown','frost'],
 noobacid:['#5ecb2a','goggles','smog'],
 police:['#1d3a6b','policecap','pistol'],
 butcher:['#8a3a2a','butchhair','pan'],
 napstablook:['#e8f0f8','none','frost','shadow'], flowey:['#f2d43a','none','dual'],
 papyrus:['#f2f2f2','none','spear'], alphys:['#f2e14a','goggles','laptop','shades'],
 undyne:['#2a4a6b','sailorhat','spear'], mettaton:['#ff3bd4','none','plasma','visor'],
 sans:['#3a7bd5','hood','skullstaff','shades'], asriel:['#2a3a4a','horns','starfist','shadow'],
 mango:['#f2a63a','panama','none','shades'],
  /* Гипер-башни (Гипер-кейс) */
  hypnoob:['#9fd8e8','cap','pistol','hyperglasses'],
  hypcop:['#2a4a8a','policecap','pistol','hyperglasses'],
  hypeng:['#4a6a8a','hardhat','wrench','hyperglasses'],
  hyplaser:['#c0392b','goggles','laser','hyperglasses'],
 hypmech:['#5a5f8a','helmet','bigmini','visor']
};
function star5(x,y,r){ ctx.beginPath();
  for(var i=0;i<10;i++){ var a=-Math.PI/2+i*Math.PI/5, rr=i%2?r*.45:r;
    ctx[i?'lineTo':'moveTo'](x+Math.cos(a)*rr,y+Math.sin(a)*rr); }
  ctx.closePath(); ctx.fill();
}
function drawHat(code,hx,hy,col){
  var c1=col, c2=hexShade(col,-50);
  switch(code){
   case 'cap': drawBlocky(hx-7,hy-10,14,5,c1); drawBlocky(hx,hy-6,8,2,c2); break;
   case 'brodie': ctx.fillStyle='rgba(0,0,0,.3)'; ctx.beginPath();
     ctx.ellipse(hx,hy-5,13.5,2.6,0,0,7); ctx.fill();
     drawBlocky(hx-7.5,hy-12,15,5,'#4f5936'); drawBlocky(hx-13,hy-8,26,3,'#5f6b45');
     ctx.fillStyle='rgba(255,255,255,.24)'; ctx.fillRect(hx-6,hy-12,10,1.5);
     ctx.fillStyle='rgba(0,0,0,.32)'; ctx.fillRect(hx-13,hy-5.6,26,1); break;
   case 'butchhair': ctx.fillStyle='#191919'; ctx.fillRect(hx-8,hy-13,16,5.5);
     ctx.fillStyle='#262626'; ctx.fillRect(hx-9.5,hy-11,2.5,6); ctx.fillRect(hx+7,hy-11,2.5,6);
     ctx.fillRect(hx-8,hy-8.5,2,4.5); ctx.fillRect(hx+6,hy-8.5,2,4.5);
     ctx.fillStyle='rgba(255,255,255,.14)'; ctx.fillRect(hx-7,hy-13,6,1.4); break;
   case 'policecap': drawBlocky(hx-8,hy-10,16,6,'#2a3a7a'); drawBlocky(hx-9,hy-4,18,2.5,'#151a2e');
     ctx.fillStyle='#f2b53a'; ctx.fillRect(hx-2,hy-9,4,3);
     ctx.fillStyle='#4a5fa8'; ctx.fillRect(hx-8,hy-5,16,1.5); break;
   case 'peaked': drawBlocky(hx-8,hy-11,16,6,'#23233a'); drawBlocky(hx-9,hy-5,18,2,'#23233a');
     ctx.fillStyle='#f2b53a'; ctx.fillRect(hx-2,hy-10,4,3); break;
   case 'hardhat': drawBlocky(hx-8,hy-10,16,5,'#f2b53a'); drawBlocky(hx-10,hy-6,20,2,'#d99a1f'); break;
   case 'lamped': drawBlocky(hx-8,hy-10,16,5,'#f2b53a'); drawBlocky(hx-10,hy-6,20,2,'#d99a1f');
     ctx.fillStyle='#fff'; ctx.fillRect(hx-2,hy-13,4,4); break;
   case 'beret': drawBlocky(hx-8,hy-9,16,4,c2); drawBlocky(hx+7,hy-8,3,2,c2); break;
   case 'bandana': ctx.fillStyle=hexShade(c1,-30); ctx.fillRect(hx-7,hy-9,14,4);
     ctx.fillStyle='#111'; ctx.fillRect(hx+7,hy-8,3,3); break;
   case 'ushanka': drawBlocky(hx-8,hy-11,16,6,'#6b4a2a'); drawBlocky(hx-11,hy-7,4,8,'#6b4a2a');
     drawBlocky(hx+7,hy-7,4,8,'#6b4a2a'); drawBlocky(hx-8,hy-5,16,2,'#e8e8e8'); break;
   case 'helmet': drawBlocky(hx-8,hy-11,16,7,c2); ctx.fillStyle=hexShade(c2,40); ctx.fillRect(hx-6,hy-11,12,2); break;
   case 'tankhelmet': drawBlocky(hx-9,hy-10,18,6,'#4a5540');
     ctx.fillStyle='#2a2a2a'; ctx.fillRect(hx-9,hy-8,2,2); ctx.fillRect(hx+7,hy-8,2,2); break;
   case 'bucket': drawBlocky(hx-8,hy-12,16,10,c1); ctx.fillStyle='#000'; ctx.fillRect(hx-5,hy-8,10,2); break;
   case 'winged': drawBlocky(hx-8,hy-12,16,10,c1); ctx.fillStyle='#000'; ctx.fillRect(hx-5,hy-8,10,2);
     drawBlocky(hx-12,hy-11,4,4,'#fff'); drawBlocky(hx+8,hy-11,4,4,'#fff'); break;
   case 'goggles': ctx.fillStyle='#222'; ctx.fillRect(hx-7,hy-9,14,3);
     ctx.fillStyle='#7ee3ff'; ctx.fillRect(hx-6,hy-9,5,3); ctx.fillRect(hx+1,hy-9,5,3); break;
   case 'wizard': ctx.fillStyle=c1; ctx.beginPath(); ctx.moveTo(hx-8,hy-8); ctx.lineTo(hx+8,hy-8);
     ctx.lineTo(hx+1,hy-22); ctx.closePath(); ctx.fill();
     drawBlocky(hx-10,hy-9,20,3,hexShade(c1,-40)); ctx.fillStyle='#f2d43a'; ctx.fillRect(hx,hy-20,3,3); break;
   case 'straw': drawBlocky(hx-11,hy-7,22,3,'#e0c060'); drawBlocky(hx-6,hy-10,12,4,'#e8cc70');
     drawBlocky(hx-6,hy-8,12,1,'#b88a3a'); break;
   case 'chefhat': drawBlocky(hx-7,hy-10,14,4,'#fff'); drawBlocky(hx-6,hy-13,12,3,'#fff');
     drawBlocky(hx-4,hy-15,8,2,'#fff'); break;
   case 'cowboy': drawBlocky(hx-11,hy-7,22,2,'#6b4a2a'); drawBlocky(hx-6,hy-11,12,4,'#7a5630');
     drawBlocky(hx-6,hy-8,12,1,'#5a3a1f'); break;
   case 'tophat': drawBlocky(hx-8,hy-7,16,2,'#1a1a1a'); drawBlocky(hx-6,hy-16,12,9,'#1a1a1a');
     ctx.fillStyle='#c0392b'; ctx.fillRect(hx-6,hy-9,12,2); break;
   case 'panama': drawBlocky(hx-8,hy-7,16,3,'#c8b078'); drawBlocky(hx-6,hy-11,12,4,'#d8c088');
     ctx.fillStyle='#8a6a3a'; ctx.fillRect(hx-6,hy-9,12,1); break;
   case 'headband': ctx.fillStyle='#f2d43a'; ctx.fillRect(hx-7,hy-9,14,3); break;
   case 'sailorhat': drawBlocky(hx-8,hy-9,16,4,'#fff'); ctx.fillStyle='#2a4a6b'; ctx.fillRect(hx-8,hy-6,16,2); break;
   case 'drumhat': drawBlocky(hx-7,hy-13,14,7,'#23233a'); ctx.fillStyle='#f2b53a'; ctx.fillRect(hx-7,hy-9,14,2);
     ctx.fillStyle='#e14b3b'; ctx.fillRect(hx-1,hy-16,2,4); ctx.fillStyle='#fff'; ctx.fillRect(hx-2,hy-18,4,2); break;
   case 'halo': ctx.strokeStyle='#f2d43a'; ctx.lineWidth=2.5; ctx.beginPath();
     ctx.ellipse(hx,hy-13,6,2,0,0,7); ctx.stroke(); break;
   case 'icrown': ctx.fillStyle='#bfeaff'; ctx.beginPath(); ctx.moveTo(hx-7,hy-6); ctx.lineTo(hx-7,hy-12);
     ctx.lineTo(hx-3.5,hy-9); ctx.lineTo(hx,hy-14); ctx.lineTo(hx+3.5,hy-9); ctx.lineTo(hx+7,hy-12);
     ctx.lineTo(hx+7,hy-6); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#7ee3ff'; ctx.fillRect(hx-7,hy-7,14,2); break;
   case 'crown': ctx.fillStyle='#f2b53a'; ctx.beginPath(); ctx.moveTo(hx-7,hy-6); ctx.lineTo(hx-7,hy-12);
     ctx.lineTo(hx-3.5,hy-9); ctx.lineTo(hx,hy-14); ctx.lineTo(hx+3.5,hy-9); ctx.lineTo(hx+7,hy-12);
     ctx.lineTo(hx+7,hy-6); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#ffd35c'; ctx.fillRect(hx-5,hy-8,2,2); ctx.fillRect(hx+3,hy-8,2,2); break;
   case 'shedroof': ctx.fillStyle='#8a3a2a'; ctx.beginPath(); ctx.moveTo(hx-11,hy-6); ctx.lineTo(hx+11,hy-6);
     ctx.lineTo(hx,hy-16); ctx.closePath(); ctx.fill();
     ctx.fillStyle=hexShade('#8a3a2a',40); ctx.fillRect(hx-1,hy-15,2,8); break;
   case 'coil': ctx.fillStyle='#8a6a3a'; ctx.fillRect(hx-1,hy-11,2,6);
     ctx.strokeStyle='#7ee3ff'; ctx.lineWidth=1.5; ctx.beginPath(); ctx.arc(hx,hy-13,3,0,7); ctx.stroke(); break;
   case 'horns': ctx.fillStyle='#2a1a3a'; ctx.beginPath(); ctx.moveTo(hx-6,hy-6); ctx.lineTo(hx-10,hy-14);
     ctx.lineTo(hx-4,hy-8); ctx.closePath(); ctx.fill();
     ctx.beginPath(); ctx.moveTo(hx+6,hy-6); ctx.lineTo(hx+10,hy-14); ctx.lineTo(hx+4,hy-8);
     ctx.closePath(); ctx.fill(); break;
   case 'starhalo': ctx.fillStyle='#ffd35c'; star5(hx,hy-14,4);
     ctx.strokeStyle='rgba(255,211,92,.6)'; ctx.lineWidth=1.5;
     ctx.beginPath(); ctx.ellipse(hx,hy-12,7,2.5,0,0,7); ctx.stroke(); break;
   case 'elfhat': ctx.fillStyle=c1; ctx.beginPath(); ctx.moveTo(hx-8,hy-8);
      ctx.lineTo(hx+7,hy-8); ctx.lineTo(hx-6,hy-16); ctx.closePath(); ctx.fill();
      ctx.fillStyle='#f2f2f2'; ctx.beginPath(); ctx.arc(hx-6,hy-16,3,0,7); ctx.fill(); break;
    case 'santahat': ctx.fillStyle='#c0392b'; ctx.beginPath(); ctx.moveTo(hx-8,hy-8);
      ctx.lineTo(hx+8,hy-8); ctx.lineTo(hx+2,hy-18); ctx.closePath(); ctx.fill();
      ctx.fillStyle='#f2f2f2'; ctx.fillRect(hx-9,hy-10,18,3);
      ctx.fillStyle='#f2f2f2'; ctx.beginPath(); ctx.arc(hx+2,hy-18,3,0,7); ctx.fill(); break;
    case 'orb': ctx.fillStyle='#b44bff'; ctx.beginPath(); ctx.arc(hx,hy-14,4,0,7); ctx.fill();
     ctx.fillStyle='rgba(180,75,255,.35)'; ctx.beginPath(); ctx.arc(hx,hy-14,6.5,0,7); ctx.fill(); break;
   case 'spring': ctx.fillStyle='#2a2a3a'; drawBlocky(hx-7,hy-11,14,6,c2);
     ctx.strokeStyle='#999'; ctx.lineWidth=2; ctx.beginPath();
     ctx.moveTo(hx,hy-11); ctx.lineTo(hx-2,hy-14); ctx.lineTo(hx+2,hy-17); ctx.stroke();
     ctx.fillStyle='#e14b3b'; ctx.fillRect(hx-2,hy-19,4,3); break;
   case 'flightcap': drawBlocky(hx-8,hy-10,16,5,'#5a4a2a'); ctx.fillStyle='#222';
     ctx.fillRect(hx-7,hy-11,14,3); break;
   case 'feather': drawBlocky(hx-8,hy-11,16,6,'#4a5f7a'); ctx.fillStyle='#4a5f7a';
     ctx.fillRect(hx-9,hy-5,18,2); ctx.fillStyle='#e14b3b'; ctx.fillRect(hx+6,hy-17,2,6); break;
   case 'plume': drawBlocky(hx-7,hy-10,14,5,'#2a2a3a'); ctx.fillStyle='#e8e8e8';
     ctx.fillRect(hx-1,hy-17,2,7); ctx.fillStyle='#f2b53a'; ctx.fillRect(hx-7,hy-6,14,2); break;
   case 'medcap': drawBlocky(hx-7,hy-10,14,4,'#fff'); ctx.fillStyle='#e14b3b';
     ctx.fillRect(hx-1,hy-11,2,4); ctx.fillRect(hx-2,hy-10,4,2); break;
   case 'hood': ctx.fillStyle=c2; ctx.fillRect(hx-8,hy-11,3,10); ctx.fillRect(hx+5,hy-11,3,10);
     ctx.fillRect(hx-8,hy-11,16,3); break;
  }
}
function drawWpn(w,cx,cy,col){
  var hx=cx+6, hy=cy-6;
  function barrel(x,y,wd,ht,c){ drawBlocky(x,y,wd,ht,c||'#2b2b2b'); }
  switch(w){
   case 'rifle': drawBlocky(cx+4,cy-9,11,3,'#5a3a1f'); barrel(cx+14,cy-9,5,3); break;
   case 'rifle1916': drawBlocky(cx+2,cy-9.2,13,3.6,'#5a3a1f'); drawBlocky(cx+4,cy-6,4.5,3.4,'#5a3a1f');
     drawBlocky(cx+14,cy-9,8,3,'#2b2b2b'); drawBlocky(cx+21,cy-9.4,4.5,3.8,'#8a8f96');
     ctx.fillStyle='#3a2412'; ctx.fillRect(cx+6,cy-9.2,7,1.2);
     ctx.fillStyle='rgba(255,255,255,.25)'; ctx.fillRect(cx+2,cy-9.2,13,1); break;
   case 'pistol': drawBlocky(cx+6,cy-9,6,3,'#2b2b2b'); drawBlocky(cx+7,cy-6,2,3,'#2b2b2b'); break;
   case 'dual': drawBlocky(cx+6,cy-9,6,3,'#2b2b2b'); drawBlocky(cx+7,cy-6,2,3,'#2b2b2b');
     drawBlocky(cx-12,cy-9,6,3,'#2b2b2b'); drawBlocky(cx-8,cy-6,2,3,'#2b2b2b'); break;
   case 'revolver': drawBlocky(cx+6,cy-9,7,3,'#2b2b2b'); drawBlocky(cx+7,cy-6,2,3,'#3a3a3a');
     ctx.fillStyle='#555'; ctx.fillRect(cx+7,cy-10,4,4); break;
   case 'sniper': drawBlocky(cx+4,cy-9,16,3,'#3a3a3a'); drawBlocky(cx+6,cy-12,6,3,'#222');
     drawBlocky(cx+2,cy-8,5,4,'#5a3a1f'); break;
   case 'shotgun': drawBlocky(cx+4,cy-9,12,5,'#3a3a3a'); drawBlocky(cx+2,cy-8,4,4,'#5a3a1f');
     drawBlocky(cx+16,cy-8,2,3,'#111'); break;
   case 'mini': drawBlocky(cx+5,cy-11,10,2,'#333'); drawBlocky(cx+5,cy-8,10,2,'#333');
     drawBlocky(cx+5,cy-5,10,2,'#333'); ctx.fillStyle='#555';
     ctx.beginPath(); ctx.arc(cx+4,cy-8,3.5,0,7); ctx.fill(); break;
   case 'bigmini': drawBlocky(cx+5,cy-13,13,2.5,'#333'); drawBlocky(cx+5,cy-9,13,2.5,'#333');
     drawBlocky(cx+5,cy-5,13,2.5,'#333'); ctx.fillStyle='#555';
     ctx.beginPath(); ctx.arc(cx+4,cy-9,5,0,7); ctx.fill(); break;
   case 'rocket': ctx.save(); ctx.translate(cx+8,cy-8); ctx.rotate(-.5);
     drawBlocky(-3,-2.5,14,5,'#4a4a4a'); drawBlocky(9,-2,4,4,'#e14b3b'); ctx.restore(); break;
   case 'nade': ctx.save(); ctx.translate(cx+8,cy-8); ctx.rotate(-.6);
     drawBlocky(-2,-3,11,6,'#3f5a2f'); drawBlocky(8,-2.5,4,5,'#7ee3a0'); ctx.restore(); break;
   case 'flame': drawBlocky(cx+4,cy-9,10,4,'#6b3a2a'); drawBlocky(cx+13,cy-9,4,4,'#333');
     ctx.fillStyle='#ff9a3a'; ctx.beginPath(); ctx.moveTo(cx+17,cy-10); ctx.lineTo(cx+21,cy-7);
     ctx.lineTo(cx+17,cy-4); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#ffd35c'; ctx.fillRect(cx+14,cy-9,3,6); break;
   case 'frost': drawBlocky(cx+4,cy-10,11,6,'#7ee3ff'); drawBlocky(cx+14,cy-9,4,4,'#bfeaff');
     ctx.fillStyle='#fff'; ctx.fillRect(cx+17,cy-8,2,2); break;
   case 'tesla': drawBlocky(cx+8,cy-14,2,10,'#8a6a3a'); ctx.fillStyle='#bfeaff';
     ctx.beginPath(); ctx.arc(cx+9,cy-16,4,0,7); ctx.fill();
     ctx.strokeStyle='#7ee3ff'; ctx.lineWidth=1.5; ctx.beginPath();
     ctx.moveTo(cx+9,cy-16); ctx.lineTo(cx+13,cy-20); ctx.stroke(); break;
   case 'laser': drawBlocky(cx+4,cy-9,12,4,'#dde3f0'); drawBlocky(cx+15,cy-9,3,4,'#7ee3ff');
     ctx.fillStyle='rgba(126,227,255,.5)'; ctx.fillRect(cx+17,cy-8,4,2); break;
   case 'plasma': drawBlocky(cx+4,cy-9,10,4,'#4a4a6a'); ctx.fillStyle='#b44bff';
     ctx.beginPath(); ctx.arc(cx+16,cy-7,3.5,0,7); ctx.fill();
     ctx.fillStyle='rgba(180,75,255,.4)'; ctx.beginPath(); ctx.arc(cx+16,cy-7,6,0,7); ctx.fill(); break;
   case 'rail': drawBlocky(cx+4,cy-10,16,2,'#5a6a8a'); drawBlocky(cx+4,cy-6,16,2,'#5a6a8a');
     ctx.fillStyle='#7ee3ff'; ctx.fillRect(cx+6,cy-8,12,2);
     ctx.fillStyle='#222'; ctx.fillRect(cx+2,cy-9,4,5); break;
   case 'harpoon': drawBlocky(cx+7,cy-16,2,14,'#8a6a3a'); ctx.fillStyle='#cfd4dd';
     ctx.beginPath(); ctx.moveTo(cx+9,cy-16); ctx.lineTo(cx+5,cy-16); ctx.lineTo(cx+7,cy-20);
     ctx.closePath(); ctx.fill(); break;
   case 'staff': drawBlocky(cx+8,cy-16,2,12,'#8a6a3a'); ctx.fillStyle='#b44bff';
     ctx.beginPath(); ctx.arc(cx+9,cy-18,3.5,0,7); ctx.fill();
     ctx.fillStyle='rgba(180,75,255,.35)'; ctx.beginPath(); ctx.arc(cx+9,cy-18,6,0,7); ctx.fill(); break;
   case 'skullstaff': drawBlocky(cx+8,cy-16,2,12,'#5a5a5a'); drawBlocky(cx+6,cy-21,6,6,'#e8e8e8');
     ctx.fillStyle='#000'; ctx.fillRect(cx+7,cy-19,1.5,1.5); ctx.fillRect(cx+9.5,cy-19,1.5,1.5); break;
   case 'darkstaff': drawBlocky(cx+8,cy-16,2,12,'#2a1a3a'); ctx.fillStyle='#b44bff';
     ctx.beginPath(); ctx.arc(cx+9,cy-18,4,0,7); ctx.fill();
     ctx.fillStyle='rgba(180,75,255,.4)'; ctx.beginPath(); ctx.arc(cx+9,cy-18,7,0,7); ctx.fill(); break;
   case 'stormstaff': drawBlocky(cx+8,cy-16,2,12,'#3a5a9a'); ctx.fillStyle='#7ee3ff';
     ctx.beginPath(); ctx.moveTo(cx+9,cy-23); ctx.lineTo(cx+5,cy-18); ctx.lineTo(cx+9,cy-18);
     ctx.lineTo(cx+6,cy-13); ctx.lineTo(cx+13,cy-19); ctx.lineTo(cx+9,cy-19); ctx.closePath(); ctx.fill(); break;
   case 'icestaff': drawBlocky(cx+8,cy-16,2,12,'#7ec8e8'); ctx.fillStyle='#bfeaff';
     ctx.beginPath(); ctx.moveTo(cx+9,cy-23); ctx.lineTo(cx+12,cy-18); ctx.lineTo(cx+9,cy-13);
     ctx.lineTo(cx+6,cy-18); ctx.closePath(); ctx.fill(); break;
   case 'sword': drawBlocky(cx+8,cy-20,3,11,'#cfd4dd'); drawBlocky(cx+6,cy-10,7,2,'#f2b53a');
     drawBlocky(cx+8.5,cy-9,2,3,'#8a6a3a'); break;
   case 'saber': ctx.save(); ctx.translate(cx+9,cy-8); ctx.rotate(-.4);
     drawBlocky(-1.5,-12,3,12,'#cfd4dd'); drawBlocky(-4,-1,8,2,'#f2b53a'); ctx.restore(); break;
   case 'dagger': drawBlocky(cx+7,cy-14,2,7,'#cfd4dd'); drawBlocky(cx+7,cy-8,4,2,'#f2b53a');
     drawBlocky(cx-9,cy-14,2,7,'#cfd4dd'); drawBlocky(cx-11,cy-8,4,2,'#f2b53a'); break;
   case 'scythe': drawBlocky(cx+8,cy-24,2,20,'#5a5a5a'); ctx.strokeStyle='#cfd4dd';
     ctx.lineWidth=3; ctx.beginPath(); ctx.arc(cx+2,cy-24,9,3.4,6.0); ctx.stroke(); break;
   case 'axe': drawBlocky(cx+8,cy-18,2,14,'#8a6a3a'); ctx.fillStyle='#cfd4dd';
     ctx.beginPath(); ctx.moveTo(cx+10,cy-18); ctx.lineTo(cx+16,cy-15); ctx.lineTo(cx+10,cy-12);
     ctx.closePath(); ctx.fill(); break;
   case 'pick': drawBlocky(cx+8,cy-16,2,12,'#8a6a3a'); drawBlocky(cx+3,cy-18,11,2,'#cfd4dd'); break;
   case 'hammer': drawBlocky(cx+8,cy-18,2,14,'#8a6a3a'); drawBlocky(cx+4,cy-21,10,5,'#8a8a9a'); break;
   case 'wrench': drawBlocky(cx+6,cy-10,2,8,'#9aa0aa'); drawBlocky(cx+4,cy-12,6,3,'#9aa0aa'); break;
   case 'trowel': drawBlocky(cx+7,cy-10,5,5,'#9aa0aa'); drawBlocky(cx+11,cy-9,4,2,'#8a6a3a'); break;
   case 'pan': ctx.fillStyle='#333'; ctx.beginPath(); ctx.arc(cx+10,cy-8,4.5,0,7); ctx.fill();
     ctx.fillStyle='#555'; ctx.beginPath(); ctx.arc(cx+10,cy-8,2.5,0,7); ctx.fill();
     drawBlocky(cx+5,cy-9,2,2,'#8a6a3a'); break;
   case 'bat': ctx.save(); ctx.translate(cx+9,cy-6); ctx.rotate(.7);
     drawBlocky(-1.5,-13,3,13,'#c89a5a'); ctx.restore(); break;
   case 'sling': drawBlocky(cx+7,cy-14,2,9,'#8a6a3a'); ctx.strokeStyle='#5a4a3a'; ctx.lineWidth=1.5;
     ctx.beginPath(); ctx.moveTo(cx+5,cy-15); ctx.lineTo(cx+11,cy-15); ctx.stroke(); break;
   case 'can': drawBlocky(cx+5,cy-9,8,6,'#4a9a4a'); ctx.fillStyle='#3a7a3a';
     ctx.fillRect(cx+13,cy-11,2,3); ctx.fillRect(cx+14,cy-9,4,2); break;
   case 'brush': drawBlocky(cx+8,cy-14,2,10,'#8a6a3a'); drawBlocky(cx+6,cy-16,6,3,'#5a5a5a'); break;
   case 'lantern': drawBlocky(cx+9,cy-16,2,12,'#5a5a5a'); ctx.fillStyle='#f2d43a';
     ctx.fillRect(cx+7,cy-13,6,6); ctx.fillStyle='rgba(242,212,58,.35)';
     ctx.beginPath(); ctx.arc(cx+10,cy-10,7,0,7); ctx.fill(); break;
   case 'drum': drawBlocky(cx-4,cy-8,9,8,'#c0392b'); ctx.fillStyle='#fff';
     ctx.fillRect(cx-4,cy-5,9,1.5); ctx.fillStyle='#23233a'; ctx.fillRect(cx-4,cy-8,9,2); break;
   case 'mega': ctx.fillStyle='#555'; ctx.beginPath(); ctx.moveTo(cx+5,cy-10); ctx.lineTo(cx+14,cy-13);
     ctx.lineTo(cx+14,cy-4); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#888'; ctx.fillRect(cx+3,cy-9,3,6); break;
   case 'medic': drawBlocky(cx+6,cy-9,7,3,'#dde3f0'); drawBlocky(cx+12,cy-8,4,1.2,'#cfd4dd');
     ctx.fillStyle='#e14b3b'; ctx.fillRect(cx-1,cy-6,3,8); ctx.fillRect(cx-4,cy-4,9,3); break;
   case 'xbow': drawBlocky(cx+4,cy-8,9,3,'#5a3a1f'); ctx.strokeStyle='#8a6a3a'; ctx.lineWidth=2;
     ctx.beginPath(); ctx.arc(cx+13,cy-6,5,-1.2,1.2); ctx.stroke();
     drawBlocky(cx+13,cy-8,5,1.5,'#cfd4dd'); break;
   case 'trap': ctx.fillStyle='#555f6b'; ctx.beginPath(); ctx.moveTo(cx-4,cy+4); ctx.lineTo(cx+9,cy+4);
     ctx.lineTo(cx+2,cy-3); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#333'; ctx.fillRect(cx-3,cy+4,10,2); break;
   case 'laptop': drawBlocky(cx+3,cy-7,10,2,'#333'); drawBlocky(cx+3,cy-13,10,6,'#222');
     ctx.fillStyle='#39b54a'; ctx.fillRect(cx+4,cy-12,8,4); break;
   case 'spear': drawBlocky(cx+8,cy-18,2,14,'#8a6a3a'); ctx.fillStyle='#cfd4dd';
     ctx.beginPath(); ctx.moveTo(cx+9,cy-22); ctx.lineTo(cx+6,cy-18); ctx.lineTo(cx+12,cy-18);
     ctx.closePath(); ctx.fill(); break;
   case 'weldtorch': drawBlocky(cx+5,cy-9,9,3,'#555'); ctx.fillStyle='#7ee3ff';
     ctx.beginPath(); ctx.moveTo(cx+14,cy-11); ctx.lineTo(cx+19,cy-7); ctx.lineTo(cx+14,cy-5);
     ctx.closePath(); ctx.fill(); break;
   case 'smog': drawBlocky(cx+4,cy-9,9,4,'#555'); ctx.fillStyle='#7a7a7a';
     ctx.beginPath(); ctx.arc(cx+15,cy-7,3,0,7); ctx.fill();
     ctx.fillStyle='rgba(160,160,160,.4)'; ctx.beginPath(); ctx.arc(cx+18,cy-9,3,0,7); ctx.fill(); break;
   case 'tankgun': drawBlocky(cx+4,cy-9,14,5,'#3a3a3a'); drawBlocky(cx+17,cy-10,3,7,'#222');
     ctx.fillStyle='#555'; ctx.fillRect(cx+2,cy-8,3,3); break;
   case 'starfist': ctx.fillStyle='#ffd35c'; star5(cx+11,cy-9,4);
     ctx.fillStyle='rgba(255,211,92,.35)'; ctx.beginPath(); ctx.arc(cx+11,cy-9,7,0,7); ctx.fill(); break;
   case 'fist': drawBlocky(cx+8,cy-12,6,6,'#e14b3a');
     ctx.fillStyle='rgba(225,75,58,.35)'; ctx.beginPath(); ctx.arc(cx+11,cy-9,7,0,7); ctx.fill(); break;
   case 'trigun': drawBlocky(cx+5,cy-11,9,2,'#333'); drawBlocky(cx+5,cy-8,9,2,'#333');
     drawBlocky(cx+5,cy-5,9,2,'#333'); break;
  }
}
/* ---------- УНИКАЛЬНЫЕ СПРАЙТЫ ПЕРСОНАЖЕЙ АНДЕРТЕИЛА ---------- */
function drawUTChar(id, cx, cy){
  switch(id){
   case 'napstablook':{ /* призрак */
     ctx.fillStyle='#000';
     ctx.fillRect(cx-11, cy-18, 22, 18);
     ctx.fillRect(cx-9, cy, 6, 6); ctx.fillRect(cx-1, cy, 4, 4); ctx.fillRect(cx+4, cy, 5, 6);
     ctx.fillStyle='#eef4ff';
     ctx.fillRect(cx-10, cy-17, 20, 17);
     ctx.fillRect(cx-9, cy-1, 6, 6); ctx.fillRect(cx-1, cy-1, 4, 4); ctx.fillRect(cx+4, cy-1, 5, 6);
     ctx.fillStyle='rgba(140,160,200,.4)'; ctx.fillRect(cx-10, cy-17, 20, 3);
     /* грустно закрытые глаза */
     ctx.fillStyle='#3a3a4a';
     ctx.fillRect(cx-6.5, cy-11.5, 3.5, 1.6); ctx.fillRect(cx+3, cy-11.5, 3.5, 1.6);
     ctx.fillRect(cx-7.5, cy-11, 1.6, 1.6); ctx.fillRect(cx+5.9, cy-11, 1.6, 1.6);
     /* грустный ротик */
     ctx.fillRect(cx-2.5, cy-7.5, 5, 1.6);
     ctx.fillRect(cx-3.8, cy-6.8, 1.6, 1.6); ctx.fillRect(cx+2.2, cy-6.8, 1.6, 1.6);
     /* слёзка */
     ctx.fillStyle='#7ec8ff'; ctx.fillRect(cx-9, cy-10, 2, 3); ctx.fillRect(cx-8.6, cy-7, 1.2, 1.5);
     break; }
   case 'flowey':{ /* цветок */
     /* стебель и листья */
     drawBlocky(cx-1.5, cy+1, 3, 7, '#2e9e46');
     drawBlocky(cx-7, cy+3, 5.5, 2.5, '#2e9e46');
     drawBlocky(cx+1.5, cy+4.5, 5.5, 2.5, '#2e9e46');
     /* шесть жёлтых лепестков */
     drawBlocky(cx-2.5, cy-15, 5, 5, '#f2d43a');
     drawBlocky(cx-10.5, cy-12, 5, 5, '#f2d43a');
     drawBlocky(cx-10.5, cy-4, 5, 5, '#f2d43a');
     drawBlocky(cx-2.5, cy-1, 5, 5, '#f2d43a');
     drawBlocky(cx+5.5, cy-4, 5, 5, '#f2d43a');
     drawBlocky(cx+5.5, cy-12, 5, 5, '#f2d43a');
     /* белая мордочка */
     drawBlocky(cx-4.5, cy-10, 9, 9, '#fff');
     /* глазки */
     ctx.fillStyle='#000';
     ctx.fillRect(cx-3.4, cy-8, 2.2, 2.8); ctx.fillRect(cx+1.2, cy-8, 2.2, 2.8);
     /* улыбка */
     ctx.fillRect(cx-3.4, cy-4.5, 6.8, 1.4);
     ctx.fillRect(cx-4.6, cy-5.4, 1.4, 1.4); ctx.fillRect(cx+3.2, cy-5.4, 1.4, 1.4);
     break; }
   case 'papyrus':{ /* высокий скелет */
     /* ноги + красные сапоги */
     drawBlocky(cx-5, cy+1, 4, 6, '#f2f2f2');
     drawBlocky(cx+1, cy+1, 4, 6, '#f2f2f2');
     ctx.fillStyle='#e14b3b'; ctx.fillRect(cx-5.5, cy+5.5, 5, 2.5); ctx.fillRect(cx+0.5, cy+5.5, 5, 2.5);
     /* руки и красные перчатки */
     drawBlocky(cx-10.5, cy-6, 3.5, 8, '#f2f2f2');
     drawBlocky(cx+7, cy-6, 3.5, 8, '#f2f2f2');
     ctx.fillStyle='#e14b3b'; ctx.fillRect(cx-11, cy+1, 4.5, 3.5); ctx.fillRect(cx+6.5, cy+1, 4.5, 3.5);
     /* боевой корпус */
     drawBlocky(cx-7, cy-8, 14, 10, '#f2f2f2');
     ctx.fillStyle='#e14b3b'; ctx.fillRect(cx-4, cy-3, 8, 1.6);
     ctx.fillStyle='rgba(0,0,0,.12)'; ctx.fillRect(cx-7, cy-8, 14, 2);
     /* шарф развевается */
     drawBlocky(cx-9.5, cy-10, 19, 3.5, '#e14b3b');
     drawBlocky(cx+7.5, cy-8, 4.5, 7, '#e14b3b');
     drawBlocky(cx+11, cy-3, 3.5, 5, '#c8382b');
     /* череп */
     drawBlocky(cx-7, cy-23, 14, 11, '#f2f2f2');
     /* глазницы */
     ctx.fillStyle='#000';
     ctx.fillRect(cx-5.5, cy-20, 3.8, 4.4); ctx.fillRect(cx+1.7, cy-20, 3.8, 4.4);
     ctx.fillStyle='#fff';
     ctx.fillRect(cx-4.8, cy-19.2, 1.7, 1.7); ctx.fillRect(cx+2.4, cy-19.2, 1.7, 1.7);
     /* нос */
     ctx.fillStyle='#000'; ctx.fillRect(cx-1, cy-15.5, 2, 2);
     /* ШИРОКАЯ УЛЫБКА */
     ctx.fillRect(cx-6.5, cy-14.5, 13, 2.8);
     ctx.fillStyle='#f2f2f2';
     for(var pp=0; pp<6; pp++) ctx.fillRect(cx-6+pp*2.1, cy-14.5, 1, 2.8);
     break; }
   case 'alphys':{ /* учёная-ящерица */
     /* хвостик */
     drawBlocky(cx-14, cy+1, 5, 3.5, '#f2e14a');
     /* лапки */
     drawBlocky(cx-5, cy+2, 4, 5, '#f2e14a');
     drawBlocky(cx+1, cy+2, 4, 5, '#f2e14a');
     /* халат */
     drawBlocky(cx-7, cy-8, 14, 10, '#f2f2f2');
     ctx.fillStyle='#c8c8d8'; ctx.fillRect(cx-1, cy-8, 1.4, 8);
     ctx.fillStyle='rgba(0,0,0,.08)'; ctx.fillRect(cx-7, cy-1, 14, 3);
     /* жёлтые лапки-рукава */
     drawBlocky(cx-10.5, cy-6, 3.5, 8, '#f2e14a');
     drawBlocky(cx+7, cy-6, 3.5, 8, '#f2e14a');
     /* голова */
     drawBlocky(cx-7, cy-19, 14, 10.5, '#f2e14a');
     ctx.fillStyle='rgba(0,0,0,.12)'; ctx.fillRect(cx-7, cy-19, 14, 2.5);
     /* очки в чёрной оправе */
     ctx.fillStyle='#000';
     ctx.fillRect(cx-6.4, cy-16.5, 5.4, 4.4); ctx.fillRect(cx+1, cy-16.5, 5.4, 4.4);
     ctx.fillRect(cx-1.4, cy-15.2, 2.8, 1.2);
     ctx.fillStyle='#e8f8ff';
     ctx.fillRect(cx-5.6, cy-15.7, 3.8, 2.8); ctx.fillRect(cx+1.8, cy-15.7, 3.8, 2.8);
     ctx.fillStyle='#000';
     ctx.fillRect(cx-4.4, cy-15.3, 1.4, 1.8); ctx.fillRect(cx+3, cy-15.3, 1.4, 1.8);
     /* зубки-бусинки */
     ctx.fillStyle='#fff'; ctx.fillRect(cx-2.2, cy-9.5, 1.6, 2); ctx.fillRect(cx+0.6, cy-9.5, 1.6, 2);
     break; }
   case 'undyne':{ /* воительница */
     /* хвост-хохолок позади */
     ctx.fillStyle='#e02040';
     ctx.fillRect(cx-12, cy-16, 4, 14); ctx.fillRect(cx-14, cy-8, 3, 6);
     /* ноги */
     drawBlocky(cx-5, cy+1, 4, 6, '#3a6ba8');
     drawBlocky(cx+1, cy+1, 4, 6, '#3a6ba8');
     /* броня */
     drawBlocky(cx-7, cy-8, 14, 10, '#3a3f4a');
     ctx.fillStyle='#8a94a8'; ctx.fillRect(cx-8, cy-8.5, 4, 4); ctx.fillRect(cx+4, cy-8.5, 4, 4);
     ctx.fillStyle='rgba(255,255,255,.15)'; ctx.fillRect(cx-7, cy-8, 14, 2);
     /* руки */
     drawBlocky(cx-10.5, cy-6, 3.5, 8, '#3a6ba8');
     drawBlocky(cx+7, cy-6, 3.5, 8, '#3a6ba8');
     /* копьё NGAAAHH */
     ctx.fillStyle='#8a5a2a'; ctx.fillRect(cx+10, cy-22, 2, 26);
     ctx.fillStyle='#c8d8e8';
     ctx.beginPath(); ctx.moveTo(cx+11, cy-26); ctx.lineTo(cx+8.4, cy-20); ctx.lineTo(cx+13.6, cy-20);
     ctx.closePath(); ctx.fill();
     /* голова */
     drawBlocky(cx-7, cy-20, 14, 11.5, '#3a6ba8');
     /* красные волосы */
     ctx.fillStyle='#e02040';
     ctx.fillRect(cx-8.5, cy-21.5, 17, 3.5);
     ctx.fillRect(cx-10.5, cy-19, 3.5, 3); ctx.fillRect(cx+7, cy-19, 3.5, 3);
     /* жабры */
     ctx.fillStyle='rgba(0,0,0,.3)';
     ctx.fillRect(cx-6.6, cy-12.5, 2, 1.2); ctx.fillRect(cx-6.6, cy-10.8, 2, 1.2);
     ctx.fillRect(cx+4.6, cy-12.5, 2, 1.2); ctx.fillRect(cx+4.6, cy-10.8, 2, 1.2);
     /* нашивка на глаз */
     ctx.fillStyle='#111'; ctx.fillRect(cx-5.6, cy-17.5, 4.8, 4.6);
     ctx.fillRect(cx-5.6, cy-16.2, 11.6, 1.4);
     /* жёлтый глаз */
     ctx.fillStyle='#f2d43a'; ctx.fillRect(cx+2.4, cy-17, 3.2, 2.6);
     ctx.fillStyle='#000'; ctx.fillRect(cx+3.6, cy-16.7, 1.4, 2.2);
     /* зубастая ухмылка */
     ctx.fillStyle='#fff'; ctx.fillRect(cx-4.5, cy-10.5, 9, 2.2);
     ctx.fillStyle='#000'; ctx.fillRect(cx-4.5, cy-10, 9, .8); ctx.fillRect(cx-4.5, cy-8.9, 9, .8);
     break; }
   case 'mettaton':{ /* робот на колесе */
     /* колесо */
     ctx.fillStyle='#000'; ctx.beginPath(); ctx.arc(cx, cy+6, 4.6, 0, 7); ctx.fill();
     ctx.fillStyle='#9a9aaa'; ctx.beginPath(); ctx.arc(cx, cy+6, 2.2, 0, 7); ctx.fill();
     /* руки с перчатками */
     drawBlocky(cx-14.5, cy-10, 5, 3.5, '#b8b8c8');
     drawBlocky(cx+9.5, cy-10, 5, 3.5, '#b8b8c8');
     ctx.fillStyle='#fff'; ctx.fillRect(cx-17, cy-11, 3.2, 5); ctx.fillRect(cx+13.8, cy-11, 3.2, 5);
     /* корпус */
     drawBlocky(cx-10, cy-17, 20, 19, '#b8b8c8');
     /* розовый неон */
     ctx.fillStyle='#ff3bd4'; ctx.fillRect(cx-9, cy-16, 18, 2);
     /* ручки по бокам */
     ctx.fillStyle='#8a8a9a'; ctx.fillRect(cx-12.5, cy-6, 2.5, 5); ctx.fillRect(cx+10, cy-6, 2.5, 5);
     /* панель приборов */
     ctx.fillStyle='#1a1a2a'; ctx.fillRect(cx-8, cy-13, 6.5, 4.5);
     ctx.fillStyle='#7ee3ff'; ctx.fillRect(cx-7, cy-12, 2.2, 2.2); ctx.fillRect(cx-3.6, cy-12, 2.2, 2.2);
     ctx.fillStyle='#1a1a2a'; ctx.fillRect(cx+1.5, cy-13, 6.5, 4.5);
     ctx.fillStyle='#f2d43a'; ctx.fillRect(cx+2.5, cy-12, 2.2, 2.2); ctx.fillRect(cx+5.9, cy-12, 2.2, 2.2);
     /* решётка динамика */
     ctx.fillStyle='#2e2e3c'; ctx.fillRect(cx-6.5, cy-7, 13, 8);
     ctx.fillStyle='#52525f';
     for(var gg=0; gg<3; gg++) ctx.fillRect(cx-5.4, cy-5.8+gg*2.7, 10.8, 1.4);
     /* нижние огоньки */
     ctx.fillStyle='#ff3bd4';
     ctx.fillRect(cx-8, cy+2, 2.2, 2.2); ctx.fillRect(cx-1.1, cy+2, 2.2, 2.2); ctx.fillRect(cx+5.8, cy+2, 2.2, 2.2);
     /* неоновая подсветка */
     ctx.save(); ctx.shadowColor='#ff3bd4'; ctx.shadowBlur=7;
     ctx.strokeStyle='rgba(255,59,212,.75)'; ctx.lineWidth=1.2;
     ctx.strokeRect(cx-10, cy-17, 20, 19); ctx.restore();
     break; }
   case 'mettaton_neo':{ /* НЕО: тёмный ангел с розовыми крыльями-пушками */
     /* крылья за корпусом */
     ctx.fillStyle='#e94fe0';
     ctx.beginPath();
     ctx.moveTo(cx-5, cy-9); ctx.lineTo(cx-23, cy-11); ctx.lineTo(cx-15, cy-4);
     ctx.lineTo(cx-24, cy+2); ctx.lineTo(cx-4, cy+3); ctx.closePath(); ctx.fill();
     ctx.beginPath();
     ctx.moveTo(cx+5, cy-9); ctx.lineTo(cx+23, cy-11); ctx.lineTo(cx+15, cy-4);
     ctx.lineTo(cx+24, cy+2); ctx.lineTo(cx+4, cy+3); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#fa86f2';
     ctx.beginPath();
     ctx.moveTo(cx-6, cy-7); ctx.lineTo(cx-19, cy-8); ctx.lineTo(cx-13, cy-2);
     ctx.lineTo(cx-19, cy+1); ctx.lineTo(cx-5, cy+1); ctx.closePath(); ctx.fill();
     ctx.beginPath();
     ctx.moveTo(cx+6, cy-7); ctx.lineTo(cx+19, cy-8); ctx.lineTo(cx+13, cy-2);
     ctx.lineTo(cx+19, cy+1); ctx.lineTo(cx+5, cy+1); ctx.closePath(); ctx.fill();
     /* ноги: серые бедра и розовые сапоги на каблуках */
     drawBlocky(cx-5, cy+1, 4, 4, '#9fc4d4');
     drawBlocky(cx+1, cy+1, 4, 4, '#9fc4d4');
     drawBlocky(cx-6.5, cy+4, 5.5, 3.2, '#f04ec8');
     drawBlocky(cx+1, cy+4, 5.5, 3.2, '#f04ec8');
     drawBlocky(cx-7.5, cy+6, 2, 1.6, '#c23a9e');
     drawBlocky(cx+5.5, cy+6, 2, 1.6, '#c23a9e');
     /* тёмный корпус */
     drawBlocky(cx-5.5, cy-9, 11, 10, '#221638');
     ctx.fillStyle='#2e2050'; ctx.fillRect(cx-4.5, cy-1, 9, 2);
     /* сердце на груди */
     ctx.fillStyle='#e84ae8';
     ctx.beginPath();
     ctx.arc(cx-1.7, cy-5.6, 2.1, 0, 7); ctx.arc(cx+1.7, cy-5.6, 2.1, 0, 7);
     ctx.moveTo(cx-3.8, cy-4.8); ctx.lineTo(cx, cy+0.2); ctx.lineTo(cx+3.8, cy-4.8); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#8ce8f8'; ctx.fillRect(cx-1.1, cy-5.2, 2.2, 2.2);
     /* руки: левая с пушкой, правая указывает */
     drawBlocky(cx-10, cy-7.5, 6, 3, '#221638');
     drawBlocky(cx+4, cy-7.5, 6.5, 3, '#221638');
     ctx.fillStyle='#9fc4d4'; ctx.fillRect(cx+10, cy-7.6, 3.4, 3.4);
     /* пушка-обрез */
     drawBlocky(cx-17, cy-8.5, 7, 5, '#aab8c2');
     ctx.fillStyle='#f04ec8'; ctx.fillRect(cx-16.4, cy-8, 2.2, 4);
     ctx.fillStyle='#0c0c14'; ctx.beginPath(); ctx.arc(cx-17.4, cy-6, 2.1, 0, 7); ctx.fill();
     ctx.fillStyle='#1a1a22'; ctx.beginPath(); ctx.arc(cx-17.4, cy-6, 1.2, 0, 7); ctx.fill();
     /* голова: чёрные волосы, белое лицо */
     drawBlocky(cx-6.5, cy-16, 13, 7, '#0d0b16');
     drawBlocky(cx-5.5, cy-13.5, 10, 5.5, '#efe9ea');
     /* прядь волос поверх лица */
     ctx.fillStyle='#0d0b16'; ctx.fillRect(cx-6.5, cy-14, 5, 1.8); ctx.fillRect(cx-6.5, cy-13, 2.2, 2.2);
     /* глаза: тёмный и серый металл */
     ctx.fillStyle='#2a2a34'; ctx.fillRect(cx-4.4, cy-12, 2.6, 2.6);
     ctx.fillStyle='#9fc4d4'; ctx.fillRect(cx+1.4, cy-12, 3, 3);
     ctx.fillStyle='#0d0b16'; ctx.fillRect(cx+1.9, cy-11.4, 1.4, 1.4);
     /* улыбка */
     ctx.fillStyle='#0d0b16'; ctx.fillRect(cx-3.4, cy-9.6, 6.4, 1.2);
     /* розовое свечение */
     ctx.save(); ctx.shadowColor='#f05be8'; ctx.shadowBlur=8;
     ctx.strokeStyle='rgba(240,91,232,.75)'; ctx.lineWidth=1.2;
     ctx.strokeRect(cx-5.5, cy-9, 11, 10); ctx.restore();
     break; }
   case 'spirit':{ /* Новогодний дух: парящий призрак в шапке Санты */
     var spT=performance.now()/1000, spB=Math.sin(spT*2.2)*2.2, spY=cy-2+spB;
     /* ледяное свечение + юбка призрака */
     ctx.save(); ctx.shadowColor='#9fe8ff'; ctx.shadowBlur=10;
     ctx.fillStyle='#dff4ff';
     ctx.beginPath();
     ctx.moveTo(cx-9, spY-6); ctx.lineTo(cx+9, spY-6); ctx.lineTo(cx+9, spY+8);
     ctx.lineTo(cx+5, spY+4); ctx.lineTo(cx+1.5, spY+8); ctx.lineTo(cx-2, spY+4);
     ctx.lineTo(cx-5.5, spY+8); ctx.lineTo(cx-9, spY+3); ctx.closePath(); ctx.fill();
     ctx.restore();
     /* глаза-тени и ротик */
     ctx.fillStyle='#2a6b8f';
     ctx.fillRect(cx-5, spY-4, 3, 3); ctx.fillRect(cx+2.5, spY-4, 3, 3);
     ctx.fillRect(cx-2.5, spY, 5, 1.6);
     /* румянец */
     ctx.fillStyle='#ff9db0'; ctx.fillRect(cx-8, spY-1.5, 2.4, 2.4); ctx.fillRect(cx+5.6, spY-1.5, 2.4, 2.4);
     /* красный шарф */
     ctx.fillStyle='#e03a3a';
     ctx.fillRect(cx-9.5, spY+2, 19, 3.4);
     ctx.fillStyle='#b32020'; ctx.fillRect(cx+5, spY+5.4, 4, 6);
     /* шапка Санты */
     ctx.fillStyle='#e03a3a';
     ctx.beginPath(); ctx.moveTo(cx-7.5, spY-9); ctx.lineTo(cx+7.5, spY-9); ctx.lineTo(cx+1, spY-17); ctx.closePath(); ctx.fill();
     ctx.fillStyle='#fff'; ctx.fillRect(cx-8.5, spY-10.5, 17, 3);
     ctx.fillStyle='#fff'; ctx.fillRect(cx+0.2, spY-19.5, 3.6, 3.6);
     /* три снежинки на орбите */
     for(var spI=0;spI<3;spI++){
       var spA=spT*1.4+spI*2.094, spX=cx+Math.cos(spA)*15, spY2=spY-4+Math.sin(spA)*5;
       ctx.strokeStyle='#cfefff'; ctx.lineWidth=1.1;
       ctx.beginPath(); ctx.moveTo(spX-2.6,spY2); ctx.lineTo(spX+2.6,spY2); ctx.moveTo(spX,spY2-2.6); ctx.lineTo(spX,spY2+2.6); ctx.stroke();
     }
     break; }
   case 'sans':{ /* скелет в толстовке */
     /* тапки */
     drawBlocky(cx-6.5, cy+4.5, 5.5, 3, '#f0a0b8');
     drawBlocky(cx+1, cy+4.5, 5.5, 3, '#f0a0b8');
     /* шорты с белыми полосками */
     drawBlocky(cx-6, cy+1, 12, 4, '#2a2a2a');
     ctx.fillStyle='#fff'; ctx.fillRect(cx-6, cy+1.5, 1, 3.2); ctx.fillRect(cx+5, cy+1.5, 1, 3.2);
     /* толстовка */
     drawBlocky(cx-7, cy-8, 14, 9, '#3a7bd5');
     ctx.fillStyle='rgba(0,0,0,.15)'; ctx.fillRect(cx-7, cy-1, 14, 2);
     /* капюшон на плечах */
     ctx.fillStyle='#3a7bd5'; ctx.fillRect(cx-9.5, cy-8.5, 3, 4.5); ctx.fillRect(cx+6.5, cy-8.5, 3, 4.5);
     /* завязки */
     ctx.fillStyle='#fff'; ctx.fillRect(cx-3, cy-7, 1.1, 4.5); ctx.fillRect(cx+1.9, cy-7, 1.1, 4.5);
     /* руки-косточки */
     drawBlocky(cx-10.5, cy-6, 3, 7.5, '#f2f2f2');
     drawBlocky(cx+7.5, cy-6, 3, 7.5, '#f2f2f2');
     /* череп */
     drawBlocky(cx-7, cy-17, 14, 9, '#f2f2f2');
     /* глазницы с белыми огоньками */
     ctx.fillStyle='#000';
     ctx.fillRect(cx-5.4, cy-15.2, 3.8, 3.8); ctx.fillRect(cx+1.6, cy-15.2, 3.8, 3.8);
     ctx.fillStyle='#fff';
     ctx.fillRect(cx-3.9, cy-14.4, 1.7, 1.7); ctx.fillRect(cx+2.7, cy-14.4, 1.7, 1.7);
     /* широкая ухмылка */
     ctx.fillStyle='#000'; ctx.fillRect(cx-6.3, cy-11.4, 12.6, 2.6);
     ctx.fillStyle='#f2f2f2';
     for(var ss=0; ss<6; ss++) ctx.fillRect(cx-5.8+ss*2.1, cy-11.4, 1, 2.6);
     break; }
   case 'asriel':{ /* козлёнок */
     /* белые ножки */
     drawBlocky(cx-5, cy+2, 4, 5, '#f2f2f2');
     drawBlocky(cx+1, cy+2, 4, 5, '#f2f2f2');
     /* зелёный свитер с жёлтой полосой */
     drawBlocky(cx-7, cy-8, 14, 10, '#4a9a4a');
     ctx.fillStyle='#f2d43a'; ctx.fillRect(cx-7, cy-5, 14, 2.2);
     /* лапки-рукава */
     drawBlocky(cx-10.5, cy-6, 3.5, 8, '#4a9a4a');
     drawBlocky(cx+7, cy-6, 3.5, 8, '#4a9a4a');
     ctx.fillStyle='#f2f2f2'; ctx.fillRect(cx-10.5, cy+1, 3.5, 2.2); ctx.fillRect(cx+7, cy+1, 3.5, 2.2);
     /* длинные уши */
     drawBlocky(cx-11.5, cy-17, 4.5, 9, '#f2f2f2');
     drawBlocky(cx+7, cy-17, 4.5, 9, '#f2f2f2');
     ctx.fillStyle='rgba(0,0,0,.2)';
     ctx.fillRect(cx-11.5, cy-9.5, 4.5, 1.8); ctx.fillRect(cx+7, cy-9.5, 4.5, 1.8);
     /* рожки */
     ctx.fillStyle='#e8d88a';
     ctx.fillRect(cx-6, cy-21.5, 3.2, 2.8); ctx.fillRect(cx+2.8, cy-21.5, 3.2, 2.8);
     /* голова */
     drawBlocky(cx-7, cy-20, 14, 11, '#f2f2f2');
     /* глазки */
     ctx.fillStyle='#3a2a2a';
     ctx.fillRect(cx-5, cy-15.5, 2.6, 3.2); ctx.fillRect(cx+2.4, cy-15.5, 2.6, 3.2);
     ctx.fillStyle='#fff';
     ctx.fillRect(cx-4.3, cy-14.9, 1.1, 1.1); ctx.fillRect(cx+3.1, cy-14.9, 1.1, 1.1);
     /* мордочка и румянец */
     ctx.fillStyle='#ffd8e8'; ctx.fillRect(cx-2.5, cy-12.5, 5, 2.2);
     ctx.fillStyle='#3a2a2a'; ctx.fillRect(cx-1, cy-12, 2, 1.2);
     ctx.fillStyle='#f4a0b8'; ctx.fillRect(cx-6, cy-12.5, 1.6, 2); ctx.fillRect(cx+4.4, cy-12.5, 1.6, 2);
     break; }
  }
  return true;
}
var UT_DRAW={napstablook:1, flowey:1, papyrus:1, alphys:1, undyne:1, mettaton:1, mettaton_neo:1, spirit:1, sans:1, asriel:1};
var GL_DRAW={
 bugnoob:function(x,y){
  ctx.fillStyle='#3a4a8c'; ctx.fillRect(x-8,y-12,16,20);
  ctx.fillStyle='#4a5cc0'; ctx.fillRect(x-8,y-12,16,4);
  ctx.fillStyle='#ffd7b0'; ctx.fillRect(x-7,y-10,14,9);
  ctx.fillStyle='#111'; ctx.fillRect(x-5,y-8,3,4); ctx.fillRect(x+2,y-8,3,4);
  ctx.fillStyle='#333'; ctx.fillRect(x-3,y-3,6,4);
  ctx.fillStyle='#2a2a2a'; ctx.fillRect(x-11,y-6,4,14); ctx.fillRect(x+7,y-6,4,14);
  var cols=['#ff0044','#00ff66','#ffee00'], i;
  for(i=0;i<4;i++){ ctx.fillStyle=cols[(performance.now()/130|0+i)%3];
    ctx.fillRect(x-12+((performance.now()/90|0)*7+i*5)%22, y-15+(i*9)%27, 3, 3); }
 },
 slime:function(x,y,tw){
  var b='#5ce65c', d='#2fae2f';
  ctx.fillStyle=d; ctx.fillRect(x-10,y-2,20,10); ctx.fillRect(x-8,y-8,16,4);
  ctx.fillStyle=b; ctx.fillRect(x-9,y-7,18,9); ctx.fillRect(x-6,y-11,12,4);
  ctx.fillStyle='#9cff9c'; ctx.fillRect(x-7,y-9,5,3);
  ctx.fillStyle='#0b2a0b'; ctx.fillRect(x-5,y-6,3,4); ctx.fillRect(x+2,y-6,3,4);
  ctx.fillStyle='#0b2a0b'; ctx.fillRect(x-1,y+1,2,3);
  ctx.fillStyle='#8bff8b'; ctx.fillRect(x-12,y+4,3,4); ctx.fillRect(x+10,y+6,3,3);
 },
 broken:function(x,y){
  ctx.save(); ctx.translate(x,y-2); ctx.rotate(Math.PI);
  ctx.fillStyle='#5a5a5a'; ctx.fillRect(-8,-14,16,20);
  ctx.fillStyle='#777'; ctx.fillRect(-8,-14,16,3);
  ctx.fillStyle='#b98a63'; ctx.fillRect(-7,-12,14,8);
  ctx.fillStyle='#111'; ctx.fillRect(-5,-10,3,3); ctx.fillRect(2,-10,3,3);
  ctx.fillStyle='#333'; ctx.fillRect(-10,-2,6,3);
  ctx.restore();
  ctx.fillStyle='#8a3b3b'; ctx.fillRect(x-2,y-16,4,20);
  ctx.fillStyle='#c94a4a'; ctx.fillRect(x-1,y-15,2,18);
  var j=(performance.now()/80|0)%2;
  ctx.fillStyle=j?'#ff5555':'#55ddff'; ctx.fillRect(x-10,y-13,3,3); ctx.fillRect(x+8,y+8,3,3);
 },
 mango:function(x,y){
  var t=performance.now()/700;
  var gold=((S.skinEq||{})['mango']==='goldmango');
  if(gold){
    /* голд-скин: блестящее золотое тело */
    var gl=Math.sin(performance.now()/300)*.5+.5;
    ctx.fillStyle='#d99a17';
    ctx.fillRect(x-6.5,y+2,5,6); ctx.fillRect(x+1.5,y+2,5,6);
    ctx.fillRect(x-8,y-8,16,10);
    ctx.fillRect(x-11.5,y-8,3.5,9); ctx.fillRect(x+8,y-8,3.5,9);
    ctx.fillStyle='rgba(255,230,110,'+(.45+.35*gl)+')';
    ctx.fillRect(x-8,y-8,16,3); ctx.fillRect(x-11.5,y-8,3.5,4);
    ctx.fillStyle='rgba(255,255,255,'+(.25+.2*gl)+')';
    ctx.fillRect(x-7,y-7,4,8); ctx.fillRect(x+3,y-7,2.4,8);
    ctx.fillStyle='rgba(120,80,0,.35)';
    ctx.fillRect(x-6.5,y+6.5,5,1.5); ctx.fillRect(x+1.5,y+6.5,5,1.5);
  } else ctx.fillStyle='#0c0c0c';
  if(!gold){
  /* блочные ноги, торс, руки */
  ctx.fillRect(x-6.5,y+2,5,6); ctx.fillRect(x+1.5,y+2,5,6);
  ctx.fillRect(x-8,y-8,16,10);
  ctx.fillRect(x-11.5,y-8,3.5,9); ctx.fillRect(x+8,y-8,3.5,9);
  }
  /* белая голова-кирпич с троллфейсом, качается как неваляшка */
  var hy=y-20+Math.sin(t*2)*0.9;
  ctx.fillStyle='#f4f4f4'; ctx.fillRect(x-8,hy-2,16,13);
  ctx.strokeStyle='#101010'; ctx.lineWidth=1.2; ctx.strokeRect(x-8,hy-2,16,13);
  ctx.fillStyle='#101010';
  ctx.beginPath(); ctx.ellipse(x-4.2,hy+2.6,1.8,1.1,-0.45,0,6.3); ctx.fill();
  ctx.beginPath(); ctx.ellipse(x+4.2,hy+2.6,1.8,1.1,0.45,0,6.3); ctx.fill();
  /* фирменная ухмылка */
  ctx.strokeStyle='#101010'; ctx.lineWidth=1.3;
  ctx.beginPath(); ctx.arc(x,hy+3.4,5,0.1*Math.PI,0.9*Math.PI); ctx.stroke();
  ctx.lineWidth=1;
  ctx.beginPath(); ctx.moveTo(x-7,hy+5.2); ctx.lineTo(x-5.6,hy+3.8); ctx.stroke();
  ctx.beginPath(); ctx.moveTo(x+7,hy+5.2); ctx.lineTo(x+5.6,hy+3.8); ctx.stroke();
 }
};
/* v6.6: уникальный визуал прокачки — набор у каждой башни свой, без повторов (проверено) */
var UPG_KIT={grenadier:{"s": 0, "c": 0, "h": 0, "a": 0, "sh": 45, "sp": 3, "hp": 5.33},bugnoob:{"s": 1, "c": 0, "h": 0, "a": 0, "sh": -10, "sp": 2, "hp": 4.27},elf:{"s": 2, "c": 0, "h": 0, "a": 0, "sh": 30, "sp": 0, "hp": 0.71},santa:{"s": 3, "c": 0, "h": 0, "a": 0, "sh": 15, "sp": 1, "hp": 2.01},noobfrozen:{"s": 4, "c": 0, "h": 0, "a": 0, "sh": -10, "sp": 2, "hp": 0.0},noob:{"s": 5, "c": 0, "h": 0, "a": 0, "sh": 15, "sp": 1, "hp": 4.15},biochem:{"s": 0, "c": 1, "h": 0, "a": 0, "sh": -10, "sp": 2, "hp": 4.27},mango:{"s": 1, "c": 1, "h": 0, "a": 0, "sh": -25, "sp": 3, "hp": 4.98},hmg:{"s": 2, "c": 1, "h": 0, "a": 0, "sh": -40, "sp": 2, "hp": 4.62},krampus:{"s": 3, "c": 1, "h": 0, "a": 0, "sh": 15, "sp": 3, "hp": 3.91},noobacid:{"s": 4, "c": 1, "h": 0, "a": 0, "sh": 45, "sp": 1, "hp": 3.08},saper:{"s": 5, "c": 1, "h": 0, "a": 0, "sh": 30, "sp": 0, "hp": 3.08},miner:{"s": 0, "c": 2, "h": 0, "a": 0, "sh": 45, "sp": 3, "hp": 3.91},asriel:{"s": 1, "c": 2, "h": 0, "a": 0, "sh": -10, "sp": 0, "hp": 0.71},snowman:{"s": 2, "c": 2, "h": 0, "a": 0, "sh": 30, "sp": 2, "hp": 0.36},omega:{"s": 3, "c": 2, "h": 0, "a": 0, "sh": -25, "sp": 3, "hp": 5.57},flowey:{"s": 4, "c": 2, "h": 0, "a": 0, "sh": -40, "sp": 0, "hp": 4.38},survivor:{"s": 5, "c": 2, "h": 0, "a": 0, "sh": 15, "sp": 1, "hp": 2.61},mettaton:{"s": 0, "c": 3, "h": 0, "a": 0, "sh": 45, "sp": 1, "hp": 5.33},papyrus:{"s": 1, "c": 3, "h": 0, "a": 0, "sh": 30, "sp": 0, "hp": 3.91},zero:{"s": 2, "c": 3, "h": 0, "a": 0, "sh": -10, "sp": 0, "hp": 5.57},nutcracker:{"s": 3, "c": 3, "h": 0, "a": 0, "sh": 15, "sp": 3, "hp": 4.74},noobgun:{"s": 4, "c": 3, "h": 0, "a": 0, "sh": 15, "sp": 1, "hp": 1.54},militarybase:{"s": 5, "c": 3, "h": 0, "a": 0, "sh": 30, "sp": 2, "hp": 1.18},undyne:{"s": 0, "c": 4, "h": 0, "a": 0, "sh": 45, "sp": 1, "hp": 4.27},sans:{"s": 1, "c": 4, "h": 0, "a": 0, "sh": -40, "sp": 2, "hp": 2.96},broken:{"s": 2, "c": 4, "h": 0, "a": 0, "sh": 30, "sp": 2, "hp": 0.0},napstablook:{"s": 3, "c": 4, "h": 0, "a": 0, "sh": -25, "sp": 1, "hp": 5.21},mason:{"s": 4, "c": 4, "h": 0, "a": 0, "sh": -25, "sp": 1, "hp": 2.01},capsule:{"s": 5, "c": 4, "h": 0, "a": 0, "sh": -10, "sp": 2, "hp": 3.67},alphys:{"s": 0, "c": 5, "h": 0, "a": 0, "sh": -25, "sp": 1, "hp": 4.03},soldat:{"s": 1, "c": 5, "h": 0, "a": 0, "sh": 15, "sp": 1, "hp": 4.38},slime:{"s": 2, "c": 5, "h": 0, "a": 0, "sh": -25, "sp": 3, "hp": 2.13}};
var ORB_KIT={bugnoob:{"dir": 1, "spd": 520, "r1": 15, "asp": 0.3, "shape": 0, "ph": 1.87},slime:{"dir": 1, "spd": 640, "r1": 15, "asp": 0.3, "shape": 1, "ph": 1.34},broken:{"dir": 1, "spd": 760, "r1": 15, "asp": 0.3, "shape": 2, "ph": 1.2},mango:{"dir": -1, "spd": 880, "r1": 15, "asp": 0.3, "shape": 0, "ph": 5.48},napstablook:{"dir": -1, "spd": 1000, "r1": 15, "asp": 0.3, "shape": 1, "ph": 0.8},flowey:{"dir": -1, "spd": 520, "r1": 17, "asp": 0.42, "shape": 2, "ph": 3.74},papyrus:{"dir": 1, "spd": 640, "r1": 17, "asp": 0.42, "shape": 0, "ph": 5.08},alphys:{"dir": 1, "spd": 760, "r1": 17, "asp": 0.42, "shape": 1, "ph": 0.4},undyne:{"dir": 1, "spd": 880, "r1": 17, "asp": 0.42, "shape": 2, "ph": 1.87},mettaton:{"dir": -1, "spd": 1000, "r1": 17, "asp": 0.42, "shape": 0, "ph": 0.67},sans:{"dir": -1, "spd": 520, "r1": 19, "asp": 0.55, "shape": 1, "ph": 3.74},asriel:{"dir": -1, "spd": 640, "r1": 19, "asp": 0.55, "shape": 2, "ph": 0.4}};
/* ----- ТЕМАТИЧЕСКИЕ ПАЛИТРЫ НАРЯДА: цвет по роду башни, а не по редкости ----- */
var OUTFIT_C={
 elf:['#1f7a33','#2fa94c','#15551f','#ffd76a'],
 snowman:['#cfe0ee','#f2f8fd','#8fc4e8','#5aa7dd'],
 nutcracker:['#a01f1f','#c83232','#6b1414','#ffd76a'],
 santa:['#b02020','#d43c3c','#7a1414','#f5f0e6'],
 krampus:['#4a2f1e','#6b452c','#2f1f14','#c96a2a'],
 noob:['#6b6f78','#9aa0a8','#43474f','#aeb4e8'],
 noobgun:['#555b3e','#7a8055','#33361f','#c9d2dc'],
 miner:['#6b4a2a','#8f6a42','#42301a','#f2b53a'],
 mason:['#c8741f','#e8931f','#8a4a10','#ffd76a'],
 noobfrozen:['#3a7fd4','#5aa7dd','#1f4a8a','#bfe9ff'],
 noobacid:['#4f8f2f','#8ee03e','#2f5f1a','#c9f28a'],
 soldat:['#5a6642','#7a8a55','#3a422c','#d9c9a0'],
 hmg:['#4a5533','#6b7a45','#2c331e','#c9d2dc'],
 grenadier:['#55603e','#77854f','#374026','#e8a13a'],
 saper:['#3f4a2c','#5f6f42','#272f1a','#e8862a'],
 militarybase:['#5f6a44','#828f5f','#3f4730','#d9c9a0'],
 survivor:['#6b4a2a','#8f6a42','#42301a','#c9a86a'],
 biochem:['#dfe8e2','#f4faf6','#4fae5f','#8ee03e'],
 capsule:['#dfe4ea','#f4f6fa','#8a5ad4','#c9a2ff'],
 zero:['#d4b52a','#f2d94a','#8f7a14','#fff1a0'],
 omega:['#2f343c','#4a525c','#1c1f24','#ff5b5b'],
 police:['#1f3a6b','#2f5a9e','#14224a','#7ec9f2'],
 trooper1916:['#6b6244','#8f8455','#433d29','#c9b28a'],
 butcher:['#7a1f1f','#a83232','#4a1414','#e14b3a'],
 hypnoob:['#3f4d5c','#7fa8b8','#22303c','#ffb02e'],
 hypcop:['#22305c','#2f4a8a','#14224a','#ffb02e'],
 hypeng:['#2c4a63','#3f6a8a','#1c3344','#ffb02e'],
 hyplaser:['#7a1f1f','#a83232','#4a1414','#ffb02e']
};
function drawTower(tw){
  var def=T(tw.id), lv=def.lv[tw.lv], rcol=RARITY[def.rarity].col;
  var eq=(S.skinEq||{})[def.id], sd=eq&&SKIN_DEFS[eq];
  var sk=(sd&&sd.tower===def.id)?sd.pal:(SKIN[def.id]||[rcol,'none','none']);
  var body=sk[0], hat=sk[1], wpn=sk[2], face=sk[3]||'';
  var OC=OUTFIT_C[def.id]||[hexShade(rcol,-55),hexShade(rcol,-15),hexShade(rcol,-45),rcol];
  var cx=tw.c*TILE+16, cy=tw.r*TILE+16+Math.sin(performance.now()/560+tw.c*1.7+tw.r*2.3)*.8,
      sc=def.h||1;
  /* прицеливание: пока враг в радиусе — башня смотрит на него */
  var aimNow=performance.now(), aiming=(aimNow-(tw.lastTgt||0)<1500), aa=tw.aimA||0;
  var flip=(aiming&&Math.cos(aa)<0)?-1:1, rA=flip<0?Math.PI-aa:aa;
  if(rA>1.15) rA=1.15; if(rA<-1.15) rA=-1.15;
  ctx.save();
  ctx.translate(cx, tw.r*TILE+30); ctx.scale(sc, sc); ctx.translate(-cx, -(tw.r*TILE+30));
  if(tw.rec){ ctx.translate(-Math.cos(rA)*tw.rec*2.6, -Math.sin(rA)*tw.rec*2.6); }
  if(flip<0){ ctx.translate(cx,0); ctx.scale(-1,1); ctx.translate(-cx,0); }
  if(aiming){ var lean=Math.max(-.14,Math.min(.14,Math.sin(aa)*.24));
    ctx.translate(cx,tw.r*TILE+29); ctx.rotate(lean); ctx.translate(-cx,-(tw.r*TILE+29)); }
  ctx.fillStyle='rgba(0,0,0,.3)'; ctx.beginPath(); ctx.ellipse(cx, tw.r*TILE+29, 13, 4, 0, 0, 7); ctx.fill();
  if(def.id.indexOf('hyp')===0){
    var hgp=.55+.3*Math.sin(performance.now()/560);
    var hga=ctx.createRadialGradient(cx, tw.r*TILE+24, 2, cx, tw.r*TILE+24, 21);
    hga.addColorStop(0,'rgba(255,176,46,'+(.42*hgp).toFixed(3)+')');
    hga.addColorStop(1,'rgba(255,176,46,0)');
    ctx.fillStyle=hga; ctx.fillRect(cx-21, tw.r*TILE+8, 42, 34);
  } else if(def.rarity==='epic'||def.rarity==='legend'||def.rarity==='myth'){
    var gg=ctx.createRadialGradient(cx, tw.r*TILE+24, 2, cx, tw.r*TILE+24, 19);
    gg.addColorStop(0, rcol+'66'); gg.addColorStop(1, rcol+'00');
    ctx.fillStyle=gg; ctx.fillRect(cx-19, tw.r*TILE+8, 38, 32);
  }
  /* вид по уровню: аура под ногами — свой стиль у каждой башни */
  if(tw.lv>0){
    var K=UPG_KIT[def.id]||{s:0,c:0,h:0,a:0,sh:0,sp:1,hp:0};
    var lcol=hexShade(rcol,K.sh);
    var lvp=.7+.3*Math.sin(performance.now()/(230+K.sp*110)+tw.c*1.3+K.hp);
    var lar=15+tw.lv*4, gy=tw.r*TILE+29;
    if(K.a===0){
      var lag=ctx.createRadialGradient(cx,gy,2,cx,gy,lar);
      lag.addColorStop(0,rgbaStr(lcol,tw.lv>1?.67:.47)); lag.addColorStop(1,rgbaStr(lcol,0));
      ctx.globalAlpha=lvp; ctx.fillStyle=lag;
      ctx.fillRect(cx-lar,gy-lar,lar*2,lar*2); ctx.globalAlpha=1;
    } else if(K.a===1){
      ctx.globalAlpha=lvp; ctx.strokeStyle=lcol; ctx.lineWidth=2;
      ctx.beginPath(); ctx.ellipse(cx,gy,lar,lar*.38,0,0,7); ctx.stroke(); ctx.globalAlpha=1;
    } else if(K.a===2){
      ctx.globalAlpha=lvp; ctx.strokeStyle=lcol; ctx.lineWidth=1.6;
      ctx.beginPath(); ctx.ellipse(cx,gy,lar,lar*.36,0,0,7); ctx.stroke();
      ctx.beginPath(); ctx.ellipse(cx,gy,lar*.62,lar*.22,0,0,7); ctx.stroke(); ctx.globalAlpha=1;
    } else if(K.a===3){
      ctx.globalAlpha=lvp*.9; ctx.strokeStyle=lcol; ctx.lineWidth=1.6;
      ctx.save(); ctx.translate(cx,gy); ctx.rotate(performance.now()/900*(K.sp%2?1:-1)+K.hp);
      ctx.strokeRect(-lar*.7,-lar*.28,lar*1.4,lar*.56); ctx.restore(); ctx.globalAlpha=1;
    } else if(K.a===4){
      ctx.globalAlpha=lvp; ctx.fillStyle=lcol;
      for(var lad=0;lad<4;lad++){
        var laa=performance.now()/(500+K.sp*150)+lad*1.5708+K.hp;
        ctx.beginPath(); ctx.arc(cx+Math.cos(laa)*lar*.8, gy+Math.sin(laa)*lar*.28, 1.8,0,7); ctx.fill();
      } ctx.globalAlpha=1;
    } else {
      var lag2=ctx.createRadialGradient(cx,gy,1,cx,gy,lar*.75);
      lag2.addColorStop(0,rgbaStr(lcol,.53)); lag2.addColorStop(1,rgbaStr(lcol,0));
      ctx.globalAlpha=lvp; ctx.fillStyle=lag2; ctx.fillRect(cx-lar,gy-lar,lar*2,lar*2);
      ctx.strokeStyle=lcol; ctx.lineWidth=1.2;
      ctx.beginPath(); ctx.ellipse(cx,gy,lar*.75,lar*.26,0,0,7); ctx.stroke(); ctx.globalAlpha=1;
    }
  }
if(face==='field'){
    drawBlocky(cx-11, cy+2, 22, 6, '#6b4a2a');
    ctx.fillStyle='#39b54a'; for(var f=0;f<4;f++) ctx.fillRect(cx-9+f*5, cy, 2, 5);
  }
  if(face==='bag'){ drawBlocky(cx-12, cy-4, 6, 7, '#8a5a2a'); }
  if(GL_DRAW[def.id]){ var gsc=(tw&&tw.isClone)?.55:1;
    if(gsc!==1){ ctx.save(); ctx.translate(cx,cy); ctx.scale(gsc,gsc); GL_DRAW[def.id](0,0,tw); ctx.restore(); }
    else GL_DRAW[def.id](cx,cy,tw); }
  else if(UT_DRAW[def.id]){ drawUTChar(def.id, cx, cy); }
  else {
  if(tw.lv>1){ /* плащ командира — свой фасон у каждой башни */
    var lcf=Math.sin(performance.now()/260+tw.c*2)*1.6;
    var cmain=OC[0], cmain2=OC[1], ctrim=OC[2];
    if(K.c===0){
      ctx.fillStyle=cmain; ctx.fillRect(cx-8+lcf, cy-10, 18, 22);
      ctx.fillStyle=cmain2; ctx.fillRect(cx-7.5+lcf, cy-11, 16, 21);
      ctx.fillStyle=ctrim; ctx.fillRect(cx-7.5+lcf, cy-11, 16, 2.4);
    } else if(K.c===1){
      ctx.fillStyle=cmain; ctx.beginPath();
      ctx.moveTo(cx-8+lcf, cy-11);
      ctx.quadraticCurveTo(cx-13+lcf*2, cy+2, cx-9+lcf*2.4, cy+14);
      ctx.lineTo(cx+9+lcf*2.4, cy+13);
      ctx.quadraticCurveTo(cx+11+lcf, cy, cx+9, cy-11); ctx.closePath(); ctx.fill();
      ctx.fillStyle=cmain2; ctx.fillRect(cx-6+lcf, cy-11, 14, 2.2);
    } else if(K.c===2){
      ctx.fillStyle=cmain; ctx.beginPath();
      ctx.moveTo(cx+8, cy-11); ctx.quadraticCurveTo(cx+18+lcf, cy+4, cx+12+lcf*2, cy+16);
      ctx.lineTo(cx+8+lcf, cy+12); ctx.lineTo(cx+8, cy-11); ctx.closePath(); ctx.fill();
    } else if(K.c===3){
      ctx.fillStyle=cmain; ctx.beginPath();
      ctx.moveTo(cx-8+lcf, cy-11); ctx.lineTo(cx+9+lcf, cy-11);
      ctx.lineTo(cx+9+lcf*2, cy+12);
      for(var ltj=0;ltj<4;ltj++) ctx.lineTo(cx+9-ltj*5+lcf*2, cy+12-(ltj%2?5:0));
      ctx.closePath(); ctx.fill();
      ctx.fillStyle=cmain2; ctx.fillRect(cx-7.5+lcf, cy-11, 16, 2);
    } else if(K.c===4){
      ctx.fillStyle=cmain; ctx.fillRect(cx-8+lcf, cy-10, 18, 22);
      ctx.fillStyle=cmain2; ctx.fillRect(cx-7.5+lcf, cy-11, 16, 21);
      ctx.fillStyle=lcol; ctx.fillRect(cx-8+lcf, cy+8, 18, 2.6);
    } else if(K.c===5){
      ctx.fillStyle=cmain; ctx.fillRect(cx-8+lcf, cy-10, 18, 22);
      ctx.fillStyle=cmain2; ctx.fillRect(cx-7.5+lcf, cy-11, 16, 21);
      ctx.save(); ctx.beginPath(); ctx.rect(cx-8+lcf, cy-11, 17, 23); ctx.clip();
      ctx.fillStyle=OC[1];
      for(var lst=0;lst<5;lst++) ctx.fillRect(cx-10+lst*6+lcf, cy-11, 2.2, 23);
      ctx.restore();
    } else if(K.c===6){
      ctx.fillStyle=cmain; ctx.fillRect(cx-8+lcf, cy-10, 18, 17);
      ctx.fillStyle=cmain2; ctx.fillRect(cx-7.5+lcf, cy-11, 16, 21);
      ctx.fillStyle=ctrim;
      for(var lsc=0;lsc<3;lsc++){ ctx.beginPath(); ctx.arc(cx-4.5+lsc*5.4+lcf, cy+7, 2.7, 0, Math.PI); ctx.fill(); }
    } else if(K.c===7){
      ctx.fillStyle=cmain; ctx.fillRect(cx-8+lcf, cy-4, 18, 16);
      ctx.fillStyle=cmain2; ctx.fillRect(cx-7.5+lcf, cy-5, 16, 15);
      ctx.fillStyle=hexShade(OC[1],28);
      for(var lfur=0;lfur<6;lfur++) ctx.fillRect(cx-8+lfur*3+lcf, cy-7+((lfur%2)*1.4), 3, 3.4);
    } else if(K.c===8){
      ctx.fillStyle=lcol; ctx.fillRect(cx+2, cy-11, 4.4, 18);
      ctx.fillStyle=cmain2; ctx.fillRect(cx+2, cy+5, 4.4, 3.2);
    } else {
      ctx.fillStyle=cmain;
      ctx.beginPath(); ctx.moveTo(cx-8, cy-11); ctx.lineTo(cx-20-lcf, cy+8);
      ctx.lineTo(cx-14-lcf, cy+10); ctx.lineTo(cx-6, cy-8); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(cx+8, cy-11); ctx.lineTo(cx+20+lcf, cy+8);
      ctx.lineTo(cx+14+lcf, cy+10); ctx.lineTo(cx+6, cy-8); ctx.closePath(); ctx.fill();
    }
  }
var pants=hexShade(body,-48);
  function part(x,y,w,h,base,sh){ base=cssCol(base); // объёмная деталь: свет сверху-слева, тень снизу-справа, обводка
    var g=null;
    try{ g=ctx.createLinearGradient(x, y, x+w, y+h); }catch(e){}
    var _b=cssCol(base); if(g){ g.addColorStop(0, hexShade(_b,34)); g.addColorStop(.55, _b); g.addColorStop(1, hexShade(_b, sh===undefined?-46:sh)); }
    ctx.fillStyle='rgba(0,0,0,.35)'; ctx.fillRect(x+1.5, y+2, w, h);
    ctx.fillStyle='#000'; ctx.fillRect(x-1, y-1, w+2, h+2);
    if(g) ctx.fillStyle=g; else ctx.fillStyle=cssCol(base);
    ctx.fillRect(x, y, w, h);
    ctx.fillStyle='rgba(255,255,255,.3)'; ctx.fillRect(x, y, w, 1.4);
    ctx.fillStyle='rgba(0,0,0,.28)'; ctx.fillRect(x, y+h-1.4, w, 1.4);
  }
  // ноги со швом
  part(cx-6, cy+4, 5, 8, pants);
  part(cx+1, cy+4, 5, 8, pants);
  ctx.fillStyle='rgba(0,0,0,.28)'; ctx.fillRect(cx-2, cy+4, 1.5, 8);
  // ботинки с подошвой
  part(cx-7.5, cy+11.5, 7, 2.5, '#2b2b2b');
  part(cx+0.5, cy+11.5, 7, 2.5, '#2b2b2b');
  ctx.fillStyle='rgba(255,255,255,.2)'; ctx.fillRect(cx-7.5, cy+11.5, 7, 1); ctx.fillRect(cx+0.5, cy+11.5, 7, 1);
  // руки с локтевым сгибом и кистями
  part(cx-12.5, cy-12, 4.5, 11, body);
  part(cx+8, cy-12, 4.5, 11, body);
  ctx.fillStyle=hexShade(body,-58); ctx.fillRect(cx-12.5, cy-4, 4.5, 1.2); ctx.fillRect(cx+8, cy-4, 4.5, 1.2);
  part(cx-12.5, cy-1.5, 4.5, 3.5, '#f0c27a');
  part(cx+8, cy-1.5, 4.5, 3.5, '#f0c27a');
  // торс с воротником и ремнём
  part(cx-8, cy-12, 16, 16, body);
  ctx.fillStyle=hexShade(body,-72); ctx.fillRect(cx-8, cy-12, 16, 2);
  ctx.fillStyle='rgba(255,255,255,.13)'; ctx.fillRect(cx-6.5, cy-9.5, 4.5, 9);
  ctx.fillStyle='#2b2b2b'; ctx.fillRect(cx-8, cy+1, 16, 2);
  ctx.fillStyle='#f2b53a'; ctx.fillRect(cx-1, cy+1, 2, 2);
  if(tw.lv>0){ /* наплечники — свой фасон у каждой башни */
    var lcol3=OC[3];
    if(K.s===0){
      part(cx-14.5, cy-14.5, 6.5, 5.5, lcol3);
      part(cx+8, cy-14.5, 6.5, 5.5, lcol3);
    } else if(K.s===1){
      ctx.fillStyle='#000'; ctx.fillRect(cx-15, cy-15.2, 8, 7); ctx.fillRect(cx+7.4, cy-15.2, 8, 7);
      ctx.fillStyle=lcol3; ctx.fillRect(cx-14.5, cy-14.5, 7, 5.2); ctx.fillRect(cx+8, cy-14.5, 7, 5.2);
      ctx.fillStyle=hexShade(lcol3,40); ctx.fillRect(cx-14.5, cy-14.5, 7, 1.6); ctx.fillRect(cx+8, cy-14.5, 7, 1.6);
      ctx.fillStyle=hexShade(lcol3,-40);
      ctx.beginPath(); ctx.arc(cx-11, cy-9.3, 3.2, Math.PI, 0); ctx.fill();
      ctx.beginPath(); ctx.arc(cx+11.4, cy-9.3, 3.2, Math.PI, 0); ctx.fill();
    } else if(K.s===2){
      ctx.fillStyle='#000';
      ctx.beginPath(); ctx.moveTo(cx-15.5, cy-9.5); ctx.lineTo(cx-14.5, cy-16); ctx.lineTo(cx-7.5, cy-16); ctx.lineTo(cx-8, cy-9.5); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(cx+8, cy-9.5); ctx.lineTo(cx+7.5, cy-16); ctx.lineTo(cx+14.5, cy-16); ctx.lineTo(cx+15.5, cy-9.5); ctx.closePath(); ctx.fill();
      ctx.fillStyle=lcol3;
      ctx.beginPath(); ctx.moveTo(cx-15, cy-10); ctx.lineTo(cx-14.2, cy-15.4); ctx.lineTo(cx-8, cy-15.4); ctx.lineTo(cx-8.5, cy-10); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(cx+8.5, cy-10); ctx.lineTo(cx+8, cy-15.4); ctx.lineTo(cx+14.2, cy-15.4); ctx.lineTo(cx+15, cy-10); ctx.closePath(); ctx.fill();
    } else if(K.s===3){
      part(cx-14, cy-16.4, 6.5, 3.2, lcol3);
      part(cx+7.5, cy-16.4, 6.5, 3.2, lcol3);
      part(cx-15, cy-13.6, 7.5, 3.6, hexShade(lcol3,-25));
      part(cx+7, cy-13.6, 7.5, 3.6, hexShade(lcol3,-25));
    } else if(K.s===4){
      part(cx-14.5, cy-14.5, 6.5, 5.5, lcol3);
      part(cx+8, cy-14.5, 6.5, 5.5, lcol3);
      ctx.fillStyle=hexShade(lcol3,-45);
      ctx.beginPath(); ctx.moveTo(cx-14.5,cy-14.5); ctx.lineTo(cx-12.6,cy-18.6); ctx.lineTo(cx-10.4,cy-14.5); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(cx+10.4,cy-14.5); ctx.lineTo(cx+12.6,cy-18.6); ctx.lineTo(cx+14.5,cy-14.5); ctx.closePath(); ctx.fill();
    } else {
      ctx.strokeStyle=lcol3; ctx.lineWidth=2.2;
      ctx.beginPath(); ctx.arc(cx-11, cy-13.4, 3.6, Math.PI*.95, Math.PI*2.05); ctx.stroke();
      ctx.beginPath(); ctx.arc(cx+11.4, cy-13.4, 3.6, Math.PI*.95, Math.PI*2.05); ctx.stroke();
      ctx.strokeStyle='rgba(0,0,0,.55)'; ctx.lineWidth=1;
    }
    /* знак ранга: ромб в цвете набора */
    ctx.fillStyle=lcol3; ctx.beginPath();
    ctx.moveTo(cx, cy-8.4); ctx.lineTo(cx+2.8, cy-5.6); ctx.lineTo(cx, cy-2.8); ctx.lineTo(cx-2.8, cy-5.6); ctx.closePath(); ctx.fill();
    ctx.strokeStyle='rgba(0,0,0,.55)'; ctx.lineWidth=1; ctx.stroke();
  }
  if(def.id.indexOf('hyp')===0 && def.id!=='hypmech'){ /* гипер-костюм кейса */
    var hsp=.5+.4*Math.sin(performance.now()/430+tw.c*1.1);
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-8,cy-12,16,16);
    ctx.fillStyle='#2a2e38'; ctx.fillRect(cx-7,cy-11,14,14);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-8,cy-12,16,1.8);
    var hgr=ctx.createRadialGradient(cx,cy-6,1,cx,cy-6,7);
    hgr.addColorStop(0,'rgba(255,176,46,'+(.4+.5*hsp).toFixed(3)+')'); hgr.addColorStop(1,'rgba(255,176,46,0)');
    ctx.fillStyle=hgr; ctx.fillRect(cx-7,cy-13,14,14);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-4,cy-9,8,2.2);
    ctx.fillStyle='rgba(126,227,255,.8)'; ctx.fillRect(cx-8,cy+1,16,2);
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-15.5,cy-15,7.5,6); ctx.fillRect(cx+8,cy-15,7.5,6);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-15.5,cy-15,7.5,1.4); ctx.fillRect(cx+8,cy-15,7.5,1.4);
  }
  if(def.id==='hypmech'){ /* меха-костюм гипер мехи */
    var msp=.5+.5*Math.sin(performance.now()/430+tw.c*1.7);
    /* наплечные блоки с антеннами и выхлопными трубами */
    ctx.fillStyle='#14161d'; ctx.fillRect(cx-18,cy-19,9.5,9); ctx.fillRect(cx+8.5,cy-19,9.5,9);
    ctx.fillStyle='#2a2e38'; ctx.fillRect(cx-17,cy-18,7.5,7); ctx.fillRect(cx+9.5,cy-18,7.5,7);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-17,cy-18,7.5,1.6); ctx.fillRect(cx+9.5,cy-18,7.5,1.6);
    ctx.fillStyle='#3a3f4c'; ctx.fillRect(cx-16.4,cy-24,2.4,5); ctx.fillRect(cx+14,cy-24,2.4,5);
    ctx.fillStyle='rgba(255,176,46,'+(.3+.6*msp).toFixed(3)+')';
    ctx.fillRect(cx-16,cy-26.4,1.6,2.4); ctx.fillRect(cx+14.4,cy-26.4,1.6,2.4);
    ctx.strokeStyle='#3a3f4c'; ctx.lineWidth=1.2;
    ctx.beginPath(); ctx.moveTo(cx-13,cy-19); ctx.lineTo(cx-13,cy-27); ctx.stroke();
    ctx.beginPath(); ctx.moveTo(cx+13,cy-19); ctx.lineTo(cx+13,cy-27); ctx.stroke();
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-13.6,cy-28.4,1.2,1.6); ctx.fillRect(cx+12.4,cy-28.4,1.2,1.6);
    /* наручи */
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-14.5,cy-13.5,6,13); ctx.fillRect(cx+8.5,cy-13.5,6,13);
    ctx.fillStyle='#2a2e38'; ctx.fillRect(cx-13.7,cy-12.7,4.4,11.4); ctx.fillRect(cx+9.3,cy-12.7,4.4,11.4);
    ctx.fillStyle='rgba(126,227,255,.75)'; ctx.fillRect(cx-13.7,cy-7,4.4,1.4); ctx.fillRect(cx+9.3,cy-7,4.4,1.4);
    /* грудная броня с кокпитом */
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-9.5,cy-13.5,19,18.5);
    ctx.fillStyle='#2a2e38'; ctx.fillRect(cx-8.5,cy-12.5,17,16.5);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-9.5,cy-13.5,19,2);
    var mcg=ctx.createLinearGradient(cx-4,cy-11,cx+4,cy-8);
    mcg.addColorStop(0,'rgba(126,227,255,'+(.5+.4*msp).toFixed(3)+')');
    mcg.addColorStop(1,'rgba(70,160,255,'+(.5+.4*msp).toFixed(3)+')');
    ctx.fillStyle='#0a0c12'; ctx.fillRect(cx-4.5,cy-11.5,9,5);
    ctx.fillStyle=mcg; ctx.fillRect(cx-3.8,cy-10.9,7.6,3.8);
    /* рёбра брони и янтарное ядро */
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-8.5,cy-5.4,17,1.4); ctx.fillRect(cx-8.5,cy-3.2,17,1.4);
    var mcr=ctx.createRadialGradient(cx,cy-.6,.5,cx,cy-.6,4.5);
    mcr.addColorStop(0,'rgba(255,176,46,'+(.45+.55*msp).toFixed(3)+')'); mcr.addColorStop(1,'rgba(255,176,46,0)');
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-1.7,cy-2.2,3.4,3.4);
    ctx.fillStyle=mcr; ctx.fillRect(cx-4.5,cy-5.1,9,9);
    /* пояс с неоновой линией и пряжкой */
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-9.5,cy+2.6,19,3.2);
    ctx.fillStyle='rgba(126,227,255,.8)'; ctx.fillRect(cx-9.5,cy+3.4,19,1.2);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-1.8,cy+2.6,3.6,3.2);
    /* набедренные пластины, голени и ботинки-платформы */
    ctx.fillStyle='#1c1f26'; ctx.fillRect(cx-8.5,cy+4.8,7,4.5); ctx.fillRect(cx+1.5,cy+4.8,7,4.5);
    ctx.fillStyle='#2a2e38'; ctx.fillRect(cx-7.5,cy+6.6,5.5,5.2); ctx.fillRect(cx+2,cy+6.6,5.5,5.2);
    ctx.fillStyle='#3a3f4c'; ctx.fillRect(cx-7,cy+8.6,4.5,1.6); ctx.fillRect(cx+2.5,cy+8.6,4.5,1.6);
    ctx.fillStyle='rgba(126,227,255,.75)'; ctx.fillRect(cx-7.5,cy+10.9,5.5,1.2); ctx.fillRect(cx+2,cy+10.9,5.5,1.2);
    ctx.fillStyle='#14161d'; ctx.fillRect(cx-9,cy+11.8,8.5,3.6); ctx.fillRect(cx+.5,cy+11.8,8.5,3.6);
    ctx.fillStyle='rgba(126,227,255,.5)'; ctx.fillRect(cx-9,cy+14.8,8.5,1); ctx.fillRect(cx+.5,cy+14.8,8.5,1);
  }
// голова: объём, подбородок, уши
  part(cx-6, cy-22, 12, 10, '#f0c27a');
  ctx.fillStyle='rgba(0,0,0,.14)'; ctx.fillRect(cx-6, cy-13, 12, 1);
  ctx.fillStyle='#dfae68'; ctx.fillRect(cx-7, cy-19, 1, 3); ctx.fillRect(cx+6, cy-19, 1, 3);
  if(face==='shades'){ ctx.fillStyle='#111'; ctx.fillRect(cx-6,cy-19,12,3);
    ctx.fillStyle='#444'; ctx.fillRect(cx-5,cy-18,4,1.5); ctx.fillRect(cx+1,cy-18,4,1.5); }
  else if(face==='hyperglasses'){ /* гипер-очки кейса: янтарные линзы, неоновый блик */
    var hg=.5+.5*Math.sin(performance.now()/430);
    ctx.fillStyle='#14141c'; ctx.fillRect(cx-7,cy-20.2,14,4.6);
    ctx.fillStyle='#ffb02e'; ctx.fillRect(cx-6,cy-19.4,5.2,3); ctx.fillRect(cx+.8,cy-19.4,5.2,3);
    ctx.fillStyle='#c27a10'; ctx.fillRect(cx-1.2,cy-19.2,2.4,2.4);
    ctx.fillStyle='rgba(126,227,255,'+(.3+.45*hg).toFixed(3)+')';
    ctx.fillRect(cx-6,cy-17.6,5.2,.9); ctx.fillRect(cx+.8,cy-17.6,5.2,.9);
  }
  else if(face==='visor'){ ctx.fillStyle='#1a1a2a'; ctx.fillRect(cx-6,cy-20,12,4);
    ctx.fillStyle='#7ee3ff'; ctx.fillRect(cx-4,cy-19,8,2); }
  else if(face==='gasmask'){ ctx.fillStyle='#4a4a4a'; ctx.fillRect(cx-6,cy-21,12,8);
    ctx.fillStyle='#222'; ctx.fillRect(cx-5,cy-19,3,2); ctx.fillRect(cx+2,cy-19,3,2);
    ctx.fillStyle='#666'; ctx.fillRect(cx-2,cy-16,4,3); }
  else if(face==='weld'){ ctx.fillStyle='#2a2a2a'; ctx.fillRect(cx-6,cy-22,12,10);
    ctx.fillStyle='#7ee3ff'; ctx.fillRect(cx-4,cy-19,8,3); }
  else if(face==='w1916'){ ctx.fillStyle='rgba(0,0,0,.22)'; ctx.fillRect(cx-6,cy-22,12,2.6);
    ctx.fillStyle='#000'; ctx.fillRect(cx-4,cy-19,2.5,2.5); ctx.fillRect(cx+2,cy-19,2.5,2.5);
    ctx.fillStyle='#fff'; ctx.fillRect(cx-3.6,cy-18.6,1,1); ctx.fillRect(cx+2.4,cy-18.6,1,1); }
  else if(face==='butch'){ ctx.fillStyle='rgba(0,0,0,.18)'; ctx.fillRect(cx-6,cy-22,12,2);
    ctx.fillStyle='#2a2620'; ctx.fillRect(cx-4,cy-19,2.5,2.5); ctx.fillRect(cx+2,cy-19,2.5,2.5);
    ctx.fillStyle='#555'; ctx.fillRect(cx-3.3,cy-18.7,1,1); ctx.fillRect(cx+2.7,cy-18.7,1,1); }
  else if(face==='shadow'){ ctx.fillStyle='rgba(0,0,0,.8)'; ctx.fillRect(cx-6,cy-22,12,10);
    ctx.fillStyle='#e14b3b'; ctx.fillRect(cx-4,cy-19,2,2); ctx.fillRect(cx+2,cy-19,2,2); }
  else { ctx.fillStyle='#000'; ctx.fillRect(cx-4,cy-19,2.5,2.5); ctx.fillRect(cx+2,cy-19,2.5,2.5); ctx.fillStyle='#fff'; ctx.fillRect(cx-3.6,cy-18.6,1,1); ctx.fillRect(cx+2.4,cy-18.6,1,1); }
  drawHat(hat, cx, cy-17, body);
  if(tw.lv>1){ /* головной убор 3-го уровня — свой у каждой башни, поверх своей шляпы */
    var lcol4=OC[3];
    ctx.fillStyle=lcol4;
    if(K.h===0){ for(var lhc=0;lhc<3;lhc++) ctx.fillRect(cx-4.6+lhc*3.4, cy-25.4+Math.abs(lhc-1)*1.8, 2.4, 4.4); }
    else if(K.h===1){
      ctx.fillRect(cx+4.4, cy-27.4, 1.5, 6.4);
      ctx.fillStyle=((performance.now()/420|0)%2)?lcol4:'#ffffff';
      ctx.fillRect(cx+3.7, cy-29.6, 2.9, 2.9);
    } else if(K.h===2){
      ctx.fillRect(cx-5.9, cy-27.4, 1.5, 6.4);
      ctx.fillStyle=((performance.now()/380|0)%2)?lcol4:'#ffffff';
      ctx.fillRect(cx-6.6, cy-29.6, 2.9, 2.9);
    } else if(K.h===3){
      ctx.beginPath(); ctx.moveTo(cx-5.6,cy-22); ctx.lineTo(cx-9.2,cy-27.4); ctx.lineTo(cx-3.4,cy-23.4); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(cx+5.6,cy-22); ctx.lineTo(cx+9.2,cy-27.4); ctx.lineTo(cx+3.4,cy-23.4); ctx.closePath(); ctx.fill();
    } else if(K.h===4){
      var lhb=Math.sin(performance.now()/540+K.hp)*1.4;
      ctx.strokeStyle=lcol4; ctx.lineWidth=2;
      ctx.beginPath(); ctx.ellipse(cx, cy-27.6+lhb, 5.4, 1.9, 0, 0, 7); ctx.stroke();
      ctx.strokeStyle='rgba(0,0,0,.4)'; ctx.lineWidth=1;
    } else if(K.h===5){
      ctx.save(); ctx.translate(cx-6.4, cy-24.2); ctx.rotate(-.5);
      ctx.fillStyle=lcol4; ctx.fillRect(-1.1, -4.8, 2.2, 7);
      ctx.fillStyle=hexShade(lcol4,35); ctx.fillRect(-1.1, -4.8, 2.2, 2.2);
      ctx.restore();
    } else if(K.h===6){
      ctx.fillStyle=lcol4; ctx.fillRect(cx-4.8, cy-26.6, 9.6, 2.2);
      ctx.fillRect(cx-5.6, cy-24.4, 1.8, 3.4); ctx.fillRect(cx+3.8, cy-24.4, 1.8, 3.4); ctx.fillRect(cx-1, cy-24.4, 2, 3.8);
      ctx.fillStyle=hexShade(lcol4,50); ctx.fillRect(cx-4.8, cy-26.6, 9.6, 1);
    } else if(K.h===7){
      ctx.beginPath(); ctx.moveTo(cx, cy-23.4); ctx.lineTo(cx-2.6, cy-18); ctx.lineTo(cx+2.6, cy-18); ctx.closePath(); ctx.fill();
      ctx.fillStyle=hexShade(lcol4,40); ctx.fillRect(cx-.9, cy-23, 1.8, 4.6);
    } else if(K.h===8){
      ctx.fillRect(cx-7.4, cy-26.4, 1.3, 5.6); ctx.fillRect(cx+6.1, cy-26.4, 1.3, 5.6);
      ctx.fillStyle=((performance.now()/450|0)%2)?lcol4:'#fff';
      ctx.fillRect(cx-8, cy-28.4, 2.7, 2.7); ctx.fillRect(cx+5.3, cy-28.4, 2.7, 2.7);
    } else if(K.h===9){
      var lfl=Math.sin(performance.now()/150+K.hp);
      ctx.fillStyle='#ff7a2a';
      ctx.beginPath(); ctx.moveTo(cx-2.6, cy-23); ctx.quadraticCurveTo(cx-3.4+lfl, cy-29, cx+.4, cy-28.6+lfl);
      ctx.quadraticCurveTo(cx+3.6, cy-28, cx+2.6, cy-23); ctx.closePath(); ctx.fill();
      ctx.fillStyle='#ffd35c'; ctx.fillRect(cx-1.2, cy-25.4, 2.4, 2.4);
    } else if(K.h===10){
      ctx.fillStyle=lcol4; ctx.beginPath(); ctx.moveTo(cx, cy-26.4); ctx.lineTo(cx+2.2, cy-24); ctx.lineTo(cx, cy-21.8); ctx.lineTo(cx-2.2, cy-24); ctx.closePath(); ctx.fill();
      ctx.fillStyle='rgba(255,255,255,.7)'; ctx.fillRect(cx-.7, cy-25.4, 1.2, 1.2);
    } else {
      ctx.fillStyle=lcol4;
      ctx.fillRect(cx-7.6, cy-22.6, 2.2, 2.2); ctx.fillRect(cx+5.4, cy-22.6, 2.2, 2.2);
      ctx.fillRect(cx-7.6, cy-25.2, 2.2, 1.6); ctx.fillRect(cx+5.4, cy-25.2, 2.2, 1.6);
    }
  }
ctx.save(); ctx.translate(cx+2, cy-7); if(aiming) ctx.rotate(rA); ctx.translate(-(cx+2), -(cy-7));
  drawWpn(wpn, cx, cy, body);
  ctx.restore();
  if(sd) drawSkinExtra(sd.id, cx, cy, body);
  }
  if((GL_DRAW[def.id]||UT_DRAW[def.id]) && tw.lv>0){ /* искры — свой стиль у каждой особой башни */
    var OK=ORB_KIT[def.id]||{dir:1,spd:700,r1:17,asp:.42,shape:0,ph:0};
    var loc2=hexShade(rcol,K.sh), lvn=tw.lv, tnow=performance.now();
    ctx.save();
    for(var lvoi=0;lvoi<lvn;lvoi++){
      var lva=tnow/OK.spd+OK.ph+lvoi*2.399;
      var lvt=(lva)%1;                                   /* цикл подъёма 0..1 */
      var ltw=Math.sin(lva*OK.dir*4.1);                  /* мерцание */
      var lx=cx+Math.sin(tnow/900*OK.dir+OK.ph+lvoi*2.4)*OK.r1*.85;
      var ly=cy+5-lvt*(14+OK.asp*26);
      var lal=(.3+.7*Math.abs(ltw))*(1-lvt*.65);
      var lsz=2+OK.asp*2.4;
      ctx.globalAlpha=lal;
      if(OK.shape===1){ /* плюс-искра */
        ctx.strokeStyle=loc2; ctx.lineWidth=1.4; ctx.lineCap='round';
        ctx.beginPath(); ctx.moveTo(lx-lsz,ly); ctx.lineTo(lx+lsz,ly);
        ctx.moveTo(lx,ly-lsz); ctx.lineTo(lx,ly+lsz); ctx.stroke();
      } else if(OK.shape===2){ /* мягкий огонёк */
        ctx.fillStyle=loc2; ctx.beginPath(); ctx.arc(lx,ly,lsz*.85,0,7); ctx.fill();
        ctx.fillStyle='rgba(255,255,255,.8)'; ctx.beginPath(); ctx.arc(lx,ly,lsz*.32,0,7); ctx.fill();
      } else { /* четырёхлучевая звёздочка */
        ctx.fillStyle=loc2;
        ctx.beginPath(); ctx.moveTo(lx,ly-lsz*1.7);
        ctx.quadraticCurveTo(lx,ly,lx+lsz*1.7,ly);
        ctx.quadraticCurveTo(lx,ly,lx,ly+lsz*1.7);
        ctx.quadraticCurveTo(lx,ly,lx-lsz*1.7,ly);
        ctx.closePath(); ctx.fill();
      }
    }
    ctx.globalAlpha=1; ctx.restore();
  }
if(tw.muz>0){
    var ma=tw.aimA||0, mx2=cx+Math.cos(ma)*15, my2=cy-8+Math.sin(ma)*11;
    ctx.save(); ctx.translate(mx2,my2); ctx.rotate(ma);
    ctx.globalAlpha=Math.min(1,tw.muz*12);
    ctx.fillStyle='#ffd35c';
    ctx.beginPath(); ctx.moveTo(0,-3.5); ctx.lineTo(9,0); ctx.lineTo(0,3.5); ctx.closePath(); ctx.fill();
    ctx.fillStyle='#fff'; ctx.beginPath(); ctx.arc(2,0,2.4,0,7); ctx.fill();
    ctx.restore(); ctx.globalAlpha=1;
  }
  ctx.restore();
  if(tw.id==='hypeng'){
    var gy2=tw.r*TILE+29, tsc2=1+tw.lv*.12;
    var tX=cx+23, tY=gy2-11, tA=(tw.turA||0);
    ctx.save(); ctx.translate(tX,tY); ctx.scale(tsc2,tsc2);
    /* тень */
    ctx.fillStyle='rgba(0,0,0,.3)'; ctx.beginPath(); ctx.ellipse(0,11,11,3.2,0,0,7); ctx.fill();
    /* тренога: три ноги с чёрной обводкой */
    ctx.strokeStyle='#000'; ctx.lineWidth=4.6; ctx.lineCap='round';
    ctx.beginPath(); ctx.moveTo(-3,3); ctx.lineTo(-9,10.5); ctx.moveTo(3,3); ctx.lineTo(9,10.5); ctx.moveTo(0,4); ctx.lineTo(0,10.5); ctx.stroke();
    ctx.strokeStyle='#3a3f46'; ctx.lineWidth=2.6;
    ctx.beginPath(); ctx.moveTo(-3,3); ctx.lineTo(-9,10.5); ctx.moveTo(3,3); ctx.lineTo(9,10.5); ctx.moveTo(0,4); ctx.lineTo(0,10.5); ctx.stroke();
    /* ствол: поворачивается за врагом (tw.turA), светло-серый с тёмным дулом */
    ctx.save(); ctx.rotate(tA);
    ctx.fillStyle='#000'; ctx.fillRect(4,-3.4,15,6.8);
    drawBlocky(5,-2.4,12,4.8,'#7a8087');
    ctx.fillStyle='#2a2d31'; ctx.fillRect(15,-3,3.4,6);
    /* синее плазменное свечение на конце ствола — пульсирует */
    var pu2=.62+.38*Math.sin(performance.now()/130);
    var mg2=ctx.createRadialGradient(17.5,0,.5,17.5,0,6.5);
    mg2.addColorStop(0,'rgba(196,246,255,'+(.95*pu2).toFixed(3)+')');
    mg2.addColorStop(.4,'rgba(142,231,255,'+(.7*pu2).toFixed(3)+')');
    mg2.addColorStop(1,'rgba(120,214,255,0)');
    ctx.fillStyle=mg2; ctx.fillRect(11,-6.5,13,13);
    ctx.fillStyle='rgba(196,246,255,'+(.75+.25*pu2).toFixed(3)+')';
    ctx.beginPath(); ctx.arc(17,0,1.9,0,7); ctx.fill();
    /* вспышка в момент выстрела */
    if(tw.turMuz>0){
      ctx.globalAlpha=Math.min(1,tw.turMuz/.09);
      ctx.fillStyle='#bfeeff';
      ctx.beginPath(); ctx.moveTo(15,-4.5); ctx.lineTo(23,0); ctx.lineTo(15,4.5); ctx.closePath(); ctx.fill();
      ctx.fillStyle='#fff'; ctx.beginPath(); ctx.arc(16.5,0,2.4,0,7); ctx.fill();
      ctx.globalAlpha=1;
    }
    ctx.restore();
    /* корпус: светло-серый блок с тёмными полосами, как на пиксель-арте */
    ctx.fillStyle='#000'; ctx.fillRect(-10.5,-9.5,21,15);
    drawBlocky(-9,-8,18,12,'#9aa1a9');
    ctx.fillStyle='#5a6068'; ctx.fillRect(-9,-4.5,18,2.2);
    ctx.fillStyle='#7d848c'; ctx.fillRect(-9,-2.2,18,2);
    ctx.fillStyle='#3a3f46'; ctx.fillRect(-9,1.6,18,2.4);
    /* задняя крышка и заклёпки */
    ctx.fillStyle='#565c64'; ctx.fillRect(-10.5,-6,2.5,8);
    ctx.fillStyle='#c3cad2'; ctx.fillRect(-7.5,-6.6,1.6,1.6); ctx.fillRect(1.5,-6.6,1.6,1.6);
    ctx.restore();
  }
  for(var i=0;i<=tw.lv;i++){
    ctx.save(); ctx.translate(tw.c*TILE+8+i*8, tw.r*TILE+4);
    ctx.fillStyle='#ffd35c'; star5(0,0,3.4);
    ctx.strokeStyle='#000'; ctx.lineWidth=1; ctx.stroke(); ctx.restore(); }
}
function drawVehicle(v){
  var vs=VEH[v.tier];
  var polOn=(S.skinEq&&S.skinEq.militarybase==='police');
  var col=polOn?['#2c3c7a','#3a4a8a','#26356e','#1f2a5c','#2c3c7a','#2c3c7a'][v.tier-1]
              :['#7a8a5a','#5a6a7a','#4a5a4a','#3f4a3f','#6a4a3a','#4a7a3c'][v.tier-1];
  var dark=hexShade(col,-45), lit=hexShade(col,35);
  ctx.save(); ctx.translate(v.x,v.y);
  ctx.fillStyle='rgba(0,0,0,.3)'; ctx.beginPath(); ctx.ellipse(0,10,15,4,0,0,7); ctx.fill();
  ctx.rotate(v.aimA||0);
  if(v.tier===6){
    ctx.fillStyle='#5a7a4a'; ctx.fillRect(-8,-11,16,22);
    ctx.fillStyle='#4a6a3c'; ctx.fillRect(-8,-11,16,3);
    ctx.fillStyle='#8fbf7a'; ctx.fillRect(-5,-17,10,7);
    ctx.fillStyle='#111'; ctx.fillRect(-3,-15,1.5,1.5); ctx.fillRect(1.5,-15,1.5,1.5);
    ctx.fillStyle='#5a7a4a'; ctx.fillRect(-13,-6,5,3); ctx.fillRect(8,-2,5,3);
  } else if(v.tier===4){
    ctx.fillStyle='#2b2b2b'; ctx.fillRect(-20,-12,4,24); ctx.fillRect(16,-12,4,24);
    ctx.fillStyle=dark; ctx.fillRect(-16,-9,32,18);
    ctx.fillStyle=lit; ctx.fillRect(-16,-9,32,3);
    ctx.fillStyle=col; ctx.fillRect(-8,-7,18,14);
    ctx.fillStyle=dark; ctx.fillRect(-2,-4,14,8);
    ctx.fillStyle='#111'; ctx.fillRect(10,-3,12,6);
  } else if(v.tier===3){
    ctx.fillStyle='#2b2b2b'; ctx.fillRect(-16,-10,4,20); ctx.fillRect(12,-10,4,20);
    ctx.fillStyle=dark; ctx.fillRect(-14,-8,28,16);
    ctx.fillStyle=lit; ctx.fillRect(-14,-8,28,3);
    ctx.fillStyle=col; ctx.fillRect(-9,-6,14,12);
    ctx.fillStyle='#4a4a4a'; ctx.fillRect(-13,-7,3,4);
    ctx.fillStyle='#111'; ctx.fillRect(5,-2.5,9,5);
  } else {
    ctx.fillStyle='#2b2b2b'; ctx.fillRect(-13,-8,3,4); ctx.fillRect(-13,4,3,4); ctx.fillRect(10,-8,3,4); ctx.fillRect(10,4,3,4);
    if(v.tier===2){ ctx.fillStyle=dark; ctx.fillRect(-13,-6,4,12); }
    ctx.fillStyle=dark; ctx.fillRect(-12,-7,24,14);
    ctx.fillStyle=lit; ctx.fillRect(-12,-7,24,3);
    ctx.fillStyle=col; ctx.fillRect(-8,-5,10,10);
    ctx.fillStyle='#f0c27a'; ctx.fillRect(-5,-4,4,4);
  }
  ctx.fillStyle='#111';
  if(v.tier<=2) ctx.fillRect(2,-3,10,2.5);
  if(polOn){ ctx.fillStyle='rgba(255,255,255,.85)'; ctx.fillRect(-12,-4.5,24,1.8); }
  ctx.restore();
  if(polOn){
    ctx.fillStyle='rgba(255,255,255,.85)'; ctx.fillRect(v.x-12,v.y-5,24,1.8);
    var blink=(performance.now()%360)<180;
    ctx.fillStyle=blink?'#e14b3b':'#3a7bd5'; ctx.fillRect(v.x-4,v.y-14,7.5,3);
    ctx.fillStyle=blink?'#3a7bd5':'#e14b3b'; ctx.fillRect(v.x+3.5,v.y-14,7.5,3);
    ctx.globalAlpha=.3; ctx.fillStyle=blink?'#e14b3b':'#3a7bd5';
    ctx.beginPath(); ctx.ellipse(v.x,v.y-12.5,16,4.5,0,0,7); ctx.fill(); ctx.globalAlpha=1;
  }
  ctx.fillStyle='#000'; ctx.fillRect(v.x-12,v.y-22,24,4);
  ctx.fillStyle=v.hp/v.max>.5?'#39b54a':(v.hp/v.max>.25?'#f2b53a':'#e14b3a');
  ctx.fillRect(v.x-12,v.y-22,24*Math.max(0,v.hp/v.max),4);
  ctx.fillStyle='#fff'; ctx.font='9px PT Sans'; ctx.textAlign='center';
  ctx.fillText(vs.name, v.x, v.y-26); ctx.textAlign='left';
}
/* варианты боссов на волнах */
var BOSSV=[
 {col:'#c0392b', n:'Король нубов'},
 {col:'#4aa3df', n:'Ледяной колосс'},
 {col:'#6b7280', n:'Мех-босс'},
 {col:'#5b2a86', n:'Тёмный властелин'},
 {col:'#6fae2a', n:'Токсичный гигант'},
 {col:'#d4a017', n:'Золотой идол'}
];
function drawEnemy(e){
  var E=ENEMY[e.type], s=E.r;
  var col=E.col;
  if(e.type==='boss'){ var BV=BOSSV[e.bvar||0]||BOSSV[0]; col=BV.col; s*=1+(e.bvar||0)*.05; }
  var bob=Math.sin(performance.now()/130+e.wob)*1.6, y=e.y+bob;
  if(e.phase) ctx.globalAlpha=.4;
  ctx.fillStyle='rgba(0,0,0,.12)'; ctx.beginPath();
  ctx.ellipse(e.x, e.y+s*.9, s*1.05, s*.4, 0, 0, 7); ctx.fill();
  ctx.fillStyle='rgba(0,0,0,.2)'; ctx.beginPath();
  ctx.ellipse(e.x, e.y+s*.9, s*.7, s*.27, 0, 0, 7); ctx.fill();
  if(e.hitT>0){ ctx.save(); ctx.translate(e.x, e.y+s*.9);
    ctx.scale(1+e.hitT*.16, 1-e.hitT*.13); ctx.translate(-e.x, -(e.y+s*.9)); }
  drawBlocky(e.x-s*.55, y+s*.2, s*.45, s*.7, '#3a3a3a');
  drawBlocky(e.x+s*.1, y+s*.2, s*.45, s*.7, '#3a3a3a');
  ctx.fillStyle='#23262e';
  ctx.fillRect(e.x-s*.62, y+s*.82, s*.66, s*.14);
  ctx.fillRect(e.x+s*.04, y+s*.82, s*.66, s*.14);
  drawBlocky(e.x-s-1.5, y-s*.35, 3, s*.9, col);
  drawBlocky(e.x+s-1.5, y-s*.35, 3, s*.9, col);
  drawBlocky(e.x-s, y-s*.6, s*2, s*1.2, col);
  ctx.fillStyle='rgba(0,0,0,.3)'; ctx.fillRect(e.x-s, y-s*.18, s*2, 3);
  ctx.fillStyle='rgba(255,255,255,.12)'; ctx.fillRect(e.x-s, y-s*.18, s*2, 1);
  drawBlocky(e.x-s*.7, y-s*1.6, s*1.4, s*1.1, '#f0c27a');
  if(e.flash>0){ ctx.globalAlpha=Math.min(1,e.flash*7);
    ctx.fillStyle='#fff'; ctx.fillRect(e.x-s-2, y-s*1.75, s*2+4, s*2.55); ctx.globalAlpha=1; }
  if(e.type==='boss' && e.bvar===2){ /* визор мех-босса */
    ctx.fillStyle='#7df9ff'; ctx.fillRect(e.x-s*.55, y-s*1.44, s*1.1, 4);
    ctx.fillStyle='#000'; ctx.fillRect(e.x-s*.12, y-s*1.44, 3, 4);
  } else if(e.type==='boss' && e.bvar===3){ /* горящие глаза тьмы */
    ctx.fillStyle='#ff3b3b'; ctx.fillRect(e.x-s*.45, y-s*1.35, 3, 3); ctx.fillRect(e.x+s*.1, y-s*1.35, 3, 3);
  } else if(e.type==='boss' && e.bvar===4){ /* противогаз */
    ctx.fillStyle='#e8e8e8'; ctx.fillRect(e.x-s*.55, y-s*1.42, s*1.1, 3);
    ctx.fillStyle='#4fc3f7'; ctx.fillRect(e.x-s*.48, y-s*1.56, 5, 5); ctx.fillRect(e.x+s*.06, y-s*1.56, 5, 5);
  } else if(e.type==='boss' && e.bvar===5){ /* светящиеся глаза идола */
    ctx.fillStyle='#fff'; ctx.fillRect(e.x-s*.45, y-s*1.38, 4, 3); ctx.fillRect(e.x+s*.06, y-s*1.38, 4, 3);
  } else {
    ctx.fillStyle='#000';
    ctx.fillRect(e.x-s*.45, y-s*1.35, 3, 3); ctx.fillRect(e.x+s*.1, y-s*1.35, 3, 3);
  }
  if(e.type==='armored'){ ctx.fillStyle='#5a648a';
    ctx.fillRect(e.x-s*.75, y-s*1.85, s*1.5, 4);
    ctx.fillStyle='#a8b2d0'; ctx.fillRect(e.x-s*.75, y-s*1.85, s*1.5, 1.5); }
  if(e.type==='healer'){ ctx.fillStyle='#fff';
    ctx.fillRect(e.x-2, y-s*2.05, 4, 10); ctx.fillRect(e.x-5, y-s*2.05+3, 10, 4); }
  if(e.type==='boss'){
    if(e.bvar===0){ /* Король нубов: золотая корона с рубином */
      ctx.fillStyle='#f2b53a';
      ctx.fillRect(e.x-s*.5, y-s*2.1, s, 3);
      ctx.fillRect(e.x-s*.5, y-s*2.4, 3, 3); ctx.fillRect(e.x+s*.5-3, y-s*2.4, 3, 3);
      ctx.fillRect(e.x-1.5, y-s*2.55, 3, 3);
      ctx.fillStyle='#e14b3a'; ctx.fillRect(e.x-2, y-s*2.05, 4, 3);
      /* красный плащ */
      ctx.fillStyle='#8a1f14'; ctx.fillRect(e.x-s-4, y-s*.55, 3, s*1.35); ctx.fillRect(e.x+s+1, y-s*.55, 3, s*1.35);
    } else if(e.bvar===1){ /* Ледяной колосс: шипы льда и снежная шапка */
      ctx.fillStyle='#d8f2ff';
      ctx.beginPath(); ctx.moveTo(e.x-s*.7,y-s*2.0); ctx.lineTo(e.x-s*.4,y-s*2.7); ctx.lineTo(e.x-s*.15,y-s*2.0); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(e.x-s*.2,y-s*2.0); ctx.lineTo(e.x,y-s*2.85); ctx.lineTo(e.x+s*.2,y-s*2.0); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(e.x+s*.15,y-s*2.0); ctx.lineTo(e.x+s*.4,y-s*2.7); ctx.lineTo(e.x+s*.7,y-s*2.0); ctx.closePath(); ctx.fill();
      ctx.fillStyle='rgba(255,255,255,.55)'; ctx.fillRect(e.x-s*.7, y-s*2.06, s*1.4, 3);
      ctx.fillStyle='#bfe9ff'; ctx.fillRect(e.x-s-3, y-s*.6, 4, s*1.1); ctx.fillRect(e.x+s-1, y-s*.6, 4, s*1.1);
    } else if(e.bvar===2){ /* Мех-босс: антенна с маячком и наплечники */
      ctx.fillStyle='#3a3f47'; ctx.fillRect(e.x-1.5, y-s*2.75, 3, s*.75);
      ctx.fillStyle=(Math.floor(performance.now()/400)%2)?'#ff5b5b':'#7d2020'; ctx.fillRect(e.x-2.5, y-s*2.9, 5, 5);
      ctx.fillStyle='#3a3f47'; ctx.fillRect(e.x-s-4, y-s*.62, 5, s*1.1); ctx.fillRect(e.x+s-1, y-s*.62, 5, s*1.1);
      ctx.fillStyle='#c9d2dc'; ctx.fillRect(e.x-s-4, y-s*.62, 5, 3); ctx.fillRect(e.x+s-1, y-s*.62, 5, 3);
      ctx.fillStyle='#2f343c'; ctx.fillRect(e.x-s*.35, y-s*.35, s*.7, 4);
    } else if(e.bvar===3){ /* Тёмный властелин: рога и аура тьмы */
      ctx.fillStyle='#1a1a24';
      ctx.beginPath(); ctx.moveTo(e.x-s*.62,y-s*2.0); ctx.lineTo(e.x-s*.95,y-s*2.85); ctx.lineTo(e.x-s*.28,y-s*2.15); ctx.closePath(); ctx.fill();
      ctx.beginPath(); ctx.moveTo(e.x+s*.62,y-s*2.0); ctx.lineTo(e.x+s*.95,y-s*2.85); ctx.lineTo(e.x+s*.28,y-s*2.15); ctx.closePath(); ctx.fill();
      ctx.fillStyle='rgba(60,20,90,'+(.22+.08*Math.sin(performance.now()/350))+')'; ctx.beginPath(); ctx.arc(e.x,y-s*.6,s*2.1,0,7); ctx.fill();
    } else if(e.bvar===4){ /* Токсичный гигант: капюшон химзащиты и баллон */
      ctx.fillStyle='#3f5a1e'; ctx.fillRect(e.x-s*.8, y-s*2.15, s*1.6, 6);
      ctx.fillStyle='#2f2f2f'; ctx.fillRect(e.x+s*.85, y-s*.55, 7, s*1.0);
      ctx.fillStyle='#8bc34a'; ctx.fillRect(e.x+s*.85, y-s*.55, 3, s*1.0);
      ctx.fillStyle='rgba(140,220,60,'+(.14+.06*Math.sin(performance.now()/280))+')'; ctx.beginPath(); ctx.arc(e.x,y-s*.5,s*1.7,0,7); ctx.fill();
    } else { /* Золотой идол: большая корона и ореол */
      ctx.fillStyle='#fff2b0';
      ctx.fillRect(e.x-s*.62, y-s*2.12, s*1.24, 4);
      ctx.fillRect(e.x-s*.62, y-s*2.5, 4, 4); ctx.fillRect(e.x+s*.62-4, y-s*2.5, 4, 4); ctx.fillRect(e.x-2, y-s*2.72, 4, 4);
      ctx.fillStyle='rgba(255,210,90,'+(.16+.08*Math.sin(performance.now()/300))+')'; ctx.beginPath(); ctx.arc(e.x,y-s*.7,s*2.0,0,7); ctx.fill();
    }
  }
  ctx.globalAlpha=1;
  if(e.type==='shield'){ ctx.strokeStyle='rgba(130,205,255,.95)'; ctx.lineWidth=2; ctx.beginPath(); ctx.arc(e.x,y-1,s+6,0,7); ctx.stroke(); if(e.shV>0){ ctx.fillStyle='rgba(130,205,255,.16)'; ctx.beginPath(); ctx.arc(e.x,y-1,s+6,0,7); ctx.fill(); } }
  if(e.type==='troll'){ ctx.fillStyle='#fff'; ctx.fillRect(e.x-2, y-s*2.05-3, 4, 9); ctx.fillRect(e.x-4.5, y-s*2.05, 9, 4); }
  if(e.type==='duper'){ ctx.fillStyle='#c48ae8'; ctx.beginPath(); ctx.moveTo(e.x, y-s*2.2); ctx.lineTo(e.x+5, y-s*2.2-5); ctx.lineTo(e.x, y-s*2.2-10); ctx.lineTo(e.x-5, y-s*2.2-5); ctx.closePath(); ctx.fill(); }
  if(e.type==='phantom'){ ctx.fillStyle='rgba(184,196,255,.25)'; ctx.beginPath(); ctx.arc(e.x,y-s*.3,s+8,0,7); ctx.fill(); }
  if(e.type==='tele'){ ctx.fillStyle='#e28bff'; ctx.font='bold 12px PT Sans'; ctx.fillText('★', e.x-5, y-s*2.6); }
  if(e.type==='cmd'){ ctx.fillStyle='#e14b3a'; ctx.fillRect(e.x+s*.5-2, y-s*2.4, 2, 10); ctx.fillRect(e.x+s*.5, y-s*2.4, 8, 5); }
  if(e.type==='jugg'){ ctx.fillStyle='#5c5c5c'; ctx.fillRect(e.x-s*.8, y-s*1.9, s*1.6, 4);
    ctx.fillStyle='#8a8a8a'; ctx.fillRect(e.x-s*.8, y-s*1.9, s*1.6, 1.5); }
  if(e.type==='kami'){ ctx.fillStyle=(Math.floor(performance.now()/180)%2)?'#ffd35c':'#ff2a1a';
    ctx.fillRect(e.x-1.5, y-s*2.5, 3, 6); }
  if(e.type==='berserk' && e.hp<e.max*.5){ ctx.fillStyle='rgba(255,60,90,'+(.18+.1*Math.sin(performance.now()/220))+')';
    ctx.beginPath(); ctx.arc(e.x, y-s*.3, s*1.9, 0, 7); ctx.fill(); }
  if(e.type==='cocoon'){ ctx.strokeStyle='#a8c060'; ctx.lineWidth=2;
    for(var cw=0;cw<3;cw++){ ctx.beginPath(); ctx.moveTo(e.x-s*.7, y-s*1.1+cw*4); ctx.lineTo(e.x+s*.7, y-s*1.3+cw*4); ctx.stroke(); } }
  if(e.type==='thief'){ ctx.fillStyle='#2a3238'; ctx.fillRect(e.x-s*.55, y-s*1.5, s*1.1, 4);
    ctx.fillStyle='#1a1e24'; ctx.fillRect(e.x-s*.45, y-s*1.42, s*.35, 2); ctx.fillRect(e.x+s*.1, y-s*1.42, s*.35, 2); }
  if(e.type==='dash' && e.dashOn>0){ ctx.fillStyle='rgba(255,255,255,.5)'; ctx.fillRect(e.x-s-8, y-6, 5, 2); ctx.fillRect(e.x-s-11, y, 7, 2); ctx.fillRect(e.x-s-8, y+5, 5, 2); }
  if(e.hitT>0) ctx.restore();
  var pw=s*2*Math.max(0,e.hp/e.max);
  ctx.fillStyle='#000'; ctx.fillRect(e.x-s, e.y-s*2.1-4, s*2, 4);
  ctx.fillStyle=e.hp/e.max>.5?'#39b54a':(e.hp/e.max>.25?'#f2b53a':'#e14b3a');
  ctx.fillRect(e.x-s, e.y-s*2.1-4, pw, 4);
  if(e.stun>0){
    ctx.globalAlpha=.55; ctx.fillStyle='#7ee3ff';
    ctx.beginPath(); ctx.arc(e.x, y, s+3, 0, 7); ctx.fill(); ctx.globalAlpha=1;
    ctx.fillStyle='#fff'; ctx.font='bold 11px PT Sans'; ctx.fillText('❄', e.x-5, y+4);
  }
  if(e.slowT>0){ ctx.fillStyle='#7ee3ff'; ctx.fillRect(e.x-s, e.y-s*2.55-4, s*2, 3); }
  if(e.poisonT>0){ ctx.fillStyle='#7ddc4e'; ctx.fillRect(e.x-s, e.y-s*2.85-4, s*2, 3); }
  if(e.burnT>0){ ctx.fillStyle='#ff8a3a'; ctx.fillRect(e.x-s, e.y-s*3.15-4, s*2, 3); }
  if(e.fearT>0){ ctx.fillStyle='#ff5340'; ctx.font='bold 12px PT Sans'; ctx.fillText('!', e.x-3, e.y-17); }
}function drawChevrons(pts,now){
  var i, step=30, off=(now*.035)%step;
  ctx.lineWidth=3; ctx.strokeStyle='#fff';
  for(i=0;i<pts.length-1;i++){
    var a=pts[i], b2=pts[i+1], L=Math.hypot(b2.x-a.x,b2.y-a.y);
    if(L<1) continue;
    var ux=(b2.x-a.x)/L, uy=(b2.y-a.y)/L;
    for(var d=off; d<L; d+=step){
      var px=a.x+ux*d, py=a.y+uy*d;
      ctx.globalAlpha=.35+.3*Math.abs(Math.sin(now*.004+d*.25));
      ctx.beginPath();
      ctx.moveTo(px-4*ux+6*uy, py-4*uy-6*ux);
      ctx.lineTo(px+4*ux, py+4*uy);
      ctx.lineTo(px-4*ux-6*uy, py-4*uy+6*ux);
      ctx.stroke();
    }
  }
  ctx.globalAlpha=1;
}
function drawAmbient(now){
  var th=G.map.theme, t=now*.001, i, x, y;
  ctx.save();
  if(th==='ice'||th==='beach'){
    for(i=0;i<24;i++){ x=((i*163+Math.sin(t*.6+i*1.7)*40)+700)%660-10; y=((i*97)+t*(26+i%4*6))%478;
      ctx.globalAlpha=.55; ctx.fillStyle='#fff'; ctx.fillRect(x,y-10,3,3); }
  } else if(th==='lava'){
    for(i=0;i<22;i++){ x=(i*167+Math.sin(t+i)*20)%640; y=478-((i*89)+t*(30+i%5*8))%498;
      ctx.globalAlpha=.5; ctx.fillStyle=i%3?'#ff7b3a':'#ffd35c'; ctx.fillRect(x,y,3,3); }
  } else if(th==='space'||th==='night'){
    for(i=0;i<30;i++){ x=(i*211)%636+2; y=(i*127)%444+2;
      ctx.globalAlpha=.25+.3*Math.abs(Math.sin(t*1.5+i)); ctx.fillStyle=th==='night'?'#f2b53a':'#fff';
      ctx.fillRect(x,y,2,2); }
  } else if(th==='jungle'){
    for(i=0;i<18;i++){ x=((i*191)+t*20)%660-10; y=(i*149+Math.sin(t*.9+i)*36)%478;
      ctx.globalAlpha=.5; ctx.fillStyle='#57d977'; ctx.fillRect(x,y-10,4,3); }
  } else if(th==='toxic'){
    for(i=0;i<16;i++){ x=(i*173)%630; y=478-((i*101)+t*35)%498;
      ctx.globalAlpha=.4; ctx.strokeStyle='#aef77a'; ctx.lineWidth=1.5;
      ctx.beginPath(); ctx.arc(x,y-6,2+(i%3),0,7); ctx.stroke(); }
  } else if(th==='candy'){
    for(i=0;i<18;i++){ x=((i*139)+Math.sin(t*.8+i)*26+700)%660-10; y=(i*181+t*30)%478;
      ctx.globalAlpha=.6; ctx.fillStyle=i%2?'#fff':'#ffd6ea'; ctx.fillRect(x,y-10,4,4); }
  } else if(th==='crater'){
    for(i=0;i<20;i++){ x=(i*181+Math.sin(t*1.2+i)*16)%640; y=478-((i*97)+t*(40+i%5*9))%498;
      ctx.globalAlpha=.5; ctx.fillStyle=i%3?'#ff7b3a':'#ffd35c'; ctx.fillRect(x,y,3,3); }
  } else if(th==='metro'){
    for(i=0;i<12;i++){ x=(i*53+2)%636; y=14+((i*67)%300);
      ctx.globalAlpha=.3+.5*Math.abs(Math.sin(t*2+i*1.3)); ctx.fillStyle='#ffd35c'; ctx.fillRect(x,y,5,2); }
  } else if(th==='sky'){
    for(i=0;i<7;i++){ x=((i*97)+t*14)%660-30; y=30+(i*67)%380;
      ctx.globalAlpha=.5; ctx.fillStyle='#ffffff'; ctx.fillRect(x,y,26,5); ctx.fillRect(x+5,y-4,16,5); }
  } else if(th==='lagoon'){
    for(i=0;i<14;i++){ x=(i*167+Math.sin(t*.7+i)*24)%630; y=478-((i*103)+t*28)%498;
      ctx.globalAlpha=.45; ctx.strokeStyle='#dff8f4'; ctx.lineWidth=1.5;
      ctx.beginPath(); ctx.arc(x,y-6,2+(i%3),0,7); ctx.stroke(); }
  } else if(th==='frost'){
    for(i=0;i<26;i++){ x=((i*163+Math.sin(t*.6+i*1.7)*40)+700)%660-10; y=((i*97)+t*(20+i%4*5))%478;
      ctx.globalAlpha=.5; ctx.fillStyle='#ffffff'; ctx.fillRect(x,y-10,3,3); }
  } else if(th==='garden'){
    for(i=0;i<16;i++){ x=((i*149)+t*22)%660-10; y=(i*181+Math.sin(t*.8+i)*30)%478;
      ctx.globalAlpha=.5; ctx.fillStyle=i%2?'#ffd6ea':'#fff3b0'; ctx.fillRect(x,y-10,3,3); }
  } else if(th==='station'){
    for(i=0;i<20;i++){ x=(i*211)%636+2; y=(i*127)%444+2;
      ctx.globalAlpha=.25+.4*Math.abs(Math.sin(t*1.7+i)); ctx.fillStyle='#7df9ff';
      ctx.fillRect(x,y,2,2); }
  } else if(th==='desert'||th==='farm'){
    for(i=0;i<20;i++){ x=((i*197)+t*55)%660-10; y=(i*211)%468;
      ctx.globalAlpha=.28; ctx.fillStyle=th==='desert'?'#e8d8a0':'#d8e8b0'; ctx.fillRect(x,y,6,2); }
  } else {
    for(i=0;i<10;i++){ x=(i*151+Math.sin(t*.5+i*2)*30+660)%660; y=(i*233+Math.cos(t*.6+i)*24)%468;
      ctx.globalAlpha=.4; ctx.fillStyle='#fffbe0'; ctx.fillRect(x,y,3,2); }
  }
  ctx.restore(); ctx.globalAlpha=1;
}
var CRTCV=null;
function crtDraw(){
  if(CRTCV===null){
    var w=COLS*TILE, h=ROWS*TILE;
    var cv=document.createElement('canvas'); cv.width=w; cv.height=h;
    var c2=cv.getContext('2d');
    var g=c2.createRadialGradient(w/2,h/2,Math.min(w,h)*.42,w/2,h/2,Math.max(w,h)*.78);
    g.addColorStop(0,'rgba(0,0,0,0)'); g.addColorStop(1,'rgba(0,0,0,.42)');
    c2.fillStyle=g; c2.fillRect(0,0,w,h);
    c2.fillStyle='rgba(0,0,0,.09)';
    for(var yy=0;yy<h;yy+=3) c2.fillRect(0,yy,w,1);
    var g2=c2.createLinearGradient(0,0,0,h*.22);
    g2.addColorStop(0,'rgba(140,180,255,.05)'); g2.addColorStop(1,'rgba(140,180,255,0)');
    c2.fillStyle=g2; c2.fillRect(0,0,w,h*.22);
    CRTCV=cv;
  }
  ctx.drawImage(CRTCV,0,0);
}
function render(){
  if(!G){ return; }
  var now=performance.now();
  ctx.save();
  ctx.setTransform(2,0,0,2,0,0);
  ctx.imageSmoothingEnabled=false;
  ctx.drawImage(BGC[G.mapKey],0,0);
  ctx.imageSmoothingEnabled=true;
  var pts=pathPx(G.map);
  drawChevrons(pts, now);
  /* подсветка мест под башни */
  if(G.selShop){
    for(var r=0;r<ROWS;r++)for(var c=0;c<COLS;c++){
      if(canBuild(c,r)){
        var _pb=.24+.09*Math.sin(now*.004); ctx.fillStyle=(r+c)%2?'rgba(57,181,74,'+(_pb+.07)+')':'rgba(57,181,74,'+_pb+')';
        ctx.fillRect(c*TILE+2,r*TILE+2,TILE-4,TILE-4);
        ctx.strokeStyle='rgba(57,181,74,.7)'; ctx.lineWidth=2;
        ctx.strokeRect(c*TILE+2.5,r*TILE+2.5,TILE-5,TILE-5);
      }
    }
  }
  var selTw=G.selTower;
  if(selTw){
    var slv=T(selTw.id).lv[selTw.lv];
    if(slv.range){
      var scx=selTw.c*TILE+16, scy=selTw.r*TILE+16;
      ctx.fillStyle='rgba(255,255,255,.07)';
      ctx.beginPath(); ctx.arc(scx,scy,slv.range,0,7); ctx.fill();
      ctx.save(); ctx.strokeStyle='rgba(255,255,255,.75)'; ctx.lineWidth=2;
      ctx.setLineDash([9,7]); ctx.lineDashOffset=-now*.02;
      ctx.beginPath(); ctx.arc(scx,scy,slv.range,0,7); ctx.stroke(); ctx.restore();
    }
    ctx.save(); ctx.shadowColor='rgba(255,211,92,.9)'; ctx.shadowBlur=7+Math.sin(now*.008)*4;
    ctx.strokeStyle='#ffd35c'; ctx.lineWidth=3;
    ctx.beginPath(); ctx.arc(selTw.c*TILE+16, selTw.r*TILE+16, selTw.isClone?8.5:15*((T(selTw.id)||{}).h||1), 0, 7); ctx.stroke(); ctx.restore();
  }
  /* призрак башни и радиус под курсором */
  if(G.hoverC>=0 && G.hoverR>=0 && !G.aiming){
    var hc=G.hoverC*TILE+16, hr=G.hoverR*TILE+16, hOver=false, hTw=null;
    var hbd=Infinity;
    for(var hi=0;hi<G.towers.length;hi++){
      var hdd=Math.hypot(hc-(G.towers[hi].c*TILE+16), hr-(G.towers[hi].r*TILE+16));
      var _thd=T(G.towers[hi].id)||{}, _th=_thd.hb||18; if(G.towers[hi].isClone) _th=_th*.6;
      if(hdd<_th && hdd<hbd){ hbd=hdd; hTw=G.towers[hi]; }
    }
    if(G.selShop){
      var gdef=T(G.selShop), glv=gdef.lv[0];
      hOver=!canBuild(G.hoverC,G.hoverR) || G.coins<gdef.cost;
      ctx.globalAlpha=.55;
      ctx.save(); ctx.translate(hc,hr); ctx.translate(-hc,-hr);
      drawTower({id:G.selShop, c:G.hoverC, r:G.hoverR, lv:0, cd:0, farmT:0, stunT:0, flash:0, wob:0});
      ctx.restore(); ctx.globalAlpha=1;
      if(glv.range){
        ctx.fillStyle=hOver?'rgba(231,76,60,.10)':'rgba(255,255,255,.08)';
        ctx.beginPath(); ctx.arc(hc,hr,glv.range,0,7); ctx.fill();
        ctx.save(); ctx.strokeStyle=hOver?'rgba(231,76,60,.8)':'rgba(255,255,255,.6)';
        ctx.lineWidth=2; ctx.setLineDash([6,5]); ctx.lineDashOffset=-now*.02;
        ctx.beginPath(); ctx.arc(hc,hr,glv.range,0,7); ctx.stroke(); ctx.restore();
      }
      ctx.strokeStyle=hOver?'#e14b3b':'#4ec950'; ctx.lineWidth=3;
      ctx.beginPath(); ctx.arc(hc, hr, 15*(gdef.h||1), 0, 7); ctx.stroke();
    } else if(hTw && !selTw){
      var hl=T(hTw.id).lv[hTw.lv];
      if(hl.range){
        ctx.fillStyle='rgba(255,255,255,.06)';
        ctx.beginPath(); ctx.arc(hc,hr,hl.range,0,7); ctx.fill();
        ctx.save(); ctx.strokeStyle='rgba(255,255,255,.5)'; ctx.lineWidth=2;
        ctx.setLineDash([6,5]); ctx.lineDashOffset=-now*.02;
        ctx.beginPath(); ctx.arc(hc,hr,hl.range,0,7); ctx.stroke(); ctx.restore();
      }
    }
  }
  if(G.state==='wave'||G.state==='inter'){
    ctx.globalAlpha=.7+Math.sin(now*.006)*.3;
    ctx.fillStyle='#e14b3b'; ctx.font='bold 13px PT Sans';
    ctx.strokeStyle='rgba(0,0,0,.7)'; ctx.lineWidth=3;
    ctx.strokeText('▶ СТАРТ', pts[0].x+4, pts[0].y-14);
    ctx.fillText('▶ СТАРТ', pts[0].x+4, pts[0].y-14); ctx.globalAlpha=1;
  }
  if(G.chest){
    var chx=G.chest.c*TILE+16, chy=G.chest.r*TILE+16+Math.sin(now*.004)*2;
    ctx.fillStyle='rgba(0,0,0,.3)'; ctx.beginPath(); ctx.ellipse(chx, G.chest.r*TILE+27, 12, 4, 0, 0, 7); ctx.fill();
    drawBlocky(chx-11, chy-8, 22, 16, '#8a4b1f');
    drawBlocky(chx-11, chy-8, 22, 5, '#a05a2a');
    drawBlocky(chx-3, chy-6, 6, 7, '#f2b53a');
    ctx.fillStyle='rgba(0,0,0,.4)'; ctx.fillRect(chx-11, chy+3, 22, 2);
  }
  if(G.aiming){
    ctx.strokeStyle='rgba(255,90,60,.9)'; ctx.lineWidth=2; ctx.setLineDash([6,5]);
    ctx.beginPath(); ctx.arc(G.aimX, G.aimY, 90, 0, 7); ctx.stroke(); ctx.setLineDash([]);
    ctx.beginPath(); ctx.moveTo(G.aimX-12, G.aimY); ctx.lineTo(G.aimX+12, G.aimY);
    ctx.moveTo(G.aimX, G.aimY-12); ctx.lineTo(G.aimX, G.aimY+12); ctx.stroke();
  }
  for(var i=0;i<G.towers.length;i++){
    var btd=T(G.towers[i].id), blv=btd.lv[G.towers[i].lv];
    if(blv.buff){ ctx.fillStyle='rgba(242,181,58,.07)'; ctx.beginPath();
      ctx.arc(G.towers[i].c*TILE+16, G.towers[i].r*TILE+16, blv.range, 0, 7); ctx.fill();
      ctx.save(); ctx.strokeStyle='rgba(242,181,58,.4)'; ctx.lineWidth=2;
      ctx.setLineDash([6,6]); ctx.lineDashOffset=now*.015;
      ctx.beginPath(); ctx.arc(G.towers[i].c*TILE+16, G.towers[i].r*TILE+16, blv.range, 0, 7); ctx.stroke(); ctx.restore(); }
    else if(blv.aura){ ctx.fillStyle='rgba(120,200,255,.07)'; ctx.beginPath();
      ctx.arc(G.towers[i].c*TILE+16, G.towers[i].r*TILE+16, blv.range, 0, 7); ctx.fill();
      ctx.save(); ctx.strokeStyle='rgba(120,200,255,.45)'; ctx.lineWidth=2;
      ctx.setLineDash([5,7]); ctx.lineDashOffset=-now*.02;
      ctx.beginPath(); ctx.arc(G.towers[i].c*TILE+16, G.towers[i].r*TILE+16, blv.range, 0, 7); ctx.stroke(); ctx.restore(); }
  }
  for(i=0;i<G.walls.length;i++){
    var wl4=G.walls[i], wSh=(wl4.hitT>0? Math.sin(now*.05)*1.2 : 0);
    ctx.save(); ctx.translate(wl4.x, wl4.y+wSh);
    drawBlocky(-13,-13,26,26,'#b0704a');
    drawBlocky(-13,-13,26,4,'#c98a5b');
    drawBlocky(-13,0,26,2,'#8a5433');
    drawBlocky(-4,-13,2,26,'#8a5433');
    drawBlocky(-13,15,26,4,'#7a4a2e');
    ctx.fillStyle='#000'; ctx.fillRect(-14,20,28,5);
    ctx.fillStyle='#6ee06e'; ctx.fillRect(-13,21,26*Math.max(0,wl4.hp/wl4.max),3);
    ctx.restore();
  }
  for(i=0;i<G.puddles.length;i++){ var pd=G.puddles[i];
    ctx.fillStyle='rgba(150,220,255,.28)'; ctx.beginPath(); ctx.arc(pd.x,pd.y,pd.r,0,7); ctx.fill();
    ctx.strokeStyle='rgba(200,245,255,.5)'; ctx.lineWidth=2;
    ctx.beginPath(); ctx.arc(pd.x,pd.y,pd.r*(.72+.06*Math.sin(now*.004)),0,7); ctx.stroke(); }
  for(i=0;i<G.nets.length;i++){ var nt=G.nets[i];
    ctx.save(); ctx.translate(nt.x,nt.y);
    ctx.strokeStyle=(nt.shk>0?'#ffffff':(nt.wire?'rgba(205,95,60,.9)':'rgba(190,220,190,.85)')); ctx.lineWidth=1.5;
    for(var ng=0;ng<3;ng++){ var na=ng*Math.PI/3+now*.001; ctx.beginPath();
      ctx.moveTo(Math.cos(na)*10,Math.sin(na)*10); ctx.lineTo(-Math.cos(na)*10,-Math.sin(na)*10); ctx.stroke(); }
    ctx.beginPath(); ctx.arc(0,0,11,0,7); ctx.stroke(); ctx.restore(); }
  for(i=0;i<G.mines.length;i++){ var mn=G.mines[i];
    ctx.save(); ctx.translate(mn.x,mn.y);
    ctx.fillStyle='#4a3a2a'; ctx.beginPath(); ctx.arc(0,2,7,0,7); ctx.fill();
    ctx.fillStyle='#6e5a40'; ctx.beginPath(); ctx.arc(0,0,5,0,7); ctx.fill();
    if(mn.arm<=0 && Math.sin(now*.012)>0){ ctx.fillStyle='#ff5340'; ctx.fillRect(-1.5,-7,3,3); }
    ctx.restore(); }
  for(i=0;i<G.enemies.length;i++) drawEnemy(G.enemies[i]);
  for(i=0;i<G.towers.length;i++) drawTower(G.towers[i]);
  if(G.coop){
    for(var oc=0;oc<G.towers.length;oc++){ var ot=G.towers[oc];
      ctx.strokeStyle=ot.own===1?'#ff9a3c':'#4a9eff'; ctx.lineWidth=2;
      ctx.beginPath(); ctx.arc(ot.c*TILE+16,ot.r*TILE+26,13,0,Math.PI*2); ctx.stroke(); }
    ctx.strokeStyle='#ff9a3c'; ctx.lineWidth=2; ctx.globalAlpha=.85;
    ctx.strokeRect(G.crossX*TILE+2,G.crossY*TILE+2,TILE-4,TILE-4);
    ctx.globalAlpha=1;
  }
  for(i=0;i<G.towers.length;i++){ var atw=G.towers[i];
    if(atw.auraMul>1.001 || (atw.auraCdMul!==undefined && atw.auraCdMul<0.999)){
      var ax=atw.c*TILE+16, ay=atw.r*TILE+4, pul=.7+.3*Math.sin(now*.006+i);
      ctx.save();
      ctx.globalAlpha=pul*.5; ctx.strokeStyle='#9fdcff'; ctx.lineWidth=2;
      ctx.beginPath(); ctx.arc(ax, atw.r*TILE+16, 21, 0, 7); ctx.stroke();
      ctx.globalAlpha=1; ctx.font='bold 9px "Courier New",monospace'; ctx.textAlign='center';
      var lbl=(atw.auraMul>1.001? '\u2744+'+Math.round((atw.auraMul-1)*100)+'%':'\u2744\u26a1');
      if(atw.auraCdMul!==undefined && atw.auraCdMul<0.999) lbl+='\u26a1-'+Math.round((1-atw.auraCdMul)*100)+'%';
      var bw=ctx.measureText(lbl).width+8;
      ctx.fillStyle='rgba(8,26,48,.85)'; ctx.fillRect(ax-bw/2, ay-15, bw, 12);
      ctx.strokeStyle='rgba(159,220,255,.6)'; ctx.lineWidth=1; ctx.strokeRect(ax-bw/2, ay-15, bw, 12);
      ctx.fillStyle='#bfe9ff'; ctx.fillText(lbl, ax, ay-6);
      ctx.restore();
    }
  }
  for(i=0;i<G.vehicles.length;i++) drawVehicle(G.vehicles[i]);
  drawParts();
  /* пули */
  for(i=0;i<G.bullets.length;i++){
    var b=G.bullets[i], vx=b.vx||1, vy=b.vy||0, VL=Math.hypot(vx,vy)||1; vx/=VL; vy/=VL;
    if(b.kind==='bomb'){
      ctx.fillStyle='rgba(0,0,0,.35)'; ctx.beginPath();
      ctx.ellipse(b.x,b.y+2,6,3,0,0,7); ctx.fill();
      var by2=b.y-b.h*.55;
      if(b.mango){
        var gsk2=((S.skinEq||{})['mango']==='goldmango');
        ctx.save(); ctx.translate(b.x,by2); ctx.rotate(b.rot||0);
        ctx.fillStyle=gsk2?'#ffd75e':'#f2a63a'; ctx.beginPath(); ctx.arc(0,0,7,0,7); ctx.fill();
        ctx.fillStyle=gsk2?'#fff2b0':'#ffcf6e'; ctx.beginPath(); ctx.arc(-2,-2,4,0,7); ctx.fill();
        ctx.fillStyle='#3fae4a'; ctx.fillRect(-2,-10,4,3.5);
        ctx.restore();
      } else if(b.heel){
        ctx.fillStyle='rgba(255,92,224,.14)'; ctx.beginPath(); ctx.arc(b.x,by2,21,0,7); ctx.fill();
        ctx.fillStyle='rgba(255,92,224,.3)'; ctx.beginPath(); ctx.arc(b.x,by2,13,0,7); ctx.fill();
        ctx.save(); ctx.translate(b.x,by2); ctx.rotate(b.rot||0);
        ctx.scale(2,2);
        ctx.shadowColor='#ff5ce0'; ctx.shadowBlur=9;
        ctx.fillStyle='#ff5ce0'; ctx.beginPath();
        ctx.moveTo(-9,-6); ctx.lineTo(9,-6); ctx.lineTo(9,0); ctx.lineTo(-1,0);
        ctx.lineTo(-1,8); ctx.lineTo(-5,8); ctx.lineTo(-5,-2); ctx.lineTo(-9,-2);
        ctx.closePath(); ctx.fill();
        ctx.shadowBlur=0;
        ctx.fillStyle='#ff9ae8'; ctx.fillRect(-9,-6,18,3);
        ctx.fillStyle='#ffd7f4'; ctx.fillRect(-9,-6,7,2);
        ctx.fillStyle='#d92fae'; ctx.fillRect(-4.4,2,1.8,7);
        if(b.rocket){
          var fl=10+Math.random()*8;
          ctx.fillStyle='#ffd35c'; ctx.beginPath();
          ctx.moveTo(-9,-5); ctx.lineTo(-9-fl,0); ctx.lineTo(-9,3); ctx.closePath(); ctx.fill();
          ctx.fillStyle='#ff5ce0'; ctx.beginPath();
          ctx.moveTo(-9,-3.5); ctx.lineTo(-9-fl*.6,0); ctx.lineTo(-9,1.8); ctx.closePath(); ctx.fill();
        }
        ctx.restore();
        var hsp=performance.now()/180; ctx.fillStyle='#ff9ae8';
        for(var hs=0;hs<3;hs++){ var ha=hsp+hs*2.09;
          star5(b.x+Math.cos(ha)*16, by2+Math.sin(ha)*9, 2.6, '#ff9ae8'); }
      } else {
      ctx.save(); ctx.translate(b.x,by2); ctx.rotate(b.rot||0);
      ctx.fillStyle='#000'; ctx.fillRect(-6,-6,12,12);
      ctx.fillStyle='#3a3a3a'; ctx.fillRect(-5,-5,10,10);
      ctx.fillStyle='#e14b3a'; ctx.fillRect(-5,-5,4,4);
      ctx.fillStyle='#ff9a5a'; ctx.fillRect(1,-6,2,3);
      ctx.restore();
      }
    } else {
      var st=b.st||{sh:'shot',c:b.trail||'255,255,255'}, col=st.c||b.trail||'255,255,255';
      ctx.save();
      ctx.fillStyle='rgba('+col+',.18)'; ctx.beginPath(); ctx.arc(b.x,b.y,9,0,7); ctx.fill();
      var ang=Math.atan2(vy,vx), sp=(b.rot||0)+now*.02; var sc=st.s||1;
      if(st.sh==='needle'){ctx.translate(b.x,b.y); ctx.rotate(ang);ctx.strokeStyle='rgba('+col+',.9)'; ctx.lineWidth=1.2*sc;ctx.beginPath(); ctx.moveTo(-14*sc,0); ctx.lineTo(7*sc,0); ctx.stroke();ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();ctx.moveTo(9*sc,0); ctx.lineTo(2*sc,-2.5*sc); ctx.lineTo(2*sc,2.5*sc); ctx.closePath(); ctx.fill();} else if(st.sh==='coin'){ctx.translate(b.x,b.y); ctx.rotate(sp);var cw=Math.max(1.4,5*sc*Math.abs(Math.cos(now*.006)));ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.ellipse(0,0,cw,5*sc,0,0,7); ctx.fill();ctx.strokeStyle='rgba(255,255,255,.7)'; ctx.lineWidth=1; ctx.beginPath(); ctx.ellipse(0,0,cw*.6,3.2*sc,0,0,7); ctx.stroke();} else if(st.sh==='diamond'){ctx.translate(b.x,b.y); ctx.rotate(sp*.7);ctx.fillStyle='rgba('+col+',.9)'; ctx.beginPath();ctx.moveTo(0,-6*sc); ctx.lineTo(4.5*sc,0); ctx.lineTo(0,6*sc); ctx.lineTo(-4.5*sc,0); ctx.closePath(); ctx.fill();ctx.fillStyle='rgba(255,255,255,.8)'; ctx.fillRect(-1,-3*sc,1.6,6*sc);} else if(st.sh==='saw'){ctx.translate(b.x,b.y); ctx.rotate(sp*3);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.arc(0,0,5*sc,0,7); ctx.fill();ctx.strokeStyle='rgba(255,255,255,.85)'; ctx.lineWidth=1.4;for(var sg=0;sg<6;sg++){var sa=sg*1.047;ctx.beginPath();ctx.moveTo(Math.cos(sa)*5*sc,Math.sin(sa)*5*sc);ctx.lineTo(Math.cos(sa)*7.5*sc,Math.sin(sa)*7.5*sc);ctx.stroke();}} else if(st.sh==='beam'){ctx.translate(b.x,b.y); ctx.rotate(ang);var gr=ctx.createLinearGradient(0,0,-30*sc,0);gr.addColorStop(0,'rgba('+col+',.85)'); gr.addColorStop(1,'rgba('+col+',0)');ctx.fillStyle=gr; ctx.beginPath(); ctx.moveTo(2,0); ctx.lineTo(-30*sc,-6*sc); ctx.lineTo(-30*sc,6*sc); ctx.closePath(); ctx.fill();ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(0,0,2.4*sc,0,7); ctx.fill();} else if(st.sh==='spark'){ctx.strokeStyle='rgba('+col+',.9)'; ctx.lineWidth=1.3;for(var sg2=0;sg2<5;sg2++){var sa2=sp+sg2*1.257,rl=(3+(sg2*7)%4)*sc;ctx.beginPath();ctx.moveTo(b.x+Math.cos(sa2)*2,b.y+Math.sin(sa2)*2);ctx.lineTo(b.x+Math.cos(sa2)*rl,b.y+Math.sin(sa2)*rl);ctx.stroke();}} else if(st.sh==='plasma'){var pr=5*sc+Math.sin(now*.02)*1.4;ctx.fillStyle='rgba('+col+',.3)'; ctx.beginPath(); ctx.arc(b.x,b.y,pr+3,0,7); ctx.fill();ctx.fillStyle='rgba('+col+',.8)'; ctx.beginPath(); ctx.arc(b.x,b.y,pr*.7,0,7); ctx.fill();ctx.fillStyle='#fff'; ctx.beginPath(); ctx.arc(b.x,b.y,2.2*sc,0,7); ctx.fill();} else if(st.sh==='rail'){ctx.lineCap='round';ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=4.5*sc;ctx.beginPath(); ctx.moveTo(b.x-vx*34,b.y-vy*34); ctx.lineTo(b.x,b.y); ctx.stroke();ctx.strokeStyle='rgba(255,255,255,.95)'; ctx.lineWidth=1.8;ctx.beginPath(); ctx.moveTo(b.x-vx*30,b.y-vy*30); ctx.lineTo(b.x,b.y); ctx.stroke();} else if(st.sh==='glitch'){var gj=now*.03;ctx.fillStyle='rgba(255,60,60,'+(.4+.4*Math.sin(gj))+')'; ctx.fillRect(b.x-5*sc,b.y-3*sc,4*sc,3*sc);ctx.fillStyle='rgba(60,255,120,'+(.4+.4*Math.cos(gj*1.3))+')'; ctx.fillRect(b.x+1*sc,b.y+1*sc,4*sc,3*sc);ctx.fillStyle='rgba(90,160,255,'+(.4+.4*Math.sin(gj*2.1))+')'; ctx.fillRect(b.x-2*sc,b.y-5*sc,4*sc,3*sc);} else if(st.sh==='dual'){ctx.translate(b.x,b.y); ctx.rotate(ang);ctx.strokeStyle='rgba('+col+',.9)'; ctx.lineWidth=1.6;ctx.beginPath(); ctx.moveTo(-10,-3); ctx.lineTo(7,-3); ctx.moveTo(-10,3); ctx.lineTo(7,3); ctx.stroke();ctx.fillStyle='rgba('+col+',.95)';ctx.beginPath(); ctx.moveTo(9,-3); ctx.lineTo(4,-5); ctx.lineTo(4,-1); ctx.closePath(); ctx.fill();ctx.beginPath(); ctx.moveTo(9,3); ctx.lineTo(4,1); ctx.lineTo(4,5); ctx.closePath(); ctx.fill();} else if(st.sh==='star'){ctx.translate(b.x,b.y); ctx.rotate(sp*2);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();for(var si=0;si<10;si++){var sr=(si%2?2.4:6)*sc,sa=si*.6284-1.5708;si?ctx.lineTo(Math.cos(sa)*sr,Math.sin(sa)*sr):ctx.moveTo(Math.cos(sa)*sr,Math.sin(sa)*sr);}ctx.closePath(); ctx.fill();} else if(st.sh==='spear'){ctx.translate(b.x,b.y); ctx.rotate(ang);ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=2.6*sc;ctx.beginPath(); ctx.moveTo(-16*sc,0); ctx.lineTo(6*sc,0); ctx.stroke();ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();ctx.moveTo(12*sc,0); ctx.lineTo(3*sc,-4.5*sc); ctx.lineTo(3*sc,4.5*sc); ctx.closePath(); ctx.fill();} else if(st.sh==='icicle'){ctx.translate(b.x,b.y); ctx.rotate(ang);ctx.fillStyle='rgba('+col+',.9)'; ctx.beginPath();ctx.moveTo(10*sc,0); ctx.lineTo(-4*sc,-4*sc); ctx.lineTo(-4*sc,4*sc); ctx.closePath(); ctx.fill();ctx.fillStyle='rgba(255,255,255,.75)'; ctx.beginPath();ctx.moveTo(10*sc,0); ctx.lineTo(-2*sc,-1.8*sc); ctx.lineTo(-2*sc,0); ctx.closePath(); ctx.fill();} else if(st.sh==='crystal'){ctx.translate(b.x,b.y); ctx.rotate(sp*.5);ctx.fillStyle='rgba('+col+',.9)'; ctx.beginPath();for(var ci=0;ci<6;ci++){var ca=ci*1.047;ci?ctx.lineTo(Math.cos(ca)*5.5*sc,Math.sin(ca)*5.5*sc):ctx.moveTo(5.5*sc,0);}ctx.closePath(); ctx.fill();ctx.fillStyle='rgba(255,255,255,.75)'; ctx.fillRect(-1,-4*sc,2,8*sc);} else if(st.sh==='snowball'){ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,5*sc,0,7); ctx.fill();ctx.fillStyle='rgba(175,210,250,.6)'; ctx.beginPath();ctx.arc(b.x-1.5*sc,b.y-1.5*sc,1.2*sc,0,7); ctx.fill();ctx.beginPath(); ctx.arc(b.x+2*sc,b.y+1*sc,1*sc,0,7); ctx.fill();} else if(st.sh==='bolt'){ctx.lineJoin='round';ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=2.2;ctx.beginPath(); ctx.moveTo(b.x-vx*20,b.y-vy*20);ctx.lineTo(b.x-vx*10-vy*5,b.y-vy*10+vx*5);ctx.lineTo(b.x-vx*4+vy*5,b.y-vy*4-vx*5);ctx.lineTo(b.x,b.y); ctx.stroke();ctx.fillStyle='rgba(255,255,255,.9)'; ctx.beginPath(); ctx.arc(b.x,b.y,2,0,7); ctx.fill();} else if(st.sh==='tri'){ctx.save(); ctx.translate(b.x,b.y); ctx.rotate(sp);ctx.fillStyle='rgba('+col+',.95)';for(var ti=0;ti<3;ti++){var ta=ti*2.094;ctx.beginPath();ctx.arc(Math.cos(ta)*4.5*sc,Math.sin(ta)*4.5*sc,2.6*sc,0,7);ctx.fill();}ctx.restore();} else if(st.sh==='comet'){var cg=ctx.createLinearGradient(b.x-vx*30*sc,b.y-vy*30*sc,b.x,b.y);cg.addColorStop(0,'rgba('+col+',0)'); cg.addColorStop(1,'rgba('+col+',.9)');ctx.strokeStyle=cg; ctx.lineWidth=4*sc; ctx.lineCap='round';ctx.beginPath(); ctx.moveTo(b.x-vx*30*sc,b.y-vy*30*sc); ctx.lineTo(b.x,b.y); ctx.stroke();ctx.fillStyle='rgba('+col+',.7)'; ctx.beginPath(); ctx.arc(b.x,b.y,4.6*sc,0,7); ctx.fill();ctx.fillStyle='#fff'; ctx.beginPath(); ctx.arc(b.x,b.y,2.2*sc,0,7); ctx.fill();} else if(st.sh==='cross'){ctx.translate(b.x,b.y); ctx.rotate(sp*1.5);ctx.fillStyle='rgba('+col+',.95)';ctx.fillRect(-1.8*sc,-7*sc,3.6*sc,14*sc); ctx.fillRect(-7*sc,-1.8*sc,14*sc,3.6*sc);ctx.fillStyle='rgba(255,255,255,.6)'; ctx.fillRect(-1.8*sc,-7*sc,1.4*sc,14*sc);} else if(st.sh==='ring'){ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=2.4;ctx.beginPath(); ctx.arc(b.x,b.y,(4+Math.sin(now*.02)*1.2)*sc,0,7); ctx.stroke();ctx.fillStyle='rgba(255,255,255,.9)'; ctx.beginPath(); ctx.arc(b.x,b.y,1.8*sc,0,7); ctx.fill();} else if(st.sh==='void'){ctx.fillStyle='rgba(20,10,40,.9)'; ctx.beginPath(); ctx.arc(b.x,b.y,5*sc,0,7); ctx.fill();ctx.strokeStyle='rgba('+col+',.8)'; ctx.lineWidth=1.6;ctx.beginPath(); ctx.arc(b.x,b.y,7.5*sc,sp,sp+4.5); ctx.stroke();ctx.strokeStyle='rgba('+col+',.4)'; ctx.beginPath(); ctx.arc(b.x,b.y,10*sc,-sp,-sp+3.5); ctx.stroke();} else if(st.sh==='note'){ctx.translate(b.x,b.y); ctx.rotate(Math.sin(now*.005)*.3);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.ellipse(-2*sc,2*sc,3*sc,2.2*sc,-.5,0,7); ctx.fill();ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=1.6; ctx.beginPath(); ctx.moveTo(1*sc,2*sc); ctx.lineTo(1*sc,-6*sc); ctx.stroke();ctx.fillStyle='rgba('+col+',.95)'; ctx.fillRect(1*sc,-6*sc,4*sc,2.4*sc);} else if(st.sh==='smoke'){ctx.fillStyle='rgba('+col+',.35)'; ctx.beginPath(); ctx.arc(b.x,b.y,7*sc,0,7); ctx.fill();ctx.fillStyle='rgba('+col+',.25)'; ctx.beginPath(); ctx.arc(b.x-vy*5*sc,b.y+vx*5*sc,5*sc,0,7); ctx.fill();ctx.fillStyle='rgba(255,255,255,.5)'; ctx.beginPath(); ctx.arc(b.x+1,b.y-1,2*sc,0,7); ctx.fill();} else if(st.sh==='egg'){ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.ellipse(b.x,b.y,5.5*sc,4*sc,sp*.3,0,7); ctx.fill();ctx.fillStyle='rgba(255,200,60,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,2.4*sc,0,7); ctx.fill();} else if(st.sh==='slash'){ctx.globalAlpha=Math.min(1,(b.life===undefined?1:b.life)*4);ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=3*sc; ctx.lineCap='round';ctx.beginPath(); ctx.arc(b.x,b.y,10*sc,ang-1.2,ang+1.2); ctx.stroke();ctx.strokeStyle='rgba(255,255,255,.8)'; ctx.lineWidth=1.4;ctx.beginPath(); ctx.arc(b.x,b.y,7*sc,ang-1,ang+1); ctx.stroke(); ctx.globalAlpha=1;} else if(st.sh==='tear'){ctx.translate(b.x,b.y); ctx.rotate(ang+1.5708);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();ctx.moveTo(0,-6*sc); ctx.bezierCurveTo(4.5*sc,-1*sc,4*sc,4*sc,0,4.5*sc);ctx.bezierCurveTo(-4*sc,4*sc,-4.5*sc,-1*sc,0,-6*sc); ctx.fill();} else if(st.sh==='seed'){ctx.translate(b.x,b.y); ctx.rotate(sp);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.ellipse(0,0,4.5*sc,2.8*sc,0,0,7); ctx.fill();ctx.strokeStyle='rgba(255,255,255,.8)'; ctx.lineWidth=1; ctx.beginPath(); ctx.moveTo(-3.5*sc,0); ctx.lineTo(3.5*sc,0); ctx.stroke();} else if(st.sh==='leaf'){ctx.translate(b.x,b.y); ctx.rotate(sp);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();ctx.moveTo(0,-6*sc); ctx.quadraticCurveTo(5*sc,0,0,6*sc); ctx.quadraticCurveTo(-5*sc,0,0,-6*sc); ctx.fill();ctx.strokeStyle='rgba(255,255,255,.7)'; ctx.lineWidth=1; ctx.beginPath(); ctx.moveTo(0,-5*sc); ctx.lineTo(0,5*sc); ctx.stroke();} else if(st.sh==='brick'){ctx.translate(b.x,b.y); ctx.rotate(sp*1.5);ctx.fillStyle='rgba('+col+',.95)'; ctx.fillRect(-5*sc,-3*sc,10*sc,6*sc);ctx.strokeStyle='rgba(255,255,255,.5)'; ctx.lineWidth=1;ctx.beginPath(); ctx.moveTo(-5*sc,0); ctx.lineTo(5*sc,0); ctx.moveTo(0,-3*sc); ctx.lineTo(0,0); ctx.stroke();} else if(st.sh==='coal'){ctx.translate(b.x,b.y); ctx.rotate(sp);ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();ctx.moveTo(-4*sc,-2*sc); ctx.lineTo(1*sc,-4.5*sc); ctx.lineTo(4.5*sc,0); ctx.lineTo(2*sc,4*sc); ctx.lineTo(-3*sc,3*sc); ctx.closePath(); ctx.fill();ctx.fillStyle='rgba(255,255,255,.25)'; ctx.fillRect(-2*sc,-2*sc,2,2);} else if(st.sh==='nade'){ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,4.5*sc,0,7); ctx.fill();ctx.strokeStyle='rgba(255,255,255,.7)'; ctx.lineWidth=1.2; ctx.beginPath(); ctx.arc(b.x,b.y,4.5*sc,sp,sp+1.6); ctx.stroke();ctx.fillStyle='#ffd060'; ctx.beginPath(); ctx.arc(b.x+Math.cos(sp*5)*3*sc,b.y+Math.sin(sp*5)*3*sc-5*sc,1.6*sc,0,7); ctx.fill();} else if(st.sh==='blob'){ctx.fillStyle='rgba('+col+',.85)'; ctx.beginPath();ctx.arc(b.x,b.y,4.5*sc+Math.sin(now*.02+(b.rot||0))*.8,0,7); ctx.fill();ctx.fillStyle='rgba(255,255,255,.6)'; ctx.beginPath(); ctx.arc(b.x-1.5*sc,b.y-1.5*sc,1.4*sc,0,7); ctx.fill();} else if(st.sh==='flask'){ctx.translate(b.x,b.y); ctx.rotate(sp*.4);ctx.fillStyle='rgba('+col+',.9)';ctx.fillRect(-1.6*sc,-7*sc,3.2*sc,4*sc);ctx.beginPath(); ctx.arc(0,0,4.5*sc,0,7); ctx.fill();ctx.fillStyle='rgba(255,255,255,.75)'; ctx.fillRect(-1.6*sc,-7*sc,1.2,3.4*sc);} else if(st.sh==='gift'){ctx.translate(b.x,b.y); ctx.rotate(sp*.7);ctx.fillStyle='rgba('+col+',.95)'; ctx.fillRect(-4.5*sc,-4.5*sc,9*sc,9*sc);ctx.fillStyle='rgba(255,255,255,.85)';ctx.fillRect(-1.2*sc,-4.5*sc,2.4*sc,9*sc); ctx.fillRect(-4.5*sc,-1.2*sc,9*sc,2.4*sc);} else if(st.sh==='shot'){var stl=st.tr||8;ctx.strokeStyle='rgba('+col+',.55)'; ctx.lineWidth=2.2*sc;ctx.beginPath(); ctx.moveTo(b.x-vx*stl,b.y-vy*stl); ctx.lineTo(b.x,b.y); ctx.stroke();ctx.fillStyle='rgba('+col+',.5)'; ctx.beginPath(); ctx.arc(b.x,b.y,3.6*sc,0,7); ctx.fill();ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,2.2*sc,0,7); ctx.fill();} else if(st.sh==='laser'){
        ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=3.5; ctx.beginPath();
        ctx.moveTo(b.x-vx*26,b.y-vy*26); ctx.lineTo(b.x,b.y); ctx.stroke();
        ctx.strokeStyle='rgba(255,255,255,.9)'; ctx.lineWidth=1.4; ctx.beginPath();
        ctx.moveTo(b.x-vx*14,b.y-vy*14); ctx.lineTo(b.x,b.y); ctx.stroke();
        ctx.fillStyle='#fff'; ctx.beginPath(); ctx.arc(b.x,b.y,1.6,0,7); ctx.fill();
      } else if(st.sh==='arrow'){
        ctx.translate(b.x,b.y); ctx.rotate(ang);
        ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=2;
        ctx.beginPath(); ctx.moveTo(-10,0); ctx.lineTo(6,0); ctx.stroke();
        ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath();
        ctx.moveTo(6,0); ctx.lineTo(1,-3); ctx.lineTo(1,3); ctx.closePath(); ctx.fill();
        ctx.fillStyle='rgba(255,255,255,.85)'; ctx.fillRect(-10,-2,3,4);
      } else if(st.sh==='snow'){
        ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,4,0,7); ctx.fill();
        ctx.strokeStyle='rgba('+col+',.9)'; ctx.lineWidth=1.5;
        ctx.beginPath(); ctx.arc(b.x,b.y,4.8,0,7); ctx.stroke();
      } else if(st.sh==='bone'){
        ctx.translate(b.x,b.y); ctx.rotate(sp);
        ctx.strokeStyle='rgba('+col+',.95)'; ctx.lineWidth=2.4;
        ctx.beginPath(); ctx.moveTo(0,-6); ctx.lineTo(0,6); ctx.stroke();
        ctx.fillStyle='rgba('+col+',.95)';
        ctx.beginPath(); ctx.arc(-2.5,-6,2.4,0,7); ctx.arc(2.5,-6,2.4,0,7);
        ctx.arc(-2.5,6,2.4,0,7); ctx.arc(2.5,6,2.4,0,7); ctx.fill();
      } else if(st.sh==='orb'){
        ctx.fillStyle='rgba('+col+',.5)'; ctx.beginPath(); ctx.arc(b.x,b.y,5.5,0,7); ctx.fill();
        ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,2.6,0,7); ctx.fill();
      } else if(st.sh==='flame'){
        var fr=3.4+Math.sin(now*.03+(b.rot||0))*1.2;
        ctx.fillStyle='rgba('+col+',.75)'; ctx.beginPath(); ctx.arc(b.x,b.y,fr+1.6,0,7); ctx.fill();
        ctx.fillStyle='rgba(255,220,120,.9)'; ctx.beginPath(); ctx.arc(b.x,b.y,fr*.6,0,7); ctx.fill();
      } else if(st.sh==='paper'){
        ctx.translate(b.x,b.y); ctx.rotate(sp*3);
        ctx.fillStyle='rgba(255,255,255,.95)'; ctx.fillRect(-3.5,-2.5,7,5);
        ctx.strokeStyle='rgba('+col+',.9)'; ctx.lineWidth=1; ctx.strokeRect(-3.5,-2.5,7,5);
      } else if(st.sh==='ball'){
        ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,4,0,7); ctx.fill();
        ctx.strokeStyle='rgba(255,255,255,.8)'; ctx.lineWidth=1.2;
        ctx.beginPath(); ctx.arc(b.x,b.y,4,sp,sp+2.2); ctx.stroke();
      } else if(st.sh==='skull'){
        ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,4,0,7); ctx.fill();
        ctx.fillStyle='rgba(20,20,40,.9)';
        ctx.fillRect(b.x-2.6,b.y-1.4,1.6,1.8); ctx.fillRect(b.x+1,b.y-1.4,1.6,1.8);
      } else if(st.sh==='pellet'){
        ctx.fillStyle='rgba('+col+',.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,2.4,0,7); ctx.fill();
      } else if(st.sh==='rock'){
        ctx.translate(b.x,b.y); ctx.rotate(sp*2);
        ctx.fillStyle='rgba('+col+',.95)'; ctx.fillRect(-4,-4,8,8);
        ctx.fillStyle='rgba(255,255,255,.35)'; ctx.fillRect(-4,-4,3,3);
      } else if(st.sh==='wave'){
        ctx.globalAlpha=Math.min(1,(b.life===undefined?1:b.life)*3);
        ctx.strokeStyle='rgba('+col+',.9)'; ctx.lineWidth=2.5;
        ctx.beginPath(); ctx.arc(b.x,b.y,9,ang-1,ang+1); ctx.stroke();
        ctx.strokeStyle='rgba(255,255,255,.7)'; ctx.lineWidth=1.2;
        ctx.beginPath(); ctx.arc(b.x,b.y,6,ang-1,ang+1); ctx.stroke();
      } else if(st.sh==='shot'){var stl=st.tr||8;ctx.strokeStyle='rgba('+col+',.55)'; ctx.lineWidth=2.2*sc;ctx.beginPath(); ctx.moveTo(b.x-vx*stl,b.y-vy*stl); ctx.lineTo(b.x,b.y); ctx.stroke();ctx.fillStyle='rgba('+col+',.5)'; ctx.beginPath(); ctx.arc(b.x,b.y,3.6*sc,0,7); ctx.fill();ctx.fillStyle='rgba(255,255,255,.95)'; ctx.beginPath(); ctx.arc(b.x,b.y,2.2*sc,0,7); ctx.fill();} else {
        ctx.strokeStyle='rgba('+col+',.5)'; ctx.lineWidth=2.5;
        ctx.beginPath(); ctx.moveTo(b.x-vx*12,b.y-vy*12); ctx.lineTo(b.x,b.y); ctx.stroke();
        ctx.fillStyle='rgba('+col+',.35)'; ctx.fillRect(b.x-4,b.y-4,8,8);
        ctx.fillStyle='rgba(255,255,255,.95)'; ctx.fillRect(b.x-2,b.y-2,4,4);
      }
      ctx.restore();
    }
  }
  /* эффекты */
  for(i=0;i<G.fx.length;i++){
    var f=G.fx[i];
    if(f.type==='txt'){ ctx.globalAlpha=Math.min(1,f.t*2); ctx.fillStyle=f.col; ctx.font='bold '+(f.sz||13)+'px PT Sans';
      ctx.strokeStyle='rgba(0,0,0,.8)'; ctx.lineWidth=3;
      ctx.strokeText(f.txt, f.x-12, f.y-(0.9-f.t)*22);
      ctx.fillText(f.txt, f.x-12, f.y-(0.9-f.t)*22); ctx.globalAlpha=1; }
    else if(f.type==='boom'){ var bp=1-f.t/.32;
      ctx.globalAlpha=Math.min(1,f.t*2.6); ctx.fillStyle='#ffe9a8';
      ctx.beginPath(); ctx.arc(f.x,f.y,f.r*bp*.5,0,7); ctx.fill();
      ctx.globalAlpha=Math.min(1,f.t*2); ctx.strokeStyle='#ff7b3a'; ctx.lineWidth=4;
      ctx.beginPath(); ctx.arc(f.x,f.y,f.r*bp,0,7); ctx.stroke();
      ctx.strokeStyle='rgba(255,255,255,.6)'; ctx.lineWidth=2;
      ctx.beginPath(); ctx.arc(f.x,f.y,f.r*bp*1.3,0,7); ctx.stroke(); ctx.globalAlpha=1; }
    else if(f.type==='ring'){ ctx.globalAlpha=f.t; ctx.strokeStyle=f.col||'#b48bff'; ctx.lineWidth=5;
      ctx.beginPath(); ctx.arc(f.x,f.y,f.r*(1-f.t/0.5),0,7); ctx.stroke(); ctx.globalAlpha=1; }
    else if(f.type==='bolt'){ ctx.globalAlpha=Math.min(1,f.t*8); ctx.strokeStyle='#7ee3ff'; ctx.lineWidth=2.5;
      ctx.beginPath(); ctx.moveTo(f.x1,f.y1);
      var mx=(f.x1+f.x2)/2+(Math.random()-0.5)*14, my=(f.y1+f.y2)/2+(Math.random()-0.5)*14;
      ctx.lineTo(mx,my); ctx.lineTo(f.x2,f.y2); ctx.stroke(); ctx.globalAlpha=1; }
    else if(f.type==='beam'){ var bp2=f.t/.22;
      ctx.globalAlpha=Math.min(1,f.t*6); ctx.strokeStyle='rgba(126,227,255,.9)'; ctx.lineWidth=6*bp2+1;
      ctx.beginPath(); ctx.moveTo(f.x1,f.y1); ctx.lineTo(f.x2,f.y2); ctx.stroke();
      ctx.strokeStyle='rgba(255,255,255,.9)'; ctx.lineWidth=2*bp2;
      ctx.beginPath(); ctx.moveTo(f.x1,f.y1); ctx.lineTo(f.x2,f.y2); ctx.stroke(); ctx.globalAlpha=1; }
  }
  /* виньетка по краям поля */
  if(!G.vig){
    var vg=ctx.createRadialGradient(320,224,170,320,224,430);
    vg.addColorStop(0,'rgba(0,0,0,0)');
    vg.addColorStop(1,'rgba(10,8,24,.42)');
    G.vig=vg;
  }
  ctx.fillStyle=G.vig; ctx.fillRect(0,0,640,448);
  drawAmbient(now);
  ctx.restore();
  if(FLASH>0){ ctx.fillStyle='rgba(255,235,200,'+FLASH*.55+')'; ctx.fillRect(0,0,640,448); }
  /* таймер между волнами */
  if(G.state==='inter'){
    ctx.fillStyle='rgba(0,0,0,.55)'; ctx.fillRect(0,0,640,26);
    ctx.fillStyle='#fff'; ctx.font='bold 15px PT Sans';
    ctx.fillText('Волна '+(G.wave+1)+' через '+Math.ceil(G.interT)+'с', 10, 19);
    ctx.textAlign='right'; ctx.fillStyle='#ffd35c';
    ctx.fillText('Сложность '+'\u2605'.repeat(MAPS[G.mapKey].diff)+'\u2606'.repeat(5-MAPS[G.mapKey].diff), 630, 19); ctx.textAlign='left';
  }
  if(G.state==='wave'){
    ctx.fillStyle='rgba(0,0,0,.55)'; ctx.fillRect(0,0,640,26);
    ctx.fillStyle='#fff'; ctx.font='bold 15px PT Sans';
    ctx.fillText('Волна '+G.wave+(G.maxWave===Infinity?'':' / '+G.maxWave)+'  осталось: '+(G.enemies.length+(G.queue.length-G.spawnIdx)), 10, 19);
    ctx.textAlign='right'; ctx.fillStyle='#ffd35c';
    ctx.fillText('Сложность '+'\u2605'.repeat(MAPS[G.mapKey].diff)+'\u2606'.repeat(5-MAPS[G.mapKey].diff), 630, 19); ctx.textAlign='left';
  }
  crtDraw();
}
/* ---------- ЦИКЛ ---------- */
var lastT=0, lastCoinsV=null;
/* ---- быстрый доступ к HUD-элементам (кэш, без DOM-поиска каждый кадр) ---- */
var _hudCache={};
function hEl(id){ var e=_hudCache[id]; if(!e || !e.isConnected){ e=document.getElementById(id); _hudCache[id]=e; } return e; }
function hSet(id,v){ var e=hEl(id); if(e && e.textContent!=v) e.textContent=v; }
function loop(t){
  var dt=Math.min(.05,(t-lastT)/1000||0); lastT=t;
  try{
  if(G && G.state!=='over' && G.state!=='won'){
    if(NET.role==='guest'){ NET.guestTick(dt); } else { update(dt*G.speed); checkWaveEnd(); }
    updAB();
    var tpp=document.getElementById('towerPanel');
    if(tpp && tpp.classList.contains('show') && G.selTower) showTowerPanel(G.selTower);
    var cbx=hEl('hudCoins');
    if(cbx && lastCoinsV!==null && G.coins!==lastCoinsV){
      (cbx.closest('.hudbox')||cbx.parentElement).classList.remove('pop'); void (cbx.closest('.hudbox')||cbx.parentElement).offsetWidth;
      (cbx.closest('.hudbox')||cbx.parentElement).classList.add('pop');
    }
    lastCoinsV=G.coins;
    hSet('hudCoins', G.coins);
    if(G.coop){ hSet('hudCoins2', G.coins2||0);
      var b2=document.getElementById('hudBoxP2'); if(b2) b2.style.display='';
      var cbl=(cbx.closest('.hudbox')||cbx.parentElement); if(cbl&&!cbl.dataset.p1){ cbl.firstChild.nodeValue='P1 💰 '; cbl.dataset.p1=1; }
    }
    hSet('hudLives', G.lives);
    hSet('hudWave', G.wave+(G.state==='inter'?('\u2192'+(G.wave+1)):'')+(G.maxWave===Infinity?'':' / '+G.maxWave));
    var wb=hEl('waveBar');
    if(wb){ var wvw=(G.state==='wave'&&G.queue.length?Math.round(G.spawnIdx/G.queue.length*100):0)+'%';
      if(wb.style.width!==wvw) wb.style.width=wvw; }
    var wt=hEl('waveTxt');
    if(wt){ var remTxt='нажми НАЧАТЬ';
      if(G.state==='wave') remTxt='врагов: '+(G.enemies.length+(G.queue.length-G.spawnIdx));
      else if(G.state==='inter') remTxt='перерыв — СКИП ускоряет';
      if(wt.textContent!==remTxt) wt.textContent=remTxt; }
    var bw=hEl('btnWave');
    if(bw){ var dis=!(G.state==='idle'||G.state==='inter');
      if(bw.disabled!==dis) bw.disabled=dis;
      var btxt=G.state==='idle'?'НАЧАТЬ':(G.state==='inter'?'СКИП':'В БОЮ');
      if(bw.textContent!==btxt) bw.textContent=btxt; }
  }
  if(G) render();
  }catch(err){
    console.error('TD loop:', err);
  }
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
/* ---------- КНОПКИ ---------- */
/* ---------- МЕНЮ КЕЙСОВ ---------- */
function fmtPct(x){ return (x>=9.95?Math.round(x):x.toFixed(1)).toString().replace('.',',')+'%'; }
function casePool(cs, r){
  var NY=['elf','snowman','nutcracker','santa','krampus'];
  return TOWERS.filter(function(t){
    return t.rarity===r && !t.promo && (cs.pool ? cs.pool.indexOf(t.id)>=0 : NY.indexOf(t.id)<0);
  });
}
function renderCasesScreen(){
  var wrap=document.getElementById('casesBig'); if(!wrap) return;
  wrap.innerHTML='';
  document.getElementById('casesCoins').textContent=S.coins;
  document.getElementById('casesGb').textContent=S.gb;
  document.getElementById('casesOpened').textContent=S.stats.cases||0;
  var order=['myth','legend','epic','rare','common'];
  CASES.forEach(function(cs){
    var p=document.createElement('div'); p.className='panel casebig';
    p.style.setProperty('--cc',cs.col);
    p.style.setProperty('--cd',shadeHex(cs.col,-70));
    var rows='', have=0, tot=0, isSkin=(cs.type==='skin');
    order.forEach(function(r){
      var ch=cs.chances[r]||0; if(ch<=0) return;
      var pool;
      if(isSkin){
        pool=[]; for(var k in SKIN_DEFS){ var sd=SKIN_DEFS[k];
          if(sd.rarity===r && (!cs.pool||cs.pool.indexOf(sd.id)>=0)) pool.push(sd); }
      } else pool=casePool(cs,r);
      if(!pool.length) return;
      var ws=0,i; for(i=0;i<pool.length;i++) ws+=(cs.weights&&cs.weights[pool[i].id])||0;
      rows+='<div class="drophdr" style="color:'+RARITY[r].col+'">'+RARITY[r].n+' — '+fmtPct(ch*100)+'</div>';
      pool.forEach(function(it){
        tot++;
        var own=isSkin?S.skins.indexOf(it.id)>=0:S.owned.indexOf(it.id)>=0; if(own) have++;
        rows+='<div class="droprow'+(own?' own':'')+'"><b>'+esc(it.name)+(isSkin?' ('+esc(T(it.tower).name)+')':'')+'</b>'+
          '<span class="dropChance">'+fmtPct((ws>0? ch*((cs.weights&&cs.weights[it.id])||0)/ws : ch/pool.length)*100)+'</span>'+
          (own?'<span class="ownTag">✓ есть</span>':'<span class="ownTag lock">🔒</span>')+'</div>';
      });
    });
    var pct=tot?Math.round(have/tot*100):0;
    p.innerHTML='<div class="caseSide">'+
        '<div class="caseArtBig" data-case="'+cs.id+'"><span class="cglow"></span>'+
          '<span class="crate"><span class="cbeam"></span><span class="cbody"></span>'+
          '<span class="clid"><i class="clatch"></i></span></span></div>'+
        '<span class="cname">'+esc(cs.name)+'</span>'+
        '<span class="cprice">'+cs.price+(cs.cur==='gb'?' 🍪':' 💰')+'</span>'+
        '<span class="cbars">'+barsHTML(cs)+'</span>'+
        '<span class="mdesc" style="color:#aeb4e8; font-size:12px; text-align:center;">'+esc(cs.desc)+'</span>'+
        '<button class="btn green">Открыть — '+cs.price+(cs.cur==='gb'?' 🍪':' 💰')+'</button>'+
      '</div>'+
      '<div class="droptable">'+
        '<div style="border-bottom:3px solid #000; padding-bottom:6px; font-weight:bold; letter-spacing:.5px;">'+
          (isSkin?'КАКИЕ СКИНЫ ПАДАЮТ':'ЧТО ПАДАЕТ ИЗ КЕЙСА')+'</div>'+rows+
        '<div class="caseCount">Собрано '+(isSkin?'скинов':'башен')+' из кейса: <b>'+have+' из '+tot+'</b> ('+pct+'%)</div>'+
        '<div class="caseProg"><i style="width:'+pct+'%;"></i></div>'+
      '</div>';
    p.querySelector('.btn').onclick=function(){ openOverlay(cs); beep(700,.06,'square',.04); };
    wrap.appendChild(p);
  });
}
function showCasesScreen(){
  document.getElementById('menuScreen').classList.add('hidden');
  document.getElementById('casesScreen').classList.remove('hidden');
  renderCasesScreen();
}
document.getElementById('btnCasesBack').onclick=function(){
  document.getElementById('casesScreen').classList.add('hidden');
  document.getElementById('menuScreen').classList.remove('hidden');
  buildMenu(); beep(500,.06,'square',.03);
};
document.getElementById('btnPlay').onclick=function(){ load(); startGame(); musicStart(); };
(function(){ var kick=function(){ if(!G && OPT.music && !MUSIC.timer) musicStart(); };
  document.addEventListener('click', kick, {once:true});
  document.addEventListener('keydown', kick, {once:true}); })();
function toggleFS(){
  var d=document, fsEl=d.fullscreenElement||d.webkitFullscreenElement||d.mozFullScreenElement||d.msFullscreenElement;
  var el=d.documentElement;
  if(fsEl){
    (d.exitFullscreen||d.webkitExitFullscreen||d.mozCancelFullScreen||d.msExitFullscreen).call(d);
  }else{
    var rq=el.requestFullscreen||el.webkitRequestFullscreen||el.mozRequestFullScreen||el.msRequestFullscreen;
    if(rq) rq.call(el);
  }
  setTimeout(function(){
    var on=!!(d.fullscreenElement||d.webkitFullscreenElement||d.mozFullScreenElement||d.msFullscreenElement);
    var b1=d.getElementById('btnFS'), b2=d.getElementById('btnFSMenu');
    if(b1) b1.title=on?'Выйти из полного экрана':'Полный экран';
    if(b2) b2.textContent=on?'⛶ ВЫЙТИ ИЗ ПОЛНОГО ЭКРАНА':'⛶ ПОЛНЫЙ ЭКРАН';
  },150);
}
document.getElementById('btnFS').onclick=toggleFS;
document.getElementById('btnFSMenu').onclick=toggleFS;
document.getElementById('btnMusic').onclick=function(){
  OPT.music=!OPT.music; saveOpt();
  if(OPT.music) musicStart(); else musicStop();
  this.classList.toggle('off', !OPT.music);
  beep(760,.06,'square',.04);
};
document.getElementById('btnWave').onclick=beginWave;
document.getElementById('btnSpeed').onclick=function(){
  if(!G) return; G.speed=G.speed===1?2:(G.speed===2?3:(G.speed===3?5:1));
  this.textContent='x'+G.speed; beep(600,.05,'square',.03);
};
document.getElementById('chkAuto').onchange=function(){ if(G) G.auto=this.checked; };
document.getElementById('abStrike').onclick=function(){ useAB('strike'); };
document.getElementById('abHeal').onclick=function(){ useAB('heal'); };
document.getElementById('btnPause').onclick=function(){
  if(!G || G.state==='over' || G.state==='won') return;
  G.paused=!G.paused;
  this.textContent=G.paused?'▶':'⏸';
  if(G.paused) showBanner('⏸ ПАУЗА — жми ▶, чтобы продолжить');
  else document.getElementById('banner').classList.add('hidden');
  updAB();
};
document.getElementById('btnQuit').onclick=function(){ toMenu(); };
window.addEventListener('keydown', function(e){ if(e.key==='Escape'){
  var ov=document.getElementById('overlay');
  if(!ov.classList.contains('hidden') && !caseBusy){
    ov.classList.add('hidden');
    document.getElementById('btnOpenCase').textContent=openBtnLabel();
  }
  if(G){ G.selShop=null; buildShop(); hideTowerPanel();
    if(G.aiming){ G.aiming=false; document.getElementById('banner').classList.add('hidden'); updAB(); } } } });
/* ---------- ГОРЯЧИЕ КЛАВИШИ ---------- */
window.addEventListener('keydown', function(e){
  var tag=(e.target&&e.target.tagName)||'';
  if(tag==='INPUT'||tag==='TEXTAREA'||tag==='SELECT') return;
  var gs=document.getElementById('gameScreen');
  if(!gs || gs.classList.contains('hidden')) return;   // только в бою
  var ov=document.getElementById('overlay');
  if(!ov.classList.contains('hidden')) return;          // кейс открыт — только Escape
  var k=e.key;
  function press(id){ var el=document.getElementById(id); if(el) el.click(); }
  if(k===' '||k==='Spacebar'){
    e.preventDefault();
    if(G.state==='idle'||G.state==='inter') press('btnWave'); else press('btnPause');
    return;
  }
  if(k==='p'||k==='P'||k==='з'||k==='З'){ press('btnPause'); return; }
  if(k==='f'||k==='F'||k==='а'||k==='А'){ toggleFS(); return; }
  if(k==='a'||k==='A'||k==='ф'||k==='Ф'){ press('abStrike'); return; }
  if(k==='r'||k==='R'||k==='к'||k==='К'){ press('abHeal'); return; }
  if(k==='v'||k==='V'||k==='м'||k==='М'){ press('btnSpeed'); return; }
  if(k==='u'||k==='U'||k==='г'||k==='Г'){ press('btnUp'); return; }
  if(k==='Delete'||k==='Backspace'){ e.preventDefault(); press('btnSell'); return; }
  if(G.coop){
    if(k==='ArrowLeft'||k==='ArrowRight'||k==='ArrowUp'||k==='ArrowDown'){ e.preventDefault();
      if(k==='ArrowLeft')G.crossX=Math.max(0,G.crossX-1);
      if(k==='ArrowRight')G.crossX=Math.min(19,G.crossX+1);
      if(k==='ArrowUp')G.crossY=Math.max(0,G.crossY-1);
      if(k==='ArrowDown')G.crossY=Math.min(13,G.crossY+1);
      return; }
    if(k==='0'){ G.sel2=null; buildShop(); beep(300,.06,'square',.03); return; }
    if(k==='Enter'){ e.preventDefault();
      if(G.sel2){ if(tryPlace(G.crossX,G.crossY,1)){ G.sel2=null; buildShop(); } }
      else { var bt=null,bd=1e9;
        for(var ti=0;ti<G.towers.length;ti++){ var dd=Math.hypot(G.crossX*TILE-(G.towers[ti].c*TILE+16),G.crossY*TILE-(G.towers[ti].r*TILE+16));
          if(dd<24&&dd<bd){bd=dd;bt=G.towers[ti];} }
        if(bt){ if(bt.own===1){ var d2=T(bt.id),n2=d2.lv[bt.lv+1];
            if(n2){ if(payFor(1,n2.cost)){ bt.lv++; addFx(bt.c*TILE+16,bt.r*TILE+4,'УЛУЧШЕНО','#ffd35c'); beep(900,.1,'square',.04); } else addFx(bt.c*TILE+16,bt.r*TILE+4,'НЕ ХВАТАЕТ 💰','#ff6b6b'); }
          } else addFx(bt.c*TILE+16,bt.r*TILE+4,'БАШНЯ P1','#4a9eff'); } }
      return; }
  }
  if(k>='1'&&k<='9'){
    var idx=parseInt(k,10)-1;
    if(idx<TOWERS.length){
      var t=TOWERS[idx];
      if(S.owned.indexOf(t.id)>=0){
        if(G.coop){ G.sel2=(G.sel2===t.id)?null:t.id; G.selShop=null; hideTowerPanel(); }
        else { G.selShop=(G.selShop===t.id)?null:t.id; if(G.selShop){ G.selTower=null; hideTowerPanel(); } }
        buildShop(); beep(800,.05,'square',.03);
      }
    }
    return;
  }
});
window.addEventListener('pointerdown', function(){
  try{ if(AC && AC.state==='suspended') AC.resume(); }catch(e){}
});
/* ---------- АККАУНТЫ ---------- */
var CURUSER=null;
var ACC={users:{}, last:null};
function hashPw(str){ var h=5381, i; str=String(str); for(i=0;i<str.length;i++){ h=((h<<5)+h+str.charCodeAt(i))|0; } return 'h'+(h>>>0).toString(16)+'_'+str.length; }
function loadAcc(){ try{ var d=JSON.parse(localStorage.getItem('retroTD_acc_v1')); if(d&&d.users) ACC=d; }catch(e){} }
function accPersist(){ try{ if(CURUSER&&ACC.users[CURUSER]) ACC.users[CURUSER].data=packSave();
  localStorage.setItem('retroTD_acc_v1', JSON.stringify(ACC)); }catch(e){} }
function freshS(){ S.coins=150; S.gb=150; S.owned=['elf','napstablook']; S.ownCnt={}; S.rec={}; S.promos=[];
  S.stats={kills:0,boss:0,chests:0,wins:0,coins:0}; S.qdone={}; S.adone={}; S.inv={}; S.skins=[]; S.skinEq={}; S.cheat=false; }
function refreshUserUI(){ var el=document.getElementById('menuUser'); if(!el) return;
  el.innerHTML=(CURUSER?'<span style="display:inline-flex;margin-right:5px;">'+avatarHTML(CURUSER,20,avatarGet(CURUSER))+'</span>':'')+esc(CURUSER||'Гость');
  var pill=el.parentElement;
  if(pill){ pill.style.cursor='pointer'; pill.title='Открыть профиль и общий рейтинг';
    pill.onclick=function(){ openInfo('players'); }; } }
function accLogin(nick){ CURUSER=nick; ACC.last=nick; try{localStorage.setItem('retroTD_acc_v1',JSON.stringify(ACC));}catch(e){}
  applyData(ACC.users[nick].data); refreshUserUI(); hideAuth(); buildMenu(); }
function accRegister(nick,pw){
  nick=String(nick||'').trim().replace(/\s+/g,' ');
  if(!nick) return 'Введите ник';
  if(nick.length>16) return 'Ник длиннее 16 символов';
  if(String(pw||'').length<3) return 'Пароль от 3 символов';
  if(ACC.users[nick]) return 'Такой ник уже занят';
  var inherit=!Object.keys(ACC.users).length;
  ACC.users[nick]={ph:hashPw(pw), guest:false, av:null, created:Date.now(), data:inherit?packSave():null};
  if(!inherit) freshS();
  accLogin(nick);
  return null;
}
function accLoginCheck(nick,pw){
  nick=String(nick||'').trim().replace(/\s+/g,' ');
  var u=ACC.users[nick];
  if(!u) return 'Нет такого игрока';
  if(!u.guest && u.ph!==hashPw(pw)) return 'Неверный пароль';
  accLogin(nick); return null;
}
function accGuest(){
  if(!ACC.users['Гость']){
    var inherit=!Object.keys(ACC.users).length;
    ACC.users['Гость']={ph:'', guest:true, av:null, created:Date.now(), data:inherit?packSave():null};
    if(!inherit) freshS();
  }
  accLogin('Гость');
}
function accLogout(){ accPersist(); CURUSER=null; ACC.last=null;
  try{localStorage.setItem('retroTD_acc_v1',JSON.stringify(ACC));}catch(e){} buildAuth(); showAuth(); }
function initAuth(){ loadAcc(); buildAuth();
  if(ACC.last && ACC.users[ACC.last]){ accLogin(ACC.last); } else { showAuth(); } }
/* ---------- АККАУНТ: СМЕНА ПАРОЛЯ, УДАЛЕНИЕ, КОД-СЕЙВ ---------- */
function b64enc(str){ return btoa(unescape(encodeURIComponent(str))); }
function b64dec(str){ return decodeURIComponent(escape(atob(String(str||'').trim()))); }
function accExportCode(){
  if(!CURUSER) return null;
  try{
    var obj={v:1,n:CURUSER,g:ACC.users[CURUSER].guest,av:ACC.users[CURUSER].av||null,d:packSave()};
    return 'RTD1.'+b64enc(JSON.stringify(obj));
  }catch(e){ return null; }
}
function accImportCode(code){
  code=String(code||'').trim();
  if(!code) return 'Вставьте код';
  if(code.indexOf('RTD1.')!==0) return 'Код не похож на сейв игры';
  var obj;
  try{ obj=JSON.parse(b64dec(code.slice(5))); }catch(e){ return 'Код повреждён'; }
  if(!obj||obj.v!==1||!obj.d) return 'Код повреждён';
  if(!CURUSER) return 'Сначала войдите в аккаунт';
  try{ applyData(obj.d); if('av' in obj) ACC.users[CURUSER].av=(typeof obj.av==='string'?obj.av:null); ACC.users[CURUSER].data=packSave(); accPersist(); }
  catch(e){ return 'Внутри кода неверные данные'; }
  refreshUserUI(); buildMenu();
  return null;
}
function accChangePw(oldPw,newPw,newPw2){
  if(!CURUSER||!ACC.users[CURUSER]) return 'Сначала войдите в аккаунт';
  var u=ACC.users[CURUSER];
  if(u.guest) return 'У гостя нет пароля';
  if(u.ph!==hashPw(oldPw)) return 'Старый пароль неверен';
  if(String(newPw||'').length<3) return 'Новый пароль от 3 символов';
  if(newPw!==newPw2) return 'Пароли не совпадают';
  if(hashPw(newPw)===u.ph) return 'Это уже ваш пароль';
  u.ph=hashPw(newPw);
  try{localStorage.setItem('retroTD_acc_v1',JSON.stringify(ACC));}catch(e){}
  return null;
}
function accDelete(pw){
  if(!CURUSER||!ACC.users[CURUSER]) return 'Сначала войдите в аккаунт';
  var u=ACC.users[CURUSER];
  if(!u.guest && u.ph!==hashPw(pw)) return 'Неверный пароль';
  delete ACC.users[CURUSER];
  if(ACC.last===CURUSER) ACC.last=null;
  try{localStorage.setItem('retroTD_acc_v1',JSON.stringify(ACC));}catch(e){}
  CURUSER=null;
  try{ localStorage.removeItem('retroTD_save_v1'); }catch(e){}
  buildAuth(); showAuth();
  return null;
}
function renderAccountTab(body){
  var u=CURUSER?ACC.users[CURUSER]:null;
  var html='<h2 style="margin-top:0;">Аккаунт</h2>';
  if(!u){
    html+='<p style="color:#ffd76a;">Вы не вошли в аккаунт.</p>'+
      '<button class="btn gold" id="accAuthGo" type="button">🚪 Войти или зарегистрироваться</button>';
    body.innerHTML=html;
    document.getElementById('accAuthGo').onclick=function(){ closeInfo(); buildAuth(); showAuth(); }; return;
  }
  html+='<div style="display:flex;align-items:center;gap:12px;background:#141824;border:2px solid #444d68;border-radius:10px;padding:10px 12px;margin-bottom:14px;flex-wrap:wrap;">'+
    avatarHTML(CURUSER,52,avatarGet(CURUSER))+
    '<div><div><b style="color:#ffd76a;">👤 '+CURUSER.replace(/</g,'&lt;')+'</b> — '+(u.guest?'гостевой режим (без пароля)':'аккаунт с паролем')+'</div>'+
    (u.created?'<div style="font-size:12px;color:#8a93b8;">создан: '+new Date(u.created).toLocaleDateString('ru-RU')+'</div>':'')+
    '<div style="margin-top:6px;"><button class="btn" id="accAvGo" type="button" style="font-size:12px;padding:5px 10px;">🖼 Сменить аватар</button></div></div></div>';
  html+='<div style="margin:0 0 14px;background:#141824;border:2px solid #7ee3ff;border-radius:10px;padding:10px 12px;"><b style="color:#7ee3ff;">∞ БЕСКОНЕЧНЫЕ РЕСУРСЫ</b> — монеты и пряники в меню не кончаются; в бою монеты и жизни обычные.<br><button class="btn gold" id="accCheat" type="button" style="margin-top:8px;">'+(S.cheat?'Выключить бесконечные ресурсы':'Включить бесконечные ресурсы')+'</button></div>';
  if(!u.guest){
    html+='<h3 style="color:#ffd76a;">🔑 Сменить пароль</h3>'+
      '<input id="accPwOld" class="ainp" type="password" maxlength="32" placeholder="Старый пароль" style="max-width:280px;">'+
      '<input id="accPwNew" class="ainp" type="password" maxlength="32" placeholder="Новый пароль (от 3 символов)" style="max-width:280px;margin-top:6px;">'+
      '<input id="accPwNew2" class="ainp" type="password" maxlength="32" placeholder="Повторите новый пароль" style="max-width:280px;margin-top:6px;">'+
      '<div style="margin-top:8px;"><button class="btn gold" id="accPwGo" type="button">Сохранить пароль</button> <span id="accPwMsg" style="font-size:13px;"></span></div>';
  }
  html+='<h3 style="color:#ffd76a;margin-top:18px;">🚪 Выйти</h3>'+
      '<div><button class="btn red" id="accLogout" type="button">Сменить игрока</button> <span style="font-size:12px;color:#8a93b8;">вернуться на экран входа</span></div>';
  html+='<h3 style="color:#ffd76a;margin-top:18px;">📦 Перенос прогресса</h3>'+
    '<p style="font-size:13px;color:#aeb4e8;margin:4px 0 8px;">Код-сейв можно скопировать и вставить на другом устройстве: откройте игру, войдите в любой аккаунт и вставьте код здесь.</p>'+
    '<button class="btn" id="accExp" type="button">📤 Получить код</button>'+
    '<textarea id="accCode" class="ainp" rows="3" style="margin-top:8px;font-size:12px;" placeholder="Код появится здесь, либо вставьте чужой код сюда"></textarea>'+
    '<div style="margin-top:8px;"><button class="btn" id="accImp" type="button">📥 Загрузить из кода</button> <span id="accCodeMsg" style="font-size:13px;"></span></div>';
  if(!u.guest){
    html+='<h3 style="color:#ff7a6b;margin-top:20px;">🗑 Удалить аккаунт</h3>'+
      '<input id="accDelPw" class="ainp" type="password" maxlength="32" placeholder="Подтвердите паролем" style="max-width:280px;">'+
      '<div style="margin-top:8px;"><button class="btn red" id="accDel1" type="button">Удалить аккаунт</button></div>'+
      '<div id="accDel2Wrap" style="display:none;margin-top:8px;">'+
        '<span style="color:#ff7a6b;font-weight:bold;">Точно удалить? Прогресс исчезнет безвозвратно.</span> '+
        '<button class="btn red" id="accDel2" type="button">Да, удалить навсегда</button></div>'+
      '<div id="accDelMsg" style="font-size:13px;color:#ff7a6b;margin-top:6px;"></div>';
  }
  body.innerHTML=html;
  var avgo=document.getElementById('accAvGo'); if(avgo) avgo.onclick=showAvatarPicker;
  var lg=document.getElementById('accLogout'); if(lg) lg.onclick=function(){ beep(660,.08,'square',.04); accLogout(); };
  var che=document.getElementById('accCheat'); if(che) che.onclick=function(){ S.cheat=!S.cheat; save(); renderAccountTab(body); buildMenu(); beep(S.cheat?880:220,.09,'square',.05); };
  function msg(id,txt){ var el=document.getElementById(id); if(el) el.textContent=txt; }
  if(!u.guest){
    document.getElementById('accPwGo').onclick=function(){
      var e=accChangePw(document.getElementById('accPwOld').value,document.getElementById('accPwNew').value,document.getElementById('accPwNew2').value);
      msg('accPwMsg', e||'✔ Пароль изменён');
      beep(e?220:880,.09,'square',.05);
      if(!e){ document.getElementById('accPwOld').value=''; document.getElementById('accPwNew').value=''; document.getElementById('accPwNew2').value=''; }
    };
  }
  document.getElementById('accExp').onclick=function(){
    var c=accExportCode();
    document.getElementById('accCode').value=c||'';
    msg('accCodeMsg', c?'✔ Код готов — скопируйте его':'Не удалось создать код');
    beep(760,.07,'square',.04);
  };
  document.getElementById('accImp').onclick=function(){
    var e=accImportCode(document.getElementById('accCode').value);
    msg('accCodeMsg', e||'✔ Прогресс загружен');
    beep(e?220:880,.09,'square',.05);
  };
  if(!u.guest){
    document.getElementById('accDel1').onclick=function(){ document.getElementById('accDel2Wrap').style.display='block'; beep(330,.09,'sawtooth',.05); };
    document.getElementById('accDel2').onclick=function(){
      var e=accDelete(document.getElementById('accDelPw').value);
      if(e) msg('accDelMsg',e);
    };
  }
}
/* ---------- АВТОРИЗАЦИЯ: ЭКРАН ---------- */
function buildAuth(){
  var ov=document.getElementById('authOv');
  if(ov) ov.remove();
  ov=document.createElement('div'); ov.id='authOv';
  ov.innerHTML=
   '<div id="authBox">'+
     '<div id="authTitle">🎄 RETRO TOWER DEFENSE</div>'+
     '<div id="authSub">Войдите, чтобы сохранить свой прогресс</div>'+
     '<div style="text-align:center;color:#8f96c9;font-size:11px;margin-top:8px;">© 2026 RETRO TOWER DEFENSE · Все права защищены</div>'+
     '<div id="authTabs">'+
       '<button class="abtn on" id="authTabIn" type="button">Вход</button>'+
       '<button class="abtn" id="authTabUp" type="button">Регистрация</button>'+
     '</div>'+
     '<input id="authNick" class="ainp" maxlength="16" placeholder="Ник" autocomplete="off">'+
     '<input id="authPw" class="ainp" type="password" maxlength="32" placeholder="Пароль">'+
     '<input id="authPw2" class="ainp" type="password" maxlength="32" placeholder="Повторите пароль" style="display:none;">'+
     '<div id="authErr"></div>'+
     '<button class="btn gold" id="authGo" type="button">▶ Войти</button>'+
     '<button class="btn" id="authGuest" type="button">🎮 Играть без регистрации</button>'+
   '</div>';
  document.body.appendChild(ov);
  var mode='in';
  function setMode(m){ mode=m;
    document.getElementById('authTabIn').classList.toggle('on',m==='in');
    document.getElementById('authTabUp').classList.toggle('on',m==='up');
    document.getElementById('authPw2').style.display=(m==='up')?'block':'none';
    document.getElementById('authGo').textContent=(m==='in')?'▶ Войти':'✅ Создать аккаунт';
    document.getElementById('authErr').textContent='';
  }
  document.getElementById('authTabIn').onclick=function(){ setMode('in'); };
  document.getElementById('authTabUp').onclick=function(){ setMode('up'); };
  document.getElementById('authGo').onclick=function(){
    var n=document.getElementById('authNick').value, p=document.getElementById('authPw').value, p2=document.getElementById('authPw2').value;
    var err;
    if(mode==='in') err=accLoginCheck(n,p);
    else err=(p!==p2)?'Пароли не совпадают':accRegister(n,p);
    var e=document.getElementById('authErr');
    e.textContent=err||'';
    if(!err) beep(880,.09,'square',.05); else beep(220,.12,'sawtooth',.05);
  };
  document.getElementById('authPw').addEventListener('keydown', function(ev){ if(ev.key==='Enter') document.getElementById('authGo').click(); });
  document.getElementById('authPw2').addEventListener('keydown', function(ev){ if(ev.key==='Enter') document.getElementById('authGo').click(); });
  document.getElementById('authGuest').onclick=function(){ accGuest(); beep(760,.06,'square',.04); };
}
function showAuth(){ var ov=document.getElementById('authOv'); if(ov) ov.style.display='flex'; }
function hideAuth(){ var ov=document.getElementById('authOv'); if(ov) ov.style.display='none'; }
/* ---------- СТАРТ ---------- */
load();
loadOpt();
initAuth();
setInterval(function(){ try{ save(); }catch(e){} },5000);
buildMenu();
buildMenuExtra();
buildXmas();
buildShop();
window.__td={ state:function(){return G?G.state:'menu';}, place:function(c,r){ return G?tryPlace(c,r):false; },
  wave:function(){ beginWave(); }, info:function(){ return G?{coins:G.coins,lives:G.lives,wave:G.wave,enemies:G.enemies.length}:null; } };

/* ================== ОНЛАЙН: P2P КО-ОП ================== */
var NET={role:null, peer:null, conn:null, ready:false, code:'', evQ:[], started:false, snapN:0};
function r1(v){ return Math.round(v*10)/10; }
function r2(v){ return Math.round(v*100)/100; }
NET.pw=function(){ if(!G) return 0; return NET.role==='guest' ? (G.coins2||0) : G.coins; };
NET.ev=function(ev){ if(NET.role==='host'&&NET.ready&&G) NET.evQ.push(ev); };
NET.send=function(o){ try{ if(NET.conn&&NET.conn.open) NET.conn.send(JSON.stringify(o)); }catch(e){} };
NET.act=function(k,d){ NET.send({t:'a', k:k, d:d}); };
/* --- перехват косметики: хост пишет события, гость проигрывает локально --- */
var _sparks=sparks, _smoke=smoke, _debris=debris, _coinsPop=coinsPop, _boomFx=boomFx,
    _flash=flash, _addFx=addFx, _beep=beep, _boom=boom, _showBanner=showBanner, _toMenu=toMenu,
    _beginWave=beginWave, _useAB=useAB, _startGame=startGame, _gameOver=gameOver, _winGame=winGame;
sparks=function(x,y,n,col,pow){ _sparks(x,y,n,col,pow); NET.ev(['s',Math.round(x),Math.round(y),n,col,r2(pow||160)]); };
smoke=function(x,y,n,col){ _smoke(x,y,n,col); NET.ev(['k',Math.round(x),Math.round(y),n,col||'']); };
debris=function(x,y,n,col){ _debris(x,y,n,col); NET.ev(['d',Math.round(x),Math.round(y),n,col||'#888']); };
coinsPop=function(x,y,n){ _coinsPop(x,y,n); NET.ev(['c',Math.round(x),Math.round(y),n]); };
boomFx=function(x,y,r,big,crater){ _boomFx(x,y,r,big,crater); NET.ev(['f',Math.round(x),Math.round(y),Math.round(r),big?1:0,crater?1:0]); };
flash=function(a){ _flash(a); NET.ev(['F',r2(a)]); };
addFx=function(x,y,txt,col){ _addFx(x,y,txt,col); NET.ev(['t',Math.round(x),Math.round(y),''+txt,col||'#fff']); };
beep=function(f,d,type,vol){ _beep(f,d,type,vol); NET.ev(['b',f,d,type,vol]); };
boom=function(vol){ _boom(vol); NET.ev(['B',vol]); };
showBanner=function(html){ _showBanner(html); NET.ev(['bn',''+html]); };
/* --- меню онлайна --- */
(function(){
  var btn=document.createElement('button');
  btn.className='btn'; btn.style.cssText='width:100%; padding:10px; margin-bottom:8px; font-size:16px;';
  btn.innerHTML='🌐 ОНЛАЙН: ИГРАТЬ ВДВОЁМ';
  var anchor=document.getElementById('btnPlay');
  if(anchor && anchor.parentElement) anchor.parentElement.insertBefore(btn, anchor);
  btn.onclick=function(){ if(NET.role){ return; } buildNetOv(); };
  var ov=document.createElement('div');
  ov.id='netOv'; ov.className='hidden';
  ov.style.cssText='position:fixed; inset:0; z-index:400; background:rgba(8,8,18,.92); display:flex; align-items:center; justify-content:center; padding:16px;';
  ov.innerHTML='<div style="background:#2b2f56; border:5px solid #000; box-shadow:0 10px 0 rgba(0,0,0,.6); max-width:420px; width:100%; padding:20px; text-align:center;">'+
    '<h2 style="font-size:22px; color:#f2b53a; margin-bottom:12px;">ОНЛАЙН-ИГРА</h2>'+
    '<div id="netStatus" style="font-size:13px; color:#aeb4e8; margin-bottom:12px;">Тот, кто первый — жмёт СОЗДАТЬ и диктует код второму</div>'+
    '<button class="btn green" id="netHost" style="width:100%; padding:12px; font-size:16px;">Я ХОСТ: СОЗДАТЬ ИГРУ</button>'+
    '<div style="display:flex; gap:8px; margin-top:10px;">'+
    '<input id="netCode" maxlength="4" placeholder="КОД" style="flex:1; background:#15172e; color:#fff; border:3px solid #000; padding:10px; font-size:18px; text-align:center; text-transform:uppercase; letter-spacing:4px; font-weight:bold;">'+
    '<button class="btn" id="netJoin" style="padding:10px 16px;">ПОДКЛЮЧИТЬСЯ</button></div>'+
    '<button class="btn red" id="netClose" style="margin-top:10px;">ЗАКРЫТЬ</button></div>';
  document.body.appendChild(ov);
  function buildNetOv(){ ov.classList.remove('hidden'); var st=document.getElementById('netStatus'); st.textContent='Хост создаёт игру, второй вводит код. Нужен интернет.'; }
  document.getElementById('netClose').onclick=function(){ ov.classList.add('hidden'); };
  document.getElementById('netHost').onclick=function(){ startHost(); };
  document.getElementById('netJoin').onclick=function(){ var v=(document.getElementById('netCode').value||'').trim().toUpperCase(); if(v.length<3){ status('Введи код из 4 символов'); return; } joinHost(v); };
  function status(s){ document.getElementById('netStatus').innerHTML=s; }
  NET.status=status;
  window.__netStatus=status;
  function makeCode(){ var A='ABCDEFGHJKLMNPQRSTUVWXYZ23456789', s=''; for(var i=0;i<4;i++) s+=A[Math.floor(Math.random()*A.length)]; return s; }
  function startHost(){
    if(NET.peer) return;
    NET.role='host'; NET.code=makeCode();
    status('Создаю игру…');
    NET.peer=new Peer('rtdx-'+NET.code);
    NET.peer.on('open', function(){ status('КОД ИГРЫ: <b style="color:#f2b53a; font-size:22px;">'+NET.code+'</b><br>Скажи код другу — он вводит его и жмёт ПОДКЛЮЧИТЬСЯ<br><span style="color:#7ee3ff;">Ждём игрока…</span>'); });
    NET.peer.on('connection', function(c){
      NET.conn=c;
      c.on('open', function(){
        NET.ready=true; ov.classList.add('hidden');
        c.send(JSON.stringify({t:'hi'}));
        _showBanner('<b style="color:#7ee3ff;">🌐 ИГРОК ПОДКЛЮЧИЛСЯ!</b><br>Режим «на двоих». Жми ▶ ИГРАТЬ');
        if(G){ NET.send({t:'start', map:S.selMap, mode:S.selMode}); }
      });
      c.on('data', function(m){ try{ var d=JSON.parse(m); if(d.t==='a') hostAct(d.k, d.d); }catch(e){} });
      c.on('close', function(){ NET.ready=false; NET.conn=null; status('Игрок отключился'); _showBanner('<b style="color:#e14b3b;">Напарник отключился</b>'); });
      c.on('error', function(e){ status('Ошибка: '+e); });
    });
    NET.peer.on('error', function(e){ status('Ошибка соединения: '+(e.type||'')+' '+(e.message?e.message:'')); if(e.type==='unavailable-id'){ NET.role=null; } });
  }
  function joinHost(code){
    if(NET.peer) return;
    NET.role='guest'; status('Подключаюсь…');
    NET.peer=new Peer();
    NET.peer.on('open', function(){
      NET.conn=NET.peer.connect('rtdx-'+code, {reliable:true});
      NET.conn.on('open', function(){ NET.ready=true; ov.classList.add('hidden'); NET.send({t:'hi'}); _showBanner('<b style="color:#7ee3ff;">🌐 Подключено!</b><br>Ждём, пока хост нажмёт ▶ ИГРАТЬ…'); });
      NET.conn.on('data', function(m){ guestOnData(m); });
      NET.conn.on('close', function(){ NET.ready=false; NET.conn=null; if(G){ _toMenu(); } _showBanner('<b style="color:#e14b3b;">Соединение потеряно</b>'); });
      NET.conn.on('error', function(){ status('Не удалось подключиться — проверь код'); });
    });
    NET.peer.on('error', function(e){ status('Ошибка: '+(e.type||'peer-error')+' — проверь код или интернет'); });
  }
  function hostAct(k,d){
    if(!G) return;
    if(k==='b'){ var os=G.selShop; G.selShop=d.id; tryPlace(d.c,d.r,1); G.selShop=os; buildShop(); }
    else if(k==='u'){ var tw=twFind(d); if(tw){ var def=T(tw.id), nxt=def.lv[tw.lv+1]; if(nxt && payFor(1,nxt.cost)) tw.lv++; } }
    else if(k==='x'){ var tw2=twFind(d); if(tw2){ var def2=T(tw2.id); var back=Math.floor((def2.cost+def2.lv.slice(0,tw2.lv).reduce(function(a,l){return a+(l.cost||0);},0))*.6); G.coins2+=back; G.towers.splice(G.towers.indexOf(tw2),1); buildShop(); hideTowerPanel(); } }
    else if(k==='pri'){ var tw3=twFind(d); if(tw3) tw3.pri=d.v; }
    else if(k==='w'){ _beginWave(); }
    else if(k==='st'){ if(G.ab.strike<=0) doStrike(d.x,d.y); }
    else if(k==='ab'){ if(d.k!=='strike' && G.ab[d.k]<=0){ G.ab[d.k]=AB[d.k].cd; S.stats.abs=(S.stats.abs||0)+1; if(d.k==='heal'){ G.lives=Math.min(G.mode.lives, G.lives+6); addFx(320,60,'+6 ❤','#7ee3ff'); beep(700,.2,'triangle',.05); } updAB(); } }
    else if(k==='cfg'){
      if(d.k==='speed'){ G.speed=G.speed===1?2:(G.speed===2?3:1); document.getElementById('btnSpeed').textContent='x'+G.speed; }
      else if(d.k==='pause'){ G.paused=!G.paused; }
      else if(d.k==='auto'){ G.auto=!G.auto; document.getElementById('chkAuto').checked=G.auto; }
    }
    else if(k==='ch'){ if(G.chest) collectChest(); }
    else if(k==='menu'){ _toMenu(); }
  }
  function twFind(d){ if(!G) return null; for(var i=0;i<G.towers.length;i++){ var tw=G.towers[i]; if(tw.c===d.c && tw.r===d.r && tw.id===d.id) return tw; } return null; }
  function guestOnData(m){
    try{ var d=JSON.parse(m); }catch(e){ return; }
    if(d.t==='start'){ S.selMap=d.map; S.selMode=d.mode; S.players=2; NET._sg(); }
    else if(d.t==='st'){ NET.apply(d); }
    else if(d.t==='a' && d.k==='menu'){ NET._toMenu(); }
  }
NET._rg=guestOnData;
  NET._rh=function(m){ try{ var d=JSON.parse(m); if(d.t==='a') hostAct(d.k,d.d); }catch(e){} };
})();
/* --- хост: старт рассылки --- */
var _startGame2=_startGame;
startGame=function(){
  if(NET.role==='guest' && NET.ready){ _showBanner('<b>Игра стартует на стороне хоста…</b>'); return; }
  if(NET.role==='host' && NET.ready){ S.players=2; }
  _startGame2();
  if(NET.role==='host' && NET.ready){ NET.started=true; NET.send({t:'start', map:S.selMap, mode:S.selMode}); }
};
NET._sg=function(){ try{ _startGame2(); }catch(e){ try{ console.error('гость: старт', e); }catch(e2){} } };
NET._toMenu=function(){ try{ _toMenu(); }catch(e){} };
toMenu=function(){ _toMenu(); if(NET.role==='host'&&NET.ready) NET.act('menu',{}); };
gameOver=function(){ _gameOver(); if(NET.role==='host'&&NET.ready) NET.send({t:'ov', win:false, k:G.kills, w:G.wave}); };
winGame=function(){ _winGame(); if(NET.role==='host'&&NET.ready) NET.send({t:'ov', win:true, k:G.kills, w:G.wave}); };
/* --- гость: гостевой тик (косметика без симуляции) --- */
NET.guestTick=function(dt){
  updateParts(dt);
  if(FLASH>0) FLASH=Math.max(0, FLASH-dt*2);
  for(var i=G.fx.length-1;i>=0;i--){ var f=G.fx[i]; f.t-=dt*G.speed; if(f.t<=0) G.fx.splice(i,1); }
};
/* --- снапшоты --- */
setInterval(function(){
  if(NET.role!=='host' || !NET.ready || !G) return;
  var d={t:'st', c:Math.round(G.coins), c2:Math.round(G.coins2||0), l:G.lives, w:G.wave, st:G.state, it:r2(G.interT),
    si:G.spawnIdx, ql:G.queue.length, k:G.kills, sp:G.speed, pa:G.paused?1:0, au:G.auto?1:0,
    cb:G.combo, cbT:r2(G.comboT), ab:[r1(G.ab.strike), r1(G.ab.heal)], ch:G.chest?[G.chest.c,G.chest.r]:0, ev:NET.evQ};
  NET.evQ=[];
  var en=[];
  for(var i=0;i<G.enemies.length;i++){ var e=G.enemies[i];
    en.push([e.type, Math.round(e.x), Math.round(e.y), Math.round(e.hp), Math.round(e.max), e.seg, r2(e.t),
      r2(e.ox), r2(e.oy), r2(e.flash), Math.round(e.shV), Math.round(e.shMax), r2(e.wob), e.phase?1:0,
      r2(e.dashOn), r2(e.stun), r2(e.slowT), r2(e.spdT), r2(e.hitT), r2(e.fearT), r2(e.blockT), r2(e.spd),
      r2(e.poisonD), r2(e.poisonT), r2(e.burnD), r2(e.burnT), e.bvar===undefined?-9:e.bvar, r2(e._hpS||1)]); }
  d.en=en;
  var tw=[];
  for(i=0;i<G.towers.length;i++){ var o=G.towers[i];
    tw.push([o.id, o.c, o.r, o.lv, o.own||0, r2(o.cd||0), r2(o.rec||0), r2(o.muz||0), r2(o.flash||0),
      r2(o.auraMul||1), o.auraCdMul===undefined?1:r2(o.auraCdMul), o.isClone?1:0,
      o.farmT===undefined?-9:r2(o.farmT), o.wallT===undefined?-9:r2(o.wallT), o.mineT===undefined?-9:r2(o.mineT),
      o.netT===undefined?-9:r2(o.netT), o.healT===undefined?-9:r2(o.healT), o.divCnt||0]); }
  d.tw=tw;
  var bu=[];
  for(i=0;i<G.bullets.length;i++){ var b=G.bullets[i];
    bu.push([Math.round(b.x), Math.round(b.y), r2(b.vx||0), r2(b.vy||0), b.kind||'', b.h===undefined?0:r2(b.h)]); }
  d.bu=bu;
  var wa=[]; for(i=0;i<G.walls.length;i++){ var w1=G.walls[i]; wa.push([w1.c,w1.r,w1.x,w1.y,Math.round(w1.hp),Math.round(w1.max),r2(w1.life),r2(w1.hitT)]); } d.wa=wa;
  var mi=[]; for(i=0;i<G.mines.length;i++){ var m1=G.mines[i]; mi.push([Math.round(m1.x),Math.round(m1.y),Math.round(m1.dmg),r2(m1.arm)]); } d.mi=mi;
  var ne=[]; for(i=0;i<G.nets.length;i++){ var n1=G.nets[i]; ne.push([Math.round(n1.x),Math.round(n1.y),r2(n1.life),r2(n1.shk||0),n1.wire?1:0,r2(n1.wireD||0)]); } d.ne=ne;
  var pu=[]; for(i=0;i<G.puddles.length;i++){ var p1=G.puddles[i]; pu.push([Math.round(p1.x),Math.round(p1.y),r2(p1.r),r2(p1.life),r2(p1.sl||1),p1.dot||0,r2(p1.tk||0)]); } d.pu=pu;
  var ve=[]; for(i=0;i<G.vehicles.length;i++){ var v1=G.vehicles[i]; ve.push([v1.tier,v1.seg,r2(v1.t),Math.round(v1.x),Math.round(v1.y),r2(v1.aimA||0),Math.round(v1.hp),Math.round(v1.max),r2(v1.life)]); } d.ve=ve;
  var fx=[]; for(i=0;i<G.fx.length;i++){ var f=G.fx[i];
    fx.push([f.type==='boom'?0:(f.type==='ring'?1:2), Math.round(f.x), Math.round(f.y), r2(f.t), f.r===undefined?0:Math.round(f.r), f.txt||'', f.col||'', f.sz||0]); }
  d.fx=fx;
  NET.send(d);
},100);
/* --- гость: применяем снапшот --- */
NET.apply=function(d){
  if(!G) return;
  G.coins=d.c; G.coins2=d.c2; G.lives=d.l; G.wave=d.w; G.state=d.st; G.interT=d.it; G.spawnIdx=d.si;
  G.kills=d.k; G.speed=d.sp; G.paused=!!d.pa; G.auto=!!d.au; G.combo=d.cb; G.comboT=d.cbT;
  G.ab.strike=d.ab[0]; G.ab.heal=d.ab[1];
  G.chest=d.ch?{c:d.ch[0], r:d.ch[1]}:null;
  G.queue=d.ql?new Array(d.ql):[];
  var old=G.enemies; G.enemies=[];
  for(var i=0;i<d.en.length;i++){ var s=d.en[i], e=old[i];
    if(!e || e.type!==s[0]){ e=NET.newE(s[0]); }
    e.type=s[0]; e.x=s[1]; e.y=s[2]; e.hp=s[3]; e.max=s[4]; e.seg=s[5]; e.t=s[6];
    e.ox=s[7]; e.oy=s[8]; e.flash=s[9]; e.shV=s[10]; e.shMax=s[11]; e.wob=s[12]; e.phase=!!s[13];
    e.dashOn=s[14]; e.stun=s[15]; e.slowT=s[16]; e.spdT=s[17]; e.hitT=s[18]; e.fearT=s[19]; e.blockT=s[20];
    e.spd=s[21]; e.poisonD=s[22]; e.poisonT=s[23]; e.burnD=s[24]; e.burnT=s[25];
    if(s[26]>=0) e.bvar=s[26]; e._hpS=s[27];
    G.enemies.push(e); }
  old=G.towers; G.towers=[];
  for(i=0;i<d.tw.length;i++){ var q=d.tw[i], o=old[i];
    if(!o || o.id!==q[0] || o.c!==q[1] || o.r!==q[2]) o=NET.newT(q);
    o.id=q[0]; o.c=q[1]; o.r=q[2]; o.lv=q[3]; o.own=q[4]; o.cd=q[5]; o.rec=q[6]; o.muz=q[7]; o.flash=q[8];
    o.auraMul=q[9]; o.auraCdMul=q[10]; o.isClone=!!q[11];
    if(q[12]>=0) o.farmT=q[12]; if(q[13]>=0) o.wallT=q[13]; if(q[14]>=0) o.mineT=q[14];
    if(q[15]>=0) o.netT=q[15]; if(q[16]>=0) o.healT=q[16]; o.divCnt=q[17];
    G.towers.push(o); }
  if(G.selTower && G.towers.indexOf(G.selTower)<0){ hideTowerPanel(); }
  G.bullets=[]; for(i=0;i<d.bu.length;i++){ var b=d.bu[i]; G.bullets.push({x:b[0],y:b[1],vx:b[2],vy:b[3],kind:b[4],h:b[5]}); }
  G.walls=[]; for(i=0;i<d.wa.length;i++){ var w=d.wa[i]; G.walls.push({c:w[0],r:w[1],x:w[2],y:w[3],hp:w[4],max:w[5],life:w[6],hitT:w[7]}); }
  G.mines=[]; for(i=0;i<d.mi.length;i++){ var m=d.mi[i]; G.mines.push({x:m[0],y:m[1],dmg:m[2],arm:m[3]}); }
  G.nets=[]; for(i=0;i<d.ne.length;i++){ var n=d.ne[i]; G.nets.push({x:n[0],y:n[1],life:n[2],shk:n[3],wire:!!n[4],wireD:n[5]}); }
  G.puddles=[]; for(i=0;i<d.pu.length;i++){ var p=d.pu[i]; G.puddles.push({x:p[0],y:p[1],r:p[2],life:p[3],sl:p[4],dot:p[5],tk:p[6]}); }
  G.vehicles=[]; for(i=0;i<d.ve.length;i++){ var v=d.ve[i]; G.vehicles.push({tier:v[0],seg:v[1],t:v[2],x:v[3],y:v[4],aimA:v[5],hp:v[6],max:v[7],life:v[8]}); }
  G.fx=[]; for(i=0;i<d.fx.length;i++){ var f=d.fx[i]; G.fx.push({type:f[0]===0?'boom':(f[0]===1?'ring':'txt'), x:f[1], y:f[2], t:f[3], r:f[4], txt:f[5], col:f[6], sz:f[7]}); }
  if(d.ev) for(i=0;i<d.ev.length;i++){ NET.playEv(d.ev[i]); }
};
NET.newE=function(type){
  var e=ENEMY[type];
  return {type:type, hp:1, max:1, r:e.r, seg:0, t:0, x:0, y:0, spd:e.spd, stun:0, wob:0, slowF:1, slowT:0,
    poisonD:0, poisonT:0, burnD:0, burnT:0, ox:0, oy:0, flash:0, dashT:3, dashOn:0, shV:0, shMax:0, shT:0,
    rgT:0, phT:4, tpT:6.5, buffT:2, spdT:0, _hpS:1, hcd:2.5, stT:4};
};
NET.newT=function(q){
  return {id:q[0], c:q[1], r:q[2], lv:q[3], own:q[4], cd:0, rec:0, muz:0, flash:0, auraMul:1, auraCdMul:1,
    isClone:false, farmT:0, wallT:0, mineT:0, netT:0, healT:0, divCnt:0};
};
NET.playEv=function(ev){
  if(!G) return;
  var c=ev[0];
  if(c==='s') _sparks(ev[1],ev[2],ev[3],ev[4],ev[5]);
  else if(c==='k') _smoke(ev[1],ev[2],ev[3],ev[4]);
  else if(c==='d') _debris(ev[1],ev[2],ev[3],ev[4]);
  else if(c==='c') _coinsPop(ev[1],ev[2],ev[3]);
  else if(c==='f') _boomFx(ev[1],ev[2],ev[3],!!ev[4],!!ev[5]);
  else if(c==='F') _flash(ev[1]);
  else if(c==='t') _addFx(ev[1],ev[2],ev[3],ev[4]);
  else if(c==='b') _beep(ev[1],ev[2],ev[3],ev[4]);
  else if(c==='B') _boom(ev[1]);
  else if(c==='bn') _showBanner(ev[1]);
};
/* --- гость: покупка башни --- */
NET.gBuild=function(c,r){
  var def=T(G.selShop); if(!def) return;
  c=Math.floor(c); r=Math.floor(r);
  if(!canBuild(c,r)){ beep(150,.15,'sawtooth',.05); return; }
  if((G.coins2||0)<def.cost){ beep(150,.15,'sawtooth',.05); addFx(c*TILE+16, r*TILE+6, 'НЕТ МОНЕТ 💰','#ff6b6b'); return; }
  G.coins2-=def.cost;
  NET.act('b',{c:c, r:r, id:def.id});
  sparks(c*TILE+16, r*TILE+24, 8, '#cfcfcf', 80);
};
/* --- панель башни: кнопки для гостя --- */
var _stp=showTowerPanel;
showTowerPanel=function(tw){
  _stp(tw);
  if(NET.role!=='guest') return;
  var def=T(tw.id), nxt=def.lv[tw.lv+1];
  var bu=document.getElementById('btnUp'), bs=document.getElementById('btnSell'), bp=document.getElementById('btnPri');
  if(bu){ bu.disabled=!nxt || NET.pw()<nxt.cost;
    bu.onclick=function(){ if(nxt && NET.pw()>=nxt.cost){ NET.act('u',{c:tw.c, r:tw.r, id:tw.id}); } }; }
  if(bs){ bs.onclick=function(){ NET.act('x',{c:tw.c, r:tw.r, id:tw.id}); hideTowerPanel(); }; }
  if(bp){ bp.onclick=function(){ var v=tw.pri==='first'?'strong':(tw.pri==='strong'?'near':'first'); tw.pri=v; NET.act('pri',{c:tw.c, r:tw.r, id:tw.id, v:v}); showTowerPanel(tw); }; }
};
/* --- волна, способности, конфиги гостя --- */
beginWave=function(){ if(NET.role==='guest'){ if(G && (G.state==='idle'||G.state==='inter')) NET.act('w',{}); return; } return _beginWave(); };
useAB=function(k){
  if(NET.role==='guest'){
    if(!G || G.state==='over' || G.state==='won') return;
    if(k==='strike'){ if(G.ab.strike>0) return; if(G.aiming){ G.aiming=false; document.getElementById('banner').classList.add('hidden'); } else G.aiming=true; updAB(); return; }
    if(G.ab[k]>0) return; G.ab[k]=AB[k].cd; updAB(); NET.act('ab',{k:k}); return;
  }
  return _useAB(k);
};
(function(){
  function tap(id,k){ var b=document.getElementById(id); if(!b) return;
    b.addEventListener('click', function(){ if(NET.role==='guest'&&G) NET.act('cfg',{k:k}); }, false); }
  tap('btnPause','pause'); tap('btnSpeed','speed');
  var tgl=document.getElementById('chkAuto'); if(tgl) tgl.addEventListener('change', function(){ if(NET.role==='guest'&&G) NET.act('cfg',{k:'auto'}); }, false);
  var bq=document.getElementById('btnQuit'); if(bq) bq.addEventListener('click', function(){ if(NET.role==='guest'&&G) NET.act('menu',{}); }, false);
  window.addEventListener('keydown', function(e){
    if(NET.role!=='guest' || !G) return;
    if(e.key==='p' || e.key==='P'){ if(G.state==='wave') NET.act('cfg',{k:'pause'}); }
    else if(e.key==='v' || e.key==='V'){ NET.act('cfg',{k:'speed'}); }
  }, false);
})();
/* панель башни гостя: клавиши U/Delete обрабатываются исходником — они дергают те же кнопки */
</script>
<script>
/* ===== РУЧНОЕ ПОДКЛЮЧЕНИЕ БЕЗ СЕРВЕРА (WebRTC P2P + TURN) ===== */
(function(){
  if(!window.NET || !NET._rg || !NET._rh) return;
  var ICE={iceServers:[
    {urls:['stun:stun.l.google.com:19302','stun:stun1.l.google.com:19302','stun:stun.cloudflare.com:3478']},
    {urls:['turn:openrelay.metered.ca:80','turn:openrelay.metered.ca:80?transport=tcp'], username:'openrelayproject', credential:'openrelayproject'},
    {urls:['turn:openrelay.metered.ca:443','turn:openrelay.metered.ca:443?transport=tcp'], username:'openrelayproject', credential:'openrelayproject'},
    {urls:['turn:freestun.net:3478','turn:freestun.net:3478?transport=tcp'], username:'free', credential:'free'}
  ], iceCandidatePoolSize:4};
  function wsum(s){ var h=5381; s=String(s); for(var i=0;i<s.length;i++){ h=((h*33)+s.charCodeAt(i))>>>0; } return h%2147483647; }
  function packM(type, sdp){
    try{ return '<<<RTD>>>'+btoa(unescape(encodeURIComponent(JSON.stringify({ty:type, sd:sdp, cs:wsum(sdp)}))))+'<<<END>>>'; }
    catch(e){ return null; }
  }
  function unpackM(t){
    t=String(t||'').replace(/[\u200B-\u200D\uFEFF]/g,'');
    var m=t.match(/<<<RTD>>>([\s\S]*?)<<<END>>>/); if(m) t=m[1];
    t=t.replace(/[\r\n\t ]+/g,'');
    if(!t) return {err:'Вставь код в поле'};
    if(t.indexOf('RTD1')===0) return {err:'Это код аккаунта, а не код подключения'};
    if(t.length<=8) return {err:'Это короткий код серверного режима — жми ПОДКЛЮЧИТЬСЯ в основном окне'};
    try{ var o=JSON.parse(decodeURIComponent(escape(atob(t)))); }
    catch(e){ return {err:'Код повреждён — копируй кнопкой КОПИРОВАТЬ, а не пальцем'}; }
    if(!o||!o.sd||!o.ty) return {err:'Код повреждён — попроси заново'};
    if(o.cs!==wsum(o.sd)) return {err:'Код пришёл не целиком — попроси отправить одним сообщением и копируй кнопкой'};
    return o;
  }
  var M={pc:null, isGuest:false, offerCode:null};
  var MO=document.createElement('div');
  MO.id='mOv'; MO.className='hidden';
  MO.style.cssText='position:fixed; inset:0; z-index:410; background:rgba(8,8,18,.94); display:flex; align-items:center; justify-content:center; padding:16px;';
  MO.innerHTML='<div style="background:#2b2f56;border:5px solid #000;box-shadow:0 10px 0 rgba(0,0,0,.6);max-width:460px;width:100%;padding:18px;text-align:center;">'
    +'<h2 style="font-size:20px;color:#f2b53a;margin-bottom:8px;">⚙ БЕЗ СЕРВЕРА</h2>'
    +'<div style="font-size:12px;color:#aeb4e8;margin-bottom:8px;">Соединение напрямую: коды передаются через любой чат</div>'
    +'<div id="mStatus" style="font-size:13px;color:#aeb4e8;margin-bottom:10px;min-height:36px;">Выбери роль: хост создаёт игру, гость присоединяется</div>'
    +'<div style="display:flex;gap:8px;margin-bottom:10px;">'
    +'<button class="btn green" id="mHost" style="flex:1;padding:10px;font-size:14px;">Я ХОСТ</button>'
    +'<button class="btn" id="mGuest" style="flex:1;padding:10px;font-size:14px;">Я ГОСТЬ</button></div>'
    +'<textarea id="mCode" style="width:100%;height:110px;background:#15172e;color:#fff;border:3px solid #000;padding:8px;font-size:11px;resize:vertical;word-break:break-all;" placeholder="Код появится здесь / вставь полученный код сюда"></textarea>'
    +'<div id="mLen" style="font-size:11px;color:#aeb4e8;margin:4px 0 8px;"></div>'
    +'<div style="display:flex;gap:8px;flex-wrap:wrap;">'
    +'<button class="btn" id="mCopy" style="flex:1;padding:10px;font-size:13px;">📋 КОПИРОВАТЬ</button>'
    +'<button class="btn green" id="mAnswer" style="flex:1;padding:10px;font-size:13px;">✍️ СОЗДАТЬ ОТВЕТ</button>'
    +'<button class="btn green" id="mAccept" style="flex:1;padding:10px;font-size:13px;">✅ ГОТОВО: ПОДКЛЮЧИТЬ</button>'
    +'<button class="btn red" id="mClose" style="padding:10px;font-size:13px;">ЗАКРЫТЬ</button></div>'
    +'</div>';
  document.body.appendChild(MO);
  function st(s,col){ var el=document.getElementById('mStatus'); if(el) el.innerHTML='<span style="color:'+(col||'#aeb4e8')+';">'+s+'</span>'; }
  function ta(){ return document.getElementById('mCode'); }
  function showB(html){ var f=window._showBanner||window.showBanner; try{ f(html); }catch(e){} }
  function doCopy(){
    var t=ta(); if(!t.value){ st('Пока нечего копировать','#f2b53a'); return; }
    t.focus(); t.select();
    var ok=function(){ st('Скопировано! Отправь код напарнику одним сообщением','#7ee3ff'); };
    if(navigator.clipboard && navigator.clipboard.writeText){ navigator.clipboard.writeText(t.value).then(ok, function(){ try{ document.execCommand('copy'); ok(); }catch(e){ st('Выдели код и скопируй вручную','#f2b53a'); } }); }
    else { try{ document.execCommand('copy'); ok(); }catch(e){ st('Выдели код и скопируй вручную','#f2b53a'); } }
  }
  function waitGather(pc, cb){
    var done=false; function fin(){ if(done) return; done=true; cb(); }
    if(pc.iceGatheringState==='complete') return fin();
    try{ pc.addEventListener('icegatheringstatechange', function(){ if(pc.iceGatheringState==='complete') fin(); }); }catch(e){}
    setTimeout(fin, 8000);
  }
  function wire(ch, isGuest){
    ch.onopen=function(){
      NET.role=isGuest?'guest':'host';
      NET.conn={ get open(){ return ch.readyState==='open'; }, send:function(m){ try{ ch.send(m); }catch(e){} } };
      NET.ready=true;
      MO.classList.add('hidden');
      var ov=document.getElementById('netOv'); if(ov) ov.classList.add('hidden');
      showB('<b style="color:#7ee3ff;">🌐 СОЕДИНЕНИЕ УСТАНОВЛЕНО!</b>'+(isGuest?'<br>Ждём, пока хост нажмёт ▶ ИГРАТЬ…':'<br>Жми ▶ ИГРАТЬ'));
      if(!isGuest){ try{ NET.send({t:'hi'}); if(window.G) NET.send({t:'start', map:S.selMap, mode:S.selMode}); }catch(e){} }
    };
    ch.onmessage=function(e){ if(isGuest){ try{ NET._rg(e.data); }catch(err){} } else { try{ NET._rh(e.data); }catch(err){} } };
    ch.onclose=function(){ if(NET.role){ NET.ready=false; NET.conn=null; showB('<b style="color:#e14b3b;">Напарник отключился</b>'); st('Соединение закрыто — начни обмен кодами заново','#f2b53a'); } };
  }
  function pcState(pc){
    pc.onconnectionstatechange=function(){
      var s=pc.connectionState;
      if(s==='connecting') st('Ищем маршрут…','#f2b53a');
      else if(s==='connected') st('Маршрут найден — открываю канал…','#7ee3ff');
      else if(s==='failed') st('❌ Маршрут не найден. Попробуй: один раздаёт Wi-Fi с телефона другому','#e14b3b');
      else if(s==='disconnected') st('Связь прервалась…','#f2b53a');
    };
  }
  function resetM(){ if(M.pc){ try{ M.pc.close(); }catch(e){} } M.pc=null; M.isGuest=false; M.offerCode=null; }
  function hostCreate(){
    if(M.pc){ var cs1=''; try{ cs1=M.pc.connectionState||''; }catch(e){}
      if(cs1==='failed'||cs1==='closed'){ resetM(); }
      else { st('Идёт подключение. Если хочешь начать заново — ЗАКРЫТЬ','#f2b53a'); return; } }
    M.isGuest=false;
    var pc; try{ pc=new RTCPeerConnection(ICE); }catch(e){ return st('Браузер не поддерживает P2P','#e14b3b'); }
    M.pc=pc; pcState(pc);
    var ch=pc.createDataChannel('rtd'); wire(ch, false);
    st('Собираю маршрут для кода…','#f2b53a');
    pc.createOffer()
      .then(function(offer){ return pc.setLocalDescription(offer); })
      .then(function(){ waitGather(pc, function(){
        var c=packM('offer', pc.localDescription.sdp);
        if(!c){ st('Не удалось собрать код','#e14b3b'); return; }
        M.offerCode=c; ta().value=c;
        document.getElementById('mLen').textContent='длина кода: '+c.length+' символов';
        st('КОД-ПРИГЛАЩЕНИЕ готов! Копируй кнопкой и отправь другу','#7ee3ff');
      }); })
      .catch(function(e){ st('Ошибка: '+e.message,'#e14b3b'); });
  }
  function hostAccept(){
    if(!M.offerCode) return st('Сначала нажми «Я ХОСТ» — создай код-приглашение','#e14b3b');
    var u=unpackM(ta().value); if(u.err) return st(u.err,'#e14b3b');
    if(u.ty!=='answer') return st('Это не ОТВЕТ — жди код от друга после «СОЗДАТЬ ОТВЕТ»','#e14b3b');
    st('Принимаю ответ, ищем маршрут…','#f2b53a');
    M.pc.setRemoteDescription({type:'answer', sdp:u.sd})
      .catch(function(e){ st('Не удалось подключить: '+e.message+' — код мог повредиться в чате','#e14b3b'); });
  }
  function guestMake(){
    if(M.pc){ var cs2=''; try{ cs2=M.pc.connectionState||''; }catch(e){}
      if(cs2==='failed'||cs2==='closed'){ resetM(); }
      else { st('Идёт подключение. Если хочешь заново — ЗАКРЫТЬ','#f2b53a'); return; } }
    var u=unpackM(ta().value); if(u.err) return st(u.err,'#e14b3b');
    if(u.ty!=='offer') return st('Это не КОД-ПРИГЛАЩЕНИЕ — попроси у друга свежий код хоста','#e14b3b');
    M.isGuest=true;
    var pc; try{ pc=new RTCPeerConnection(ICE); }catch(e){ return st('Браузер не поддерживает P2P','#e14b3b'); }
    M.pc=pc; pcState(pc);
    pc.ondatachannel=function(ev){ if(ev.channel) wire(ev.channel, true); };
    st('Приглашение принято. Создаю ОТВЕТ…','#f2b53a');
    pc.setRemoteDescription({type:'offer', sdp:u.sd})
      .then(function(){ return pc.createAnswer(); })
      .then(function(a){ return pc.setLocalDescription(a); })
      .then(function(){ waitGather(pc, function(){
        var c=packM('answer', pc.localDescription.sdp);
        if(!c){ st('Не удалось собрать ОТВЕТ','#e14b3b'); return; }
        ta().value=c;
        document.getElementById('mLen').textContent='длина ОТВЕТА: '+c.length+' символов';
        st('ОТВЕТ готов! Копируй кнопкой и отправь хосту. Дальше ничего не жми — подключение произойдёт само','#7ee3ff');
      }); })
      .catch(function(e){ st('Ошибка: '+e.message,'#e14b3b'); });
  }
  document.getElementById('mHost').onclick=function(){ resetM(); MO.classList.remove('hidden'); st('Ты хост — код создаётся…','#f2b53a'); hostCreate(); };
  document.getElementById('mGuest').onclick=function(){ resetM(); MO.classList.remove('hidden'); ta().value=''; document.getElementById('mLen').textContent=''; st('Вставь КОД-ПРИГЛАЩЕНИЕ друга в поле — ответ соберётся сам, либо нажми «СОЗДАТЬ ОТВЕТ»','#f2b53a'); };
  document.getElementById('mCopy').onclick=doCopy;
  document.getElementById('mAnswer').onclick=guestMake;
  document.getElementById('mAccept').onclick=hostAccept;
  ta().addEventListener('input', function(){
    if(M.pc) return;
    var u=unpackM(ta().value);
    if(!u.err && u.ty==='offer'){ guestMake(); }
  });
  document.getElementById('mClose').onclick=function(){ if(M.pc && M.pc.connectionState!=='connected') resetM(); MO.classList.add('hidden'); };
  /* кнопки входа в ручной режим — в окно ОНЛАЙН */
  var nc=document.getElementById('netClose');
  if(nc && nc.parentElement){
    var wrap=document.createElement('div');
    wrap.style.cssText='margin-top:10px;border-top:2px solid #000;padding-top:10px;';
    var lbl=document.createElement('div'); lbl.textContent='НЕ ПОДКЛЮЧАЕТСЯ ЧЕРЕЗ СЕРВЕР? — РУЧНОЙ РЕЖИМ:'; lbl.style.cssText='font-size:12px;color:#aeb4e8;margin-bottom:6px;';
    var bh=document.createElement('button'); bh.className='btn'; bh.style.cssText='width:100%;padding:10px;font-size:14px;'; bh.textContent='⚙ БЕЗ СЕРВЕРА: Я ХОСТ';
    var bg=document.createElement('button'); bg.className='btn'; bg.style.cssText='width:100%;padding:10px;font-size:14px;margin-top:6px;'; bg.textContent='⚙ БЕЗ СЕРВЕРА: Я ГОСТЬ';
    bh.onclick=function(){ resetM(); MO.classList.remove('hidden'); ta().value=''; document.getElementById('mLen').textContent=''; st('Ты хост — код создаётся…','#f2b53a'); hostCreate(); };
    bg.onclick=function(){ resetM(); MO.classList.remove('hidden'); ta().value=''; document.getElementById('mLen').textContent=''; st('Вставь КОД-ПРИГЛАЩЕНИЕ друга в поле — ответ соберётся сам, либо нажми «СОЗДАТЬ ОТВЕТ»','#f2b53a'); };
    wrap.appendChild(lbl); wrap.appendChild(bh); wrap.appendChild(bg);
    nc.parentElement.insertBefore(wrap, nc);
  }
})();
</script>
</body>
</html>
