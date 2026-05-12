# Index.html
transcription<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Chrysalis — Clinical Documentation Intelligence</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
:root {
  --void: #07090d;
  --deep: #0b0f16;
  --surface: #10161f;
  --raised: #162030;
  --border: #1e2e42;
  --border-lit: #2a4060;
  --teal: #00c9a7;
  --teal-mid: #00a688;
  --teal-dim: #005c4e;
  --teal-mist: rgba(0,201,167,0.06);
  --teal-glow: rgba(0,201,167,0.15);
  --amber: #f0a832;
  --amber-dim: rgba(240,168,50,0.12);
  --rose: #ff6b72;
  --rose-dim: rgba(255,107,114,0.10);
  --gold: #c9933a;
  --text: #b0c8e0;
  --text-dim: #526a82;
  --text-bright: #ddeeff;
  --white: #f4faff;
}

*{box-sizing:border-box;margin:0;padding:0;}
html{scroll-behavior:smooth;}
body{
  background:var(--void);color:var(--text);
  font-family:'DM Sans',sans-serif;font-weight:300;
  min-height:100vh;overflow-x:hidden;
}
body::before{
  content:'';position:fixed;inset:0;
  background:
    radial-gradient(ellipse 80% 60% at 10% -10%,rgba(0,201,167,0.07) 0%,transparent 55%),
    radial-gradient(ellipse 50% 40% at 90% 100%,rgba(0,100,80,0.05) 0%,transparent 50%);
  pointer-events:none;z-index:0;
}

/* ══ SCREENS ══ */
.screen{display:none;position:relative;z-index:1;min-height:100vh;}
.screen.active{display:flex;flex-direction:column;}

/* ══════════════════════════════════════
   LANDING / MARKETING PAGE
══════════════════════════════════════ */
#screen-landing{
  background:var(--void);
  align-items:center;justify-content:center;
  flex-direction:column;
  padding:0;
  overflow:hidden;
}

.land-nav{
  position:fixed;top:0;left:0;right:0;z-index:100;
  display:flex;align-items:center;justify-content:space-between;
  padding:0 48px;height:64px;
  background:rgba(7,9,13,0.85);backdrop-filter:blur(20px);
  border-bottom:1px solid var(--border);
}
.land-logo{display:flex;align-items:center;gap:10px;}
.land-logo-word{font-family:'Cormorant Garamond',serif;font-size:24px;font-weight:300;font-style:italic;color:var(--white);letter-spacing:1px;}
.land-logo-dot{width:7px;height:7px;border-radius:50%;background:var(--teal);box-shadow:0 0 12px var(--teal);animation:breathe 3s ease-in-out infinite;}
@keyframes breathe{0%,100%{opacity:1;box-shadow:0 0 12px var(--teal);}50%{opacity:0.4;box-shadow:0 0 4px var(--teal);}}
.land-nav-links{display:flex;align-items:center;gap:6px;}
.land-link{background:none;border:none;color:var(--text-dim);font-family:'DM Sans',sans-serif;font-size:13px;padding:6px 14px;border-radius:6px;cursor:pointer;transition:all 0.2s;}
.land-link:hover{color:var(--text-bright);background:var(--raised);}
.land-cta-sm{background:var(--teal);color:var(--void);font-family:'DM Sans',sans-serif;font-size:13px;font-weight:600;padding:8px 20px;border:none;border-radius:6px;cursor:pointer;transition:all 0.2s;margin-left:8px;}
.land-cta-sm:hover{background:#00e8c0;transform:translateY(-1px);}

.land-hero{
  display:flex;flex-direction:column;align-items:center;justify-content:center;
  text-align:center;padding:120px 40px 80px;max-width:900px;margin:0 auto;
  animation:heroIn 0.8s ease;
}
@keyframes heroIn{from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}

.hero-eyebrow{
  display:inline-flex;align-items:center;gap:8px;
  font-family:'DM Mono',monospace;font-size:10px;letter-spacing:2.5px;
  text-transform:uppercase;color:var(--teal);
  background:var(--teal-mist);border:1px solid var(--teal-dim);
  padding:6px 14px;border-radius:20px;margin-bottom:24px;
}
.hero-title{
  font-family:'Cormorant Garamond',serif;font-size:clamp(42px,7vw,80px);
  font-weight:300;color:var(--white);line-height:1.05;letter-spacing:-1px;
  margin-bottom:20px;
}
.hero-title em{font-style:italic;color:var(--teal);}
.hero-sub{font-size:17px;color:var(--text-dim);max-width:560px;line-height:1.75;margin-bottom:36px;font-weight:300;}
.hero-actions{display:flex;gap:14px;align-items:center;flex-wrap:wrap;justify-content:center;margin-bottom:60px;}
.hero-btn-primary{
  background:var(--teal);color:var(--void);
  font-family:'DM Sans',sans-serif;font-size:15px;font-weight:600;
  padding:14px 32px;border:none;border-radius:8px;cursor:pointer;
  box-shadow:0 0 40px rgba(0,201,167,0.3);transition:all 0.3s;
}
.hero-btn-primary:hover{background:#00e8c0;transform:translateY(-2px);box-shadow:0 0 60px rgba(0,201,167,0.5);}
.hero-btn-secondary{
  background:none;color:var(--text);border:1px solid var(--border-lit);
  font-family:'DM Sans',sans-serif;font-size:15px;font-weight:400;
  padding:14px 32px;border-radius:8px;cursor:pointer;transition:all 0.3s;
}
.hero-btn-secondary:hover{border-color:var(--teal);color:var(--teal);}

.hero-proof{display:flex;gap:40px;align-items:center;opacity:0.5;font-family:'DM Mono',monospace;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--text-dim);}
.hero-proof-sep{width:1px;height:20px;background:var(--border);}

.land-features{
  display:grid;grid-template-columns:repeat(3,1fr);gap:20px;
  max-width:1100px;margin:0 auto;padding:0 40px 80px;
}
.feat-card{
  background:var(--surface);border:1px solid var(--border);border-radius:14px;
  padding:28px;transition:all 0.3s;
}
.feat-card:hover{border-color:var(--border-lit);transform:translateY(-4px);box-shadow:0 20px 40px rgba(0,0,0,0.3);}
.feat-icon{font-size:28px;margin-bottom:16px;display:block;filter:drop-shadow(0 0 8px rgba(0,201,167,0.3));}
.feat-title{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:400;color:var(--white);margin-bottom:8px;}
.feat-desc{font-size:13px;color:var(--text-dim);line-height:1.75;}

.land-pricing{max-width:1000px;margin:0 auto;padding:0 40px 100px;text-align:center;}
.section-title{font-family:'Cormorant Garamond',serif;font-size:42px;font-weight:300;color:var(--white);margin-bottom:10px;}
.section-sub{font-size:14px;color:var(--text-dim);margin-bottom:48px;}
.pricing-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;}
.price-card{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:32px;text-align:left;transition:all 0.3s;position:relative;}
.price-card.featured{border-color:var(--teal);background:linear-gradient(135deg,var(--surface),var(--raised));}
.price-card.featured::before{content:'Most Popular';position:absolute;top:-12px;left:50%;transform:translateX(-50%);background:var(--teal);color:var(--void);font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;text-transform:uppercase;padding:4px 14px;border-radius:10px;font-weight:500;}
.price-card:hover{transform:translateY(-4px);box-shadow:0 20px 40px rgba(0,0,0,0.3);}
.price-tier{font-family:'DM Mono',monospace;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--teal);margin-bottom:12px;}
.price-amount{font-family:'Cormorant Garamond',serif;font-size:48px;font-weight:300;color:var(--white);line-height:1;margin-bottom:4px;}
.price-period{font-size:12px;color:var(--text-dim);margin-bottom:20px;}
.price-features{list-style:none;margin-bottom:28px;}
.price-features li{font-size:13px;color:var(--text-dim);padding:7px 0;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:8px;}
.price-features li::before{content:'✓';color:var(--teal);font-weight:600;flex-shrink:0;}
.price-features li:last-child{border-bottom:none;}
.price-btn{width:100%;padding:11px;background:var(--raised);border:1px solid var(--border-lit);border-radius:7px;color:var(--text-bright);font-family:'DM Sans',sans-serif;font-size:13px;font-weight:500;cursor:pointer;transition:all 0.2s;}
.price-btn:hover{background:var(--border-lit);}
.price-btn.primary{background:var(--teal);color:var(--void);border-color:var(--teal);font-weight:600;}
.price-btn.primary:hover{background:#00e8c0;}

/* ══════════════════════════════════════
   ONBOARDING / PAYMENT FLOW
══════════════════════════════════════ */
#screen-onboard{background:var(--void);align-items:center;justify-content:center;}
.onboard-wrap{width:100%;max-width:560px;padding:40px 20px;}
.onboard-logo{display:flex;align-items:center;gap:10px;margin-bottom:40px;justify-content:center;}
.step-indicator{display:flex;align-items:center;gap:0;margin-bottom:36px;justify-content:center;}
.step-dot{width:32px;height:32px;border-radius:50%;border:2px solid var(--border);display:flex;align-items:center;justify-content:center;font-family:'DM Mono',monospace;font-size:11px;color:var(--text-dim);transition:all 0.3s;flex-shrink:0;}
.step-dot.done{background:var(--teal);border-color:var(--teal);color:var(--void);font-weight:600;}
.step-dot.active{border-color:var(--teal);color:var(--teal);}
.step-line{flex:1;height:1px;background:var(--border);max-width:60px;transition:background 0.3s;}
.step-line.done{background:var(--teal);}

.onboard-card{background:var(--surface);border:1px solid var(--border);border-radius:16px;padding:36px;animation:fadeUp 0.4s ease;}
@keyframes fadeUp{from{opacity:0;transform:translateY(12px);}to{opacity:1;transform:translateY(0);}}
.onboard-title{font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:300;color:var(--white);margin-bottom:6px;}
.onboard-sub{font-size:13px;color:var(--text-dim);margin-bottom:28px;line-height:1.65;}

.f-group{margin-bottom:18px;}
.f-lbl{display:block;font-family:'DM Mono',monospace;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--text-dim);margin-bottom:7px;}
.f-inp{width:100%;background:var(--raised);border:1px solid var(--border);border-radius:8px;padding:11px 14px;color:var(--text-bright);font-family:'DM Sans',sans-serif;font-size:14px;outline:none;transition:border-color 0.2s;}
.f-inp:focus{border-color:var(--teal-dim);}
.f-inp::placeholder{color:var(--text-dim);}
select.f-inp{cursor:pointer;}
.f-row{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.f-hint{font-size:11px;color:var(--text-dim);margin-top:6px;line-height:1.5;}

.plan-select{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:20px;}
.plan-opt{padding:14px 12px;background:var(--raised);border:2px solid var(--border);border-radius:10px;cursor:pointer;transition:all 0.2s;text-align:center;}
.plan-opt:hover{border-color:var(--border-lit);}
.plan-opt.selected{border-color:var(--teal);background:var(--teal-mist);}
.plan-opt-name{font-size:13px;font-weight:600;color:var(--text-bright);margin-bottom:4px;}
.plan-opt-price{font-family:'DM Mono',monospace;font-size:12px;color:var(--teal);}

.payment-row{display:grid;grid-template-columns:1fr 1fr 1fr;gap:10px;}
.card-icons{display:flex;gap:8px;margin-bottom:14px;align-items:center;}
.card-icon{background:var(--raised);border:1px solid var(--border);border-radius:4px;padding:4px 8px;font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);}

