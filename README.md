<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Basma Promotions · Links</title>
<meta name="description" content="Find Basma Promotions on social media and apply to join the team.">
<meta name="theme-color" content="#FCF9F0">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --gold:#F3B912;
    --gold-deep:#D99E00;
    --cream:#FCF9F0;
    --ink:#3A2C00;
  }
  *{box-sizing:border-box;margin:0}
  body{
    min-height:100vh;
    background:var(--cream);
    color:var(--ink);
    font-family:"Montserrat",system-ui,sans-serif;
    display:flex;justify-content:center;
    padding:48px 20px 40px;
    background-image:radial-gradient(circle at 50% -10%,rgba(243,185,18,.18),transparent 55%);
  }
  main{width:100%;max-width:480px;display:flex;flex-direction:column;align-items:center}
  .logo{width:min(320px,80%);height:auto;animation:rise .7s ease both}
  .tag{
    margin:10px 0 34px;font-size:.7rem;letter-spacing:.16em;text-transform:uppercase;
    color:var(--gold-deep);font-weight:500;text-align:center;animation:rise .7s .1s ease both;
  }
  .links{width:100%;display:flex;flex-direction:column;gap:14px;list-style:none;padding:0}
  .links li{animation:rise .6s ease both}
  .link{
    display:flex;align-items:center;gap:14px;
    padding:16px 20px;border-radius:999px;text-decoration:none;
    background:#fff;color:var(--ink);font-weight:600;font-size:1rem;
    border:2px solid var(--gold);
    box-shadow:0 4px 0 var(--gold);
    transition:transform .15s,box-shadow .15s,background .15s,color .15s;
  }
  .link:hover,.link:focus-visible{transform:translateY(-2px);box-shadow:0 6px 0 var(--gold);outline:none}
  .link:active{transform:translateY(3px);box-shadow:0 1px 0 var(--gold)}
  .link svg{width:24px;height:24px;flex:none;fill:var(--gold-deep)}
  .link span{flex:1;text-align:center;margin-right:24px}
  .link.featured{background:var(--gold);color:#2b1f00;box-shadow:0 4px 0 var(--gold-deep);border-color:var(--gold-deep)}
  .link.featured svg{fill:#2b1f00}
  .link.featured:hover{box-shadow:0 6px 0 var(--gold-deep)}
  .link.featured:active{box-shadow:0 1px 0 var(--gold-deep)}
  .divider{
    width:100%;display:flex;align-items:center;gap:14px;margin:12px 0 2px;
    color:var(--gold-deep);font-size:.7rem;letter-spacing:.3em;text-transform:uppercase;font-weight:500;
  }
  .divider::before,.divider::after{content:"";flex:1;height:1px;background:var(--gold);opacity:.6}
  .mail{margin-top:26px;font-size:.8rem;color:var(--gold-deep);user-select:all}
  footer{margin-top:12px;font-size:.75rem;color:var(--gold-deep);opacity:.85}
  @keyframes rise{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
  @media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<main>
  <img class="logo" src="logo.png" alt="Basma Promotions">
  <p class="tag">Build. Aspire. Strive. Master. Ascend.</p>
  <ul class="links" id="links"></ul>
  <p class="mail">Basma.promotions@gmail.com</p>
  <footer>© <span id="year"></span> Basma Promotions</footer>
</main>

<script>
/* ============ EDIT YOUR LINKS HERE ============
   icon options: jobs, instagram, tiktok, facebook, whatsapp, email, web, linkedin, youtube, x, phone
   featured: true  -> filled gold button
   divider: "text" -> adds a small heading between buttons
   Replace each url with your real link. */
const LINKS = [
  { label: "Apply to Work With Us",  url: "https://cgr.cubemarketing.us/refer/boston-ma?ref=Basmala%20Ibrahim", icon: "jobs", featured: true },
  { divider: "Follow Us" },
  { label: "Instagram",              url: "https://www.instagram.com/basmapromotions?cnvx=MWUwczBoenBqemRvNA%3D%3D&utm_source=qr", icon: "instagram" },
  { label: "TikTok",                 url: "https://www.tiktok.com/@basma.promotions?_r=1&_t=ZT-9CD9VwFEdSx", icon: "tiktok" },
  { divider: "Get in Touch" },
  { label: "WhatsApp",               url: "https://wa.me/18572609960?s=p", icon: "whatsapp" },
  { label: "Email Us",               url: "mailto:Basma.promotions@gmail.com", icon: "email" },
];

const ICONS = {
  jobs:'<path d="M9 3a2 2 0 0 0-2 2v1H4a2 2 0 0 0-2 2v4h20V8a2 2 0 0 0-2-2h-3V5a2 2 0 0 0-2-2H9Zm0 2h6v1H9V5ZM2 14v5a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2v-5h-8v1.5h-4V14H2Z"/>',
  instagram:'<path d="M7 2h10a5 5 0 0 1 5 5v10a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5Zm0 2a3 3 0 0 0-3 3v10a3 3 0 0 0 3 3h10a3 3 0 0 0 3-3V7a3 3 0 0 0-3-3H7Zm5 3.5a4.5 4.5 0 1 1 0 9 4.5 4.5 0 0 1 0-9Zm0 2a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5Zm5.2-3.2a1.1 1.1 0 1 1 0 2.2 1.1 1.1 0 0 1 0-2.2Z"/>',
  tiktok:'<path d="M16.6 2h-3.2v13.2a2.9 2.9 0 1 1-2.9-2.9c.3 0 .6 0 .8.1V9.1a6.1 6.1 0 1 0 5.3 6V8.6a7.3 7.3 0 0 0 4.2 1.3V6.7A4.3 4.3 0 0 1 16.6 2Z"/>',
  facebook:'<path d="M22 12a10 10 0 1 0-11.6 9.9v-7H7.9V12h2.5V9.8c0-2.5 1.5-3.9 3.8-3.9 1.1 0 2.2.2 2.2.2v2.5h-1.3c-1.2 0-1.6.8-1.6 1.6V12h2.8l-.4 2.9h-2.3v7A10 10 0 0 0 22 12Z"/>',
  whatsapp:'<path d="M12 2a10 10 0 0 0-8.6 15.1L2 22l5-1.3A10 10 0 1 0 12 2Zm0 2a8 8 0 1 1-4.2 14.8l-.3-.2-2.9.8.8-2.8-.2-.3A8 8 0 0 1 12 4Zm-3 3.3c-.2 0-.5.1-.7.4-.3.3-1 1-1 2.4s1 2.8 1.2 3c.1.2 2 3.1 4.9 4.3 2.4.9 2.9.7 3.4.7.5-.1 1.7-.7 1.9-1.4.2-.7.2-1.2.2-1.4l-.5-.3-1.8-.9c-.3-.1-.5-.1-.7.1l-.8 1c-.1.2-.3.2-.6.1-.3-.1-1.1-.4-2.1-1.3-.8-.7-1.3-1.5-1.4-1.8-.2-.3 0-.4.1-.5l.4-.5c.1-.2.2-.3.3-.5.1-.2 0-.4 0-.5l-.8-1.9c-.2-.5-.4-.5-.6-.5H9Z"/>',
  email:'<path d="M4 4h16a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2Zm0 2v.5l8 5 8-5V6H4Zm16 3-8 5-8-5v9h16V9Z"/>',
  web:'<path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20Zm6.9 9h-3a15 15 0 0 0-1.2-5.2A8 8 0 0 1 18.9 11ZM12 4c.8 1 1.8 3.2 2 7h-4c.2-3.8 1.2-6 2-7ZM9.3 5.8A15 15 0 0 0 8.1 11h-3a8 8 0 0 1 4.2-5.2ZM5.1 13h3c.1 1.9.5 3.700 1.200 5.200A8 8 0 0 1 5.100 13ZM12 20c-.8-1-1.800-3.200-2-7h4c-.2 3.800-1.200 6-2 7Zm2.700-1.800c.7-1.500 1.100-3.300 1.200-5.200h3a8 8 0 0 1-4.200 5.200Z"/>',
  linkedin:'<path d="M4.98 3.5a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5ZM3 9.5h4V21H3V9.5Zm6.5 0h3.8v1.6c.6-1 1.900-1.900 3.900-1.900 4 0 4.800 2.600 4.800 6V21h-4v-5c0-1.300 0-3-1.900-3s-2.100 1.400-2.100 2.900V21h-4V9.500Z"/>',
  youtube:'<path d="M21.6 7.2a2.5 2.5 0 0 0-1.800-1.800C18.200 5 12 5 12 5s-6.200 0-7.800.4A2.500 2.500 0 0 0 2.400 7.200C2 8.800 2 12 2 12s0 3.200.4 4.800a2.500 2.500 0 0 0 1.800 1.800C5.800 19 12 19 12 19s6.200 0 7.800-.4a2.500 2.500 0 0 0 1.800-1.800c.4-1.600.4-4.800.4-4.800s0-3.200-.4-4.800ZM10 15V9l5.200 3L10 15Z"/>',
  x:'<path d="M17.800 3h3.100l-6.800 7.700L22 21h-6.200l-4.900-6.400L5.300 21H2.200l7.300-8.300L2 3h6.400l4.400 5.800L17.800 3Zm-1.100 16.200h1.700L7.400 4.700H5.600l11.100 14.500Z"/>',
  phone:'<path d="M6.600 10.800a15 15 0 0 0 6.600 6.600l2.200-2.200a1 1 0 0 1 1-.25c1.100.37 2.300.57 3.600.57a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1A17 17 0 0 1 3 4a1 1 0 0 1 1-1h3.500a1 1 0 0 1 1 1c0 1.300.2 2.500.57 3.600a1 1 0 0 1-.25 1l-2.200 2.200Z"/>'
};

const ul = document.getElementById("links");
LINKS.forEach((l, i) => {
  const li = document.createElement("li");
  li.style.animationDelay = (0.15 + i * 0.07) + "s";
  if (l.divider) {
    li.innerHTML = '<div class="divider"></div>';
    li.firstChild.textContent = l.divider;
  } else {
    const a = document.createElement("a");
    a.className = "link" + (l.featured ? " featured" : "");
    a.href = l.url;
    if (!l.url.startsWith("mailto:") && !l.url.startsWith("tel:")) { a.target = "_blank"; a.rel = "noopener"; }
    a.innerHTML = '<svg viewBox="0 0 24 24" aria-hidden="true">' + (ICONS[l.icon] || ICONS.web) + '</svg><span></span>';
    a.querySelector("span").textContent = l.label;
    li.appendChild(a);
  }
  ul.appendChild(li);
});
document.getElementById("year").textContent = new Date().getFullYear();
</script>
</body>
</html>