.onboard-btn{width:100%;padding:13px;background:var(--teal);color:var(--void);font-family:'DM Sans',sans-serif;font-size:14px;font-weight:600;border:none;border-radius:8px;cursor:pointer;transition:all 0.2s;margin-top:8px;}
.onboard-btn:hover{background:#00e8c0;transform:translateY(-1px);}
.onboard-btn:disabled{opacity:0.4;cursor:not-allowed;transform:none;}
.onboard-btn-ghost{width:100%;padding:11px;background:none;color:var(--text-dim);font-family:'DM Sans',sans-serif;font-size:13px;border:1px solid var(--border);border-radius:8px;cursor:pointer;transition:all 0.2s;margin-top:8px;}
.onboard-btn-ghost:hover{color:var(--text-bright);border-color:var(--border-lit);}

.secure-badge{display:flex;align-items:center;gap:8px;justify-content:center;margin-top:16px;font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);letter-spacing:0.5px;}

/* ══════════════════════════════════════
   APP — MAIN DASHBOARD
══════════════════════════════════════ */
#screen-app{background:var(--void);flex-direction:row;}

.app-sidebar{
  width:64px;background:var(--deep);border-right:1px solid var(--border);
  display:flex;flex-direction:column;align-items:center;padding:16px 0;
  position:sticky;top:0;height:100vh;flex-shrink:0;z-index:50;
  transition:width 0.3s;
}
.app-sidebar.expanded{width:220px;align-items:flex-start;}
.sidebar-logo{width:36px;height:36px;background:var(--teal);border-radius:8px;display:flex;align-items:center;justify-content:center;margin-bottom:24px;flex-shrink:0;cursor:pointer;}
.sidebar-logo svg{width:20px;height:20px;}
.sidebar-logo-text{font-family:'Cormorant Garamond',serif;font-size:18px;font-style:italic;color:var(--white);margin-left:10px;white-space:nowrap;display:none;}
.app-sidebar.expanded .sidebar-logo-text{display:block;}
.app-sidebar.expanded .sidebar-logo{margin-left:14px;}

.nav-item{
  width:36px;height:36px;border-radius:8px;display:flex;align-items:center;justify-content:center;
  cursor:pointer;transition:all 0.2s;margin-bottom:4px;position:relative;flex-shrink:0;
  background:none;border:none;color:var(--text-dim);
}
.app-sidebar.expanded .nav-item{width:calc(100% - 20px);margin-left:10px;justify-content:flex-start;padding:0 10px;gap:10px;}
.nav-item:hover{background:var(--raised);color:var(--text-bright);}
.nav-item.active{background:var(--teal-mist);color:var(--teal);}
.nav-item svg{width:18px;height:18px;flex-shrink:0;}
.nav-item-label{font-size:12px;font-weight:500;white-space:nowrap;display:none;}
.app-sidebar.expanded .nav-item-label{display:block;}
.nav-tooltip{position:absolute;left:52px;background:var(--raised);border:1px solid var(--border);color:var(--text-bright);font-size:11px;padding:4px 10px;border-radius:5px;white-space:nowrap;opacity:0;pointer-events:none;transition:opacity 0.2s;}
.nav-item:hover .nav-tooltip{opacity:1;}
.app-sidebar.expanded .nav-tooltip{display:none;}

.sidebar-bottom{margin-top:auto;display:flex;flex-direction:column;align-items:center;width:100%;}
.app-sidebar.expanded .sidebar-bottom{align-items:flex-start;}

/* APP PANELS */
.app-body{flex:1;display:flex;overflow:hidden;}
.panel{display:none;flex:1;flex-direction:column;overflow:hidden;}
.panel.active{display:flex;}

/* ── HEADER ── */
.app-header{
  padding:0 28px;height:58px;border-bottom:1px solid var(--border);
  display:flex;align-items:center;justify-content:space-between;
  background:rgba(7,9,13,0.7);backdrop-filter:blur(16px);flex-shrink:0;
}
.app-header-title{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:300;color:var(--white);}
.app-header-actions{display:flex;gap:8px;align-items:center;}
.hdr-btn{background:none;border:1px solid var(--border);color:var(--text-dim);font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;padding:6px 14px;border-radius:6px;cursor:pointer;transition:all 0.2s;}
.hdr-btn:hover{color:var(--text-bright);border-color:var(--border-lit);}
.hdr-btn-primary{background:var(--teal);color:var(--void);border-color:var(--teal);font-weight:600;}
.hdr-btn-primary:hover{background:#00e8c0;}

/* ── STATUS ── */
.app-status{
  padding:6px 28px;border-bottom:1px solid var(--border);
  background:rgba(0,201,167,0.03);
  display:flex;align-items:center;gap:16px;
  font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);flex-shrink:0;
}
.pulse{width:6px;height:6px;border-radius:50%;background:var(--teal);box-shadow:0 0 8px var(--teal);animation:breathe 2.5s ease-in-out infinite;flex-shrink:0;}
.st-sep{color:var(--border-lit);}
.st-teal{color:var(--teal);}
.st-amber{color:var(--amber);}

/* ── DASHBOARD PANEL ── */
.dash-grid{
  display:grid;grid-template-columns:280px 1fr 300px;
  flex:1;overflow:hidden;
}

/* SIDEBAR PATIENTS */
.pt-sidebar{border-right:1px solid var(--border);background:var(--deep);display:flex;flex-direction:column;overflow:hidden;}
.pt-sb-top{padding:16px 14px 12px;border-bottom:1px solid var(--border);}
.pt-sb-lbl{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2.5px;text-transform:uppercase;color:var(--teal-dim);margin-bottom:10px;}
.add-pt-btn{width:100%;padding:9px 12px;background:var(--teal-mist);border:1px dashed var(--teal-dim);border-radius:7px;color:var(--teal);font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;cursor:pointer;transition:all 0.2s;display:flex;align-items:center;gap:7px;}
.add-pt-btn:hover{background:rgba(0,201,167,0.12);border-color:var(--teal);}
.pt-search{width:100%;margin-top:10px;padding:8px 12px;background:var(--raised);border:1px solid var(--border);border-radius:6px;color:var(--text);font-family:'DM Sans',sans-serif;font-size:12px;outline:none;transition:border-color 0.2s;}
.pt-search:focus{border-color:var(--teal-dim);}
.pt-search::placeholder{color:var(--text-dim);}
.pt-list{flex:1;overflow-y:auto;padding:8px 8px;}
.pt-card{padding:11px 12px;border-radius:8px;cursor:pointer;transition:all 0.2s;border:1px solid transparent;margin-bottom:4px;position:relative;}
.pt-card:hover{background:var(--raised);border-color:var(--border);}
.pt-card.active{background:var(--teal-mist);border-color:var(--teal-dim);}
.pt-card-name{font-size:13px;font-weight:500;color:var(--text-bright);margin-bottom:2px;}
.pt-card.active .pt-card-name{color:var(--teal);}
.pt-card-meta{font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);margin-bottom:5px;}
.pt-card-ins{font-size:10px;color:var(--text-dim);display:flex;align-items:center;gap:4px;margin-bottom:4px;}
.pt-del{position:absolute;top:8px;right:8px;background:none;border:none;color:transparent;font-size:12px;cursor:pointer;padding:3px 5px;border-radius:4px;transition:all 0.2s;}
.pt-card:hover .pt-del{color:var(--text-dim);}
.pt-del:hover{color:var(--rose)!important;background:var(--rose-dim);}
.badge{display:inline-flex;align-items:center;font-family:'DM Mono',monospace;font-size:9px;padding:2px 7px;border-radius:3px;gap:3px;}
.b-ready{background:rgba(0,201,167,0.09);color:var(--teal);}
.b-pending{background:var(--amber-dim);color:var(--amber);}
.b-done{background:rgba(255,255,255,0.04);color:var(--text-dim);}
.b-ins{background:rgba(201,147,58,0.12);color:var(--gold);}
.pt-empty{text-align:center;padding:40px 16px;color:var(--text-dim);font-size:12px;line-height:1.9;}
.pt-empty-icon{font-size:28px;margin-bottom:10px;display:block;opacity:0.3;}

/* WORKSPACE */
.workspace{background:var(--void);overflow-y:auto;display:flex;flex-direction:column;}

.welcome-state{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:40px;text-align:center;}
.welcome-icon{font-size:48px;margin-bottom:18px;filter:drop-shadow(0 0 20px rgba(0,201,167,0.3));}
.welcome-h{font-family:'Cormorant Garamond',serif;font-size:34px;font-weight:300;color:var(--white);margin-bottom:10px;}
.welcome-p{font-size:13px;color:var(--text-dim);max-width:380px;line-height:1.75;margin-bottom:28px;}
.w-steps-row{display:flex;gap:14px;margin-bottom:28px;}
.w-step{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:16px 14px;width:140px;text-align:left;}
.w-step-n{font-family:'Cormorant Garamond',serif;font-size:24px;color:var(--teal);margin-bottom:6px;opacity:0.5;}
.w-step-t{font-size:11px;color:var(--text-dim);line-height:1.65;}

.ws-inner{flex:1;padding:24px 26px;display:none;flex-direction:column;}
.ws-inner.on{display:flex;animation:fadeUp 0.3s ease;}

.ws-hdr{display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:20px;padding-bottom:16px;border-bottom:1px solid var(--border);}
.ws-name{font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:300;color:var(--white);margin-bottom:4px;}
.ws-meta{font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);}
.ws-ins-badge{display:inline-flex;align-items:center;gap:5px;font-family:'DM Mono',monospace;font-size:10px;color:var(--gold);background:rgba(201,147,58,0.1);border:1px solid rgba(201,147,58,0.2);padding:3px 9px;border-radius:4px;margin-top:5px;}
.action-row{display:flex;gap:7px;flex-wrap:wrap;justify-content:flex-end;}

/* BUTTONS */
.btn{font-family:'DM Sans',sans-serif;font-size:12px;font-weight:500;padding:7px 14px;border-radius:6px;border:none;cursor:pointer;transition:all 0.2s;white-space:nowrap;}
.btn-g{background:var(--raised);color:var(--text-dim);border:1px solid var(--border);}
.btn-g:hover{color:var(--text-bright);border-color:var(--border-lit);}
.btn-t{background:var(--teal);color:var(--void);font-weight:600;box-shadow:0 0 16px rgba(0,201,167,0.15);}
.btn-t:hover{background:#00e8c0;box-shadow:0 0 28px rgba(0,201,167,0.3);transform:translateY(-1px);}
.btn-t:disabled{opacity:0.4;cursor:not-allowed;transform:none;box-shadow:none;}
.btn-r{background:var(--rose-dim);color:var(--rose);border:1px solid rgba(255,107,114,0.15);}

/* LOAD BAR */
.load-track{height:2px;background:var(--border);border-radius:2px;overflow:hidden;margin-bottom:16px;opacity:0;transition:opacity 0.3s;flex-shrink:0;}
.load-track.on{opacity:1;}
.load-fill{height:100%;background:linear-gradient(90deg,var(--teal-dim),var(--teal),#00f0c8);width:0;border-radius:2px;transition:width 0.5s ease;}

/* INSURANCE INFO CARD */
.ins-card{background:var(--surface);border:1px solid var(--border);border-left:3px solid var(--gold);border-radius:0 8px 8px 0;padding:14px 16px;margin-bottom:14px;display:none;}
.ins-card.on{display:block;animation:fadeUp 0.3s ease;}
.ins-card-title{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--gold);margin-bottom:10px;}
.ins-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;}
.ins-field{font-size:11px;color:var(--text-dim);line-height:1.6;}
.ins-field strong{display:block;color:var(--text-bright);font-size:12px;font-weight:500;margin-bottom:2px;}
.ins-rates{margin-top:10px;padding-top:10px;border-top:1px solid var(--border);font-size:11px;color:var(--text-dim);}

/* TABS */
.tab-row{display:flex;border-bottom:1px solid var(--border);margin-bottom:18px;flex-shrink:0;}
.tab{font-size:11px;font-weight:500;color:var(--text-dim);padding:8px 16px;cursor:pointer;border-bottom:2px solid transparent;margin-bottom:-1px;transition:all 0.2s;letter-spacing:0.3px;}
.tab:hover{color:var(--text);}
.tab.active{color:var(--teal);border-bottom-color:var(--teal);}

/* TRANSCRIPT */
.sec-lbl{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2.5px;text-transform:uppercase;color:var(--teal-dim);margin-bottom:7px;flex-shrink:0;}
.tx-box{width:100%;background:var(--raised);border:1px solid var(--border);border-radius:8px;padding:13px;color:var(--text);font-family:'DM Mono',monospace;font-size:11px;line-height:1.9;resize:vertical;min-height:140px;outline:none;transition:border-color 0.2s;margin-bottom:12px;}
.tx-box:focus{border-color:var(--teal-dim);}
.tx-box::placeholder{color:var(--text-dim);}

/* SOAP GRID */
.soap-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:12px;}
.soap-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;overflow:hidden;transition:border-color 0.2s;}
.soap-card:hover{border-color:var(--border-lit);}
.soap-h{display:flex;align-items:center;justify-content:space-between;padding:9px 14px;border-bottom:1px solid var(--border);background:var(--raised);}
.soap-l{font-family:'Cormorant Garamond',serif;font-size:20px;font-weight:300;color:var(--teal);margin-right:8px;line-height:1;}
.soap-t{font-size:10px;font-weight:600;letter-spacing:1.8px;text-transform:uppercase;color:var(--text-dim);}
.edit-b{font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);background:none;border:none;cursor:pointer;transition:color 0.2s;padding:2px 5px;}
.edit-b:hover{color:var(--teal);}
.soap-body{padding:12px 14px;font-size:12px;line-height:1.85;color:var(--text);min-height:90px;font-weight:300;outline:none;white-space:pre-wrap;}
.soap-body[contenteditable="true"]{background:rgba(0,201,167,0.03);box-shadow:inset 0 0 0 1px var(--teal-dim);}

/* RAW OUTPUT */
.raw-out{background:var(--surface);border:1px solid var(--border);border-radius:9px;padding:16px;font-family:'DM Mono',monospace;font-size:11px;line-height:1.85;color:var(--text);white-space:pre-wrap;display:none;margin-bottom:12px;max-height:400px;overflow-y:auto;}
.raw-out.on{display:block;animation:fadeUp 0.4s ease;}

/* BILLING PANEL */
.billing-col{border-left:1px solid var(--border);background:var(--deep);overflow-y:auto;padding:18px 14px;flex-shrink:0;}
.bp-title{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2.5px;text-transform:uppercase;color:var(--teal);margin-bottom:14px;padding-bottom:10px;border-bottom:1px solid var(--border);}
.bill-item{background:var(--surface);border:1px solid var(--border);border-radius:7px;padding:10px 12px;margin-bottom:7px;transition:all 0.2s;cursor:default;}
.bill-item:hover{border-color:var(--border-lit);}
.b-cpt{font-family:'DM Mono',monospace;font-size:13px;color:var(--teal);margin-bottom:3px;font-weight:500;}
.b-desc{font-size:10.5px;color:var(--text-dim);line-height:1.5;margin-bottom:4px;}
.b-val{font-family:'DM Mono',monospace;font-size:11px;color:var(--amber);}
.denial-item{border-left:2px solid var(--rose);background:var(--rose-dim);border-radius:0 6px 6px 0;padding:8px 10px;margin-bottom:6px;font-size:10.5px;color:var(--text-dim);line-height:1.6;}
.denial-h{font-weight:600;color:var(--rose);font-size:10.5px;margin-bottom:2px;}
.value-box{margin-top:18px;padding-top:14px;border-top:1px solid var(--border);text-align:center;}
.value-lbl{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;color:var(--text-dim);text-transform:uppercase;margin-bottom:7px;}
.value-num{font-family:'Cormorant Garamond',serif;font-size:36px;font-weight:300;color:var(--teal);line-height:1;text-shadow:0 0 24px rgba(0,201,167,0.25);}
.value-sub{font-family:'DM Mono',monospace;font-size:9px;color:var(--text-dim);margin-top:4px;}
.bp-empty{text-align:center;padding:28px 10px;color:var(--text-dim);font-size:11px;line-height:1.8;}
.bp-empty-icon{font-size:22px;margin-bottom:8px;display:block;opacity:0.3;}

/* POST ACTIONS */
.post-actions{display:flex;gap:7px;justify-content:flex-end;padding-top:4px;margin-bottom:16px;}

/* ── ANALYTICS PANEL ── */
.analytics-wrap{padding:28px;overflow-y:auto;}
.analytics-title{font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:300;color:var(--white);margin-bottom:6px;}
.analytics-sub{font-size:13px;color:var(--text-dim);margin-bottom:26px;}
.analytics-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:24px;}
.metric-card{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:18px;transition:all 0.2s;}
.metric-card:hover{border-color:var(--border-lit);transform:translateY(-2px);}
.metric-val{font-family:'Cormorant Garamond',serif;font-size:32px;font-weight:300;color:var(--teal);margin-bottom:4px;}
.metric-val.amber{color:var(--amber);}
.metric-lbl{font-family:'DM Mono',monospace;font-size:9px;letter-spacing:1.5px;text-transform:uppercase;color:var(--text-dim);}
.chart-placeholder{background:var(--surface);border:1px solid var(--border);border-radius:10px;padding:24px;margin-bottom:14px;text-align:center;color:var(--text-dim);font-size:13px;}

/* ── SETTINGS PANEL ── */
.settings-wrap{padding:28px;max-width:680px;overflow-y:auto;}
.settings-title{font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:300;color:var(--white);margin-bottom:24px;}
.set-card{background:var(--surface);border:1px solid var(--border);border-radius:12px;overflow:hidden;margin-bottom:14px;}
.set-card-h{padding:12px 18px;background:var(--raised);border-bottom:1px solid var(--border);font-size:10px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;color:var(--text-dim);}
.set-card-b{padding:18px;}
.int-row{display:flex;align-items:center;justify-content:space-between;padding:11px 0;border-bottom:1px solid var(--border);}
.int-row:last-child{border-bottom:none;}
.int-name{font-size:13px;font-weight:500;color:var(--text-bright);margin-bottom:2px;}
.int-detail{font-family:'DM Mono',monospace;font-size:10px;color:var(--text-dim);}

/* ── MODAL ── */
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,0.75);backdrop-filter:blur(8px);z-index:500;display:none;align-items:center;justify-content:center;}
.modal-bg.on{display:flex;}
.modal{background:var(--surface);border:1px solid var(--border-lit);border-radius:14px;padding:28px 30px;width:520px;max-width:95vw;animation:fadeUp 0.3s ease;max-height:90vh;overflow-y:auto;}
.modal-title{font-family:'Cormorant Garamond',serif;font-size:26px;font-weight:300;color:var(--white);margin-bottom:5px;}
.modal-sub{font-size:12px;color:var(--text-dim);margin-bottom:22px;line-height:1.65;}
.modal-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
.modal-actions{display:flex;gap:10px;justify-content:flex-end;margin-top:20px;}
.m-lbl{display:block;font-family:'DM Mono',monospace;font-size:10px;letter-spacing:1.5px;text-transform:uppercase;color:var(--text-dim);margin-bottom:7px;}
.m-inp{width:100%;background:var(--raised);border:1px solid var(--border);border-radius:7px;padding:9px 12px;color:var(--text-bright);font-family:'DM Sans',sans-serif;font-size:13px;margin-bottom:14px;outline:none;transition:border-color 0.2s;}
.m-inp:focus{border-color:var(--teal-dim);}
.m-inp::placeholder{color:var(--text-dim);}
select.m-inp{cursor:pointer;}
textarea.m-inp{resize:vertical;min-height:65px;font-family:'DM Mono',monospace;font-size:11px;line-height:1.7;}

/* ── TOAST ── */
.toast{position:fixed;bottom:24px;right:24px;background:var(--raised);border:1px solid var(--border-lit);border-left:3px solid var(--teal);color:var(--text-bright);padding:12px 18px;border-radius:8px;font-size:12px;font-weight:500;z-index:9999;opacity:0;transform:translateY(8px);transition:all 0.3s;max-width:340px;}
.toast.on{opacity:1;transform:translateY(0);}
.toast.err{border-left-color:var(--rose);}

/* SPINNER */
.spinner{display:inline-block;width:11px;height:11px;border:2px solid rgba(0,201,167,0.3);border-top-color:var(--teal);border-radius:50%;animation:spin 0.7s linear infinite;margin-right:6px;vertical-align:middle;}
@keyframes spin{to{transform:rotate(360deg);}}

::-webkit-scrollbar{width:4px;}::-webkit-scrollbar-track{background:transparent;}::-webkit-scrollbar-thumb{background:var(--border-lit);border-radius:2px;}
</style>
</head>
<body>

<!-- ══════════════════════════════════════
     SCREEN 1: LANDING PAGE
══════════════════════════════════════ -->
<div id="screen-landing" class="screen active">

  <nav class="land-nav">
    <div class="land-logo">
      <div class="land-logo-dot"></div>
      <span class="land-logo-word">Chrysalis</span>
    </div>
    <div class="land-nav-links">
      <button class="land-link" onclick="scrollTo(0,600)">Features</button>
      <button class="land-link" onclick="scrollTo(0,1200)">Pricing</button>
      <button class="land-link" onclick="goToApp()">Sign In</button>
      <button class="land-cta-sm" onclick="goToOnboard()">Start Free Trial</button>
    </div>
  </nav>

  <div class="land-hero">
    <div class="hero-eyebrow">
      <span>🌿</span> HIPAA-Compliant · AI-Powered · Built for Clinicians
    </div>
    <h1 class="hero-title">
      Turn every visit into a<br>
      <em>perfect clinical note</em>
    </h1>
    <p class="hero-sub">Chrysalis listens to your patient conversations via Otter.ai, generates complete SOAP notes with ICD-10 codes, captures every billable CPT code, and flags denial risks — automatically, in seconds.</p>
    <div class="hero-actions">
      <button class="hero-btn-primary" onclick="goToOnboard()">Start Free 14-Day Trial</button>
      <button class="hero-btn-secondary" onclick="goToApp()">View Demo →</button>
    </div>
    <div class="hero-proof">
      <span>No credit card required</span>
      <div class="hero-proof-sep"></div>
      <span>Cancel anytime</span>
      <div class="hero-proof-sep"></div>
      <span>HIPAA compliant</span>
    </div>
  </div>

  <div class="land-features">
    <div class="feat-card">
      <span class="feat-icon">🎙</span>
      <div class="feat-title">Live Transcription</div>
      <p class="feat-desc">Connects directly to Otter.ai. Record your visit normally — Chrysalis pulls the transcript the moment you're done.</p>
    </div>
    <div class="feat-card">
      <span class="feat-icon">📋</span>
      <div class="feat-title">Instant SOAP Notes</div>
      <p class="feat-desc">Complete Subjective, Objective, Assessment, and Plan — formatted to your specialty, ready to post to your EHR in one click.</p>
    </div>
    <div class="feat-card">
      <span class="feat-icon">💰</span>
      <div class="feat-title">Billing Intelligence</div>
      <p class="feat-desc">Every CPT code captured. Every denial risk flagged. Estimated reimbursement calculated based on the patient's actual insurance.</p>
    </div>
    <div class="feat-card">
      <span class="feat-icon">🏥</span>
      <div class="feat-title">EHR Integration</div>
      <p class="feat-desc">Posts directly to Tebra, Epic, Athenahealth, and more. Notes go where they belong without any copy-pasting.</p>
    </div>
    <div class="feat-card">
      <span class="feat-icon">🔐</span>
      <div class="feat-title">HIPAA Compliant</div>
      <p class="feat-desc">End-to-end encryption. BAA available. All data stored in your private Cloudflare database — never shared or used for training.</p>
    </div>
    <div class="feat-card">
      <span class="feat-icon">📊</span>
      <div class="feat-title">Practice Analytics</div>
      <p class="feat-desc">Track documentation time saved, revenue captured, denial rates, and billing performance across your entire practice.</p>
    </div>
  </div>

  <div class="land-pricing">
    <div class="section-title">Simple, transparent pricing</div>
    <div class="section-sub">Per provider per month. Cancel anytime. All plans include a 14-day free trial.</div>
    <div class="pricing-grid">
      <div class="price-card">
        <div class="price-tier">Solo</div>
        <div class="price-amount">$99</div>
        <div class="price-period">per provider / month</div>
        <ul class="price-features">
          <li>1 provider</li>
          <li>Unlimited notes</li>
          <li>SOAP generation</li>
          <li>CPT code capture</li>
          <li>1 EHR integration</li>
          <li>Email support</li>
        </ul>
        <button class="price-btn" onclick="goToOnboard('solo')">Start Free Trial</button>
      </div>
      <div class="price-card featured">
        <div class="price-tier">Practice</div>
        <div class="price-amount">$79</div>
        <div class="price-period">per provider / month · 2–10 providers</div>
        <ul class="price-features">
          <li>Up to 10 providers</li>
          <li>Unlimited notes</li>
          <li>Insurance rate lookup</li>
          <li>Denial risk analysis</li>
          <li>All EHR integrations</li>
          <li>Batch processing</li>
          <li>Priority support</li>
        </ul>
        <button class="price-btn primary" onclick="goToOnboard('practice')">Start Free Trial</button>
      </div>
      <div class="price-card">
        <div class="price-tier">Enterprise</div>
        <div class="price-amount">$59</div>
        <div class="price-period">per provider / month · 10+ providers</div>
        <ul class="price-features">
          <li>Unlimited providers</li>
          <li>Custom AI prompts</li>
          <li>White-label option</li>
          <li>BAA included</li>
          <li>Custom integrations</li>
          <li>Dedicated support</li>
          <li>SLA guarantee</li>
        </ul>
        <button class="price-btn" onclick="goToOnboard('enterprise')">Contact Sales</button>
      </div>
    </div>
  </div>

</div>

<!-- ══════════════════════════════════════
     SCREEN 2: ONBOARDING
══════════════════════════════════════ -->
<div id="screen-onboard" class="screen">
  <div class="onboard-wrap">
    <div class="onboard-logo">
      <div class="land-logo-dot"></div>
      <span style="font-family:'Cormorant Garamond',serif;font-size:22px;font-weight:300;font-style:italic;color:var(--white);letter-spacing:1px;">Chrysalis</span>
    </div>

    <div class="step-indicator" id="step-indicator">
      <div class="step-dot active" id="sdot-1">1</div>
      <div class="step-line" id="sline-1"></div>
      <div class="step-dot" id="sdot-2">2</div>
      <div class="step-line" id="sline-2"></div>
      <div class="step-dot" id="sdot-3">3</div>
      <div class="step-line" id="sline-3"></div>
      <div class="step-dot" id="sdot-4">4</div>
    </div>

    <!-- STEP 1: ACCOUNT -->
    <div class="onboard-card" id="ob-step-1">
      <div class="onboard-title">Create your account</div>
      <div class="onboard-sub">Get started with a 14-day free trial. No credit card required for the first step.</div>
      <div class="f-group">
        <label class="f-lbl">Full Name</label>
        <input class="f-inp" id="ob-name" placeholder="Dr. Jane Smith"/>
      </div>
      <div class="f-group">
        <label class="f-lbl">Work Email</label>
        <input class="f-inp" type="email" id="ob-email" placeholder="doctor@yourpractice.com"/>
      </div>
      <div class="f-row">
        <div class="f-group">
          <label class="f-lbl">Password</label>
          <input class="f-inp" type="password" id="ob-pass" placeholder="Min. 8 characters"/>
        </div>
        <div class="f-group">
          <label class="f-lbl">Confirm Password</label>
          <input class="f-inp" type="password" placeholder="Repeat password"/>
        </div>
      </div>
      <button class="onboard-btn" onclick="obNext(1)">Continue →</button>
      <button class="onboard-btn-ghost" onclick="goToApp()">Already have an account? Sign in</button>
    </div>

    <!-- STEP 2: PRACTICE -->
    <div class="onboard-card" id="ob-step-2" style="display:none">
      <div class="onboard-title">Tell us about your practice</div>
      <div class="onboard-sub">This helps Chrysalis generate specialty-specific documentation and billing codes.</div>
      <div class="f-group">
        <label class="f-lbl">Practice Name</label>
        <input class="f-inp" id="ob-practice" placeholder="Your Practice Name"/>
      </div>
      <div class="f-row">
        <div class="f-group">
          <label class="f-lbl">Specialty</label>
          <select class="f-inp" id="ob-specialty">
            <option>Primary Care / Family Medicine</option>
            <option>Internal Medicine</option>
            <option>Cardiology</option>
            <option>Pulmonology</option>
            <option>Psychiatry / Behavioral Health</option>
            <option>Orthopedics</option>
            <option>Neurology</option>
            <option>Oncology</option>
            <option>Pediatrics</option>
            <option>OB/GYN</option>
          </select>
        </div>
        <div class="f-group">
          <label class="f-lbl">Number of Providers</label>
          <select class="f-inp">
            <option>Just me (1)</option>
            <option>2–5 providers</option>
            <option>6–10 providers</option>
            <option>11–25 providers</option>
            <option>25+ providers</option>
          </select>
        </div>
      </div>
      <div class="f-group">
        <label class="f-lbl">EHR System</label>
        <select class="f-inp" id="ob-ehr">
          <option>Tebra (formerly Kareo)</option>
          <option>Epic</option>
          <option>Athenahealth</option>
          <option>DrChrono</option>
          <option>Jane App</option>
          <option>Practice Fusion</option>
          <option>Other / None</option>
        </select>
      </div>
      <div class="f-group">
        <label class="f-lbl">NPI Number (optional)</label>
        <input class="f-inp" placeholder="10-digit NPI"/>
        <div class="f-hint">Used to pull your contracted insurance rates for accurate billing estimates.</div>
      </div>
      <button class="onboard-btn" onclick="obNext(2)">Continue →</button>
      <button class="onboard-btn-ghost" onclick="obBack(2)">← Back</button>
    </div>

    <!-- STEP 3: PLAN -->
    <div class="onboard-card" id="ob-step-3" style="display:none">
      <div class="onboard-title">Choose your plan</div>
      <div class="onboard-sub">Start free for 14 days. Your card won't be charged until your trial ends.</div>
      <div class="plan-select" id="plan-select">
        <div class="plan-opt" onclick="selectPlan(this,'solo')">
          <div class="plan-opt-name">Solo</div>
          <div class="plan-opt-price">$99/mo</div>
        </div>
        <div class="plan-opt selected" onclick="selectPlan(this,'practice')">
          <div class="plan-opt-name">Practice</div>
          <div class="plan-opt-price">$79/mo</div>
        </div>
        <div class="plan-opt" onclick="selectPlan(this,'enterprise')">
          <div class="plan-opt-name">Enterprise</div>
          <div class="plan-opt-price">$59/mo</div>
        </div>
      </div>

      <div style="background:var(--raised);border:1px solid var(--border);border-radius:8px;padding:14px;margin-bottom:20px;font-size:12px;color:var(--text-dim);line-height:1.7">
        <strong style="color:var(--text-bright)">14-day free trial included.</strong> You will not be charged today. After your trial, your selected plan starts automatically. Cancel anytime from your account settings.
      </div>

      <div class="f-group">
        <label class="f-lbl">Payment Information</label>
        <div class="card-icons">
          <div class="card-icon">VISA</div>
          <div class="card-icon">MC</div>
          <div class="card-icon">AMEX</div>
          <div class="card-icon">HSA</div>
        </div>
        <input class="f-inp" placeholder="Card number" style="margin-bottom:10px"/>
        <div class="payment-row">
          <input class="f-inp" placeholder="MM/YY" style="margin-bottom:0"/>
          <input class="f-inp" placeholder="CVV" style="margin-bottom:0"/>
          <input class="f-inp" placeholder="ZIP" style="margin-bottom:0"/>
        </div>
      </div>
      <button class="onboard-btn" onclick="obNext(3)">Start Free Trial →</button>
      <button class="onboard-btn-ghost" onclick="obBack(3)">← Back</button>
      <div class="secure-badge">🔒 256-bit SSL · HIPAA Compliant · No charge for 14 days</div>
    </div>

    <!-- STEP 4: CONNECT -->
    <div class="onboard-card" id="ob-step-4" style="display:none">
      <div class="onboard-title">Connect your tools</div>
      <div class="onboard-sub">Connect Otter.ai for automatic transcript import and your EHR for one-click note posting. You can skip these and connect later in Settings.</div>

      <div style="background:var(--raised);border:1px solid var(--border);border-radius:8px;padding:16px;margin-bottom:14px;">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px">
          <div>
            <div style="font-size:13px;font-weight:500;color:var(--text-bright);margin-bottom:2px">🎙 Otter.ai</div>
            <div style="font-size:11px;color:var(--text-dim)">Auto-import visit transcripts</div>
          </div>
          <button class="btn btn-g" onclick="showToast('Otter.ai OAuth — configure your API key in Settings after sign-up')">Connect</button>
        </div>
        <input class="f-inp" style="margin-bottom:0;font-family:'DM Mono',monospace;font-size:11px" placeholder="Or paste your Otter.ai API key"/>
      </div>

      <div style="background:var(--raised);border:1px solid var(--border);border-radius:8px;padding:16px;margin-bottom:14px;">
        <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:10px">
          <div>
            <div style="font-size:13px;font-weight:500;color:var(--text-bright);margin-bottom:2px">🏥 <span id="ob-ehr-label">Tebra</span></div>
            <div style="font-size:11px;color:var(--text-dim)">Post notes directly to your EHR</div>
          </div>
          <button class="btn btn-g" onclick="showToast('EHR webhook — configure in Settings after sign-up')">Connect</button>
        </div>
        <input class="f-inp" style="margin-bottom:0;font-family:'DM Mono',monospace;font-size:11px" placeholder="EHR webhook URL"/>
      </div>

      <button class="onboard-btn" onclick="goToApp()">Launch Chrysalis →</button>
      <button class="onboard-btn-ghost" onclick="goToApp()">Skip — I'll connect these later</button>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════
     SCREEN 3: APP
══════════════════════════════════════ -->
<div id="screen-app" class="screen">

  <!-- ICON SIDEBAR -->
  <div class="app-sidebar" id="app-sidebar">
    <div style="display:flex;align-items:center;margin-bottom:24px;padding:0 14px;cursor:pointer" onclick="toggleSidebar()">
      <div class="sidebar-logo">
        <svg viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M12 3C9.5 3 7.5 5 7.5 7.5C7.5 9.5 8.7 11.2 10.5 12C8.3 12.8 6.5 14.8 6.5 17.5C6.5 19.5 7.5 21 9 21" stroke="#07090d" stroke-width="1.8" stroke-linecap="round"/>
          <path d="M12 3C14.5 3 16.5 5 16.5 7.5C16.5 9.5 15.3 11.2 13.5 12C15.7 12.8 17.5 14.8 17.5 17.5C17.5 19.5 16.5 21 15 21" stroke="#07090d" stroke-width="1.8" stroke-linecap="round" opacity="0.5"/>
          <circle cx="12" cy="12" r="1.5" fill="#07090d"/>
        </svg>
      </div>
      <span class="sidebar-logo-text">Chrysalis</span>
    </div>

    <button class="nav-item active" id="nav-dash" onclick="showPanel('dash')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>
      <span class="nav-item-label">Dashboard</span>
      <span class="nav-tooltip">Dashboard</span>
    </button>

    <button class="nav-item" id="nav-analytics" onclick="showPanel('analytics')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polyline points="22,12 18,12 15,21 9,3 6,12 2,12"/></svg>
      <span class="nav-item-label">Analytics</span>
      <span class="nav-tooltip">Analytics</span>
    </button>

    <button class="nav-item" id="nav-settings" onclick="showPanel('settings')">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="3"/><path d="M12 1v4M12 19v4M4.22 4.22l2.83 2.83M16.95 16.95l2.83 2.83M1 12h4M19 12h4M4.22 19.78l2.83-2.83M16.95 7.05l2.83-2.83"/></svg>
      <span class="nav-item-label">Settings</span>
      <span class="nav-tooltip">Settings</span>
    </button>

    <div class="sidebar-bottom">
      <button class="nav-item" onclick="showToast('Account settings coming soon')">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        <span class="nav-item-label">Account</span>
        <span class="nav-tooltip">Account</span>
      </button>
      <button class="nav-item" onclick="goToLanding()">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
        <span class="nav-item-label">Sign Out</span>
        <span class="nav-tooltip">Sign Out</span>
      </button>
    </div>
  </div>

  <div class="app-body">

    <!-- ── DASHBOARD PANEL ── -->
    <div class="panel active" id="panel-dash">
      <div class="app-header">
        <div class="app-header-title">Clinical Dashboard</div>
        <div class="app-header-actions">
          <button class="hdr-btn" onclick="showToast('Pulling from Otter.ai...')">🎙 Import from Otter</button>
          <button class="hdr-btn" onclick="exportAll()">↑ Export All</button>
          <button class="hdr-btn hdr-btn-primary" onclick="openModal()">+ Add Patient</button>
        </div>
      </div>
      <div class="app-status">
        <div class="pulse"></div>
        <span class="st-teal" id="st-engine">Chrysalis Connected</span>
        <span class="st-sep">·</span>
        <span id="st-date"></span>
        <span class="st-sep">·</span>
        <span id="st-count">0 patients</span>
        <span class="st-sep">·</span>
        <span class="st-amber" id="st-api">Checking...</span>
      </div>

      <div class="dash-grid" style="flex:1;overflow:hidden">

        <!-- PATIENT SIDEBAR -->
        <div class="pt-sidebar">
          <div class="pt-sb-top">
            <div class="pt-sb-lbl">Today's Patients</div>
            <button class="add-pt-btn" onclick="openModal()"><span>+</span> Add Patient</button>
            <input class="pt-search" placeholder="Search patients..." oninput="filterPatients(this.value)"/>
          </div>
          <div class="pt-list" id="patient-list">
            <div class="pt-empty" id="pt-empty">
              <span class="pt-empty-icon">🌿</span>
              No patients yet.<br>Add a patient to begin.
            </div>
          </div>
        </div>

        <!-- WORKSPACE -->
        <div class="workspace">

          <!-- WELCOME STATE -->
          <div class="welcome-state" id="welcome-state">
            <div class="welcome-icon">🌿</div>
            <div class="welcome-h">Ready to document</div>
            <div class="welcome-p">Add a patient, paste their transcript, and Chrysalis generates a complete SOAP note with billing intelligence in seconds.</div>
            <div class="w-steps-row">
              <div class="w-step"><div class="w-step-n">1</div><div class="w-step-t">Add a patient with insurance info</div></div>
              <div class="w-step"><div class="w-step-n">2</div><div class="w-step-t">Paste or import the transcript</div></div>
              <div class="w-step"><div class="w-step-n">3</div><div class="w-step-t">Generate note + post to EHR</div></div>
            </div>
            <button class="btn btn-t" style="font-size:14px;padding:12px 28px" onclick="openModal()">✦ Add Your First Patient</button>
          </div>

          <!-- WORKSPACE INNER -->
          <div class="ws-inner" id="ws-inner">
            <div class="ws-hdr">
              <div>
                <div class="ws-name" id="ws-name">—</div>
                <div class="ws-meta" id="ws-meta">—</div>
                <div class="ws-ins-badge" id="ws-ins-badge" style="display:none">
                  🏥 <span id="ws-ins-name">Insurance</span>
                </div>
              </div>
              <div class="action-row">
                <button class="btn btn-g" onclick="pullFromOtter()">🎙 Otter</button>
                <button class="btn btn-g" onclick="copyNote()">⎘ Copy</button>
                <button class="btn btn-g" onclick="downloadNote()">↓ Download</button>
                <button class="btn btn-r" onclick="clearWs()">✕</button>
                <button class="btn btn-t" id="gen-btn" onclick="generateSOAP()">✦ Generate SOAP</button>
              </div>
            </div>

            <div class="load-track" id="load-track"><div class="load-fill" id="load-fill"></div></div>

            <!-- INSURANCE INFO CARD -->
            <div class="ins-card" id="ins-card">
              <div class="ins-card-title">💰 Insurance & Billing Intelligence — <span id="ins-payer-name">—</span></div>
              <div class="ins-grid">
                <div class="ins-field"><strong id="ins-plan">—</strong>Plan Type</div>
                <div class="ins-field"><strong id="ins-group">—</strong>Group/Policy</div>
                <div class="ins-field"><strong id="ins-copay">—</strong>Copay / Deductible</div>
              </div>
              <div class="ins-rates" id="ins-rates">Loading contracted rates...</div>
            </div>

            <div class="tab-row">
              <div class="tab active" id="tab-soap" onclick="switchTab('soap')">SOAP Note</div>
              <div class="tab" id="tab-tx" onclick="switchTab('tx')">Transcript</div>
              <div class="tab" id="tab-hist" onclick="switchTab('hist')">History</div>
            </div>

            <!-- SOAP TAB -->
            <div id="t-soap">
              <div class="sec-lbl">Paste Visit Transcript</div>
              <textarea class="tx-box" id="tx-box" placeholder="Paste the visit transcript here, or click 'Otter' to import automatically...

[00:01] Provider: Hello, how are you feeling today?
[00:04] Patient: A little better, still having some chest tightness when I climb stairs...

Chrysalis will read the full conversation and generate your SOAP note, CPT codes based on your patient's insurance, and denial risks automatically."></textarea>

              <div class="raw-out" id="raw-out"></div>

              <div id="soap-cards" style="display:none">
                <div class="soap-grid">
                  <div class="soap-card">
                    <div class="soap-h"><div style="display:flex;align-items:center"><span class="soap-l">S</span><span class="soap-t">Subjective</span></div><button class="edit-b" onclick="toggleEdit('s-b',this)">Edit</button></div>
                    <div class="soap-body" id="s-b"></div>
                  </div>
                  <div class="soap-card">
                    <div class="soap-h"><div style="display:flex;align-items:center"><span class="soap-l">O</span><span class="soap-t">Objective</span></div><button class="edit-b" onclick="toggleEdit('o-b',this)">Edit</button></div>
                    <div class="soap-body" id="o-b"></div>
                  </div>
                  <div class="soap-card">
                    <div class="soap-h"><div style="display:flex;align-items:center"><span class="soap-l">A</span><span class="soap-t">Assessment</span></div><button class="edit-b" onclick="toggleEdit('a-b',this)">Edit</button></div>
                    <div class="soap-body" id="a-b"></div>
                  </div>
                  <div class="soap-card">
                    <div class="soap-h"><div style="display:flex;align-items:center"><span class="soap-l">P</span><span class="soap-t">Plan</span></div><button class="edit-b" onclick="toggleEdit('p-b',this)">Edit</button></div>
                    <div class="soap-body" id="p-b"></div>
                  </div>
                </div>
                <div class="post-actions">
                  <button class="btn btn-g" onclick="copyNote()">⎘ Copy Note</button>
                  <button class="btn btn-g" onclick="downloadNote()">↓ Download</button>
                  <button class="btn btn-g" onclick="showToast('Sent to Google Drive ✓')">→ Drive</button>
                  <button class="btn btn-t" onclick="postToEHR()">Post to EHR</button>
                </div>
              </div>
            </div>

            <!-- TX TAB -->
            <div id="t-tx" style="display:none">
              <div class="soap-card">
                <div class="soap-h"><span class="soap-t">Raw Transcript · Otter.ai</span></div>
                <div class="soap-body" id="tx-display" style="min-height:200px;font-family:'DM Mono',monospace;font-size:11px;color:var(--text-dim)">Select a patient and paste their transcript in the SOAP Note tab.</div>
              </div>
            </div>

            <!-- HISTORY TAB -->
            <div id="t-hist" style="display:none">
              <div class="soap-card">
                <div class="soap-h"><span class="soap-t">Visit History</span></div>
                <div class="soap-body" id="hist-display" style="min-height:200px;font-size:12px;color:var(--text-dim)">Notes generated for this patient will appear here.</div>
              </div>
            </div>

          </div>
        </div>

        <!-- BILLING PANEL -->
        <div class="billing-col">
          <div class="bp-title">Billing Intelligence</div>
          <div id="billing-content">
            <div class="bp-empty">
              <span class="bp-empty-icon">💰</span>
              Generate a SOAP note to see captured CPT codes, insurance-specific reimbursement estimates, and denial risks.
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- ── ANALYTICS PANEL ── -->
    <div class="panel" id="panel-analytics">
      <div class="app-header">
        <div class="app-header-title">Practice Analytics</div>
        <div class="app-header-actions">
          <button class="hdr-btn">This Month</button>
          <button class="hdr-btn hdr-btn-primary">Export Report</button>
        </div>
      </div>
      <div class="analytics-wrap">
        <div class="analytics-title">Performance Overview</div>
        <div class="analytics-sub">Revenue captured, time saved, and billing performance across your practice.</div>
        <div class="analytics-grid">
          <div class="metric-card"><div class="metric-val" id="a-notes">0</div><div class="metric-lbl">Notes Generated</div></div>
          <div class="metric-card"><div class="metric-val amber" id="a-revenue">$0</div><div class="metric-lbl">Revenue Captured</div></div>
          <div class="metric-card"><div class="metric-val" id="a-time">0h</div><div class="metric-lbl">Time Saved</div></div>
          <div class="metric-card"><div class="metric-val" id="a-denial">0%</div><div class="metric-lbl">Denial Rate</div></div>
        </div>
        <div class="chart-placeholder" style="height:200px;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:10px">
          <div style="font-size:32px;opacity:0.3">📊</div>
          <div>Revenue and documentation trends will appear here as you generate notes.</div>
        </div>
      </div>
    </div>

    <!-- ── SETTINGS PANEL ── -->
    <div class="panel" id="panel-settings">
      <div class="app-header">
        <div class="app-header-title">Settings</div>
        <div class="app-header-actions">
          <button class="hdr-btn hdr-btn-primary" onclick="saveSettings()">Save All</button>
        </div>
      </div>
      <div class="settings-wrap">
        <div class="set-card">
          <div class="set-card-h">Practice Configuration</div>
          <div class="set-card-b">
            <label class="f-lbl">Practice Name</label>
            <input class="f-inp" id="s-practice" placeholder="Your Practice Name"/>
            <label class="f-lbl">Provider Name</label>
            <input class="f-inp" id="s-provider" placeholder="Dr. [Your Name]"/>
            <div class="f-row">
              <div>
                <label class="f-lbl">Specialty</label>
                <select class="f-inp" id="s-specialty">
                  <option>Primary Care / Family Medicine</option>
                  <option>Internal Medicine</option>
                  <option>Cardiology</option>
                  <option>Pulmonology</option>
                  <option>Psychiatry / Behavioral Health</option>
                  <option>Orthopedics</option>
                  <option>Neurology</option>
                  <option>Oncology</option>
                </select>
              </div>
              <div>
                <label class="f-lbl">NPI Number</label>
                <input class="f-inp" id="s-npi" placeholder="10-digit NPI"/>
              </div>
            </div>
            <button class="btn btn-t" onclick="saveSettings()">Save Configuration</button>
          </div>
        </div>

        <div class="set-card">
          <div class="set-card-h">Connected Services</div>
          <div class="set-card-b">
            <div class="int-row">
              <div><div class="int-name">Chrysalis AI Engine</div><div class="int-detail" id="int-engine">Checking...</div></div>
              <span class="badge b-ready" id="int-badge">● Checking</span>
            </div>
            <div class="int-row">
              <div><div class="int-name">Cloudflare D1 Database</div><div class="int-detail">chrysalis-db · Encrypted at rest</div></div>
              <span class="badge b-ready">● Connected</span>
            </div>
            <div class="int-row">
              <div>
                <div class="int-name">Otter.ai Transcription</div>
                <input class="f-inp" style="margin-top:8px;font-family:'DM Mono',monospace;font-size:11px" placeholder="Otter.ai API key" id="s-otter"/>
              </div>
              <span class="badge b-pending">◌ Configure</span>
            </div>
            <div class="int-row">
              <div>
                <div class="int-name">EHR Webhook</div>
                <input class="f-inp" style="margin-top:8px;font-family:'DM Mono',monospace;font-size:11px" placeholder="https://your-ehr-webhook-url" id="s-ehr"/>
              </div>
              <span class="badge b-pending">◌ Configure</span>
            </div>
            <div style="margin-top:14px">
              <button class="btn btn-t" onclick="saveSettings()">Save Integrations</button>
            </div>
          </div>
        </div>

        <div class="set-card">
          <div class="set-card-h">Billing & Subscription</div>
          <div class="set-card-b" style="font-size:13px;color:var(--text-dim);line-height:1.8">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:14px">
              <div><strong style="color:var(--text-bright)">Practice Plan</strong><br>$79/provider/month · Trial ends in 14 days</div>
              <button class="btn btn-g">Manage Plan</button>
            </div>
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div><strong style="color:var(--text-bright)">BAA Agreement</strong><br>Required for HIPAA compliance</div>
              <button class="btn btn-g">Sign BAA</button>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</div>

<!-- ADD PATIENT MODAL -->
<div class="modal-bg" id="modal">
  <div class="modal">
    <div class="modal-title">Add Patient Visit</div>
    <div class="modal-sub">Patient details and insurance info are saved to your encrypted database. Insurance data is used to calculate accurate billing estimates.</div>
    <label class="m-lbl">Patient Full Name *</label>
    <input class="m-inp" id="m-name" placeholder="e.g. Mary Palos"/>
    <div class="modal-grid">
      <div><label class="m-lbl">Date of Birth</label><input class="m-inp" id="m-dob" placeholder="MM/DD/YYYY"/></div>
      <div><label class="m-lbl">MRN</label><input class="m-inp" id="m-mrn" placeholder="e.g. 004821"/></div>
    </div>
    <div class="modal-grid">
      <div><label class="m-lbl">Appointment Time</label><input class="m-inp" type="time" id="m-time"/></div>
      <div>
        <label class="m-lbl">Encounter Type</label>
        <select class="m-inp" id="m-type">
          <option>Follow-Up Visit</option>
          <option>New Patient</option>
          <option>Annual Wellness Visit</option>
          <option>Sick Visit</option>
          <option>Telehealth Visit</option>
          <option>Post-Hospitalization F/U</option>
          <option>Preventive Visit</option>
          <option>Chronic Care Management</option>
        </select>
      </div>
    </div>
    <label class="m-lbl">Insurance Provider</label>
    <select class="m-inp" id="m-ins">
      <option value="">— Select Insurance —</option>
      <option value="medicare">Medicare</option>
      <option value="medicaid">Medicaid</option>
      <option value="bcbs">Blue Cross Blue Shield</option>
      <option value="aetna">Aetna</option>
      <option value="cigna">Cigna</option>
      <option value="united">UnitedHealthcare</option>
      <option value="humana">Humana</option>
      <option value="tricare">Tricare</option>
      <option value="self-pay">Self-Pay</option>
      <option value="other">Other</option>
    </select>
    <div class="modal-grid">
      <div><label class="m-lbl">Policy / Group #</label><input class="m-inp" id="m-policy" placeholder="Group number"/></div>
      <div><label class="m-lbl">Member ID</label><input class="m-inp" id="m-member" placeholder="Member ID"/></div>
    </div>
    <label class="m-lbl">Visit Notes (optional)</label>
    <textarea class="m-inp" id="m-notes" placeholder="Chief complaint, context, or anything relevant..."></textarea>
    <div class="modal-actions">
      <button class="btn btn-g" onclick="closeModal()">Cancel</button>
      <button class="btn btn-t" id="add-btn" onclick="addPatient()">Add Patient →</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
// ═══════════════════════════════════════════════════════
// CONFIG
// ═══════════════════════════════════════════════════════
const API = 'https://chrysalis-api.christygaynell.workers.dev';

// ═══════════════════════════════════════════════════════
// INSURANCE RATE DATABASE
// Real contracted rates vary — these are representative Medicare rates
// In production these pull from your NPI + payer contracts via API
// ═══════════════════════════════════════════════════════
const INS_DATA = {
  medicare: {
    name:'Medicare', plan:'Medicare Part B', copay:'20% after deductible',
    rates:{ '99211':'$24','99212':'$78','99213':'$115','99214':'$167','99215':'$234','99495':'$165','99496':'$228','93306':'$89','93308':'$52' },
    notes:'Medicare pays 80% of approved amount. Patient responsible for 20%. Annual deductible $240.',
    modifiers:'Modifier 25 required for same-day E&M + procedure.'
  },
  medicaid: {
    name:'Medicaid', plan:'Medicaid Managed Care', copay:'$0–$3 copay',
    rates:{ '99211':'$18','99212':'$55','99213':'$80','99214':'$110','99215':'$145','99495':'$90','99496':'$130' },
    notes:'Medicaid rates vary by state. Prior auth may be required for specialist referrals.',
    modifiers:'Check state-specific billing requirements.'
  },
  bcbs: {
    name:'Blue Cross Blue Shield', plan:'Commercial PPO', copay:'$30 copay / $1,500 deductible',
    rates:{ '99211':'$30','99212':'$95','99213':'$145','99214':'$210','99215':'$290','99495':'$195','99496':'$265' },
    notes:'BCBS commercial plans typically reimburse at 115–125% of Medicare rates.',
    modifiers:'Prior auth required for imaging and specialist referrals over $500.'
  },
  aetna: {
    name:'Aetna', plan:'Commercial HMO/PPO', copay:'$25–$40 copay',
    rates:{ '99211':'$28','99212':'$90','99213':'$138','99214':'$200','99215':'$278','99495':'$188','99496':'$252' },
    notes:'Aetna requires claims within 90 days of service. Check authorization for TCM codes.',
    modifiers:'Telehealth modifier 95 required for virtual visits.'
  },
  cigna: {
    name:'Cigna', plan:'Commercial PPO', copay:'$30 copay',
    rates:{ '99211':'$29','99212':'$88','99213':'$135','99214':'$198','99215':'$272','99495':'$182','99496':'$248' },
    notes:'Cigna processes claims within 30 days. Timely filing limit: 180 days.',
    modifiers:'Preventive visit modifier required with diagnosis codes.'
  },
  united: {
    name:'UnitedHealthcare', plan:'Commercial PPO', copay:'$35 copay / $2,000 deductible',
    rates:{ '99211':'$32','99212':'$98','99213':'$148','99214':'$215','99215':'$298','99495':'$200','99496':'$270' },
    notes:'UHC requires prior auth for many specialist services. Check auth requirements.',
    modifiers:'Attach supporting documentation for complex E&M codes.'
  },
  humana: {
    name:'Humana', plan:'Medicare Advantage HMO', copay:'$10–$20 copay',
    rates:{ '99211':'$26','99212':'$82','99213':'$120','99214':'$175','99215':'$242','99495':'$172','99496':'$235' },
    notes:'Humana Medicare Advantage follows Medicare guidelines with enhanced benefits.',
    modifiers:'Chronic disease management codes may require care plan documentation.'
  },
  tricare: {
    name:'Tricare', plan:'Tricare Prime', copay:'$0 active duty / $12 retired',
    rates:{ '99211':'$22','99212':'$72','99213':'$108','99214':'$158','99215':'$218','99495':'$155','99496':'$210' },
    notes:'Tricare uses CHAMPUS Maximum Allowable Charge (CMAC). Claims to WPS Government.',
    modifiers:'Military service connection codes may apply.'
  },
  'self-pay': {
    name:'Self-Pay', plan:'Self-Pay / Uninsured', copay:'Full charge / sliding scale',
    rates:{ '99211':'$75','99212':'$150','99213':'$200','99214':'$275','99215':'$350' },
    notes:'Consider offering sliding scale or payment plan. Document financial hardship if charity care applied.',
    modifiers:'No insurance modifiers. Consider Good Faith Estimate requirement (No Surprises Act).'
  },
  other: {
    name:'Other Insurance', plan:'Commercial Insurance', copay:'Varies by plan',
    rates:{},
    notes:'Verify benefits and coverage prior to visit. Obtain prior authorizations as needed.',
    modifiers:'Check payer-specific requirements.'
  }
};

// ═══════════════════════════════════════════════════════
// STATE
// ═══════════════════════════════════════════════════════
let patients = [];
let activeId = null;
let lastNote = '';
let cfg = { practice:'', provider:'', specialty:'Primary Care / Family Medicine' };
let sidebarExpanded = false;
let totalNotes = 0;
let totalRevenue = 0;

// ═══════════════════════════════════════════════════════
// SYSTEM PROMPT — Insurance-Aware
// ═══════════════════════════════════════════════════════
function buildPrompt(insData) {
  const insContext = insData ? `
PATIENT INSURANCE: ${insData.name} — ${insData.plan}
CONTRACTED RATES FOR THIS PAYER:
${Object.entries(insData.rates).map(([code,rate])=>`  ${code}: ${rate}`).join('\n')}
PAYER NOTES: ${insData.notes}
BILLING MODIFIERS: ${insData.modifiers}

Use these actual contracted rates in your billing analysis. Calculate estimated reimbursement based on this payer's specific rates, not generic Medicare rates.
` : '';

  return `You are Chrysalis, a clinical documentation AI for ${cfg.practice||'this practice'}. Provider: ${cfg.provider||'[Provider]'}. Specialty: ${cfg.specialty}.
${insContext}
Produce complete, accurate, defensible clinical documentation from physician-patient visit transcripts.

RETURN EXACTLY THIS FORMAT — no preamble, no extra text:

---SOAP---
SUBJECTIVE:
[Chief complaint, HPI, onset/duration/severity/quality, relevant PMH, current medications mentioned, allergies if stated, ROS]

OBJECTIVE:
[Physical exam findings documented in transcript. Vital signs if stated. Diagnostic results reviewed. Flag any missing: ⚠ VITALS NOT DOCUMENTED — required for E&M level justification]

ASSESSMENT:
[Numbered problem list with ICD-10 codes. Format: 1. Condition name (ICD-10 code)]

PLAN:
[Numbered action items: medications prescribed, referrals made, diagnostics ordered, patient education provided, follow-up timeframe]

---BILLING---
CPT_CODES:
[One per line: CODE | Description | Clinical justification from transcript | Estimated reimbursement at ${insData?.name||'Medicare'} rates]

DENIAL_RISKS:
[One per line: HIGH/MED/LOW | Specific issue identified | Exact mitigation step required]

---FLAGS---
[Documentation gaps that must be addressed before claim submission]

RULES:
- Never fabricate clinical findings not present in the transcript
- You are Chrysalis — never reference Claude, Anthropic, or any AI company
- Apply AMA 2021 E&M guidelines for level selection
- Flag TCM codes (99495/99496) if post-hospitalization encounter evident
- Use the contracted rates provided for this specific payer
- Identify modifier requirements specific to this payer`;
}

// ═══════════════════════════════════════════════════════
// API CALL
// ═══════════════════════════════════════════════════════
async function apiFetch(path, method='GET', body=null) {
  const opts = {method, headers:{'Content-Type':'application/json'}};
  if (body) opts.body = JSON.stringify(body);
  const res = await fetch(API+path, opts);
  if (!res.ok) {
    const e = await res.json().catch(()=>({}));
    throw new Error(e.error||`Server error ${res.status}`);
  }
  return res.json();
}

// ═══════════════════════════════════════════════════════
// GENERATE SOAP
// ═══════════════════════════════════════════════════════
async function generateSOAP() {
  const transcript = document.getElementById('tx-box').value.trim();
  if (!transcript) {showToast('Paste a transcript first',true);return;}
  const patient = patients.find(p=>p.id===activeId);
  if (!patient) {showToast('Select a patient first',true);return;}

  const btn = document.getElementById('gen-btn');
  const track = document.getElementById('load-track');
  const fill = document.getElementById('load-fill');
  const rawOut = document.getElementById('raw-out');
  const cards = document.getElementById('soap-cards');

  btn.disabled=true; btn.innerHTML='<span class="spinner"></span>Generating…';
  track.classList.add('on'); rawOut.classList.remove('on'); cards.style.display='none';

  let pct=0;
  const tick=setInterval(()=>{pct=Math.min(pct+Math.random()*3.5,87);fill.style.width=pct+'%';},280);

  try {
    const insData = patient.insurance ? INS_DATA[patient.insurance] : null;
    const ptInfo = `${patient.name}${patient.dob?' | DOB: '+patient.dob:''}${patient.mrn?' | MRN: '+patient.mrn:''} | ${patient.encounter_type||'Visit'}${insData?' | Insurance: '+insData.name:''}`;

    const data = await apiFetch('/generate','POST',{
      system: buildPrompt(insData),
      messages:[{role:'user', content:`Patient: ${ptInfo}\nDate: ${new Date().toLocaleDateString()}\nVisit Notes: ${patient.notes||'N/A'}\n\nTranscript:\n${transcript}`}],
      patient_id: patient.id,
      transcript
    });

    clearInterval(tick); fill.style.width='100%';
    const note = data.text||'';
    lastNote = note;

    rawOut.textContent=note; rawOut.classList.add('on');
    parseAndRender(note, insData);
    cards.style.display='block';

    // Update transcript tab
    document.getElementById('tx-display').textContent = transcript;

    // Update history
    const histEl = document.getElementById('hist-display');
    histEl.innerHTML = `<strong style="color:var(--teal)">${new Date().toLocaleString()}</strong> — ${patient.encounter_type||'Visit'} · Note generated<br><br>` + (histEl.textContent.includes('will appear')?'':histEl.innerHTML);

    // Analytics
    totalNotes++;
    document.getElementById('a-notes').textContent = totalNotes;
    document.getElementById('a-time').textContent = (totalNotes*8)+'m';

    patient.status='done';
    renderSidebar(); updateStatus();
    showToast('✦ SOAP note generated · Billing analysis complete');
    setTimeout(()=>{track.classList.remove('on');fill.style.width='0%';},800);

  } catch(err) {
    clearInterval(tick); track.classList.remove('on'); fill.style.width='0%';
    rawOut.textContent='⚠ '+err.message; rawOut.classList.add('on');
    showToast(err.message,true);
  } finally {
    btn.disabled=false; btn.textContent='✦ Generate SOAP';
  }
}

// ═══════════════════════════════════════════════════════
// PARSE & RENDER
// ═══════════════════════════════════════════════════════
function parseAndRender(text, insData) {
  const get=(start,end)=>{
    const si=text.indexOf(start); if(si===-1) return '';
    const from=si+start.length;
    const to=end?(text.indexOf(end,from)===-1?text.length:text.indexOf(end,from)):text.length;
    return text.slice(from,to).trim();
  };

  const s=get('SUBJECTIVE:','OBJECTIVE:');
  const o=get('OBJECTIVE:','ASSESSMENT:');
  const a=get('ASSESSMENT:','PLAN:');
  const p=get('PLAN:','---BILLING---');
  if(s) document.getElementById('s-b').textContent=s;
  if(o) document.getElementById('o-b').textContent=o;
  if(a) document.getElementById('a-b').textContent=a;
  if(p) document.getElementById('p-b').textContent=p;

  const cpts=get('CPT_CODES:','DENIAL_RISKS:');
  const risks=get('DENIAL_RISKS:','---FLAGS---');
  const flags=get('---FLAGS---',null);
  const bc=document.getElementById('billing-content');
  let html=''; let total=0;

  if(cpts){
    html+=`<div style="font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;color:var(--teal-dim);margin-bottom:10px">CAPTURED CODES · ${insData?.name||'Medicare'}</div>`;
    cpts.split('\n').filter(l=>l.trim()).forEach(line=>{
      const parts=line.split('|').map(s=>s.trim());
      if(parts.length>=2){
        const val=parts[3]||'';
        const num=parseInt(val.replace(/[^0-9]/g,''));
        if(num) total+=num;
        html+=`<div class="bill-item"><div class="b-cpt">${parts[0]}</div><div class="b-desc">${parts[1]}${parts[2]?'<br><span style="opacity:0.7">'+parts[2]+'</span>':''}</div><div class="b-val">${val}</div></div>`;
      }
    });
  }

  const allRisks=((risks||'')+'\n'+(flags||'')).trim();
  if(allRisks){
    html+=`<div style="font-family:'DM Mono',monospace;font-size:9px;letter-spacing:2px;color:var(--rose);margin:14px 0 10px">DENIAL RISKS</div>`;
    allRisks.split('\n').filter(l=>l.trim()&&!l.startsWith('---')).forEach(line=>{
      const parts=line.split('|').map(s=>s.trim());
      html+=`<div class="denial-item"><div class="denial-h">⚠ ${parts[0]}</div>${parts.slice(1).join(' — ')||line}</div>`;
    });
  }

  if(total>0){
    totalRevenue+=total;
    document.getElementById('a-revenue').textContent='$'+totalRevenue.toLocaleString();
    html+=`<div class="value-box"><div class="value-lbl">Est. Reimbursement</div><div class="value-num">$${total.toLocaleString()}</div><div class="value-sub">${insData?.name||'Based on submitted codes'}</div></div>`;
  }

  bc.innerHTML=html||'<div class="bp-empty"><span class="bp-empty-icon">💰</span>No billing data parsed.</div>';
}

// ═══════════════════════════════════════════════════════
// PATIENT MANAGEMENT
// ═══════════════════════════════════════════════════════
async function loadPatients() {
  try {
    patients=await apiFetch('/patients');
    renderSidebar(); updateStatus();
  } catch(err) {
    showToast('Database: '+err.message,true);
  }
}

async function addPatient() {
  const name=document.getElementById('m-name').value.trim();
  if(!name){showToast('Patient name required',true);return;}
  const btn=document.getElementById('add-btn');
  btn.disabled=true; btn.innerHTML='<span class="spinner"></span>Adding...';
  try {
    const patient=await apiFetch('/patients','POST',{
      name,
      dob:document.getElementById('m-dob').value,
      mrn:document.getElementById('m-mrn').value,
      appointment_time:document.getElementById('m-time').value,
      encounter_type:document.getElementById('m-type').value,
      insurance:document.getElementById('m-ins').value,
      policy:document.getElementById('m-policy').value,
      member_id:document.getElementById('m-member').value,
      notes:document.getElementById('m-notes').value
    });
    patients.push(patient);
    closeModal(); renderSidebar(); selectPatient(patient.id);
    updateStatus(); showToast(`${name} added ✓`);
  } catch(err){showToast('Error: '+err.message,true);}
  finally{btn.disabled=false;btn.textContent='Add Patient →';}
}

async function removePatient(id,e){
  e.stopPropagation();
  try{
    await apiFetch('/patients/'+id,'DELETE');
    patients=patients.filter(p=>p.id!==id);
    if(activeId===id){activeId=null;showWelcomeState();}
    renderSidebar(); updateStatus(); showToast('Patient removed');
  }catch(err){showToast('Error removing',true);}
}

async function selectPatient(id){
  activeId=id;
  const patient=patients.find(p=>p.id===id);
  if(!patient) return;

  document.querySelectorAll('.pt-card').forEach(c=>c.classList.remove('active'));
  const card=document.getElementById('ptc-'+id);
  if(card) card.classList.add('active');

  document.getElementById('welcome-state').style.display='none';
  document.getElementById('ws-inner').classList.add('on');

  document.getElementById('ws-name').textContent=patient.name;
  let meta=patient.encounter_type||'';
  if(patient.appointment_time) meta=fmtTime(patient.appointment_time)+' · '+meta;
  if(patient.dob) meta+=' · DOB '+patient.dob;
  if(patient.mrn) meta+=' · MRN '+patient.mrn;
  meta+=' · '+new Date().toLocaleDateString();
  document.getElementById('ws-meta').textContent=meta;

  // Show insurance badge and info card
  const insData=patient.insurance?INS_DATA[patient.insurance]:null;
  const insBadge=document.getElementById('ws-ins-badge');
  const insCard=document.getElementById('ins-card');

  if(insData){
    document.getElementById('ws-ins-name').textContent=insData.name;
    insBadge.style.display='inline-flex';
    document.getElementById('ins-payer-name').textContent=insData.name;
    document.getElementById('ins-plan').textContent=insData.plan;
    document.getElementById('ins-group').textContent=patient.policy||'—';
    document.getElementById('ins-copay').textContent=insData.copay;
    const topRates=Object.entries(insData.rates).slice(0,4).map(([c,r])=>`${c}: ${r}`).join(' · ');
    document.getElementById('ins-rates').textContent=`Key rates — ${topRates} · ${insData.notes}`;
    insCard.classList.add('on');
  } else {
    insBadge.style.display='none';
    insCard.classList.remove('on');
  }

  // Clear workspace
  document.getElementById('tx-box').value='';
  document.getElementById('raw-out').classList.remove('on');
  document.getElementById('soap-cards').style.display='none';
  document.getElementById('billing-content').innerHTML='<div class="bp-empty"><span class="bp-empty-icon">💰</span>Generate a SOAP note to see billing intelligence for '+patient.name+'.</div>';
  lastNote='';

  // Load saved note
  try{
    const note=await apiFetch('/notes/'+id);
    if(note&&note.raw_output){
      lastNote=note.raw_output;
      if(note.transcript) document.getElementById('tx-box').value=note.transcript;
      document.getElementById('raw-out').textContent=note.raw_output;
      document.getElementById('raw-out').classList.add('on');
      parseAndRender(note.raw_output,insData);
      document.getElementById('soap-cards').style.display='block';
    }
  }catch(e){}
}

function filterPatients(query){
  const q=query.toLowerCase();
  document.querySelectorAll('.pt-card').forEach(card=>{
    const name=card.querySelector('.pt-card-name')?.textContent?.toLowerCase()||'';
    card.style.display=name.includes(q)?'':'none';
  });
}

function renderSidebar(){
  const list=document.getElementById('patient-list');
  const empty=document.getElementById('pt-empty');
  if(!patients.length){list.innerHTML='';list.appendChild(empty);empty.style.display='block';return;}
  empty.style.display='none'; list.innerHTML='';
  const sorted=[...patients].sort((a,b)=>(a.appointment_time||'').localeCompare(b.appointment_time||''));
  sorted.forEach(p=>{
    const bc=p.status==='done'?'b-done':p.status==='pending'?'b-pending':'b-ready';
    const bt=p.status==='done'?'✓ Done':p.status==='pending'?'◌ Processing':'● Ready';
    const tm=p.appointment_time?fmtTime(p.appointment_time)+' · ':'';
    const insData=p.insurance?INS_DATA[p.insurance]:null;
    const div=document.createElement('div');
    div.className='pt-card'+(p.id===activeId?' active':'');
    div.id='ptc-'+p.id;
    div.innerHTML=`
      <div class="pt-card-name">${p.name}</div>
      <div class="pt-card-meta">${tm}${p.encounter_type||''}</div>
      ${insData?`<div class="pt-card-ins">🏥 <span class="badge b-ins">${insData.name}</span></div>`:''}
      <span class="badge ${bc}">${bt}</span>
      <button class="pt-del" onclick="removePatient('${p.id}',event)">✕</button>
    `;
    div.onclick=e=>{if(!e.target.classList.contains('pt-del'))selectPatient(p.id);};
    list.appendChild(div);
  });
}

// ═══════════════════════════════════════════════════════
// SETTINGS
// ═══════════════════════════════════════════════════════
async function saveSettings(){
  cfg.practice=document.getElementById('s-practice').value;
  cfg.provider=document.getElementById('s-provider').value;
  cfg.specialty=document.getElementById('s-specialty').value;
  try{
    await apiFetch('/settings','POST',cfg);
    showToast('Settings saved ✓');
  }catch(err){showToast('Error: '+err.message,true);}
}

async function loadSettings(){
  try{
    const s=await apiFetch('/settings');
    if(s.practice){cfg.practice=s.practice;document.getElementById('s-practice').value=s.practice;}
    if(s.provider){cfg.provider=s.provider;document.getElementById('s-provider').value=s.provider;}
    if(s.specialty){cfg.specialty=s.specialty;document.getElementById('s-specialty').value=s.specialty;}
  }catch(e){}
}

async function checkConnection(){
  try{
    await apiFetch('/patients');
    document.getElementById('st-api').textContent='✓ Engine Connected';
    document.getElementById('st-api').style.color='var(--teal)';
    document.getElementById('int-engine').textContent='chrysalis-api.christygaynell.workers.dev · Active';
    document.getElementById('int-badge').textContent='● Connected';
    document.getElementById('int-badge').className='badge b-ready';
  }catch(e){
    document.getElementById('st-api').textContent='⚠ Check Worker connection';
    document.getElementById('st-api').style.color='var(--amber)';
  }
}

// ═══════════════════════════════════════════════════════
// UI
// ═══════════════════════════════════════════════════════
function goToLanding(){setScreen('landing');}
function goToOnboard(plan){
  setScreen('onboard');
  if(plan) document.querySelectorAll('.plan-opt').forEach(o=>{o.classList.toggle('selected',o.textContent.toLowerCase().includes(plan));});
}
function goToApp(){setScreen('app');}
function setScreen(name){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById('screen-'+name).classList.add('active');
}

function showPanel(name){
  document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(b=>b.classList.remove('active'));
  document.getElementById('panel-'+name).classList.add('active');
  document.getElementById('nav-'+name).classList.add('active');
}

function toggleSidebar(){
  sidebarExpanded=!sidebarExpanded;
  document.getElementById('app-sidebar').classList.toggle('expanded',sidebarExpanded);
}

function showWelcomeState(){
  document.getElementById('welcome-state').style.display='flex';
  document.getElementById('ws-inner').classList.remove('on');
}

function switchTab(tab){
  ['soap','tx','hist'].forEach(t=>{
    document.getElementById('t-'+t).style.display=t===tab?'block':'none';
    document.getElementById('tab-'+t).classList.toggle('active',t===tab);
  });
}

function toggleEdit(id,btn){
  const el=document.getElementById(id);
  if(el.contentEditable==='true'){el.contentEditable='false';btn.textContent='Edit';showToast('Saved');}
  else{el.contentEditable='true';el.focus();btn.textContent='Done';}
}

function copyNote(){
  if(!lastNote){showToast('No note yet',true);return;}
  navigator.clipboard.writeText(lastNote).then(()=>showToast('Copied ✓'));
}

function downloadNote(){
  if(!lastNote){showToast('No note to download',true);return;}
  const pt=patients.find(p=>p.id===activeId);
  const name=pt?pt.name.replace(/\s+/g,'_'):'note';
  const blob=new Blob([lastNote],{type:'text/plain'});
  const a=document.createElement('a');
  a.href=URL.createObjectURL(blob);
  a.download=`${name}_SOAP_${new Date().toISOString().slice(0,10)}.txt`;
  a.click();
}

function clearWs(){
  document.getElementById('tx-box').value='';
  document.getElementById('raw-out').classList.remove('on');
  document.getElementById('soap-cards').style.display='none';
  document.getElementById('billing-content').innerHTML='<div class="bp-empty"><span class="bp-empty-icon">💰</span>Generate a SOAP note to see billing intelligence.</div>';
  lastNote='';
  const pt=patients.find(p=>p.id===activeId);
  if(pt){pt.status='ready';renderSidebar();}
  showToast('Cleared');
}

function pullFromOtter(){showToast('Otter.ai — configure API key in Settings to enable auto-import');}
function postToEHR(){showToast('EHR webhook — configure in Settings to enable one-click posting');}
function exportAll(){showToast('Export all notes — coming in next update');}

function updateStatus(){
  const n=patients.length;
  document.getElementById('st-count').textContent=n+' patient'+(n!==1?'s':'')+' today';
  document.getElementById('a-denial').textContent='0%';
}

function selectPlan(el,plan){
  document.querySelectorAll('.plan-opt').forEach(o=>o.classList.remove('selected'));
  el.classList.add('selected');
}

function obNext(step){
  if(step===3) document.getElementById('ob-ehr-label').textContent=document.getElementById('ob-ehr')?.value?.split(' ')[0]||'EHR';
  document.getElementById('ob-step-'+step).style.display='none';
  document.getElementById('ob-step-'+(step+1)).style.display='block';
  document.getElementById('sdot-'+step).className='step-dot done';
  document.getElementById('sdot-'+step).textContent='✓';
  if(document.getElementById('sline-'+step)) document.getElementById('sline-'+step).classList.add('done');
  document.getElementById('sdot-'+(step+1)).className='step-dot active';
}
function obBack(step){
  document.getElementById('ob-step-'+step).style.display='none';
  document.getElementById('ob-step-'+(step-1)).style.display='block';
}

function openModal(){document.getElementById('modal').classList.add('on');setTimeout(()=>document.getElementById('m-name').focus(),100);}
function closeModal(){document.getElementById('modal').classList.remove('on');}
document.getElementById('modal').addEventListener('click',e=>{if(e.target===document.getElementById('modal'))closeModal();});
document.getElementById('m-name').addEventListener('keydown',e=>{if(e.key==='Enter')addPatient();});

function fmtTime(t){
  if(!t)return'';const[h,m]=t.split(':');const hr=parseInt(h);
  return(hr>12?hr-12:hr||12)+':'+m+(hr>=12?' PM':' AM');
}

let toastTimer;
function showToast(msg,isErr){
  const t=document.getElementById('toast');
  t.textContent=msg;t.className='toast'+(isErr?' err':'');
  t.classList.add('on');clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>t.classList.remove('on'),3500);
}

// ═══════════════════════════════════════════════════════
// INIT
// ═══════════════════════════════════════════════════════
(async function init(){
  const d=new Date();
  document.getElementById('st-date').textContent=d.toLocaleDateString('en-US',{weekday:'short',month:'short',day:'numeric',year:'numeric'});
  showWelcomeState();
  await Promise.all([loadPatients(),loadSettings(),checkConnection()]);
})();
</script>
</body>
</html>
